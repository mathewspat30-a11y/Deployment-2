# FuelIQ

FuelIQ's active interface is a browser-local fleet workspace. It opens without an account or password and saves vehicle, driver, trip, fuel-purchase, and manually reported fuel-price records in this browser's `localStorage`.

## Run a local preview

Requirements: Python 3.

```powershell
python -m http.server 8001 --bind 127.0.0.1
```

Open `http://127.0.0.1:8001`. The workspace starts directly; no database setup or sign-in is required. The FastAPI backend remains in the repository but is not used by the active HTML interface.

## Data sources and limits

- Dashboard metrics, charts, alerts, reports, and the rule-based fleet assistant use records saved in this browser.
- Browser data is not protected by an account, is shared with anyone using the same browser profile, and does not sync across browsers or devices. Clearing browser/site data can remove it. Export reports regularly if you need a separate copy.
- Fuel-price reports are entered by users, tagged with the supplied source, and timestamped by the browser. They are not verified market prices or a live market average.
- Nearby station lookup runs only after the user selects **Find stations near me** and approves browser location access. Rounded coordinates are sent to the public OpenStreetMap Overpass service and are not saved by FuelIQ. Coverage and freshness are not guaranteed; when the public service is unavailable, the UI offers a map fallback. This lookup does not provide prices.
- Subscription cards are informational; checkout and recurring billing are not active.

## Security and deployment

This no-sign-in, browser-local mode is intended for local use or demonstrations, not secure multi-user commercial fleet data. A static Cloudflare deployment can serve the interface, but each browser/device has a separate local workspace. The FastAPI backend and database are separate and are not connected to this interface.

`assets/app.js` is an older frontend development copy and is not loaded by `index.html`.
