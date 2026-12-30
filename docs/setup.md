# Local setup

Run commands from the repository root. The offline suite needs Python 3.12
or 3.13 and no service credentials. To run it on Linux, see the
[quick start](../README.md#getting-started).

## Install and test on Windows

```powershell
py -3.13 --version
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest -q
```

All tests should pass. The commands below use the same interpreter.
On Linux, replace `.\.venv\Scripts\python.exe` with `./.venv/bin/python`.

## Live integration checks

The following commands contact production services. Check that your eBay
application has access to Browse and that your intended use is permitted.
The [probe](../probe.py) runs one check at a time without saving listing state.

Only when ready, create the local file once with
`Copy-Item .env.example .env` and edit it locally. Existing environment
variables take precedence. Never share .env, tokens, request headers or raw logs.

### eBay

From [Application Keys](https://developer.ebay.com/my/keys), use Production
App ID for EBAY_CLIENT_ID and Cert ID for EBAY_CLIENT_SECRET.
Each invocation requests a short-lived application token and uses it once
for one page of up to five fixed-price results. EBAY_DE is the default.
Use `--marketplace EBAY_GB` or `--marketplace EBAY_US` to check a different
site. The delivery country stays CZ for every site. A marketplace selects
the eBay site and can include items located outside its home country.

```powershell
.\.venv\Scripts\python.exe probe.py ebay
.\.venv\Scripts\python.exe probe.py ebay --keywords "Fairy Tail Manga Box Set 1"
.\.venv\Scripts\python.exe probe.py ebay --marketplace EBAY_GB --keywords "Fairy Tail Manga Box Set 1"
```

The default query uses ISBN 9781632368850 as GTIN. If it succeeds with zero
matches, try the keyword command separately. Keyword searches can find listings
missing that identifier and can also match unrelated editions. Zero results
only describes this query. The CZ delivery filter and returned shipping quotes
do not guarantee delivery or a final cost to a specific address.
On failure, share only the operation, HTTP status and numeric error ID if shown.

Check application usage on demand with the [Developer Analytics API](https://developer.ebay.com/develop/api/sell/developer_analytics_api).

```powershell
.\.venv\Scripts\python.exe probe.py ebay-quota
```

Look for the Browse window, limit, used count, remaining count and reset.
The [public quota table](https://developer.ebay.com/develop/api/buy/api_call_limits)
lists a default of 5,000 calls/day for Browse methods other than getItems.
Use your application's reported limit. The one-shot probe stops on HTTP 429
and shows the retry time if supplied. If it is absent, check the reported quota
and reset before trying again. Enforce a budget before introducing polling.

### Telegram

Use [BotFather](https://t.me/BotFather) and /newbot for a dedicated bot.
Set TELEGRAM_BOT_TOKEN locally. Start a private chat with the bot using /start.
For a new bot without a webhook, run this from the project directory.
It prints a candidate ID only for a single private /start chat. Keep it private.

```powershell
.\.venv\Scripts\python.exe probe.py chat-id
```

Only proceed if you can identify your own chat. Set TELEGRAM_CHAT_ID to its ID.
No group or administrator permissions are needed. Send one generic message with
`.\.venv\Scripts\python.exe probe.py telegram` and confirm receipt in Telegram.

Once both live checks work, rerun whichever search found results, this time
with `--notify` to send one detailed alert from your local machine.
This contacts production eBay and Telegram without writing tracker state.

```powershell
.\.venv\Scripts\python.exe probe.py ebay --keywords "Fairy Tail Manga Box Set 1" --marketplace EBAY_DE --notify
```

The terminal shows up to five results. The probe sends the first matching
fixed-price listing with a supported direct link, using the query as the
watchlist name. If none qualifies, it sends nothing.

## Create a watchlist

Start with the [example](../config/products.example.yaml).

For a fresh installation, create your local watchlist from the repository
root. Skip this step if you already have one. Offline tests need no local
watchlist. Git ignores the local copy, so back it up separately.

PowerShell:

```powershell
if (-not (Test-Path config/products.yaml)) {
    Copy-Item config/products.example.yaml config/products.yaml
}
```

Linux:

```bash
cp -n config/products.example.yaml config/products.yaml
```

Edit `config/products.yaml` on each machine that runs the tracker.
The example starts with one product on eBay Germany. Leave the webhook
and retention settings unchanged for preview. Set the budget before running it.

## Preview a search

Use the quota reported above. In `config/products.yaml`, set
`daily_api_budget` below the available daily limit, allowing room for API
usage outside this tracker. For example, 4,000 leaves headroom if the app has a
5,000-call daily Browse allowance and no other substantial usage. The tracker
charges each Browse attempt, including retries, to a local rolling 24-hour
counter that survives restarts. Requests from the probe or other clients
use the application’s actual quota separately. [Default Browse limits](https://developer.ebay.com/develop/api/buy/api_call_limits)

```powershell
.\.venv\Scripts\python.exe -m app.main --preview
```

Expect a `Check success` line with successful search and match counts. A
successful search can return zero matches. `partial` means some requests or
alerts failed while at least one search succeeded. `failed` means every search
failed. The command exits with status 1 for partial or failed runs. Preview
saves aggregate check results and usage counters locally. Listing data stays in
memory and Telegram is idle. Share the summary line and any warning’s operation,
HTTP status and numeric eBay error code.

To confirm production Browse returns the seller IDs required for deletion,
run the same preview with `--verify-seller-ids`. It adds one Browse
item-detail lookup per candidate per watchlist product, plus any retries.
Expect a `Seller ID preview` line showing verified and candidate counts.
A zero-candidate run leaves the item-detail integration unverified. The
preview saves only aggregate diagnostics and usage counts.

## Watchlist and alert behavior

To block a misleading eBay listing, replace `blocked_listing_ids: []` under
`settings` with a list of quoted item numbers. Copy the number after `/itm/`
in the alert link and omit the query string.

```yaml
settings:
  blocked_listing_ids:
    - "123456789012"
```

Keep the other settings in place. The block applies across all tracked
products and marketplaces, including price drops and 14-day reminders.
Restart the tracker after editing. Blocking a listing leaves its previous
Telegram messages and existing alert history alone.

- Keep each product’s `id` stable across edits. Set `enabled: false` to pause
  it or remove the entry from YAML. Give a materially different product its own
  ID. Quote identifiers to preserve their digits. The `isbn` field accepts an
  ISBN-13 or an 8-, 12-, 13- or 14-digit GTIN.
- Each enabled product sends one request per configured marketplace for each
  configured search method, with up to 20 results per request and no additional
  pages. The example makes two searches per check. The deployed watchlist
  uses four products, three marketplaces
  and two methods, or 24 searches per check. At 48 checks per day that
  would be 1,152 searches before seller lookups and retries. The tracker
  waits 30 minutes after each completed check.
- The tracker processes GTIN results first and merges search results with the
  same eBay listing ID. Keyword searches require the query’s words in the title
  and check the number for numbered box sets. Results can still vary by
  edition or language. Add a language term to the keywords if you want to
  require that term in titles, accepting that some sellers omit it.
- The default uses fixed-price listings in eBay’s broad new and used condition
  categories. Setting `fixed_price_only: false` allows new-listing alerts for
  auction-only listings too. Price-drop alerts apply to fixed prices.
- The eBay delivery-country filter checks eligibility at the country level.
  Delivery to your address and the destination used for returned shipping
  estimates remain unverified. Missing quotes appear as unknown.
  [Browse filters](https://developer.ebay.com/api-docs/buy/static/ref-buy-browse-filters.html)
- A price drop is measured against the last successful new-listing or
  price-drop alert's fixed price.
  When eBay supplies the original listing currency and price, the tracker uses
  those amounts to avoid comparing currency conversions. A currency change
  or expired comparison price establishes a fresh baseline. Small reductions
  can add up to the configured threshold.
- A failed alert is retried in a later check if the listing is still found and
  qualifies. An interruption between Telegram accepting the alert and SQLite
  recording it can result in a duplicate. Missing search results leave
  existing observations intact until expiry.

For unattended polling and live alerts, continue with the
[deployment guide](deployment.md). The tracker requires a verified webhook
before it will save listings.
