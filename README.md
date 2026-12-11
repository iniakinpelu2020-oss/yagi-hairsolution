# Yagi_hairsolution — Bespoke Digital Storefront

A standalone digital storefront / landing preview for Yagi_hairsolution, hair care & styling service in Ife.

Shared design system and modules are loaded from the ten-storefronts-showcase repo via CDN.

## Stack

- Static HTML / CSS / vanilla JS
- GSAP + ScrollTrigger (CDN)
- Cloudflare Pages ready (no build step)

## Security

- No hardcoded API keys or secrets.
- Booking / quote / order forms structured for server-side verification (Cloudflare Turnstile).
- No custom auth or payment code.
