# Deploying the tracker

I run the tracker and webhook on one Ubuntu 24.04 VPS with Python 3.12,
systemd and Caddy. The paths and service names below are examples from
that installation. The repository does not install systemd units or Caddy.

If you already run the services, see [service health](#check-service-health)
and [watchlist updates](#update-the-live-watchlist) before updating the checkout.

## Prepare the server

Follow the [setup guide](setup.md) to verify API access and choose a budget.
From a fresh checkout on the VPS, create the environment and local files
as the service user. These commands assume Python 3.12 with venv is installed.

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
cp -n .env.example .env
chmod 600 .env
cp -n config/products.example.yaml config/products.yaml
```

Set the eBay and Telegram credentials in the server's own `.env`. Edit the
local watchlist and set the budget. Run `./.venv/bin/python -m app.main --preview`
to check searches before enabling storage.

## Register the account-deletion webhook

The tracker obtains the seller's immutable `userId` with Browse `getItem`
and `fieldgroups=ADDITIONAL_SELLER_DETAILS` before storing a listing.
Each item lookup and retry counts against the same Browse budget. If the ID
is missing or the lookup fails, that listing is skipped for persistence and
alerting. The webhook matches `notification.data.userId` to the indexed
seller ID, so one verified notice removes that seller's rows for every
watchlist product. The username and EIAS token stay out of SQLite.
[Browse item details](https://developer.ebay.com/develop/guides/buy/inventory-discovery-and-refresh-guide) ·
[eBay Marketplace User Account Deletion](https://developer.ebay.com/develop/guides/buy/marketplace-user-account-deletion)

Run the webhook in a separate process on the same VPS, from the same
checkout as the tracker. Use the same SQLite file and a dedicated OS user
with access to the project’s `.env` and `data/`. Waitress listens only on
`127.0.0.1:8081`. Route the public HTTPS path `/ebay/account-deletion`
to that backend with the VPS reverse proxy, preserving the path, query,
signature header and request body. Run both processes under a supervisor
so they restart after failures. The webhook uses `cryptography` to verify
eBay's signature with a cached public key fetched directly from eBay.
[eBay Notification API](https://developer.ebay.com/develop/api/sell/notification_api)

1. Keep `account_deletion_ready: false` and `listing_retention_hours: null`.
2. Set `EBAY_DELETION_ENDPOINT_URL` in the VPS `.env` to the exact public URL
   you will register, including the path. Set `EBAY_DELETION_VERIFICATION_TOKEN`
   to a random secret of 32–80 letters, digits, hyphens or underscores.
   The existing Production `EBAY_CLIENT_ID` and `EBAY_CLIENT_SECRET` let the
   webhook fetch signing keys with an application token. Use the same
   verification token in the portal and keep the credential values private.
3. From the VPS checkout start `./.venv/bin/python -m app.webhook`. With
   the HTTPS route in place, append `?challenge_code=smoke-test` to your
   endpoint URL and open it. Expect HTTP 200 and JSON with a
   `challengeResponse` field. The Portal verifies that the response uses
   the exact URL registered there.
4. Open **Application Keys** in the eBay Developer Portal, select
   **Production**, then **Notifications** next to the App ID. Switch off the
   exemption and select **Marketplace Account Deletion**. Save the alert
   email, notification URL and verification token. Use **Send Test
   Notification**. Expect HTTP 204 and `Verified eBay deletion notice |
   rows deleted=0` in the webhook logs for a database with no matching
   rows. The offline tests exercise actual deletion with fake accounts.
   Share only the HTTP status and the sanitized result line when asking for
   help. [eBay Application Keys](https://developer.ebay.com/my/keys)

The webhook acknowledges with 204 after SQLite commits. Duplicate notices
are safe. A temporary verification or SQLite failure returns 503 so eBay
can retry. A deletion committed during a seller lookup invalidates that
lookup for saving. SQLite uses `secure_delete` for the working copy.
Avoid snapshots or backups of listing state unless you have a way to handle
deleted records in those copies. During an outage of the deletion endpoint,
pause live listing checks until delivery is restored.

## Choose retention and verify alerts

The reminder interval is 14 days from the last successful alert. A reminder
fires on the next check that finds that listing once the interval is due.
Routine sightings update `last_seen_at` and leave the last-alert timestamp
alone. A qualifying price drop takes precedence when both alerts are due.
A successful price drop or reminder starts the next 14-day interval.
A failed send leaves the timer unchanged. A reminder updates the timer
while preserving the price-drop baseline.

To recognize a returning item, SQLite needs the watchlist ID, the eBay
listing ID and the last successful alert time. The seller's immutable ID
links the row to account-deletion notices. The last-seen time controls
expiry. Comparing prices also needs the baseline amount, currency, its
timestamp and whether the price was fixed. The latest title, item URL,
shipping quote and raw API response stay outside the database.

`listing_retention_hours: 336` would mean 14 days **since last seen**.
A repeatedly seen listing can retain its ID and seller association beyond
day 14, and its last-alert time must survive long enough to reach the next
successful qualifying check. If a listing goes unseen for the full period,
its row will expire and a later sighting can send a new-listing alert. A
hard 14-day cap from first observation would remove the link across the
reminder boundary. The chosen policy is **360 hours of inactivity**
(15 days), giving a check that runs late one extra day beyond the reminder
interval. Keep the setting unset until the Developer Portal test passes.
eBay Support supplied no specific duration for this case.
[eBay API License Agreement](https://developer.ebay.com/join/api-license-agreement)

Expiry runs at the start of live checks. Old comparison prices expire
separately, so an active listing can keep its reminder timer after its old
price baseline is gone. Check history keeps 30 days of aggregate counts
and sanitized errors. Account-deletion notices remove matching rows
immediately, independent of the expiry window.

After you end the exemption, register the endpoint and pass the Portal
test, set `account_deletion_ready: true` and
`listing_retention_hours: 360` on the VPS. Run the one-shot from the same
checkout as the webhook with `./.venv/bin/python -m app.main --once`. The
tracker also checks for evidence of a processed signed notice in that
SQLite file. The GET challenge alone leaves that marker unset.

For a matching listing, expect a **New listing** message and a successful
run summary. Each Telegram alert shows the watchlist name, marketplace,
UTC message time, listing title, price, condition, shipping estimates and
direct eBay link. If the link is missing or unsupported, the tracker shows
the listing ID. The deletion webhook clears matching local database rows.
It cannot remove details already sent to Telegram.
Repeat the command. For the same listings at the same prices, expect zero
new alerts. To start continuous checking once the one-shot test works, run
`./.venv/bin/python -m app.main`. It checks immediately and waits
15 minutes after each completed cycle by default. Stop it with Ctrl+C.
Restart after editing the watchlist. A local process lock prevents two tracker
commands from running against the same state at once.

## Running services

The deployed tracker runs on Ubuntu 24.04 with Python 3.12 from the virtual
environment in `/home/admin/item_tracker/.venv`. The app and its account-deletion
webhook share `/home/admin/item_tracker/data/tracker.sqlite3`.

| Service | Role |
|---|---|
| `listie-tracker.service` | Runs `python -m app.main`, checks immediately on startup, then waits 30 minutes after each completed cycle |
| `listie-webhook.service` | Runs `python -m app.webhook` with Waitress on `127.0.0.1:8081` |
| `caddy.service` | Serves HTTPS and forwards `/ebay/account-deletion` to the webhook |

The tracker starts after the webhook. The deployed watchlist searches for
Fairy Tail Manga Box Sets 3–6 by ISBN and keywords on eBay Germany, the UK
and the US. It uses the Czechia delivery filter, a 5% price-drop threshold,
and a local limit of 4,000 Browse requests per rolling 24 hours.

## Check service health

Run these commands from the VPS shell.

```bash
systemctl is-active listie-tracker listie-webhook caddy
sudo journalctl -u listie-tracker -n 50 --no-pager
sudo journalctl -u listie-webhook -n 25 --no-pager
```

Expect all three services to report `active`. In the tracker log, look for
the latest `Check success` summary. A check can succeed with zero matches
or zero alerts. A `partial` or `failed` summary warrants checking the
warnings from that cycle.

## Update the live watchlist

If upgrading a Git checkout that previously tracked `config/products.yaml`,
back up that file outside the checkout **before pulling** the change that
removes it from Git. Restore your copy if missing before restarting.

Edit `/home/admin/item_tracker/config/products.yaml` on the VPS, then apply
the change and check the new run.

```bash
sudo systemctl restart listie-tracker
sudo journalctl -u listie-tracker -n 50 --no-pager
```

Keep the VPS watchlist, `.env`, virtual environment and `data/` in place
when copying application updates. The database holds alert history, the
rolling API budget and evidence of the signed webhook test. The tracker
holds a lock while running, so use the service logs for routine checks.
Run a manual check against the same state only while the service is stopped.

## Deletion and expiry limits

The tracker detects a deletion committed during a seller lookup and skips
that observation. It starts this check after collecting search results.
If a deletion arrives before the lookup starts and eBay still returns
the seller ID, a stale result could recreate a deleted row. This is a
possible timing issue identified during code review.

Expiry runs at the start of live checks. If the tracker is stopped or
all products are disabled, expired rows can remain until live checks
resume. The webhook can still handle deletions independently while running.
