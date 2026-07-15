# Google Flights Scraper API 💰$0.8/1k

Extract structured data from [Google Flights](https://google.com/travel/flights) — 💰$0.8/1k — Scrape Google Flights: fares, routes, layovers, airlines, CO₂. One structured row per itinerary (JSON/CSV). Track price changes across runs, expand to nearby airports & flexible dates, resolve per-seller booking options. API + MCP for AI agents.

**[Google Flights Scraper API 💰$0.8/1k on Apify →](https://apify.com/blackfalcondata/google-flights-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged across runs. Build audit trails of how listings evolve over time.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from Google Flights on a schedule. Export to CSV, JSON, or directly to your database.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from Google Flights.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows.

---

## Quick start

```json
{
  "origin": "JFK",
  "destination": "LAX",
  "outboundDate": "2026-07-22",
  "maxItems": 5
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `origin` | string | — | Origin airport IATA code (e.g., JFK, LAX, LHR) |
| `destination` | string | — | Destination airport IATA code (e.g., LAX, ORD, CDG) |
| `outboundDate` | string | — | Departure date (YYYY-MM-DD format) |
| `returnDate` | string | — | Return date for round-trip flights (YYYY-MM-DD format). Leave empty for one-way. |
| `tripType` | enum | `"one-way"` | Type of trip. If omitted and returnDate is set, defaults to round-trip. |
| `adults` | integer | `1` | Number of adult passengers |
| `children` | integer | `0` | Number of child passengers |
| `cabinClass` | enum | `"economy"` | Preferred cabin class |
| `currency` | string | `"USD"` | Currency code for prices |
| `market` | string | `"us"` | Market code (e.g., us, gb, de) |
| `language` | string | `"en"` | Language code (e.g., en, de, fr) |
| `maxItems` | integer | — | Maximum number of results to return. Leave empty for unlimited. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `maxQueries` | integer | `1000` | Hard cap on total searches after fan-out (radius × dates × batch). |
| `maxExtraFetches` | integer | `100000` | Hard cap on opt-in add-on lookups (market compare / through-fare / booking options). |
| `searches` | array | — | Array of search objects for batch processing |
| `startUrls` | array | — | Paste one or more Google Flights links (a search URL or a results URL with a tfs parameter). Each is fetched as-is and its itineraries are returned — origin, destination, and date are not required when you use this. Accepts a list of URL strings. |
| `incremental` | boolean | `false` | Track NEW / UPDATED / EXPIRED itineraries across runs (price-drop detection). |
| `emitUnchanged` | boolean | `false` | Also output itineraries whose tracked fields did not change since the last run. |
| `stateKey` | string | — | Optional. Pin a name to share one incremental tracking history across runs. Leave empty and each distinct search keeps its own isolated history automatically. |
| `originRadiusKm` | integer | — | Expand the origin to all airports within this many km (0 = origin only). |
| `destRadiusKm` | integer | — | Expand the destination to all airports within this many km (0 = destination only). |
| `dateScanDays` | integer | — | Scan ±N days around the outbound date and return the cheapest itinerary per day (0 = off). |
| `compareMarkets` | array | — | Re-query each itinerary in these markets and attach a point-of-sale price comparison. Billed per extra market. INDICATIVE ONLY — see README; this actor reports prices only and books nothing. |
| `detectThroughFares` | boolean | `false` | For connecting itineraries, look up the direct fare to the connection point and attach a NEUTRAL comparison flag. INFORMATIONAL ONLY — see README; no booking advice, books/sells nothing, no airline branding. |
| `resolveBookingOptions` | boolean | `false` | For each itinerary, resolve the per-seller booking options (airline + travel agencies) with their prices, fare names, and a booking link. Billed per itinerary resolved. INFORMATIONAL ONLY — see README; prices are indicative, this actor books/sells nothing and uses no airline or agency branding. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID where alerts are sent. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Business phone number ID from Meta Business Manager. |
| `whatsappAccessToken` | string | — | Meta Cloud API access token with whatsapp_business_messaging scope. |
| `whatsappTo` | string | — | Recipient phone number in E.164 format (e.g. +14155551234). |
| `webhookUrl` | string | — | Universal escape hatch for n8n / Make / Zapier / custom HTTP backends. Receives a JSON POST per run. |
| `webhookHeaders` | object | — | Additional HTTP headers sent with the generic webhook POST. |
| `notificationLimit` | integer | `5` | Maximum number of itineraries included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental tracking is on, only notify for NEW and UPDATED itineraries. |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. A run-summary is written to the connected app; support is best-effort as Apify expands its connector catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 21-field schema. Missing values are `null` — never omitted.

- `itineraryId`
- `tripType`
- `originIata`
- `destIata`
- `outboundDate`
- `priceUsd`
- `currency`
- `airlines`
- `stops`
- `layoverIatas`
- `durationMinutes`
- `carbonKg`
- `segments`
- `bookingToken`
- `routeDistanceKm`
- `pricePerKm`
- `detourFactor`
- `effectiveSpeedKmh`
- `co2PerKm`
- `trackedHash`
- `changeStatus`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "itineraryId": "3f2a9c1e7b4d8a6f0c5e2d1b9a8f7e6d5c4b3a2f",
  "tripType": "one-way",
  "originIata": "JFK",
  "destIata": "LAX",
  "outboundDate": "2026-07-22",
  "priceUsd": 199,
  "currency": "USD",
  "airlines": [
    "American"
  ],
  "stops": 0,
  "layoverIatas": [],
  "durationMinutes": 361,
  "carbonKg": 215
}
```

*Truncated — full records contain 21 fields. See Output fields for the complete schema.*

**[Try Google Flights Scraper API 💰$0.8/1k now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/google-flights-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Run start | $0.005 |
| Result | $0.0008 |
| Market compared | $0.0025 |
| Through-fare check | $0.0025 |
| Booking options resolved | $0.005 |

See the [actor on Apify](https://apify.com/blackfalcondata/google-flights-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape Google Flights?**
Use this actor on Apify to extract structured data from google.com/travel/flights. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get Google Flights data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape Google Flights?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check Google Flights's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Google Flights Scraper API 💰$0.8/1k](https://apify.com/blackfalcondata/google-flights-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 07*
