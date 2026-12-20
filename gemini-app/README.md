# Shamela Link for Google Gemini App (Web & Mobile)

Unlike Claude Desktop's `.mcpb` bundles or Google Antigravity plugins, the **Google Gemini App** (`gemini.google.com` and the Android/iOS mobile app) does **not** install local plugin zip files. Instead, it connects directly to remote MCP servers via **Connected Apps** and uses **Skills** (which replaced Gems for personal Google Accounts in November–December 2026) for reusable research instructions.

> **Disclaimer:** **Shamela Link** (`https://shamela.link`) is an independent, unofficial hosted service not affiliated with `shamela.ws`. This guide and its companion Skills are MIT-licensed community resources.

---

## Prerequisites

1. **A free Shamela Link account:** Sign up at <https://shamela.link> before connecting.
2. **A Google Account with Activity / History turned on** (Gemini Apps requires **Keep Activity** / History enabled for custom MCP connectors).
3. **Desktop or mobile web browser:** Custom MCP apps must be added in the **Gemini web app** (`https://gemini.google.com`). Once connected there, they automatically become available in the Gemini mobile app.
4. **Google availability note:** As of December 2026, Google limits custom MCP apps in the consumer Gemini App to eligible personal Google Accounts (18+, English UI, initially US and rolling out progressively — work/school Workspace accounts require admin approval in Gemini Enterprise). If you don't see **+ Custom** / **Add a custom app** in your Gemini web app yet, use the **Google Antigravity** plugin or **Gemini CLI** extension from the root of this repository instead.

---

## Step 1: Connect the Shamela Link MCP Server

1. Open <https://gemini.google.com> in your browser and sign in.
2. Open the connector settings (Google uses slightly different labels depending on rollout):
   - **Customize → Connectors → `+ Custom`**, *or*
   - **Settings → Connected Apps → Add a custom app** (if you don't see **Connected Apps**, open **Personal Intelligence → Connected Apps** first).
3. Name it **`Shamela Link`**.
4. Paste this exact **MCP Server URL**:
   ```text
   https://shamela.link/mcp
   ```
5. Click **Next**, review the security/privacy confirmation checkbox, and click **Connect**.
6. A **Shamela Link** sign-in page will open — sign in with your Shamela Link account and click **Allow** (then click **Connect** again if prompted to save).

### Optional: No-Account Alternative (Official Shamela MCP)
If you prefer not to create a Shamela Link account, follow the same steps above using the official, public, read-only Shamela MCP endpoint:
```text
https://mcp.shamela.ws
```
*(Leave OAuth / Advanced fields blank.)*

---

## Step 2: Add Reusable Gemini App Skills (Replacing Gems)

In late 2026, Google Gemini Apps transitioned **Gems** to **Skills** (invoked with `/` or applied automatically when relevant, and stackable inside a chat).

To get the same structured scholarly research workflows available in Antigravity and Gemini CLI:

1. In `gemini.google.com`, open **Customize → Skills** and click to create a new Skill.
2. Copy the clean plain-text Markdown body from any file in [`./skills/`](./skills/) and paste it into the Skill instructions box:

| Suggested Skill Name | File | Purpose |
| :--- | :--- | :--- |
| `shamela-research` | [`skills/shamela-research.md`](./skills/shamela-research.md) | General classical Arabic & Islamic textual research with verified citations |
| `shamela-fiqh-compare` | [`skills/shamela-fiqh-compare.md`](./skills/shamela-fiqh-compare.md) | Four-madhhab (*Hanafi*, *Maliki*, *Shafi'i*, *Hanbali*) comparative fiqh survey |
| `shamela-hadith-takhrij` | [`skills/shamela-hadith-takhrij.md`](./skills/shamela-hadith-takhrij.md) | Hadith tracing (*takhrij*) with *isnad*/*matn* reading and attributed gradings |
| `shamela-verify-quote` | [`skills/shamela-verify-quote.md`](./skills/shamela-verify-quote.md) | Verbatim quote and attribution verification (*tawthiq*) |
| `shamela-tafsir-compare` | [`skills/shamela-tafsir-compare.md`](./skills/shamela-tafsir-compare.md) | Comparative Quranic exegesis (*tafsir*) across classical commentators |

---

## Step 3: Use Shamela Link in Chat (Web & Mobile)

In Gemini Apps, **explicitly `@`-mentioning the connector** ensures Gemini invokes it instead of answering from memory:

```text
@Shamela Link /shamela-hadith-takhrij إنما الأعمال بالنيات
```
```text
@Shamela Link /shamela-fiqh-compare Zakat on personal gold jewelry worn by women
```
```text
@Shamela Link /shamela-tafsir-compare Surah Al-Baqarah 2:255
```
```text
@Shamela Link /shamela-verify-quote Verify this quote and its claimed book, volume, and page: "..."
```

When Gemini asks permission to call a Shamela Link tool, click **Allow**.

---

## Troubleshooting

- **`@Shamela Link` doesn't appear in chat:** Re-open **Customize → Connectors** (or **Settings → Connected Apps**), confirm **Shamela Link** shows as connected/enabled, then start a **new chat**.
- **Answers ignore Shamela sources:** Make sure you included **`@Shamela Link`** at the start of the prompt.
- **No `+ Custom` / `Add a custom app` button:** Check that **Keep Activity** / History is turned on, that you are signed into a personal Google Account (not Workspace/school), and check regional eligibility at <https://support.google.com/gemini/answer/17209137>.
- **Usage limits:** Shamela Link enforces per-account burst, steady-state, and daily rate limits. If you hit one, wait until the timestamp returned by the server.
