<div align="center">
  <img src="chore.png" width="140" alt="Chore0 Automation" />
  <h1>Chore0 — landing page</h1>
  <p>Static marketing page for <strong>Chore0</strong>, the public face of the ChoreoAI automation platform.</p>
</div>

## What this is

A single-file React landing page for a product that combines **AI voice assistants** with **VLM-powered credential automation**. It was the top of the funnel for the ChoreoAI platform — the actual product is documented in the [ChoreoAI case study](https://github.com/AinaLuc/choreoai).

No build step: React, ReactDOM, Babel and Tailwind load from CDNs, so the page is three HTML files and an image. That made it trivial to edit copy and deploy to any static host.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Landing page — hero, features, about, contact |
| `terms.html` | Terms of Service |
| `privacy.html` | Privacy Policy |

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Editing

Everything is in `index.html`:

- **Copy / sections** — `Hero`, `Features`, `About`, `Contact` components.
- **Contact form** — posts to a Formspree endpoint; change the `action` to your own form id.
- **Brand** — colors are Tailwind `teal`/`cyan` utilities; the logo is `chore.png`.
- **Images** — Pexels placeholders in the feature cards.

## Note

This is a marketing artifact, not the product source. The platform itself (multi-tenant n8n/Langflow/Flowise deployment, Stripe billing, LiveKit voice agents) is private. See [AinaLuc/choreoai](https://github.com/AinaLuc/choreoai) for the architecture write-up.
