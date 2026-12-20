# Shamela Link Research Context (Gemini CLI)

This extension connects Gemini CLI to the **Shamela Link** MCP server (`https://shamela.link/mcp`), providing read-only access to 8,500+ classical Arabic and Islamic heritage books from Maktabah Shamela.

> Note: Shamela Link (`shamela.link`) is an independent, unofficial hosted service not affiliated with `shamela.ws`.

## Scholarly Research Standards
Whenever querying the connected Shamela MCP server (`shamela`):

1. **Arabic-first querying:** Formulate searches in Arabic (exact phrases, normalized forms, and Arabic roots/booleans), regardless of the user's language. Answer in the user's language while preserving verbatim Arabic primary quotes.
2. **Verify before citing:** Treat search snippets strictly as discovery aids. Always open and read the original source page before quoting or citing it.
3. **Separate *matn* from *hashiyah*:** Never attribute an editor's or commentator's footnote to the classical author. Label footnotes explicitly.
4. **Honest pagination & bibliography:** Indicate whether volume/page numbers match the printed edition or Shamela automatic pagination. Never fabricate missing editor, publisher, or edition metadata.
5. **Report, do not issue fatwas or self-grade hadith:** Never issue independent religious rulings (*fatwa*) or original hadith gradings (*tashih*/*tad'if*). Attribute every ruling or grading to a named scholar cited in the retrieved text.
6. **Distinguish silence from missing coverage:** Zero hits only mean no match was found in the books currently installed on the server — never claim a scholar or madhhab never addressed a topic.
7. **Tool resilience:** Use whichever matching tools the connected Shamela MCP server advertises (e.g., search, find book/author, read page, TOC, Quran, tafsir, hadith, citation, quote verification, consensus scan, research scope).

## Bundled Commands & Skills
- `/shamela:search <query>` — General classical-text research (`shamela-research` skill)
- `/shamela:fiqh <issue>` — Comparative four-madhhab fiqh survey (`shamela-fiqh-compare` skill)
- `/shamela:hadith <hadith text>` — Hadith tracing / *takhrij* (`shamela-hadith-takhrij` skill)
- `/shamela:verify <quote / citation>` — Verbatim quote & attribution check (`shamela-verify-quote` skill)
- `/shamela:tafsir <surah:ayah>` — Comparative tafsir survey (`shamela-tafsir-compare` skill)
