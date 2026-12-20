---
name: shamela-verify-quote
description: >-
  Verify whether an Arabic quotation actually appears verbatim in a cited classical book and page
  on the Shamela Link MCP server, checking for wording discrepancies and matn vs. footnote attribution.
  Use when the user asks to fact-check, authenticate, locate, or verify a quote or scholarly attribution.
---

# Quote & Attribution Verification (*Tawthiq*)

Use this skill whenever a user provides a quote, paraphrase, or claimed citation (often from another AI, article, or book) and asks to check its accuracy via the connected Shamela MCP server (using matching discovered tools such as `shamela_verify_quote`, `shamela_find`, `shamela_search`, `shamela_read`, and `shamela_get_citation`).

## Step-by-Step Procedure

1. **Parse the claim**
   - Extract: exact quoted text (Arabic if provided; translate search keywords to Arabic if only a translation was given), claimed author, claimed book title, claimed volume/page, and claimed edition (if any).

2. **Locate the claimed book & page**
   - Use `shamela_find` to match the book title/author (handles partial or transliterated names).
   - Check whether the claimed page corresponds to **printed-edition pagination** or Shamela's automatic numbering.
   - If the edition on the server differs from the user's cited edition, state that difference explicitly.

3. **Run mechanical quote verification & read context**
   - Call `shamela_verify_quote` (if available) against the located page(s).
   - Regardless of match result, open the page (and adjacent pages if it could straddle a page break) with `shamela_read` to confirm who is speaking (e.g., whether the author is quoting an opponent, reporting a weak view, or endorsing the statement).
   - If not found on the claimed page, run a broader `shamela_search` inside that book first, then across the whole library to detect misattribution or wrong volume/page.

4. **Classify the verification verdict strictly**
   Assign exactly one verdict per quote:
   - **Exact match (*matn*):** Appears verbatim in the author's main text on the cited page.
   - **Partial / variant wording:** Core passage found, but with omissions, paraphrases, diacritic/wording differences, or concatenation across pages (list the exact differences).
   - **Footnote / editor note only (*hashiyah*):** Words appear in an editor's or commentator's footnote, **not** in the author's *matn*.
   - **Found elsewhere (misattributed or wrong citation):** Appears in a different book, author, volume, or page.
   - **Not found in installed edition:** Not located in the edition hosted on the server (explicitly note this does not prove non-existence in other editions or unhosted books).

5. **Confirm bibliographic details**
   - Fetch citation metadata with `shamela_get_citation` (when available) and report pagination type truthfully.

## Output Structure
- **Verification Verdict** (one of the 5 labels above)
- **Claimed vs. Verified Citation** (side-by-side table: Author, Book, Vol./Page, Pagination Type, Edition)
- **Side-by-Side Text Comparison** (Claimed text vs. verbatim Arabic from the source page; highlight diffs if partial)
- **Context & Attribution Check** (*matn* vs. *hashiyah*; whether the author is endorsing, narrating, or refuting the quote)
- **Corpus Note** (if edition differs or book is unavailable on the server)
