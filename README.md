# Bivrotha HTML quickstart

A single HTML page, no build step, that loads the Bivrotha browser SDK and only collects analytics after the visitor accepts a consent banner.

## What it shows

1. **Consent first.** The inline consent gate is passed to `init`. The SDK is fail-closed: until it reports `granted`, nothing is stored or sent.
2. **Track.** `page_view` on load (buffered in memory until the banner is answered), `cta_clicked` on the button.
3. **Identify.** `identify({ accountId: "user_123" })`.

## Run

Set `PROPERTY_KEY` in `index.html` to your public property key, then serve the folder (ES modules do not load from `file://`):

```sh
python3 -m http.server 8000   # http://localhost:8000
```

## Environment

There is no build, so no `.env`: the only setting is `PROPERTY_KEY` in `index.html` (public, safe to ship).

## Limitation: the SDK must be published first

The page imports the SDK from jsDelivr's npm CDN (`@bivrotha/sdk@0.1`).
