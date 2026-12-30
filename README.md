# eBay Availability & Price Tracker

This self-hosted Python app monitors eBay for items on your watchlist.
It sends you a Telegram message when it finds a new listing or the price
drops by a percentage you choose.

I built it because *Fairy Tail* manga box sets were hard to find, and I didn't want to check eBay every day.

![Telegram alert](docs/images/telegram-alert.png)

## Features

- Search eBay Germany, the UK and the US by ISBN, GTIN or keywords.
- Filter by condition, delivery country and buying format.
- Choose a minimum price drop and block individual listings in YAML.
- Get a reminder if a listing is still around 14 days after the last alert.
- Keep alert history across restarts.

## How it works

The tracker reads the [watchlist](config/products.example.yaml) at startup.
I run it on a VPS with a 30-minute wait between checks. If a product has both
an ISBN and keywords, the tracker searches for each separately. That way it
can still find copies where the seller left out the ISBN.

```mermaid
flowchart LR
    W[Watchlist] --> T[Tracker]
    T <-->|Search and seller lookup| E[eBay Browse API]
    T <-->|Listing and alert history| D[(SQLite)]
    T -->|Alerts| B[Telegram]
    N[eBay account deletions] --> C[Caddy] --> H[Webhook]
    H -->|Remove seller records| D
```

The [tracker](app/tracker.py) merges results by listing ID for each product.
It records an alert only after Telegram confirms delivery. If a message
fails, the tracker can try again the next time it sees the listing.

Small price cuts add up. With a 5% threshold, a listing first reported at
€100 can fall to €97 without triggering an alert. If it then reaches €95,
the tracker sends one. A reminder alone doesn't reset that comparison.

A separate [webhook](app/webhook.py) verifies signed account-deletion
notices from eBay and removes matching seller records from the same
SQLite database. Neither process needs a separate database server.

## Getting started

To try the offline suite from the repository root on Linux with Python 3.12
or 3.13, run the following commands. You can leave the watchlist and
credentials unset.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pytest -q
```

- [Windows setup, credentials and a first search](docs/setup.md)
- [VPS deployment, webhook registration and service checks](docs/deployment.md)

## Testing

[GitHub Actions](.github/workflows/tests.yml) runs pytest on Python 3.12
and 3.13 after every push. The [tests](tests/) use simulated HTTP responses
and temporary SQLite databases to check cases like failed deliveries,
duplicate listings after a restart and expired access tokens.

## Limitations

- Keyword matches can include other editions. The country filter doesn't
  guarantee delivery or a final shipping price for your address.
- A crash after Telegram accepts a message but before SQLite records it
  can cause a duplicate. If a listing disappears after a failed send,
  the tracker may never retry it.
- Expiry cleanup runs during live checks. A deletion notice arriving between
  search and seller lookup can leave a [timing gap](docs/deployment.md#deletion-and-expiry-limits).

## AI assistance

I used OpenAI Codex to explain unfamiliar concepts and help me find and
interpret API documentation. I also used it to assist me with code writing, refactoring, debugging and md documents formatting.

## Results
I was able to get sets 1, 2, 3 and 5 for now thanks to this, and it is still looking for sets 4 and 6!

<img src="docs/images/IMG_4930.jpg" alt="frontimage" width="500">

<img src="docs/images/IMG_4931.jpg" alt="backimage" width="500">






## License

[MIT](LICENSE)
