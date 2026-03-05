# Roadmap: PDF Optimizer — DGS PDF SEO & LLM Pipeline

**Total phases:** 5
**v1 requirements:** 27
**Created:** 2026-03-04
**Depth:** Standard

---

## Phase Overview

| # | Phase | Goal | Requirements | Est. Complexity |
|---|-------|------|--------------|-----------------|
| 1 | Audit Engine | Users can scan all PDFs and see a full compliance report with no write operations performed | AUDIT-01 – AUDIT-11 | Medium |
| 2 | Metadata Writer | Users can batch-write correct SEO metadata to all PDFs from a CSV config with automatic backup and round-trip verification | META-01 – META-05 | Medium-High |
| 3 | Footer Injector | Users can add a branded, accessible, hyperlinked footer to every page of every PDF without overlapping existing content | FOOT-01 – FOOT-07 | High |
| 4 | Publish Pipeline | Users can generate a sitemap, server config snippets, and submit URLs to Google Search Console from a single command | PUB-01 – PUB-04 | Medium |
| 5 | AI Content Engine | Users can generate AI-drafted keyword lists and landing pages per PDF, review them, approve them, and render final HTML | AI-01 – AI-05 | Medium-High |

---

## Phase Details

### Phase 1: Audit Engine

**Goal:** Users can run a single command against a directory of PDFs and receive a complete compliance report — CSV and HTML — showing PASS/FAIL/WARNING for 40+ checks per file, with no PDFs modified.

**Requirements:** AUDIT-01, AUDIT-02, AUDIT-03, AUDIT-04, AUDIT-05, AUDIT-06, AUDIT-07, AUDIT-08, AUDIT-09, AUDIT-10, AUDIT-11

**Plans:** 3 plans

Plans:
- [ ] 01-01-PLAN.md — Project scaffolding: pyproject.toml, Pydantic models, file discovery, CLI entry point
- [ ] 01-02-PLAN.md — Audit engine: 9 check categories (metadata, structure, fonts, text, filesize, password, filename)
- [ ] 01-03-PLAN.md — Report output: CSV writer, HTML dashboard, audit CLI command wiring

**Success criteria:**
1. Running `pdf-optimizer --input-dir ./pdfs audit` produces `audit-report.csv` and `audit-report.html` without modifying any input PDF.
2. The HTML report displays a row per PDF with columns for each check, colored PASS (green), FAIL (red), WARNING (yellow).
3. A PDF with missing Title metadata is flagged FAIL on AUDIT-02; a PDF with all metadata present passes.
4. A password-protected PDF is flagged at AUDIT-09 without crashing the run; remaining PDFs continue processing.
5. Running with `--dry-run` produces the same report output while guaranteeing zero file writes.

**Dependencies:** None — this is the foundation phase. No pikepdf write operations, no Claude API, no Ghostscript required.

**Key risks:**
- PyMuPDF structure tree inspection for Tagged PDF heading hierarchy (AUDIT-04, AUDIT-05) may behave differently across PDF variants; test against actual DGS PDFs before declaring checks complete.
- CJK CMap detection (AUDIT-06) requires PyMuPDF font enumeration — verify exact API calls against PyMuPDF 1.27.x docs.
- Project scaffolding decisions made here (directory layout, `PdfRecord` model, backup convention, `--dry-run` flag) cannot be easily changed later; establish them before writing any PDF.

---

### Phase 2: Metadata Writer

**Goal:** Users can write correct SEO metadata (PDF Info Dictionary + XMP) to all PDFs in a directory using a CSV config file, with automatic backup, CJK encoding handled correctly, and round-trip verification confirming written values match config.

**Requirements:** META-01, META-02, META-03, META-04, META-05

**Success criteria:**
1. Running `pdf_optimizer metadata --config metadata.csv` writes Title, Author, Subject, Keywords, CreationDate, ModDate to all PDFs listed in the CSV and produces a backup of each original before any write.
2. A PDF opened in Adobe Acrobat after processing shows the Title, Author, and Keywords matching the CSV config exactly, including Traditional Chinese characters.
3. XMP metadata (`dc:title`, `dc:description`, `dc:subject`, `dc:language`, `dc:creator`) is readable by `exiftool` and matches the config values.
4. After writing, the system re-reads each PDF's metadata and prints a verification table; any mismatch is flagged as an error with the PDF filename, field name, expected value, and actual value.
5. If CSV is missing a required column or contains an invalid value, the run fails before touching any PDF with a clear error message identifying the row and column.

**Dependencies:** Phase 1 (backup infrastructure, `PdfRecord` model, file discovery). pikepdf 10.3.0 must be installed.

**Key risks:**
- Traditional Chinese in PDF Info Dictionary requires `pikepdf.String()` with UTF-16-BE encoding; standard Python string assignment will corrupt CJK characters (Pitfall 2). Verify pikepdf 10.x API before writing.
- Excel-generated CSV files use UTF-8 BOM; pandas `read_csv` must specify `encoding='utf-8-sig'` or encoding detection will fail (Pitfall 13).
- Info Dictionary and XMP metadata can diverge if written separately; always write both in the same save operation to keep them in sync (Pitfall 8).
- Verify `pdf.open_metadata()` context manager behavior in pikepdf 10.x docs — this is the highest-risk API call in the phase.

---

### Phase 3: Footer Injector

**Goal:** Users can add a branded footer (company PNG + selectable transparent text + clickable hyperlinks) to every page of every PDF, with the footer positioned below existing content and marked as a PDF Artifact so it does not pollute search engine or RAG text extraction.

**Requirements:** FOOT-01, FOOT-02, FOOT-03, FOOT-04, FOOT-05, FOOT-06, FOOT-07

**Success criteria:**
1. Running `pdf_optimizer footer --input-dir ./pdfs` adds the company PNG footer to every page of every PDF; the PNG is visually identical to `20211217-德記-報價單_FA.png` with no black fill replacing transparent areas.
2. On a PDF page with content extending to 80% of page height, the footer image is placed below 80% with no overlap; on a PDF with content only in the top half, the footer is still placed near the bottom (not at 50%).
3. Selecting all text on a footer page in a PDF viewer includes the footer's company name, website URL, email, and phone number as selectable text — but the footer text does not appear in the extracted text output of `pdftotext` or PyMuPDF's text extraction (Artifact tagging working).
4. Clicking the website URL area in the footer opens `https://www.dgs.com.tw/?utm_source=pdf&utm_medium=footer&utm_campaign=pdf-footer` in a browser; clicking the email area opens a mailto compose window for `doggerco@ms42.hinet.net`; clicking the phone area triggers `tel:+886226841142`.
5. After footer injection, re-running the audit command on the output PDFs shows no new FAIL conditions introduced by the footer.

**Dependencies:** Phase 1 (backup, `PdfRecord`, file discovery, `--dry-run`). Phase 2 recommended first (metadata should be written before footer to avoid overwriting). PyMuPDF 1.27.1 for rendering; pikepdf for final save.

**Key risks:**
- Dynamic bottom-margin detection must scan per-page bounding boxes, not use a fixed Y offset — hardcoding will cause overlap on variable-height DGS content pages (Pitfall 4).
- PNG alpha channel must be handled explicitly; PyMuPDF renders alpha as black fill by default unless the correct insertion mode is used (Pitfall 15).
- Artifact tagging API in PyMuPDF 1.27.x — verify exact flag names and method signatures before writing footer engine; training knowledge may be out of date (Pitfall 9).
- This is the most complex engine in the project; test against at least 3 representative DGS PDFs (short page, long page, mixed CJK/English) before marking complete.

---

### Phase 4: Publish Pipeline

**Goal:** Users can generate a complete publish package — sitemap-pdf.xml, robots.txt validation, web server config snippets, and Google Search Console URL submissions — ready to hand to a web administrator or deploy directly.

**Requirements:** PUB-01, PUB-02, PUB-03, PUB-04

**Success criteria:**
1. Running `pdf_optimizer publish --base-url https://www.dgs.com.tw/pdfs/` generates `sitemap-pdf.xml` with one `<url>` entry per PDF containing correct `<loc>`, `<lastmod>` (from PDF ModDate metadata, not filesystem mtime), `<changefreq>`, and `<priority>` values.
2. The publish command reads the existing `robots.txt` and prints a PASS if PDF paths are not blocked, or a FAIL with the blocking rule if they are.
3. Running the command produces `server-config.txt` containing Nginx header directives (`Content-Type: application/pdf`, `Content-Disposition: inline`, `Cache-Control`, `X-Robots-Tag: index, follow`) and 301 redirect rules for any renamed files from Phase 2.
4. Running `pdf_optimizer publish --submit-gsc` submits sitemap URL to Google Search Console via the API and prints a confirmation with HTTP response status; authentication failure prints a clear message with the expected service account credential path.

**Dependencies:** Phase 1 (file discovery). Phase 2 strongly recommended (sitemap `<lastmod>` reads PDF ModDate written in Phase 2; redirect rules depend on Phase 2 rename output). No dependency on Phase 3.

**Key risks:**
- GSC Indexing API officially supports only Job Posting / BroadcastEvent schemas; use `sitemaps.submit` endpoint instead of URL indexing — verify which GSC API scope applies before building OAuth flow.
- Sitemap `<lastmod>` must read from PDF ModDate metadata, not filesystem `mtime` (which changes on every processing run), to avoid spurious GSC re-crawl requests (Pitfall 14).
- GSC OAuth service account setup requires manual configuration outside the tool; document the required credential file path and GSC property verification steps clearly.

---

### Phase 5: AI Content Engine

**Goal:** Users can extract text from PDFs, send it to Claude Sonnet for keyword and landing page generation, review the AI-generated drafts in structured files, approve them, and render final HTML landing pages with Schema.org JSON-LD markup.

**Requirements:** AI-01, AI-02, AI-03, AI-04, AI-05

**Success criteria:**
1. Running `pdf_optimizer ai-draft --input-dir ./pdfs` extracts full text from each PDF using PyMuPDF and generates a draft file per PDF in `./drafts/` containing keyword candidates and a landing page draft (title, meta description, 200-300 word summary, FAQ, Schema.org JSON-LD, Open Graph tags), with status `PENDING`.
2. The draft file for a UV-Vis spectrophotometer spec sheet contains at least 10 keyword candidates including long-tail variants (e.g., "UV-Vis spectrophotometer for water quality analysis") and industry application terms, all in Traditional Chinese and English where appropriate.
3. Token usage per API call and cumulative session cost are logged to `ai-usage.log`; running on 10 PDFs produces a log showing per-file token counts and a total cost estimate.
4. Changing a draft file's status from `PENDING` to `APPROVED` and running `pdf_optimizer render-landing` produces a complete HTML file per approved draft with valid Schema.org JSON-LD (validates at schema.org/validator), Open Graph tags, and FAQ structured data.
5. The pipeline does not render or publish any AI content with `PENDING` status; attempting to run `render-landing` with unapproved drafts prints a list of pending files and exits without producing HTML.

**Dependencies:** Phase 1 (file discovery, `PdfRecord`). Text extractability confirmed in Phase 1 audit results. Claude API key must be set in environment. Jinja2 for HTML rendering (already installed).

**Key risks:**
- AI hallucination of technical specifications for niche laboratory instruments is the primary content risk; system prompt must enforce "only from document text" with no extrapolation, and the human review gate is mandatory before any content is persisted (Pitfall — AI hallucination).
- Long PDF documents may exceed Claude Sonnet's effective context; implement token counting before each API call and truncate or chunk input if needed; never silently truncate without logging the truncation.
- Draft file format (YAML vs Markdown with frontmatter) must be decided before writing the first API call — changing format later invalidates existing drafts.
- Raw PDF text extracted by PyMuPDF may include footer text injected in Phase 3; if Phase 3 ran first, apply Artifact filtering or strip known footer strings before sending to Claude.

---

## Coverage Validation

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUDIT-01 | Phase 1 | Pending |
| AUDIT-02 | Phase 1 | Pending |
| AUDIT-03 | Phase 1 | Pending |
| AUDIT-04 | Phase 1 | Pending |
| AUDIT-05 | Phase 1 | Pending |
| AUDIT-06 | Phase 1 | Pending |
| AUDIT-07 | Phase 1 | Pending |
| AUDIT-08 | Phase 1 | Pending |
| AUDIT-09 | Phase 1 | Pending |
| AUDIT-10 | Phase 1 | Pending |
| AUDIT-11 | Phase 1 | Pending |
| META-01 | Phase 2 | Pending |
| META-02 | Phase 2 | Pending |
| META-03 | Phase 2 | Pending |
| META-04 | Phase 2 | Pending |
| META-05 | Phase 2 | Pending |
| FOOT-01 | Phase 3 | Pending |
| FOOT-02 | Phase 3 | Pending |
| FOOT-03 | Phase 3 | Pending |
| FOOT-04 | Phase 3 | Pending |
| FOOT-05 | Phase 3 | Pending |
| FOOT-06 | Phase 3 | Pending |
| FOOT-07 | Phase 3 | Pending |
| PUB-01 | Phase 4 | Pending |
| PUB-02 | Phase 4 | Pending |
| PUB-03 | Phase 4 | Pending |
| PUB-04 | Phase 4 | Pending |
| AI-01 | Phase 5 | Pending |
| AI-02 | Phase 5 | Pending |
| AI-03 | Phase 5 | Pending |
| AI-04 | Phase 5 | Pending |
| AI-05 | Phase 5 | Pending |

**v1 coverage: 27/27 requirements mapped. No orphans.**

---

## v2 Backlog

### Filename Normalization
- **FILE-01**: Rename PDFs to SEO-friendly format (`[category]-[topic]-[type]-[year].pdf`)
- **FILE-02**: Generate rename preview table (old name -> new name) before executing
- **FILE-03**: Output URL redirect mapping (old path -> new path) after renaming

### Compression
- **COMP-01**: Compress PDFs over 5MB using Ghostscript
- **COMP-02**: Validate text extractability is preserved after compression
- **COMP-03**: Log file size before and after compression

### RAG Quality
- **RAG-01**: Split PDF into chunks using multiple strategies (by chapter, by word count, recursive)
- **RAG-02**: Use Claude Sonnet to score each chunk for self-sufficiency (1-5) and context completeness
- **RAG-03**: Output RAG quality report with improvement suggestions per document

---

## Research Flags for Plan-Phase

| Phase | Research Needed | Specific Gap |
|-------|----------------|--------------|
| 2 | YES | Verify `pdf.open_metadata()` context manager API in pikepdf 10.x; verify `pikepdf.String()` UTF-16-BE behavior for CJK Info Dictionary fields |
| 3 | YES | Verify PyMuPDF 1.27.x Artifact tagging API (exact flag names); verify PNG alpha channel insertion mode; test dynamic bottom-margin detection on actual DGS PDFs |
| 4 | YES | Confirm GSC `sitemaps.submit` vs Indexing API endpoint; confirm OAuth scope requirements |
| 5 | YES | Decide draft file format (YAML vs Markdown frontmatter) before writing first API call; design token budget and chunking strategy for long PDFs |
| 1 | No | Standard PyMuPDF audit patterns -- well-documented |

---

*Roadmap created: 2026-03-04*
*Phase 1 planned: 2026-03-04 -- 3 plans in 3 waves*
*Next step: `/gsd:execute-phase 1`*
