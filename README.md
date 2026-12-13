# Placeholder Website

Placeholder website across all new domains.

## What gets deployed

- `public/index.html` is the live page. It is the only folder the Cloudflare Worker serves (see `wrangler.jsonc`).
- `designs/` holds the design proposals for development only. It is not deployed and cannot be reached on the live site.

## Previewing the designs (developers)

Open `designs/preview.html` (round 1) or `designs/round-2/preview.html` (round 2) directly in a browser from your local copy.

## Local testing of the live page

Open `public/index.html` in a browser, or run `npx wrangler dev` to serve it as the Worker would.
