---
name: shamela-hadith-takhrij
description: >-
  Trace a hadith (takhrij) across primary collections, read full isnad and matn passages, and gather
  attributed scholarly gradings from the Shamela Link MCP server. Use when the user asks where a hadith
  is recorded, what its chain and wording variants are, or what scholars said about its authenticity.
---

# Hadith Tracing (*Takhrij*) Workflow

Use this skill to perform *takhrij* and collect **attributed** scholarly assessments via the connected Shamela MCP server (using matching discovered tools such as `shamela_hadith`, `shamela_search`, `shamela_read`, `shamela_get_toc`, `shamela_get_citation`, and `shamela_verify_quote`).

## Step-by-Step Procedure

1. **Search the hadith wording in Arabic**
   - Use exact distinctive phrases (not overly long sentences that fail on minor *riwayah bi-l-ma'na* variants).
   - Run `shamela_hadith` (if exposed) and `shamela_search` across hadith categories (*kutub al-sunnah*, *shuruh al-hadith*, *al-takhrij wa-l-atraf*, *al-'ilal*).
   - Try at least 2–3 key wording variants if the first query is narrow.

2. **List all primary collections recording it**
   - Identify canonical sources (e.g., *Sahih al-Bukhari*, *Sahih Muslim*, *Sunan Abi Dawud*, *Jami' al-Tirmidhi*, *Sunan al-Nasa'i*, *Sunan Ibn Majah*, *Musnad Ahmad*, *Muwatta' Malik*, *Sahih Ibn Hibban*, *Mustadrak al-Hakim*, *Sunan al-Darimi*, *Mu'jam al-Tabarani*, etc.) found on the server.
   - Record Shamela's hadith number (if returned) alongside printed book/chapter/hadith numbering.

3. **Read the full *isnad* and *matn* in each source**
   - Open each source page via `shamela_read` rather than relying on snippet previews.
   - Note the Companion narrator, key wording differences, and any authorial remark directly attached to the narration (e.g., al-Tirmidhi's grading phrase, al-Bukhari's *ta'liq* or chapter title).

4. **Collect scholarly gradings (*hukm*) — strictly attributed**
   - Check classical *shuruh*, *takhrij*, and *'ilal* works (e.g., *Fath al-Bari*, *al-Talkhis al-Habir*, *Nasb al-Rayah*, *al-Badr al-Munir*, *al-Daraqutni*, *Ibn Abi Hatim*, *al-Dhahabi*) as well as modern editors' gradings when present.
   - **Never assign your own grading** (*sahih*, *hasan*, *da'if*, *mawdu'*).
   - **Strictly separate *matn* from *hashiyah*:** A modern editor's footnote grading (e.g., Shu'ayb al-Arna'ut or Muhammad Fu'ad 'Abd al-Baqi) MUST be labeled as an editor's footnote — never attributed to the classical author (e.g., Imam Ahmad or al-Tirmidhi).

5. **Verify exact citations**
   - Call `shamela_get_citation` / `shamela_verify_quote` where available. Note printed-edition vs. Shamela auto-pagination and any missing edition metadata.

## Output Structure
1. **Hadith Text Checked** (exact Arabic wording queried + variants)
2. **Primary Sources Table** (Collection, Narrator/Companion, Book/Chapter, Hadith # / Vol. & Page, Pagination Type, Notable Wording Difference)
3. **Full Sample *Isnad* & *Matn*** (verbatim Arabic from the primary source(s))
4. **Attributed Scholarly Assessments** (Scholar, Source, Verdict as quoted, clearly marked **Author's text** vs. **Editor's footnote**)
5. **Corpus Limitations** (collections not present or not checked; disclaimer that no independent grading is issued)
