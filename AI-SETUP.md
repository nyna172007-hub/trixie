# Connect Trixie to Gemini AI

The website remains a static GitHub Pages app. This Cloudflare Worker securely connects Trixie to Google's Gemini API. Your Gemini API key stays in Cloudflare and is never placed in browser JavaScript.

## What you need
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
- A Cloudflare account.
- Node.js installed on your computer.

## 1. Get your Gemini API key
1. Open Google AI Studio and create an API key.
2. Keep it private. Do not paste it into GitHub, a source file, or the website.

## 2. Deploy the AI backend
1. Download/clone this repository.
2. Open a terminal in the `worker` folder.
3. Run `npx wrangler login`.
4. Run `npx wrangler secret put GEMINI_API_KEY` and paste your Gemini API key when prompted.
5. Run `npx wrangler deploy`.
6. Cloudflare will show a Worker URL similar to `https://trixie-api.YOUR-SUBDOMAIN.workers.dev`.

## 3. Restrict the backend to your website
1. In Cloudflare, open Workers & Pages → trixie-api → Settings → Variables and Secrets.
2. Add a **Text** variable named `ALLOWED_ORIGIN` with the exact website origin, for example `https://nyna172007-hub.github.io` (no trailing slash and no path).
3. Save and deploy the Worker again.

## 4. Point the website at the Worker
1. Open `index.html`.
2. Find `const TRIXIE_API_URL=`.
3. Replace the placeholder with your actual Worker URL, including `https://`.
4. Commit the change to `master`; GitHub Pages will redeploy the website.

## 5. Test safely
Ask Trixie about a late invoice using fictional data first. Confirm that she asks for missing amounts/dates, uses the workspace context carefully, and escalates tax/HMRC, legal, inability-to-cover-essentials, and mounting-debt cases.

## Important limitations
- The Worker defaults to `gemini-2.5-flash`. You can change `GEMINI_MODEL` in `wrangler.toml` to another model available to your Google AI Studio key.
- Gemini API free-tier access, model availability and quotas depend on Google's current terms and your project. Check the current limits in Google AI Studio; free access is not unlimited.
- The current prototype sends the last 12 chat messages and up to 30 recent transactions/invoices to Gemini when a user sends a message. The Worker does not intentionally store chat content. Check Google's current data policies before using real client data.
- This is not yet a production multi-user service. There is no login, per-user cloud database, user-level authorisation, or abuse/rate limiting. Test with fictional data and add these controls before public launch.
- Trixie is decision support, not financial, tax or legal advice.
