# Sprottlebed: diagram notes

Sprottlebed is a made-up product for booking allotment plots. Its providers (Vennigrook, Zindlemoor, Frindlecote) and every file cited below are invented to show what proof looks like. In a real project these files live in the project's own repo.

Element ids match the ids in `architecture.excalidraw`. For a person, the id is the figure's body, which the arrows bind to. The head is `<id>-head` and the role name is `<id>-role`.

## People and boxes

| Element | Status | Proof |
|---|---|---|
| `gardener` Gardener | person | `web/routes/book` is the booking page |
| `plotadmin` Plot admin | person | `console/routes/plots` is the plot admin page |
| `proxy` Proxy | running | `.github/workflows/deploy.yml` starts the `proxy` service; `deploy/proxy.conf` sets TLS and rate limits |
| `botcheck` Bot check | new | `.github/workflows/deploy.yml` starts the `botcheck` service, added since the last approved diagram |
| `gate` Admin gate | running | `.github/workflows/deploy.yml` starts the `gate` service |
| `webapp` Web app | running | `.github/workflows/deploy.yml` starts the `web` service |
| `api` Booking API | running | `.github/workflows/deploy.yml` starts the `api` service |
| `console` Admin console | running | `.github/workflows/deploy.yml` starts the `console` service |
| `worker` Reminder worker | planned | `worker/main.py` is a stub, and the deploy workflow does not start it |
| `photos` Photo store | running | `.github/workflows/deploy.yml` starts the `photos` storage service |
| `db` Database | running | `.github/workflows/deploy.yml` starts the `db` service |
| `maps` Vennigrook | running | `web/map.ts` loads tiles with the Vennigrook client library; `web` gets `VENNIGROOK_PUBLIC_KEY` |
| `pay` Zindlemoor | running | `api/fees.py` imports the Zindlemoor client library; `api` gets `ZINDLEMOOR_SECRET_KEY` |
| `mail` Frindlecote | planned | no code imports a Frindlecote client, and no deployed service gets a Frindlecote setting |

## Arrows

| Element | Flow | Status | Proof |
|---|---|---|---|
| `a1` | gardener to proxy: page requests, forms | running | `deploy/proxy.conf` serves the public hostname |
| `a2` | proxy to web app: page requests | running | `deploy/proxy.conf` forwards to `web` |
| `a3` | proxy to bot check: sign-up forms | new | `deploy/proxy.conf` forwards `/sign-up` to `botcheck` |
| `a4` | bot check to Booking API: checked sign-ups | new | `botcheck` gets `API_URL`; `botcheck/forward.py` posts to it |
| `a5` | web app to Booking API: bookings (JSON) | running | `web` gets `API_URL`; `web/api.ts` calls it |
| `a6` | web app to photo store: photo uploads | running | `web` gets `PHOTO_STORE_URL`; `web/upload.ts` writes to it |
| `a7` | plot admin to admin gate: staff sign-in | running | `deploy/gate.conf` serves the admin hostname |
| `a8` | admin gate to admin console: signed-in requests | running | `deploy/gate.conf` forwards to `console` |
| `a9` | admin console to Booking API: plot changes | running | `console` gets `API_URL`; `console/api.ts` calls it |
| `a10` | Booking API to database: reads, writes | running | `api` gets `DATABASE_URL`; `api/db.py` uses the database client library |
| `a11` | Booking API to Zindlemoor: fee payments | running | `api/fees.py` creates charges with the Zindlemoor client library |
| `a12` | reminder worker to Frindlecote: reminder emails | planned | neither end is built |
| `a13` | gardener to Vennigrook: map tiles, straight from the browser (bypass) | running | `web/map.ts` requests tiles from the browser, not through the proxy |

## Footnotes

| Footnote | Link | Status | Proof | Why it is not drawn |
|---|---|---|---|---|
| [1] | Zindlemoor to Booking API, through the proxy: webhook when a fee is paid (bypass) | running | `deploy/proxy.conf` forwards `/webhooks/zindlemoor` to `api`; `api/webhooks.py` handles it | from the providers back to the proxy, it would cross other arrows |
| [2] | Reminder worker to database: reads due bookings | planned | the worker is a stub | it would cross the fee-payments arrow |

## Export

- Settings: scale 2, padding 32, white background, light mode.
- Size: 4017 x 2156 pixels.
- Method: `exportToBlob` from `@excalidraw/excalidraw` 0.17.6 in headless Chrome, after `restoreElements` on the file's elements, with `getDimensions` setting the scale. A real project names its export script here.
