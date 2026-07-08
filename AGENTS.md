# Gosu Copilot

AI coding assistant UI (NTT DATA) fine-tuned on Guidewire Gosu patterns. Single-page
Create React App frontend (`react-scripts` 5) with one Vercel serverless function
(`api/chat.js`) that proxies chat requests to the Anthropic Messages API.

## Cursor Cloud specific instructions

### Layout / services
- Frontend: Create React App. Standard scripts live in `package.json` (`npm start` dev
  server on port 3000, `npm run build`, `npm test`). Lint runs automatically as part of
  `npm start` / `npm run build` via the CRA `react-app` ESLint config.
- API: `api/chat.js` is a Vercel serverless function (POST `/api/chat`) that forwards the
  body to `https://api.anthropic.com/v1/messages` using the `ANTHROPIC_API_KEY` env var.

### Non-obvious gotchas
- `npm start` (react-scripts) serves ONLY the static frontend. It does **not** serve
  `/api/*`. So the **Chat** panel (and the sidebar "GW Modules" / "Quick Actions" /
  "Review" / "Refactor" buttons, which all POST to `/api/chat`) will return an API error
  when running the plain dev server. This is expected, not a setup failure.
- To exercise the chat end-to-end locally you need BOTH the Anthropic proxy running and a
  valid key: run `npx vercel dev` (Vercel CLI serves `api/chat.js` + the frontend together)
  with `ANTHROPIC_API_KEY` set in the environment. Without the key the function returns a
  500 with a clear "ANTHROPIC_API_KEY ... is not set" message.
- The **Code Editor** and **Snippet Library** panels are fully client-side and work with
  the plain `npm start` dev server (no API key needed) — good for verifying the app runs.
- `npm test` reports "No tests found" (there are no test files); use `--passWithNoTests`
  (or `CI=true`) in automation so it exits 0.
- `npm install` reports audit vulnerabilities from the CRA/react-scripts dependency tree.
  Do not run `npm audit fix --force` — it breaks the react-scripts build.
