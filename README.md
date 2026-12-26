# blood-analytics

A tiny self-hosted pageview collector, written in [Blood](https://github.com/anomalyco/blood). One small binary serves a JavaScript snippet, stores pageviews in a local file, and shows a report of pageviews, top pages and top referrers for any date range, as JSON or a plain HTML page.

It is an open-source marketing primitive in the spirit of TracerKit: no accounts, no hosted service, no database, no third-party scripts.

> [!WARNING]
> **Blood is early pre-alpha.** The language, its standard library and the `http` package change often, with no backward compatibility before 1.0. This project pins Blood **0.0.23**. Treat blood-analytics as an experiment, not production infrastructure.

## What it collects, and what it doesn't

Each pageview stores three things: the time, the page's path, and the host of the referring site.

- **No cookies.** The server never sends `Set-Cookie`, and the snippet uses no cookies, `localStorage` or `sessionStorage`.
- **No query strings.** `/pricing?email=ada@example.com` is stored as `/pricing`.
- **No full referrer URLs.** `https://news.ycombinator.com/item?id=1` is stored as `news.ycombinator.com`. Links within your own site count as direct visits.
- **No IP addresses or user agents.** Nothing identifies a visitor, so there are no unique-visitor counts.
- **Nothing leaves your server.** The binary makes no outbound requests.

## Build

You need Linux x86-64 (Haswell or newer) or macOS 15+ on Apple Silicon, and Clang 16 or newer.

```sh
# Install Blood (puts blood in ~/.blood/bin)
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh && sh install.sh
export PATH="$HOME/.blood/bin:$PATH"

# Build and test
git clone https://github.com/coreyhaines31/blood-analytics && cd blood-analytics
blood test
blood build -o analytics
```

`package.blood` pins the compiler to 0.0.23, so a newer `blood` switches to that version (and offers to download it). `package.lock` pins the `http` package and its dependencies.

## Run

```sh
./analytics
# analytics: listening on http://127.0.0.1:8787, storing events in analytics-events.tsv
```

Settings come from environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `ANALYTICS_PORT` | `8787` | Port to listen on |
| `ANALYTICS_BIND` | `127.0.0.1` | `127.0.0.1` for this machine only, `0.0.0.0` for every interface |
| `ANALYTICS_DATA` | `analytics-events.tsv` | The event file. It is created on the first pageview |
| `ANALYTICS_REPORT_TOKEN` | unset | When set, the reports require this token |

The server stops cleanly on Ctrl-C or `SIGTERM`. It speaks plain HTTP, so put it behind a reverse proxy such as Caddy or nginx for HTTPS, for example at `https://stats.example.com`.

## Add it to a site

```html
<script defer src="https://stats.example.com/a.js"></script>
```

The snippet sends one pageview when the page loads and one for each `history.pushState` or back/forward navigation, so single-page apps work too. It posts to `/e` on the server it was loaded from, using `navigator.sendBeacon`.

## Read the report

- **HTML:** open `https://stats.example.com/report`. Pick a range with the date fields.
- **JSON:** `GET /api/report?from=2026-12-01&to=2026-12-26`

`from` and `to` are inclusive UTC dates. Without them the report covers the last 30 days. A range can span up to 366 days.

```json
{
  "from": "2026-12-25",
  "to": "2026-12-26",
  "pageviews": 3,
  "days": [
    { "date": "2026-12-25", "pageviews": 1 },
    { "date": "2026-12-26", "pageviews": 2 }
  ],
  "top_pages": [
    { "path": "/", "pageviews": 2 },
    { "path": "/blog", "pageviews": 1 }
  ],
  "top_referrers": [
    { "referrer": "news.ycombinator.com", "pageviews": 1 }
  ]
}
```

Top pages and top referrers list up to 10 entries each.

If `ANALYTICS_REPORT_TOKEN` is set, send the token as `Authorization: Bearer <token>` or add `?token=<token>` to the report URL. Ingest stays open so any page can report a view. Without a token, anyone who can reach the server can read the reports.

## Endpoints

| Method and path | What it does |
|---|---|
| `GET /a.js` | The snippet |
| `POST /e` | Stores one pageview. Body: `{"p": "/path", "r": "referrer URL", "t": unix_ms}`; `r` and `t` are optional. Answers `204` |
| `GET /api/report` | The report as JSON |
| `GET /report` | The report as an HTML page |
| `GET /` | Redirects to `/report` |

The server keeps the browser's timestamp when it is within a day of its own clock, and uses its own time otherwise.

## Storage

Events go to one append-only, tab-separated file, one line per pageview:

```text
1798310186007	/pricing	news.ycombinator.com
```

Back it up by copying the file. Delete lines to delete data. Lines that don't parse are skipped.

## Limits of v1

- Each report reads the whole event file, which is fine for small and medium sites (a million pageviews is roughly 50 MB).
- Days are UTC.
- There is no bot filtering beyond the fact that most bots don't run JavaScript.
- One process writes the file; don't run two servers on the same file.

## Code

| File | Contents |
|---|---|
| `main.blood` | Reads settings and starts the server |
| `app.blood` | The snippet and the HTTP routes |
| `store.blood` | Cleaning, encoding and appending events |
| `report.blood` | Date ranges, counting, and the HTML page |
| `*_tests.blood` | Tests, run with `blood test` |

## License

[MIT](LICENSE)
