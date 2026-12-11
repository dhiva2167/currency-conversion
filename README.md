# Currency Conversion

Full-stack currency conversion application built with a **Spring Boot 4.1** REST API, **Redis** rate caching, **MongoDB** conversion history persistence, and a **React + Vite** client.

Exchange rates are sourced from [Open Exchange Rates](https://openexchangerates.org/), cached in Redis for 1 hour to minimize external API calls, and used to calculate arbitrary cross-currency conversions on the server. Each conversion is recorded in MongoDB and surfaced in the client's recent history feed.

---

## System Architecture

```mermaid
flowchart LR
    User(["Browser"]) -->|"Static SPA (Vercel / Vite :5173)"| FE["React Client (currency-frontend)"]
    FE -->|"/api/* via Vite Proxy or VITE_API_URL"| Ctrl["CurrencyController (/api)"]

    subgraph Backend["Spring Boot Service (currency_conversion :8080)"]
        Ctrl --> Svc["CurrencyServiceImpl"]
        Svc -->|"getRates()"| Client["ExchangeRateClient (@Cacheable exchangeRates)"]
        Svc -->|"save() / findAll()"| Repo["ConversionHistoryRepository"]
    end

    Client <-->|"Cache Hit or Miss (TTL 3600s, TLS)"| Redis[("Upstash Redis")]
    Client -->|"GET /latest.json (on cache miss)"| OER["Open Exchange Rates API"]
    Repo <-->|"collection: conversion_history"| Mongo[("MongoDB Atlas (currencydb)")]
```

### Architectural Highlights

- **USD-Normalized Cross-Rate Calculation**: Open Exchange Rates' standard `/latest.json` endpoint returns all currency quotes anchored to `USD`. Rather than issuing per-currency base requests, `CurrencyServiceImpl` fetches the unified rate table once and derives any pair's exchange rate via `toRate / fromRate`.
- **Cache-Aside Rate Layer**: `CurrencyConversionApplication` enables Spring caching (`@EnableCaching`), and `ExchangeRateClient.getRates()` caches the `ExchangeRateApiResponse` payload in Redis under the `exchangeRates` key with a 1-hour TTL (`3600000` ms) and null-caching disabled.
- **Zero-Config Dev Proxy, Env-Driven Prod Routing**: During local development, `vite.config.js` proxies `/api` directly to `http://localhost:8080`. In production builds, the React client reads `VITE_API_URL` and routes directly to the hosted backend.

---

## End-to-End Execution Flow

### 1. Application Initialization

```mermaid
sequenceDiagram
    autonumber
    participant UI as React Client (Converter.jsx)
    participant API as CurrencyController
    participant Svc as CurrencyServiceImpl
    participant Cache as Redis (exchangeRates)
    participant OER as Open Exchange Rates
    participant DB as MongoDB (conversion_history)

    par Initial Hydration on Mount
        UI->>API: GET /api/currencies
        API->>Svc: getSupportedCurrencies()
        Svc->>Cache: Lookup "exchangeRates"
        alt Cache Miss
            Cache-->>Svc: null
            Svc->>OER: GET /api/latest.json?app_id=...
            OER-->>Svc: ExchangeRateApiResponse (rates map)
            Svc->>Cache: Store response (TTL 1h)
        else Cache Hit
            Cache-->>Svc: Cached ExchangeRateApiResponse
        end
        Svc-->>API: Set of currency codes
        API-->>UI: JSON array of ISO codes
    and
        UI->>API: GET /api/history
        API->>Svc: getHistory()
        Svc->>DB: findAll()
        DB-->>Svc: All ConversionHistory documents
        Svc-->>API: Reversed list (capped at 10)
        API-->>UI: Recent conversions JSON
    end
```

1. **Client Boot**: `Converter.jsx` initializes with a curated 40-currency fallback list (`CURRENCIES` in `src/currencies.js`) and fires `GET /api/currencies` and `GET /api/history` in parallel via `useEffect`.
2. **Currency Enrichment**: When `/api/currencies` returns, each ISO code is matched against `getCurrencyInfo(code)` to attach display names, symbols, and flags (defaulting to `🌐` for extra codes returned by Open Exchange Rates) and sorted alphabetically by name. If the backend is unreachable at startup, the dropdowns continue working with the local 40-currency list.

### 2. Currency Conversion & Persistence

1. **Client Validation & Submission**: `handleConvert` checks that `amount` is present and greater than `0`, then dispatches `POST /api/convert` with `{ from, to, amount }`.
2. **Rate Lookup**: `CurrencyServiceImpl.convert()` calls `exchangeRateClient.getRates()`, hitting Redis first and calling Open Exchange Rates via WebFlux `WebClient` only on a cache miss.
3. **Server Validation & Arithmetic**:
   - Verifies that `rates` is non-null and contains both `from` and `to` keys; otherwise throws `IllegalArgumentException`.
   - Computes `rateUsed = toRate / fromRate` and `convertedAmount = originAmount * rateUsed`.
4. **Audit Persistence**: Instantiates a `ConversionHistory` document stamped with `LocalDateTime.now()` formatted as `yyyy-MM-dd HH:mm:ss` and saves it to the `conversion_history` collection in MongoDB.
5. **UI Update**: The frontend renders the converted total (2–4 fractional digits), displays both forward (`1 FROM = X TO`) and inverse (`1 TO = 1/X FROM`) unit rates, exposes a one-click copy action, and immediately re-fetches `GET /api/history`.

### 3. History Retrieval

- `CurrencyServiceImpl.getHistory()` reads records via `conversionHistoryRepository.findAll()`, reverses the list in memory so newest entries appear first, and slices to at most 10 items.

---

## Repository Structure

```text
currency_conversion/
├── Dockerfile                         # Root multi-stage Docker build (Temurin 21 JDK -> JRE)
├── render.yaml                        # Render Blueprint targeting ./currency_conversion/Dockerfile
├── .gitignore
├── currency_conversion/               # Spring Boot Backend
│   ├── Dockerfile                     # Service-scoped Dockerfile used by Render dockerContext
│   ├── pom.xml                        # Maven config (Spring Boot 4.1.0, Java 17 target)
│   ├── mvnw / mvnw.cmd                # Maven Wrapper scripts
│   └── src/main/
│       ├── java/project/currency_conversion/
│       │   ├── CurrencyConversionApplication.java   # Entry point + @EnableCaching
│       │   ├── config/WebClientConfig.java          # WebClient bean (Open Exchange Rates base URL)
│       │   ├── client/ExchangeRateClient.java       # @Cacheable("exchangeRates") upstream client
│       │   ├── controller/CurrencyController.java   # REST controller (/api/*, CORS *)
│       │   ├── service/
│       │   │   ├── CurrencyService.java             # Service interface
│       │   │   └── CurrencyServiceImpl.java         # Cross-rate math, history, currency list
│       │   ├── document/ConversionHistory.java      # MongoDB @Document ("conversion_history")
│       │   ├── repository/ConversionHistoryRepository.java
│       │   └── dto/
│       │       ├── ConversionRequest.java
│       │       ├── ConversionResponse.java
│       │       └── ExchangeRateApiResponse.java     # Serializable payload cached in Redis
│       └── resources/
│           ├── application.properties               # Runtime config (env var placeholders + defaults)
│           └── application.properties.example       # Clean template for local setup
└── currency-frontend/                 # React + Vite Frontend
    ├── index.html                     # Mount point + Google Fonts (Inter, Outfit)
    ├── package.json                   # React 18.2, Vite 5.1
    ├── vite.config.js                 # Dev server (:5173) + /api proxy to :8080
    ├── vercel.json                    # Vercel build & SPA rewrite rules
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── Converter.jsx              # Main UI: form, swap, presets, result card, history, theme
        ├── currencies.js              # Metadata for 40 currencies + fallback helper
        └── index.css                  # Light/dark CSS variables & responsive layout
```

---

## Tech Stack

| Layer | Technology | Notes |
| --- | --- | --- |
| **Backend Framework** | Spring Boot `4.1.0` | Compiled for Java `17`; containerized on Eclipse Temurin `21` |
| **HTTP Client** | Spring WebFlux (`WebClient`) | Reactive client invoked synchronously (`.block()`) behind Redis cache |
| **Cache** | Spring Cache + Spring Data Redis | `exchangeRates` cache, TLS enabled, 1-hour TTL (`3600000` ms) |
| **Database** | Spring Data MongoDB | Stores `ConversionHistory` documents in `currencydb.conversion_history` |
| **Frontend** | React `18.2` + Vite `5.1` | Vanilla CSS custom properties (light/dark themes), native Fetch API |
| **External Rate Feed** | Open Exchange Rates | `/api/latest.json` |
| **Hosting** | Render (Docker) & Vercel (Static SPA) | Configured via `render.yaml` and `currency-frontend/vercel.json` |

---

## API Reference

Base path: `/api` (CORS enabled for `*` via `@CrossOrigin(origins = "*")`).

### `POST /api/convert`

Converts an amount between two supported ISO 4217 currency codes and saves the transaction to MongoDB.

**Request Body**

```json
{
  "from": "USD",
  "to": "EUR",
  "amount": 100
}
```

**Response (`200 OK`)**

```json
{
  "from": "USD",
  "to": "EUR",
  "originAmount": 100.0,
  "convertedAmount": 92.15,
  "rateUsed": 0.9215
}
```

- Throws `IllegalArgumentException` if the rate table is unavailable or either currency code is missing from the upstream `rates` map.

### `GET /api/history`

Returns up to the 10 most recent conversion records stored in MongoDB, ordered newest-first.

**Response (`200 OK`)**

```json
[
  {
    "id": "66c71a2b9f1d2e0012ab3456",
    "from": "USD",
    "to": "EUR",
    "originAmount": 100.0,
    "convertedAmount": 92.15,
    "rateUsed": 0.9215,
    "timestamp": "2026-08-22 14:30:05"
  }
]
```

### `GET /api/currencies`

Returns the `Set<String>` of supported currency codes from the cached Open Exchange Rates payload. If the upstream response or its rate map is null, falls back to `["USD", "EUR", "GBP", "INR", "JPY", "AUD", "CAD", "CHF", "CNY"]`.

---

## Configuration & Environment Variables

### Backend (`currency_conversion`)

Configured in `currency_conversion/src/main/resources/application.properties` (see `application.properties.example` for a template):

| Environment Variable | Property Key | Purpose |
| --- | --- | --- |
| `PORT` | `server.port` | HTTP listener port (default: `8080`) |
| `OPENEXCHANGERATES_APP_ID` | `openexchangerates.app-id` | Open Exchange Rates App ID |
| `SPRING_MONGODB_URI` | `spring.mongodb.uri` | MongoDB connection string (targeting `currencydb`) |
| `SPRING_DATA_REDIS_HOST` | `spring.data.redis.host` | Redis host (SSL/TLS enabled in properties) |
| `SPRING_DATA_REDIS_PORT` | `spring.data.redis.port` | Redis port (default: `6379`) |
| `SPRING_DATA_REDIS_PASSWORD` | `spring.data.redis.password` | Redis authentication password |

Fixed cache properties in `application.properties`:
- `spring.data.redis.ssl.enabled=true`
- `spring.cache.type=redis`
- `spring.cache.redis.time-to-live=3600000`
- `spring.cache.redis.cache-null-values=false`

> **Security Note**: Before publishing or sharing forks, ensure `application.properties` relies solely on environment variables and rotate any embedded development credentials.

### Frontend (`currency-frontend`)

| Environment Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_API_URL` | `""` (empty string) | Backend origin for production builds (e.g., `https://your-service.onrender.com`). Leave unset in local development to use the Vite `/api` proxy. |

---

## Local Development

### Prerequisites

- **Java 17+** (or use Docker with Temurin 21)
- **Node.js 18+** and `npm`
- Access to a **MongoDB** instance, a TLS-enabled **Redis** instance (or disable SSL locally), and an **Open Exchange Rates** App ID

### 1. Start the Backend

```bash
cd currency_conversion
```

Export the required environment variables (or populate `src/main/resources/application.properties` from `application.properties.example`):

```bash
# macOS / Linux
export OPENEXCHANGERATES_APP_ID=your_app_id
export SPRING_MONGODB_URI="mongodb+srv://user:pass@cluster.mongodb.net/currencydb?retryWrites=true&w=majority"
export SPRING_DATA_REDIS_HOST=your-redis-host
export SPRING_DATA_REDIS_PORT=6379
export SPRING_DATA_REDIS_PASSWORD=your-redis-password

./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
$env:OPENEXCHANGERATES_APP_ID="your_app_id"
$env:SPRING_MONGODB_URI="mongodb+srv://user:pass@cluster.mongodb.net/currencydb?retryWrites=true&w=majority"
$env:SPRING_DATA_REDIS_HOST="your-redis-host"
$env:SPRING_DATA_REDIS_PORT="6379"
$env:SPRING_DATA_REDIS_PASSWORD="your-redis-password"

.\mvnw.cmd spring-boot:run
```

The API listens on `http://localhost:8080`.

### 2. Start the Frontend

In a separate terminal:

```bash
cd currency-frontend
npm install
npm run dev
```

Vite serves the app on `http://localhost:5173` and forwards `/api/*` requests to `http://localhost:8080`.

---

## Docker & Deployment

### Running Locally with Docker

Build and run from the repository root using the root `Dockerfile`:

```bash
docker build -t currency-backend .
docker run -p 8080:8080 \
  -e PORT=8080 \
  -e OPENEXCHANGERATES_APP_ID=your_app_id \
  -e SPRING_MONGODB_URI="your_mongodb_uri" \
  -e SPRING_DATA_REDIS_HOST=your_redis_host \
  -e SPRING_DATA_REDIS_PORT=6379 \
  -e SPRING_DATA_REDIS_PASSWORD=your_redis_password \
  currency-backend
```

### Production Deployment

- **Backend (Render)**: `render.yaml` defines a Docker web service (`currency-backend`) building from `./currency_conversion/Dockerfile` with `dockerContext: ./currency_conversion`. Configure the MongoDB, Redis, and Open Exchange Rates environment variables in the Render dashboard.
- **Frontend (Vercel)**: `currency-frontend/vercel.json` builds `dist/` via `npm run build` and rewrites all routes to `/index.html`. Set `VITE_API_URL` in Vercel's project environment variables to your deployed Render backend URL (without a trailing slash).

---

## Implementation Notes & Known Limitations

- **History Query Scaling**: `CurrencyServiceImpl.getHistory()` currently calls `findAll()`, reverses the collection in memory, and slices the first 10 items. As `conversion_history` grows, replacing this with a MongoDB `PageRequest` sorted descending by an indexed timestamp or `_id` field will avoid loading the entire collection.
- **Timestamp Format**: `ConversionHistory.timestamp` is stored as an unzoned `String` (`yyyy-MM-dd HH:mm:ss`) generated via `LocalDateTime.now()` in the server's local timezone rather than an ISO-8601 UTC `Instant`.
- **Input & Exception Handling**: `spring-boot-starter-validation` is declared in `pom.xml`, though `ConversionRequest` does not currently enforce bean-validation annotations (`@NotBlank`, `@Positive`) and there is no `@RestControllerAdvice` mapping `IllegalArgumentException` to a structured `400 Bad Request` payload.
- **Serialization**: `ExchangeRateApiResponse` implements `java.io.Serializable` for default Spring Data Redis JDK serialization; switching to a JSON `RedisSerializer` is recommended if cache entries need to remain schema-tolerant across DTO updates.
- **Test Coverage**: Currently includes the default Spring Boot `contextLoads()` test (`CurrencyConversionApplicationTests`), and Docker builds pass `-DskipTests`.
