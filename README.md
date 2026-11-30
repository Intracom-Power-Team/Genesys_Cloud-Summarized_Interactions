# Genesys Cloud – Summarized Interactions

A single static page (`index.html`) that lists Genesys Cloud interactions that have an
Agent Copilot / AI summary, together with their categories and summary insights.
It runs entirely in the browser: no backend, no secrets. Each user signs in with their own
Genesys Cloud account (OAuth Authorization Code + PKCE), so they only see what their
role permissions allow.

## 1. Publish on GitHub Pages

1. Create a repository (e.g. `gc-summaries`) and upload `index.html`, `.nojekyll` and this README to the root.
2. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)` → Save.
3. After about a minute the page is live at `https://intracom-power-team.github.io/Genesys_Cloud-Summarized_Interactions/`.

## 2. Genesys Cloud OAuth client (Admin → Integrations → OAuth)

- Grant type: **Code Authorization / PKCE**
- Authorized redirect URIs (exact match, folder address with the trailing `/`):
  - `https://intracom-power-team.github.io/Genesys_Cloud-Summarized_Interactions/`
  - `http://localhost:8080/` (optional, for local testing)
- Scopes:
  - `analytics:readonly`: interaction search
  - `speech-and-text-analytics:readonly`: summaries and categories
  - `conversations:readonly`: summaries fallback endpoint
  - `users:readonly`: agent names
  - `routing:readonly`: queue and wrap-up names, queue filter
  - `outbound:readonly`: campaign names

## 3. Add it inside Genesys Cloud (Client App integration), once per customer org

Each customer org needs **its own** PKCE OAuth client (step 2) and one Client Application integration.
Users then just open **Apps → Summarized Interactions**; they never enter anything.

Admin → Integrations → **+ Integration** → *Client Application* → Configuration → Properties:

- **Application URL**:
  `https://intracom-power-team.github.io/Genesys_Cloud-Summarized_Interactions/?clientId=<OAUTH_CLIENT_ID>&gcHostOrigin={{gcHostOrigin}}&gcTargetEnv={{gcTargetEnv}}`
- Application type: *standalone* (shows under **Apps** in the menu)
- **Iframe Sandbox Options**: `allow-scripts,allow-same-origin,allow-forms,allow-modals,allow-popups,allow-downloads`
  - `allow-popups`: required for sign-in. The Genesys login page refuses to load inside a frame
    (`frame-ancestors 'none'`), so inside Genesys Cloud the app signs in through a small popup window.
  - `allow-downloads`: required for the Export button; without it Chrome silently blocks the file.
- Group filtering: limit to the supervisors/QA groups that should see it
- Activate the integration

`{{gcHostOrigin}}` / `{{gcTargetEnv}}` are filled in by Genesys Cloud, so the page detects the
org's region automatically (works for .de, .ie, etc.). The Client ID is not a secret (PKCE has no client secret).

## 4. Permissions users need

Analytics › Conversation Detail › View, Speech and Text Analytics view permissions
(summaries, categories), plus view rights for users, queues, wrap-up codes and outbound campaigns.

## Data sources and retention

| Interaction age | Source | Data |
|---|---|---|
| up to ~10 days | `GET /api/v2/conversations/{id}/summaries` (Agent Copilot store) | Reason for call, Resolution + outcome, Follow-up, custom insights, AI vs agent-edited summary, editor, AI-suggested wrap-up codes |
| older, or no Copilot record | `GET /api/v2/speechandtextanalytics/conversations/{id}/summaries` | Summary text only (AI original + agent-edited); Reason/Resolution/insights only if present as headings / "•" lines in the text |

Per Genesys, Agent Copilot summaries persist beyond 10 days only with an STA license and **AI Insights** enabled in the
STA program for the Copilot queues/flows, and then only for as long as the recording is kept:
https://help.genesys.cloud/faqs/do-summaries-generated-by-agent-copilot-persist-longer-than-10-days/
For longer-term QA reporting on reason/resolution/outcome/insights, export regularly (within 10 days).

## Notes

- The interaction search runs in 7-day chunks (Genesys limit per query) and then checks each
  interaction for a summary, so long periods with many interactions take longer. Use
  *Max scanned*, the queue filter or a shorter period to keep it fast.
- The Client ID is not a secret; with PKCE no client secret exists.
