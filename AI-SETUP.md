# Connect Trixie to live AI

The website remains a static GitHub Pages app. This Cloudflare Worker is the small server-side bridge to OpenAI, so the API key is never placed in browser JavaScript.

## What you need
- An OpenAI API key and API billing enabled.
- A Cloudflare account.
- Node.js installed on your computer.

## 1. Deploy the AI backend
1. Download/clone this repository.
2. Open a terminal in the `worker` folder.
3. Run `npx wrangler login`.
4. Run `npx wrangler secret put OPENAI_API_KEY` and paste your OpenAI API key when prompted. Do not put the key in GitHub, a source file, or the website.
5. Run `npx wrangler deploy`.
6. Cloudflare will show a Worker URL similar to `https://trixie-api.YOUR-SUBDOMAIN.workers.dev`.

## 2. Restrict the backend to your website
1. In Cloudflare, open Workers & Pages → trixie-api → Settings → Variables and Secrets.
2. Add a **Text** variable named `ALLOWED_ORIGIN` with the exact website origin, for example `https://nyna172007-hub.github.io` (no trailing slash and no path).
3. Save and deploy the Worker again.

## 3. Point the website at the Worker
1. Open `index.html`.
2. Find `const TRIXIE_API_URL=`.
3. Replace the placeholder with your actual Worker URL, including `https://`.
4. Commit the change to `master`; GitHub Pages will redeploy the website.

## 4. Test safely
Ask Trixie about a late invoice using fictional data first. Confirm that she asks for missing amounts/dates, uses the workspace context carefully, and escalates tax/HMRC, legal, inability-to-cover-essentials, and mounting-debt cases.

## Important limitations
- OpenAI API usage is billed separately from a ChatGPT subscription.
- The model defaults to `gpt-6.3-astra`; if that model is not enabled for your API project, change `OPENAI_MODEL` in `wrangler.toml` to a model available to your API account.
- The current prototype sends the last 12 chat messages and up to 30 recent transactions/invoices to OpenAI when a user sends a message. Cloudflare's Worker forwards the request and does not intentionally store the chat, and the OpenAI request uses `store: false`; check the providers' current data policies before using real client data.
- This is not yet a production multi-user service. There is no login, per-user cloud database, user-level authorisation, or abuse/rate limiting. Restrict access and test with fictional data before sharing widely; add rate limiting, authentication and privacy controls before public launch.
- Trixie is decision support, not financial, tax or legal advice.
