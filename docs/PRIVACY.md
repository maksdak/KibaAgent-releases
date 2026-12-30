# KibaAgent — Privacy, Cookies & Local-First Guarantee

Effective date: 2026-12-10 · Owner: Kiba Team

## 1. No Usage Telemetry & Zero Cloud Lock-In
KibaAgent is engineered as a **local-first desktop and LAN studio**:
- **No analytics, no usage telemetry, no crash-report uploads, no tracking pixels.** The one exception is a
  tamper report: when the agent finds its own shipped files changed, it sends the licence server one small signed
  report, once per finding (section 4, item 5b). Some features do reach the internet, a few of them
  automatically once set up; section 4 lists every one.
- KibaAgent keeps your project files, local journals, project records and logs on your computer
  or private NAS. When you use a connected model or tool, selected content can be included
  in requests to that service. See section 4 for the features that make network requests.
- Offline security & lint tools (`ruff`, `biome`, `gitleaks`, `semgrep --metrics=off`,
  `trivy --offline-scan --skip-db-update`, `cppcheck`) run locally with telemetry explicitly disabled.

## 2. Cookies & Local Storage
KibaAgent uses **zero advertising or third-party tracking cookies**.
- The desktop UI uses browser `localStorage` on `http://127.0.0.1:8787` solely for functional
  preferences (theme, active project and its open tabs, panel layout, unsent chat drafts, voice auto-send).
- No cookies are shared with any external analytics or ad network.

### Chat history and action review

The local journal can contain original messages and rolling summaries. Fitting a
request to a smaller model window does not erase the journal. The tool review
record stores a turn reference, step number, a fingerprint of the tool name
and arguments, and the outcome. This record does not store the raw arguments or
tool result. The chat itself may still contain information you supplied.

## 3. Secrets & API Keys
- API keys and tokens are **never written into your code repositories**.
- Keys are stored outside the repo in your OS user profile (`%LOCALAPPDATA%\KibaMediator\`) and
  injected only into child processes that require them.

## 4. Outbound network requests — the complete list
No request carries analytics or usage data about you. Checked against the code on 2026-12-14, the
automatic requests again on 2026-12-30.

**Automatic (no click needed once the feature is set up):**
1. Mail sync: IMAP on a timer for every account that has a host and a password or OAuth sign-in
   (`mediator/web.py` start-up, `mediator/mail_sync.py`).
2. Your KibaChat bot (`https://chat.kibachat.app`), once this install is linked to your KibaChat account and until you switch the
   bot off. If the KibaChat desktop app is installed on this computer and nothing is linked, the app asks KibaChat for a
   sign-in code and opens its confirmation page in your browser, once; if KibaChat gives no code, it asks again at the next start.
   Nothing is linked until you allow it there. The switch
   "Show KibaChat offers" in Settings turns this off (`mediator/page2/kibachat.js`). Your messages to the bot, its answers and its
   notices pass through the KibaChat server, which can read them: a chat with a bot is not end-to-end encrypted.
3. The limits panel: while the page polls it, the app asks each cloud provider you connected that reports a
   balance or a limit, at that provider's own address and only if you set a key for it (cached 60 seconds,
   `mediator/usage_sources.py`), and reads the quota of a local coding-assistant subscription from
   its vendor if that subscription's sign-in token exists in your user profile (cached 90 s) (`mediator/dash.py`).
4. A briefing reminder fetches the weather from Open-Meteo when it fires (`mediator/web.py` briefing text).
5. A map card in the chat loads map tiles from `tile.openstreetmap.org` when it is drawn (`mediator/page/page.js`).
5a. The licence: on the first start, then once a day and once right after an update the app asks our licence server
   (`https://mediamake.app/agent/licence`) for its free licence. `KIBA_LICENCE_SERVER` (an address, or `off`) or
   `licence-server.json` (an empty `url` = off) replace that address or turn the request off. It sends this install's
   public key (the install ID is derived from it), the app version, the operating system name, a signed time
   and a mark of this computer: a one-way hash of the id the operating system gave it, so that one computer is one
   licence however often the app is installed on it; the id itself is not sent. No name, account, e-mail, project or
   usage data. The server keeps the install ID, the computer mark, the version, the OS, the first and last time it
   was seen, and a keyed hash of the address it was asked from (the limit on new installs)
   (`mediator/activation.py`, `licence_server/`). Turned off, the app makes no licence request.
5b. The tamper report: only when the agent finds that its own shipped files differ from what was installed, it
   sends one report to the same licence server (`POST /v1/tamper`), once per finding; the same finding is not sent
   again. It is off whenever the licence request is off (`licence-server.json` with an empty `url`). The report
   holds this install's public key, a signed time, the app version, the operating system name, three counts
   (files changed, missing, added) and one hash of the changed file paths. It never holds file names, file
   contents or any project data, and the server does not store the address it came from (it counts requests per
   address in memory only, for a limit of a few reports an hour) (`licence_server/server.py`).
5c. Automatic setup: only after you agreed to it. At the start and then once a day the app reads our signed lists of
   programs and tools (`https://mediamake.app/agent/updates/`, or the open copy `https://mediamake.app/agent/download/`)
   and downloads what is missing or changed among its own parts and tools (the local engine, Git, Node.js and the
   tools you installed) from the addresses those lists and the tools' publishers name (`mediator/auto_setup.py`).
5d. The list of starter models is read from the same two addresses when the first-start sheet or Settings shows
   local models (`mediator/starter_models.py`). The directory of models (`models.dev`) is read again when the kept
   copy is more than a day old and the model picker needs it.
5e. Automations and reminders you created run at the times you set and make the requests you put into them.
5f. Shared projects: only after you share a project or join one by an invitation. While the app is open it then
   exchanges that project's changes, files and chat with the other members through our server
   (`https://mediamake.app/agent/team`). Everything is encrypted on your computer before it is sent: the server cannot
   read file names, file contents, the chat, the project's name or the members' names, and it does not have the keys.
   It sees and keeps an ID of the shared project, the members' public keys and roles, sizes and times, and its usual
   log of requests with the address a request came from. A change is deleted from the server once every member has
   received it, after 30 days at the latest; pieces of files after 14 days. The files themselves are on the members'
   computers. Without a shared project there is no such request (`mediator/teams.py`, `team_server/`).

**Model and tool requests**

6. A chat turn can send your message, relevant history, project context, attachments
   and tool results to the selected provider. A configured automatic backup can
   receive a request after a failed attempt. A connected model may also receive
   older messages for a summary after a reply. Key checks and model lookups can
   contact the selected provider and model directory (`models.dev`).
   **Local only** restricts the Brain's model destination to a local HTTP endpoint.
   Deferred summaries recheck the route before using a previously selected model.
   A local proxy can forward requests according to its own configuration.
   Hands, web search, embeddings and other integrations have separate settings.
   Changing Brain routing does not cancel requests already in progress.
7. Web search and page reading inside a chat turn that asks for live information (DuckDuckGo, GitHub search,
   then the pages found).
8. Weather, local events, map search (OpenStreetMap Nominatim, OSRM) and Speaker weather/RSS when you ask.
9. Your own iCal calendar URL when you set or sync it.
10. Mail OAuth sign-in (Google or Microsoft) and sending mail (SMTP).
11. Installs you start: Ollama, Hugging Face, npm, PyPI and GitHub release downloads.
12. Cloning a public GitHub repository you name.
13. An n8n or MCP server at the address you entered.
14. Update check: in the installed app, a check shortly after it starts and every 15 minutes, plus Check now and
   Download on the Updates card, ask the update address that is set (`https://mediamake.app/agent/updates/` built in; `KIBA_UPDATE_FEED` or `update-feed.json` replace it, `off`
   or an empty `url` turn it off); each request carries this install's licence when it has one
   (`app/updater.js`).
