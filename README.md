# 📡 IP Reputation Checker API

> **Version:** `v0.0.2` · **Release date:** Aug 28, 2026

The **IP Reputation Checker API** helps developers, security teams, and businesses assess the trustworthiness of IPv4/IPv6 addresses. Classifies IPs into categories (VPN, Proxy, Spam Source, Botnet, Clean) with a 0–100 risk score, abuse history, ISP, geolocation, ASN, and Tor detection.

✅ Perfect for:

* Login systems
* Fraud detection
* Firewalls
* Email security
* Web apps
* Bot / botnet mitigation
* Threat intelligence feeds

![IP Reputation Checker API](https://res.cloudinary.com/ds64xs2lp/image/upload/v1757694786/ip_address_e4in4i.gif)

---

## 🔑 Authentication

All requests require an API key (`x-rapidapi-key` header if using RapidAPI).

**Bring Your Own Key (BYOK):** send your own AbuseIPDB key in the `X-AbuseIPDB-Key` header on scan/report endpoints to use your own quota and tier.

---

## 📍 Endpoints

### 1. `/status`

Check service health, API version, and uptime.

**Methods:** `GET`, `POST`

**Parameters:** none

**Example Request (GET):**

```
GET /status
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/status",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 1.2
  },
  "data": {
    "status": "online",
    "version": "v0.0.2",
    "uptime_seconds": 86400,
    "uptime_human": "1d 0h 0m",
    "database": "ok"
  }
}
```

---

### 2. `/scan`

Analyze an IP address for reputation, abuse history, and risk score. Results are cached for 24 hours for fast repeat lookups.

**Methods:** `GET`, `POST`

**Parameters:**

* `ip` *(string, required)* → The IPv4/IPv6 address to scan (e.g. `8.8.8.8`, `118.25.6.39`)
* `max_age` *(int, optional, default 90)* → Look-back window in days (1–365)
* `include_reports` *(bool, optional)* → Include the full abuse report list (`1`/`true`)
* `force_refresh` *(bool, optional)* → Bypass cache and query AbuseIPDB live
* `geo` *(bool, optional)* → Attach geolocation/ASN data to the analysis
* `X-AbuseIPDB-Key` *(header, optional)* → Your own AbuseIPDB key (BYOK)

**Example Request (GET):**

```
GET /scan?ip=118.25.6.39&include_reports=1&geo=1
```

**Example Request (POST):**

```json
POST /scan
{
  "ip": "118.25.6.39",
  "max_age": 90,
  "include_reports": true,
  "geo": true,
  "force_refresh": false
}
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/scan",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 241.1,
    "key_source": "server"
  },
  "data": {
    "input": "118.25.6.39",
    "cached": false,
    "analysis": {
      "ip": "118.25.6.39",
      "risk_score": 85,
      "risk_level": "high",
      "category": "Proxy/VPN",
      "is_whitelisted": false,
      "country_code": "CN",
      "isp": "Tencent Cloud Computing",
      "is_public": true,
      "ip_version": 4,
      "usage_type": "Data Center/Web Hosting/Transit",
      "domain": "tencent.com",
      "is_tor": false,
      "num_distinct_users": 15,
      "total_reports": 48,
      "last_reported_at": "2023-07-10T20:55:14+00:00",
      "reports": [
        {
          "reported_at": "2023-07-10T20:55:14+00:00",
          "comment": "SSH brute force attempt",
          "categories": [18, 22],
          "reporter_id": 1,
          "reporter_country_code": "US",
          "reporter_country_name": "United States"
        }
      ],
      "checked_at": "2026-08-28T10:00:00Z"
    }
  }
}
```

**Errors:**

* `400` → Missing or invalid IP
* `401` → Invalid AbuseIPDB key
* `429` → AbuseIPDB rate limit reached
* `503` → No AbuseIPDB key available
* `500` → Internal error

---

### 3. `/scan/me`

Analyze the caller's own IP address — no parameters needed.

**Methods:** `GET`, `POST`

**Parameters:** none

**Example Request (GET):**

```
GET /scan/me
```

**Example Response:** same shape as `/scan` → `data.analysis`.

---

### 4. `/scan/batch`

Scan up to 20 IP addresses in a single request. Each IP is evaluated independently — one bad address won't fail the whole batch.

**Methods:** `POST`

**Parameters (JSON body):**

* `ips` *(array, required)* → List of IPv4/IPv6 addresses to scan (max 20)
* `max_age` *(int, optional, default 90)* → Look-back window in days (1–365)
* `include_reports` *(bool, optional)* → Include full report lists per IP
* `force_refresh` *(bool, optional)* → Bypass cache for all IPs
* `geo` *(bool, optional)* → Attach geolocation per IP
* `X-AbuseIPDB-Key` *(header, optional)* → Your own AbuseIPDB key (BYOK)

**Example Request (POST):**

```json
POST /scan/batch
{
  "ips": ["118.25.6.39", "8.8.8.8", "1.1.1.1"],
  "max_age": 90,
  "include_reports": true
}
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/scan/batch",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 1200.5
  },
  "data": {
    "scanned": 3,
    "from_cache": 1,
    "errors": 0,
    "results": [
      { "input": "118.25.6.39", "cached": false, "analysis": { "risk_score": 85, "category": "Proxy/VPN", "...": "..." } },
      { "input": "8.8.8.8", "cached": true, "analysis": { "risk_score": 0, "category": "Clean", "...": "..." } },
      { "input": "1.1.1.1", "cached": false, "analysis": { "risk_score": 0, "category": "Clean", "...": "..." } }
    ]
  }
}
```

**Errors:**

* `400` → Missing `ips` array
* `413` → More than 20 IPs provided

---

### 5. `/scan/bulk`

Scan a whole CIDR block (e.g. `8.8.8.0/24`) or a list of up to 40 IPs. Provide exactly one of `network` or `ips`.

**Methods:** `POST`

**Parameters (JSON body):**

* `network` *(string, optional)* → CIDR block to check (e.g. `8.8.8.0/24`)
* `ips` *(array, optional)* → List of IPs to scan (max 40)
* `max_age` *(int, optional, default 90)* → Look-back window in days (1–365)
* `X-AbuseIPDB-Key` *(header, optional)* → Your own AbuseIPDB key (BYOK)

**Example Request (POST — CIDR):**

```json
POST /scan/bulk
{
  "network": "8.8.8.0/24",
  "max_age": 90
}
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/scan/bulk",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 800.2
  },
  "data": {
    "network": "8.8.8.0/24",
    "min_address": "8.8.8.0",
    "max_address": "8.8.8.255",
    "num_possible_hosts": 256,
    "num_distinct_users": 3,
    "total_reports": 7,
    "reported_count": 2,
    "reported_addresses": [
      {
        "ip": "8.8.8.2",
        "num_reports": 5,
        "abuse_confidence_score": 100,
        "country_code": "US",
        "most_recent_report": "2026-08-10T12:00:00Z",
        "last_reported_at": "2026-08-10T12:00:00Z"
      }
    ]
  }
}
```

**Example Request (POST — IP list):**

```json
POST /scan/bulk
{
  "ips": ["118.25.6.39", "8.8.8.8"],
  "max_age": 90
}
```

**Errors:**

* `400` → Missing `network` and `ips`, or invalid network
* `413` → More than 40 IPs provided
* `402` → Block search beyond 30 days requires an AbuseIPDB subscription

---

### 6. `/ipinfo`

Get rich geolocation and network intel for an IP: continent, country, region, city, coordinates, flag, organization, ISP, ASN, and timezone.

**Methods:** `GET`, `POST`

**Parameters:**

* `ip` *(string, required)* → The IPv4/IPv6 address to look up (e.g. `8.8.8.8`)

**Example Request (GET):**

```
GET /ipinfo?ip=8.8.8.8
```

**Example Request (POST):**

```json
POST /ipinfo
{
  "ip": "8.8.8.8"
}
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/ipinfo",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 312.7
  },
  "data": {
    "input": "8.8.8.8",
    "cached": true,
    "geo": {
      "ip": "8.8.8.8",
      "type": "IPv4",
      "continent": "North America",
      "country": "United States",
      "country_code": "US",
      "region": "California",
      "city": "Mountain View",
      "latitude": 37.4056,
      "longitude": -122.0775,
      "flag_emoji": "🇺🇸",
      "org": "Google LLC",
      "isp": "Google LLC",
      "domain": "google.com",
      "asn": 15169,
      "timezone": "America/Los_Angeles"
    }
  }
}
```

**Errors:**

* `400` → Missing or invalid IP
* `400` → `geo_unavailable` for private/reserved addresses

---

### 7. `/domain/{domain}`

Resolve a domain to all its IP addresses and scan the reputation of every one. Accepts bare domains, subdomains, or full URLs.

**Methods:** `GET`, `POST`

**Parameters:**

* `domain` *(path, required)* → Domain, subdomain, or URL (e.g. `example.com`, `https://example.com/page`)
* `max_age` *(int, optional, default 90)* → Look-back window in days (1–365)
* `include_reports` *(bool, optional)* → Include full report lists
* `force_refresh` *(bool, optional)* → Bypass cache
* `X-AbuseIPDB-Key` *(header, optional)* → Your own AbuseIPDB key (BYOK)

**Example Request (GET):**

```
GET /domain/example.com
```

**Example Request (GET — with options):**

```
GET /domain/https://example.com/page?include_reports=1&max_age=30
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/domain/example.com",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 540.3
  },
  "data": {
    "input": "example.com",
    "addresses": ["93.184.216.34", "2606:2800:220:1:248:1893:25c8:1946"],
    "scanned": 2,
    "results": [
      { "input": "93.184.216.34", "cached": false, "analysis": { "risk_score": 0, "category": "Clean", "...": "..." } },
      { "input": "2606:2800:220:1:248:1893:25c8:1946", "cached": false, "analysis": { "risk_score": 0, "category": "Clean", "...": "..." } }
    ]
  }
}
```

**Errors:**

* `400` → Invalid domain
* `400` → `no_addresses` if the domain doesn't resolve

---

### 8. `/reports`

Fetch the complete abuse report history for an IP, including report date, comment, abuse categories, and reporter details.

**Methods:** `GET`, `POST`

**Parameters:**

* `ip` *(string, required)* → The IPv4/IPv6 address (e.g. `118.25.6.39`)
* `max_age` *(int, optional, default 90)* → Look-back window in days (1–365)
* `X-AbuseIPDB-Key` *(header, optional)* → Your own AbuseIPDB key (BYOK)

**Example Request (GET):**

```
GET /reports?ip=118.25.6.39&max_age=90
```

**Example Request (POST):**

```json
POST /reports
{
  "ip": "118.25.6.39",
  "max_age": 90
}
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/reports",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 410.9
  },
  "data": {
    "input": "118.25.6.39",
    "total_reports": 48,
    "reports": [
      {
        "reported_at": "2023-07-10T20:55:14+00:00",
        "comment": "SSH brute force attempt",
        "categories": [18, 22],
        "reporter_id": 1,
        "reporter_country_code": "US",
        "reporter_country_name": "United States"
      }
    ]
  }
}
```

**Errors:**

* `400` → Missing or invalid IP

---

### 9. `/report`

Submit an abuse report for an IP to AbuseIPDB. Requires a key with reporting permission (your own via BYOK, or the server key).

**Methods:** `POST`

**Parameters (JSON body):**

* `ip` *(string, required)* → Address to report (e.g. `1.2.3.4`)
* `categories` *(array, required)* → 1–5 abuse category IDs (see `/categories`)
* `comment` *(string, optional)* → Description of the abuse
* `X-AbuseIPDB-Key` *(header, optional)* → Your own AbuseIPDB key (BYOK)

**Example Request (POST):**

```json
POST /report
{
  "ip": "1.2.3.4",
  "categories": [4, 22],
  "comment": "DDoS traffic observed"
}
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/report",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 380.1
  },
  "data": {
    "reported": true,
    "ip": "1.2.3.4",
    "abuse_confidence_score": 100
  }
}
```

**Errors:**

* `400` → Missing/invalid IP, or invalid categories
* `401` → Key without reporting permission

---

### 10. `/categories`

Get the full AbuseIPDB abuse category reference (IDs 1–23) with names and descriptions. Use these IDs with the `/report` endpoint and to interpret `reports[].categories`.

**Methods:** `GET`

**Parameters:** none

**Example Request (GET):**

```
GET /categories
```

**Example Response:**

```json
{
  "success": true,
  "meta": {
    "api": "IP Reputation Checker",
    "version": "v0.0.2",
    "endpoint": "/categories",
    "timestamp": "2026-08-28T10:00:00Z",
    "latency_ms": 5.0
  },
  "data": {
    "count": 23,
    "categories": [
      { "id": 1, "name": "DNS Compromise", "description": "Abuse was involved in DNS cache poisoning, DNS DDoS, or DNS hijacking." },
      { "id": 4, "name": "DDoS Attack", "description": "Abuse was involved in distributed denial of service attacks." },
      { "id": 7, "name": "Phishing", "description": "Abuse was involved in phishing." }
    ]
  }
}
```

---

## 📦 Changelog (v0.0.2)

**Released Aug 28, 2026** — major expansion over v0.0.1:

* 🆕 9 new endpoints (batch, bulk, geo, domain, reports, reporting, categories, my-IP)
* 🎯 Unified response envelope with `version`, latency, and `key_source`
* ⚡ 24h caching with `force_refresh` control for fast repeat lookups
* 🔑 **Bring Your Own Key (BYOK)** — use your own AbuseIPDB quota
* 🌍 Geolocation & ASN enrichment on every IP
* 📊 New `/scan` options: `max_age`, `include_reports`, `force_refresh`, `geo`

See `docs/CHANGELOG.md` for the full breakdown.
