---
name: shamela-fiqh-compare
description: >-
  Survey and compare positions across the four Sunni madhhabs (Hanafi, Maliki, Shafi'i, Hanbali)
  using primary classical fiqh texts on the Shamela Link MCP server. Use when the user asks for a
  comparative fiqh breakdown, madhhab rulings, consensus (ijma'), or scholarly disagreement (khilaf).
---

# Comparative Fiqh Survey (Four Madhhabs)

Use this skill to compare *Hanafi*, *Maliki*, *Shafi'i*, and *Hanbali* positions strictly from retrieved primary texts via the connected Shamela MCP server (using matching discovered tools such as `shamela_research_scope`, `shamela_list_books`, `shamela_scan_consensus`, `shamela_search`, `shamela_read`, `shamela_get_toc`, `shamela_get_citation`, and `shamela_verify_quote`).

## Step-by-Step Procedure

1. **Formulate Arabic fiqh terminology**
   - Translate the issue into classical fiqh terms and common chapter headings (*kitab* / *bab* / *fasl*), e.g., synonyms used differently across schools.

2. **Check corpus coverage per madhhab FIRST**
   - Call `shamela_research_scope` (or filter books by fiqh category with `shamela_list_books`).
   - Record which relied-upon (*mu'tamad*) manuals are available for each of the four schools:
     - **Hanafi:** e.g., *al-Mabsut*, *Bada'i' al-Sana'i'*, *al-Hidayah*, *Radd al-Muhtar*
     - **Maliki:** e.g., *al-Mudawwanah*, *Mukhtasar Khalil* commentaries (*al-Dardir*, *al-Hattab*), *al-Dhakhirah*, *al-Qawanin al-Fiqhiyyah*
     - **Shafi'i:** e.g., *al-Umm*, *al-Majmu'*, *Rawdat al-Talibin*, *Minhaj al-Talibin* commentaries (*Mughni al-Muhtaj*, *Nihayat al-Muhtaj*, *Tuhfat al-Muhtaj*)
     - **Hanbali:** e.g., *al-Mughni*, *al-Insaf*, *Kashshaf al-Qina'*, *al-Iqna'*, *Sharh Muntaha al-Iradat*
   - Always represent **all four madhhabs**, even if a school returns zero hits.

3. **Scan consensus and disagreement markers**
   - Use `shamela_scan_consensus` (or targeted searches for `أجمعوا`, `لا خلاف`, `اتفقوا`, `اختلفوا`, `قولان`, `روايتان`, `وجهان`) to map where scholars claim *ijma'* versus *khilaf*, without turning frequency counts into rulings.

4. **Read primary *mu'tamad* passages in context**
   - Open full pages via `shamela_read` for each school (and note internal school disagreement, e.g., *riwayatan* or *wajhan*, or earlier vs. later *mu'tamad* position if stated in the text).
   - Separate the author's *matn* from modern editors' *hashiyah*.

5. **Cite strictly & distinguish silence from missing books**
   - Call `shamela_get_citation` where available and mark **printed edition** vs. **Shamela auto-pagination**.
   - Never equate "0 hits" with "the madhhab says no" — clearly label each absent school as either:
     - **Not found in the checked installed books** (books present, no match for the query), or
     - **Unknown — insufficient corpus coverage** (no relied-upon manual for that school was available/installed).

6. **Remain descriptive (no personal *fatwa* or *tarjih*)**
   - Do **not** declare a winning opinion (*rajih*) as your own judgment or issue a personal *fatwa*. If quoting a scholar's *tarjih*, attribute it explicitly to that scholar and book.

## Output Structure
1. **Issue Definition (Arabic terms searched)**
2. **Four-Madhhab Comparison Table** (always 4 rows: Hanafi, Maliki, Shafi'i, Hanbali — columns: Madhhab, Summary of Position, Stated Basis/Conditions, Primary Source & Pagination Type, Coverage Status)
3. **Claims of Consensus (*Ijma'*) & Disagreement (*Khilaf*)** (verbatim Arabic quotes with attributions)
4. **Evidence & Verbatim Arabic Excerpts** (separating *matn* vs. *hashiyah*)
5. **Corpus Coverage & Research Limits**
