Pink Card application — Version 2

Run locally: node serve-local.mjs
Open http://127.0.0.1:3012 in a browser. Node 20+ is required.
No package installation or build is required. PDF.js loads from a CDN.

Choose a bundled demo (L16 or M28) or upload a two-page PDF. Prepare and
rotate pages, then extract data or open saved sample JSON directly in the
HTML form. Check entries against the source card and export the CSV.
The source card can be shown, rotated, enlarged, and hidden during review.
Page images cannot be saved for demos. Review messages identify affected
visit rows and group identical messages.

Saved sample results need no API key or access code. They are illustrative
transcriptions requiring review. A1815 has been removed from the app.

Live extraction requires OPENAI_API_KEY and OPENAI_ACCESS_CODE in Vercel's
server environment, or in an untracked .env.local for local development.
OPENAI_LATEST_MODEL optionally sets the second model choice.
Never put API key values in browser code, documentation, or Git.
.gitignore excludes environment files and logs. .vercelignore excludes
these from uploads too. The local server serves only allowlisted assets.
The browser sends requests to /api/extract; the API key stays on the server.

Set Vercel Root Directory to App. No build command is required.
Changes to GitHub and deployment must be committed/pushed separately.
