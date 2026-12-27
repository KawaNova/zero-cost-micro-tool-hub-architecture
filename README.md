# Zero-Cost Micro-Tool Hub Architecture

Reference architecture for running SEO & AI-search (`/llms.txt`) ready static micro-tool hubs on **Cloudflare Pages for $0/month** — with **zero npm dependencies**, pure ESM unit testing, and a 6-point pre-deploy QA gate.

## Live Production Hubs Built on This Pattern

- **[Japan Tools Hub](https://japan-tools-hub.pages.dev/?utm_source=github&utm_medium=readme&utm_campaign=010_arch)** — 8 client-side inbound Japan travel & logistics calculators
- **[JP Seido Hub](https://jp-seido-hub.pages.dev/?utm_source=github&utm_medium=readme&utm_campaign=010_arch)** — Japanese compliance & multilingual tax POP generators
- **[AI Dev Tools Hub](https://ai-dev-tools-hub.pages.dev/?utm_source=github&utm_medium=readme&utm_campaign=010_arch)** — LLM API FinOps simulator & raw-HTML `/llms.txt` auditor

Every hub exposes live `/sitemap.xml`, `/robots.txt`, and `/llms.txt` with zero runtime backend.

## Architecture Overview

```text
apps.json                 # Single source of truth (routes, themes, SEO, CTA slots)
├── apps/<slug>/
│   ├── engine.js         # Pure ESM logic (tested via node:assert/strict)
│   └── app.js            # Minimal DOM binding + CSV / Print export
├── tests/
│   └── verify_*.mjs      # Zero-dep unit tests run by check.mjs
├── scripts/
│   ├── build.mjs         # Generates static HTML, OGP, JSON-LD, sitemap.xml, llms.txt
│   └── check.mjs         # 6-point QA gate (tests, SEO, CDN/path/paid-file leak blocks)
└── dist/                 # Deploy directly to Cloudflare Pages ($0/mo)
```

## Core Design Principles

1. **Zero `node_modules` & Zero External CDNs**: Builds in milliseconds on Node 18+ and won't break a year later from peer-dependency churn.
2. **Pure `engine.js` Testing**: Business rules are tested directly with `node:assert/strict` — zero test-runner bloat.
3. **AI-Search Native**: Outputs full static HTML, validated `application/ld+json`, and root `/llms.txt` automatically.
4. **Safe-by-Default Monetization Slots**: Leave `products[].url` empty and zero CTA markup renders; paste a checkout URL and matching tools display a print-hidden product card.

## Get the Full Turnkey Boilerplate

Want the ready-to-clone Node 18+ repository instead of building it from scratch?

Included in the commercial pack:
- Complete `boilerplate/` starter (zero npm deps)
- 3 built-in CSS themes (`dark-dev`, `editorial`, `clean`) switched via 1 line in `apps.json`
- Automated `build.mjs` + 6-point `check.mjs` QA gate
- Working *SaaS Pricing & Break-Even Calculator* (`engine.js` + 5 unit tests)
- 6-page A4 Developer Playbook PDF & Unlimited Commercial Projects License

→ **[Zero-Cost Micro-Tool Hub Boilerplate ($29 · $19 w/ code `SHIPZERO`)](https://kawadev6.gumroad.com/l/zero-cost-micro-tool-hub-boilerplate?utm_source=github&utm_medium=readme&utm_campaign=010_boilerplate)**
