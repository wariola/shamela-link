# Shamela Link Plugin

Connect **Google Antigravity**, **Gemini CLI**, and the **Google Gemini App** to the **Shamela Link** MCP server (`https://shamela.link/mcp`) — opening **8,500+ classical Arabic and Islamic heritage books** from Maktabah Shamela with scholarly citation-verification workflows, *matn* vs. *hashiyah* separation, and built-in research skills.

> **Disclaimer & Attribution:**
> - **Shamela Link** (`https://shamela.link`) is an independent, unofficial hosted MCP service and is **not** affiliated with `shamela.ws` (the owners of Maktabah Shamela).
> - This repository is an independent, MIT-licensed community integration that packages plugin manifests, scholarly research rules, agent skills, custom commands, and Gemini App setup resources for connecting to Shamela Link. It contains no proprietary source code or copyrighted book texts.

---

## Platform Support

| Platform | Integration Type | Endpoint / Transport | Setup Method |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** (App, IDE, CLI, IDE extensions) | Native plugin (`plugin.json` + `mcp_config.json` + rules + 5 skills + custom agent) | `https://shamela.link/mcp` (Streamable HTTP + OAuth 2.0 PKCE) | `agy plugin install https://github.com/wariola/shamela-link` or extract zip into `~/.gemini/config/plugins/shamela-link/` |
| **Gemini CLI** | Native extension (`gemini-extension.json` + `GEMINI.md` + 5 shared skills + 5 `/shamela:*` commands) | `https://shamela.link/mcp` (`httpUrl`, Streamable HTTP + OAuth) | `gemini extensions install https://github.com/wariola/shamela-link` |
| **Google Gemini App** (`gemini.google.com` + Android/iOS) | Remote MCP Connected App + 5 copy-paste Skills (replacing Gems) | `https://shamela.link/mcp` | See [`gemini-app/README.md`](./gemini-app/README.md) |

---

## Prerequisite

Create a **free Shamela Link account** at <https://shamela.link> before authenticating. Your account includes per-account burst, steady-state, and daily usage limits enforced by Shamela Link.

*(Prefer no account? See [Switching to the Official No-Auth Shamela MCP](#optional-switch-to-the-official-no-auth-shamela-mcp) below.)*

---

## Installation

### 1. Google Antigravity (App, IDE, CLI)

#### Option A — Install directly via `agy` CLI (recommended)
```bash
agy plugin validate --strict ./shamela-link   # Optional if cloned locally
agy plugin install https://github.com/wariola/shamela-link
agy plugin list
```

#### Option B — Manual install from ZIP or clone (macOS / Linux / Windows)
Download `shamela-link-v1.0.0.zip` (or clone this repo) and place the extracted `shamela-link/` folder into your global plugins directory:

- **macOS / Linux:**
  ```bash
  mkdir -p ~/.gemini/config/plugins
  git clone https://github.com/wariola/shamela-link.git ~/.gemini/config/plugins/shamela-link
  ```
- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
  git clone https://github.com/wariola/shamela-link.git "$env:USERPROFILE\.gemini\config\plugins\shamela-link"
  ```
- **Workspace-scoped alternative:** Put `shamela-link/` inside `<your-project>/.agents/plugins/shamela-link/`.

#### Complete OAuth Sign-In & Verify
1. **Antigravity App:** Make sure your conversation runtime is set to **This Computer** (not **Remote**). To view installed plugins and MCP servers in the sidebar, switch **Settings → General → Interface Layout** to **Software Engineering**, then open **Customizations → Installed**. Restart the app if needed and approve the **Shamela Link** OAuth sign-in prompt in your browser (**Allow**).
2. **Antigravity IDE:** Click **`…` → MCP Servers** in the Agent side panel and approve the OAuth prompt.
3. **Antigravity CLI (`agy`):** Launch `agy`, type `/mcp`, select `shamela-link_shamela`, and choose **Authenticate** to sign in via your browser.

---

### 2. Google Gemini App (Web & Mobile)

The Google Gemini App links directly to remote MCP server URLs rather than installing local plugin archives.

See the full step-by-step guide in **[`gemini-app/README.md`](./gemini-app/README.md)**:
1. On <https://gemini.google.com>, go to **Customize → Connectors → `+ Custom`** (or **Settings → Connected Apps → Add a custom app**).
2. Paste `https://shamela.link/mcp`, confirm, sign in to Shamela Link, and click **Allow**.
3. Copy any of the 5 clean Skill files from [`gemini-app/skills/`](./gemini-app/skills/) into **Customize → Skills** (Skills replaced Gems in late 2026).
4. Start a chat and mention `@Shamela Link` with your question (and optional `/skill-name`).

---

### 3. Gemini CLI

```bash
gemini extensions install https://github.com/wariola/shamela-link
```
*(Or test locally with `gemini extensions link ./shamela-link`.)*

Restart Gemini CLI, complete the browser OAuth prompt on first connection, and run `/extensions list` to verify. You now have all 5 slash commands:

- `/shamela:search <question>` — General classical-text research
- `/shamela:fiqh <issue>` — Comparative four-madhhab fiqh survey
- `/shamela:hadith <hadith text>` — Hadith tracing (*takhrij*) & attributed gradings
- `/shamela:verify <quote / citation>` — Verbatim quote & attribution check
- `/shamela:tafsir <surah:ayah>` — Comparative classical tafsir survey

---

## What's Included

| Component | Path | Description |
| :--- | :--- | :--- |
| Antigravity Manifest | [`plugin.json`](./plugin.json) | Metadata, icon, and 3 starter prompts following the Antigravity v1 schema |
| Antigravity MCP Config | [`mcp_config.json`](./mcp_config.json) | Connects `shamela` (`shamela-link_shamela` at runtime) to `https://shamela.link/mcp` |
| Gemini CLI Manifest | [`gemini-extension.json`](./gemini-extension.json) | Connects `shamela` via `httpUrl` (Streamable HTTP) and loads `GEMINI.md` |
| Always-On Rules | [`rules/AGENTS.md`](./rules/AGENTS.md), [`GEMINI.md`](./GEMINI.md) | Enforces Arabic-first search, read-before-citing, *matn* vs. *hashiyah* separation, honest pagination, no fatwas/self-grading, and corpus-scope honesty |
| Shared Agent Skills | [`skills/`](./skills/) | `shamela-research`, `shamela-fiqh-compare`, `shamela-hadith-takhrij`, `shamela-verify-quote`, `shamela-tafsir-compare` |
| Custom Agent / Subagent | [`agents/shamela-researcher.md`](./agents/shamela-researcher.md) | Read-only research specialist (usable as main agent or delegated subagent in Antigravity) |
| Gemini CLI Commands | [`commands/shamela/`](./commands/shamela/) | `/shamela:search`, `/shamela:fiqh`, `/shamela:hadith`, `/shamela:verify`, `/shamela:tafsir` |
| Gemini App Kit | [`gemini-app/`](./gemini-app/) | Web + mobile setup guide and 5 copy-paste Skills without YAML frontmatter |
| Logo Asset | [`assets/logo.svg`](./assets/logo.svg) | Standalone 128×128 geometric emblem legible on Light & Dark themes |

---

## Example Prompts

- *Trace the hadith «إنما الأعمال بالنيات» across the primary collections with book, volume, and page citations.*
- *Compare what the four Sunni madhhabs hold on zakat for personal gold jewelry, citing classical fiqh texts.*
- *Gather classical tafsir commentary on Surah Al-Baqarah 2:255 (Ayat al-Kursi) with exact volume and page citations.*
- *Verify whether this quote actually appears verbatim in Ibn Qudamah's al-Mughni on the claimed page: "…"*

---

## Optional: Switch to the Official No-Auth Shamela MCP

If you prefer not to create a Shamela Link account (or hit OAuth/rate-limit issues), you can point this plugin to the official, public, read-only Maktabah Shamela server (**`https://mcp.shamela.ws`** — no account required):

- In [`mcp_config.json`](./mcp_config.json), change `"url"` to `"https://mcp.shamela.ws"`.
- In [`gemini-extension.json`](./gemini-extension.json), change `"httpUrl"` to `"https://mcp.shamela.ws"`.
- In the Google Gemini App, use `https://mcp.shamela.ws` as the **MCP Server URL** and leave OAuth settings blank.

*(Note: Some specialized tools such as dedicated root statistics, consensus scanning, or `shamela_research_scope` are specific to Shamela Link; the included rules and skills automatically adapt to whichever tools the connected server exposes.)*

---

## License

MIT License — see [`LICENSE`](./LICENSE).
