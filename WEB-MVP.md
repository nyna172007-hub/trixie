# Trixie web MVP

This branch adds a browser-based Trixie testing interface.

## Run locally

Open `index.html` in any modern browser. No package manager, build step, or installation is needed. The demo workspace stores its sample data in that browser's local storage.

## Publish a shareable website with GitHub Pages

1. Merge this branch into `master`.
2. In the GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. The included workflow deploys the static site when `index.html` or the workflow changes on `master`.
5. When the workflow completes, the public site will be at `https://nyna172007-hub.github.io/trixie/`.

The repository must remain public for a free public Pages site. If GitHub Pages is not available for the account/repository plan, use another static host such as Cloudflare Pages or Netlify.

## Prototype scope and limitations

- This is a front-end testing MVP. It has a single shared demo login prompt, not real user accounts.
- Transactions, invoices, suggestions and activity are stored in local browser storage, not a shared database. Each tester sees their own browser's records.
- CSV parsing happens locally in the browser. Only CSV is supported; PDF, Excel and bank-feed imports are not implemented.
- The assistant uses guided rule-based responses. It is not connected to OpenAI or a live model yet.
- The dashboard includes illustrative sample records and a deliberately illustrative chart. Replace these with test data before evaluating real workflows.
- Do not upload real bank statements or sensitive financial information during public testing. There is no authentication, server-side storage, encryption workflow, or production security review.
- Trixie is decision support, not financial, tax or legal advice. HMRC/tax, legal disputes, inability to cover essentials and mounting debt should be escalated to qualified support.

## Next production steps

A production service will need real authentication, a database with per-user access controls, secure file processing, audited OpenAI API integration on a server (never expose an API key in browser code), robust CSV/PDF/XLSX parsers, consent and retention controls, and security/privacy review.
