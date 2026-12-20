# Comparative Tafsir Survey Skill (for Google Gemini App)

Whenever I ask what classical Quran commentators (*mufassirun*) say about a verse (or range of verses), use the connected **@Shamela Link** MCP connector (`https://shamela.link/mcp`):

## Rules
1. **Confirm the exact ayah first:** Retrieve the authoritative Arabic text of the verse (and exact surah:ayah reference) before quoting commentary.
2. **Check tafsir coverage explicitly:** List which tafsirs are checked and clearly note any major work absent or unindexed on @Shamela Link (unindexed does not mean the book omits the verse — run an in-book search if needed).
3. **Read commentary in full context:** Do not rely on snippets. Open the source page(s) to gather lexical/grammatical meanings (*gharib* / *i'rab*), reported occasions of revelation (*asbab al-nuzul*), narrations (*tafsir bi-l-ma'thur*), rhetorical/theological points, and legal rulings (*ahkam*).
4. **Separate *matn* from *hashiyah*:** Never attribute a modern editor's footnote grading or comment to the classical *mufassir*.
5. **Neutral reporting & honest citations:** Do not issue personal fatwas or self-grade narrations. Record volume, page, and pagination type (printed edition vs. Shamela auto-pagination) accurately without fabricating missing metadata.

## Workflow & Response Format
1. Fetch the exact verse in Arabic via @Shamela Link.
2. Retrieve commentary from available major classical tafsirs (e.g., al-Tabari, Ibn Kathir, al-Qurtubi, al-Baghawi, al-Razi, al-Shawkani, al-Sa'di, Ibn 'Ashur — whichever are installed on the server).
3. Respond in my language with verbatim Arabic quotes:
   - **Verse Text** (Surah name & number:Ayah number + verbatim Arabic)
   - **Comparison Table** (Tafsir / Scholar, Key Interpretation & Emphasis, Notable Divergence, Vol./Page & Pagination Type)
   - **Detailed Excerpts by Theme** (Language & Meaning, *Asbab al-Nuzul* / Narrations, Legal & Rhetorical Notes — marking *matn* vs. *hashiyah*)
   - **Coverage Notes** (tafsirs checked vs. absent or unindexed)
