---
name: shamela-tafsir-compare
description: >-
  Retrieve a Quranic verse and compare classical tafsir commentary across installed exegesis works
  on the Shamela Link MCP server with exact citations. Use when the user asks what commentators
  (mufassirun) say about an ayah, its linguistic meaning, asbab al-nuzul, or legal implications.
---

# Comparative Tafsir Survey

Use this skill to compare classical exegesis (*tafsir*) for one or more Quranic verses via the connected Shamela MCP server (using matching discovered tools such as `shamela_quran`, `shamela_tafsir`, `shamela_read`, `shamela_search`, `shamela_get_citation`, and `shamela_list_books`).

## Step-by-Step Procedure

1. **Retrieve the exact ayah**
   - Call `shamela_quran` (if exposed) with the surah/ayah reference or Arabic phrase to get the authoritative Arabic text (Uthmani/standard script) and confirm exact verse boundaries.

2. **Check available tafsir coverage**
   - Call `shamela_tafsir` (coverage check mode, if available) or `shamela_list_books` in the *tafsir* category to see which works are installed and indexed for this verse (e.g., *Jami' al-Bayan* by al-Tabari, *Tafsir al-Qur'an al-'Azim* by Ibn Kathir, *al-Jami' li-Ahkam al-Qur'an* by al-Qurtubi, *Ma'alim al-Tanzil* by al-Baghawi, *Mafatih al-Ghayb* by al-Razi, *Fath al-Qadir* by al-Shawkani, *Taysir al-Karim al-Rahman* by al-Sa'di, *al-Tahrir wa-l-Tanwir* by Ibn 'Ashur).
   - Note that an unindexed verse in a tafsir tool does **not** prove the book omits that ayah — follow up with `shamela_search` inside the book if needed.

3. **Read the commentary passages in context**
   - Fetch/read the relevant page(s) via `shamela_tafsir` and `shamela_read`.
   - Capture:
     - Core lexical / grammatical explanations (*gharib* / *i'rab*)
     - Reported occasions of revelation (*asbab al-nuzul*) and prophetic/Companion narrations (*tafsir bi-l-ma'thur*)
     - Theological, rhetorical, or legal points (*ahkam*) and differences of scholarly opinion (*khilaf*)
   - Separate the *mufassir*'s *matn* from modern editors' *hashiyah* (e.g., footnote hadith gradings).

4. **Verify citations & pagination**
   - Record exact book title, *mufassir*, volume/page, and pagination type (**printed edition** vs. **Shamela auto-pagination**). Never fabricate missing edition metadata.

5. **Synthesize neutrally**
   - Highlight agreements and key divergences across commentators without issuing personal rulings (*fatwa*) or self-grading narrations mentioned in *asbab al-nuzul* (report gradings only if attributed to a named scholar).

## Output Structure
1. **Verse Text** (Surah name & number:Ayah number + verbatim Arabic ayah)
2. **Comparison Table** (Tafsir / Scholar, Main Emphasis & Interpretive Positions, Notable Difference, Vol./Page & Pagination Type)
3. **Detailed Excerpts** (grouped by theme: Meaning & Language, *Asbab al-Nuzul* / Narrations, Legal/Rhetorical Notes — with verbatim Arabic quotes and *matn* vs. *hashiyah* labels)
4. **Coverage Notes** (tafsirs checked vs. absent or unindexed on the server)
