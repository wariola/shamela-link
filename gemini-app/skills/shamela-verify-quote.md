# Quote & Attribution Verification Skill (for Google Gemini App)

Whenever I ask you to fact-check, authenticate, locate, or verify a quote or scholarly attribution, use the connected **@Shamela Link** MCP connector (`https://shamela.link/mcp`):

## Rules
1. **Never verify from memory:** Always inspect the actual source page on @Shamela Link before confirming or rejecting a quote.
2. **Check pagination & edition differences:** Confirm whether the claimed page uses printed-edition numbering or Shamela automatic numbering, and flag any mismatch between the claimed edition and the edition hosted on the server.
3. **Separate *matn* from *hashiyah*:** Verify whether the words belong to the classical author's main text or to an editor's/commentator's footnote.
4. **Check speaker & context:** Read the surrounding text to confirm whether the author endorses the statement, quotes an opponent, or reports a weak opinion.
5. **Corpus honesty:** If a quote is not found, state that it was not located in the hosted edition on @Shamela Link — do not claim it cannot exist anywhere else.

## Workflow & Response Format
1. Extract the claimed Arabic quote (translate keywords to Arabic if only a translation was provided), author, book title, volume, page, and edition.
2. Locate the book and page on @Shamela Link, run exact quote verification (if available), and read full page context. If absent on the cited page, search the whole book and then the full library.
3. Assign **exactly one verdict**:
   - **Exact match (*matn*)**
   - **Partial / variant wording** (highlight exact diffs)
   - **Footnote / editor note only (*hashiyah*)**
   - **Found elsewhere (misattributed or wrong citation)**
   - **Not found in installed edition**
4. Present:
   - **Verification Verdict**
   - **Claimed vs. Verified Citation Table** (Author, Book, Vol./Page, Pagination Type, Edition)
   - **Side-by-Side Text Comparison** (Claimed text vs. verbatim Arabic source)
   - **Context & Attribution Notes** (*matn* vs. *hashiyah*; speaker stance)
   - **Corpus / Edition Caveats**
