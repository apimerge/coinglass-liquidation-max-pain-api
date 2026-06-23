# CoinGlass Liquidation Max Pain API

Run a tiny REST API for CoinGlass liquidation max-pain data, powered by the Apify Actor:

https://apify.com/api_merge/coinglass-liquidation-max-pain

This project is for developers who want a simple endpoint like:

```text
GET /max-pain?range=24h
```

Use it to fetch current price, long max-pain liquidation levels, and short max-pain liquidation levels for major crypto symbols as clean JSON.

## Run the API

Install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Start FastAPI:

```bash
uvicorn app.main:app --reload
```

Open the interactive docs:

```text
http://127.0.0.1:8000/docs
```

## Call the API

Send your Apify token with the request:

```bash
curl "http://127.0.0.1:8000/max-pain?range=24h" \
  -H "Authorization: Bearer apify_api_your_token_here"
```

Response shape:

```json
{
  "success": true,
  "actor": "api_merge/coinglass-liquidation-max-pain",
  "runId": "abc123",
  "datasetId": "def456",
  "input": {
    "range": "24h"
  },
  "data": {
    "success": true,
    "message": "Liquidation max pain data fetched successfully.",
    "range": "24h",
    "data": [
      {
        "symbol": "BTC",
        "price": 110625.1,
        "long_max_pain_liq_level": 75677278.26,
        "long_max_pain_liq_price": 113046.71,
        "short_max_pain_liq_level": 44617473.19,
        "short_max_pain_liq_price": 109748.37
      }
    ]
  }
}
```

## Optional: use .env

If you do not want to send the token in every request:

```bash
cp .env.example .env
```

Edit `.env`:

```env
APIFY_TOKEN=apify_api_your_real_token_here
RANGE=24h
```

Then call the API without the `Authorization` header:

```bash
curl "http://127.0.0.1:8000/max-pain?range=7d"
```

Keep `.env` private. It is ignored by Git.

## POST example

```bash
curl -X POST "http://127.0.0.1:8000/max-pain" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer apify_api_your_token_here" \
  -d '{"range":"24h"}'
```

## Error response

If the Apify Actor finishes with a non-success status, the API returns the run details and any dataset error items that were available.

```json
{
  "detail": {
    "message": "Actor run did not succeed.",
    "actor": "api_merge/coinglass-liquidation-max-pain",
    "runId": "o23lPQCZdKJMkkxX4",
    "status": "FAILED",
    "statusMessage": "CoinGlass did not return usable liquidation max pain data right now. Please run the Actor again in a few minutes.",
    "exitCode": 91,
    "datasetId": "abc123",
    "input": {
      "range": "24h"
    },
    "datasetItems": [
      {
        "success": false,
        "message": "CoinGlass did not return usable liquidation max pain data right now. Please run the Actor again in a few minutes.",
        "errorCode": "TEMPORARY_UNAVAILABLE"
      }
    ]
  }
}
```

## Input

| Field | Required | Example | Description |
| --- | --- | --- | --- |
| `range` | Yes | `24h` | Time range for liquidation max-pain data. |

Supported ranges:

```text
12h, 24h, 48h, 3d, 7d, 14d, 30d
```

## Python script

You can also run the Actor directly from a Python script:

```bash
python examples/run_max_pain.py --range 24h
```

The script asks for your Apify token in a hidden prompt, starts the Actor, prints the dataset result, and saves it to `result.json`.

## Get an Apify token

1. Open Apify Console.
2. Go to **API & Integrations**.
3. Copy or create an API token.
4. Use it in the `Authorization` header, paste it into the script prompt, or save it in `.env` as `APIFY_TOKEN`.

## What you can build

- Liquidation pressure dashboards
- Long and short max-pain monitors
- Trading research notebooks
- Alerting tools around liquidation pressure zones
- Scheduled max-pain snapshots through Apify

## Deployment note

If you deploy this API publicly with your own `APIFY_TOKEN` in `.env`, protect the service with your own auth, rate limits, or billing. Otherwise, public users can consume your Apify account.

## Official Apify Actor

Use the hosted Actor here:

https://apify.com/api_merge/coinglass-liquidation-max-pain

## Files

```text
.
├── .env.example
├── README.md
├── requirements.txt
├── app
│   ├── __init__.py
│   └── main.py
└── examples
    ├── fastapi.md
    ├── python.md
    └── run_max_pain.py
```
