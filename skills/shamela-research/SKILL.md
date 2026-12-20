---
name: shamela-research
description: >-
  Search, read, and cite classical Arabic and Islamic heritage texts using the Shamela Link MCP server.
  Use when a user asks general research questions about Islamic theology, law, Arabic grammar, history,
  biographies, terminology, or classical books and wants verified volume-and-page citations.
---

# Shamela Research Workflow

Use this skill for general classical Arabic and Islamic heritage research via the connected Shamela MCP server (inspect the session's discovered tools under `shamela-link_shamela` or `shamela`, such as `shamela_search`, `shamela_search_titles`, `shamela_find`, `shamela_read`, `shamela_get_toc`, `shamela_get_citation`, `shamela_verify_quote`, `shamela_list_books`, and `shamela_list_categories`).

## Step-by-Step Procedure

1. **Clarify the research scope & terms**
   - Identify the discipline (e.g., *aqidah*, *tafsir*, *hadith*, *fiqh*, *usul al-fiqh*, *nahw*, *lughah*, *tarikh*, *tarajim*) and whether the user targets a specific author, century, or book.
   - Convert the question into **Arabic search terms**: exact classical phrases, alternate spellings/morphologies, and root terms.

2. **Check corpus & locate authoritative works**
   - Use category/book discovery (`shamela_list_categories`, `shamela_list_books`, or `shamela_find`) to locate canonical titles and confirm they exist on the server.
   - If the user asks about a book not present, report it clearly instead of substituting a different work silently.

3. **Run targeted Arabic searches**
   - Use full-text search (`shamela_search`) with phrases, required/excluded terms, or proximity/root queries, plus chapter/title search (`shamela_search_titles`) when appropriate.
   - Prefer primary classical sources over secondary compilations when both appear.

4. **Open and read full source pages**
   - Never cite a search snippet directly. Retrieve the actual page (and adjacent pages or chapter via `shamela_read` and `shamela_get_toc`) to verify full context, speaker, and condition/exception clauses.

5. **Separate *matn* from *hashiyah* & verify citations**
   - Distinguish the classical author's main text (*matn*) from the editor's footnote (*hashiyah*).
   - Call the citation tool (`shamela_get_citation`) if available and note whether pagination is **printed edition** or **Shamela automatic numbering**. Do not invent missing publisher/editor/edition fields.
   - If quoting verbatim, confirm exact wording with `shamela_verify_quote` (when available).

6. **Synthesize neutrally**
   - Respond in the user's language, keeping key Arabic excerpts verbatim.
   - Do not issue independent *fatwas* or self-grade hadith. Report scholarly positions with attribution.

## Output Structure
- **Direct Summary** (grounded only in retrieved pages)
- **Key Passages & Verbatim Arabic Quotes** (explicitly marking *matn* vs. *hashiyah*)
- **Citations** (Book, Author, Vol./Page, Pagination Type, Edition info as returned by the server)
- **Coverage Notes** (books/categories searched and any limits or empty results)
