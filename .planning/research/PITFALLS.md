# Domain Pitfalls: PDF Manipulation Pipeline

**Domain:** Python CLI — PDF metadata, text extraction, footer injection, compression, AI content generation
**Project:** DGS PDF SEO & LLM Pipeline
**Researched:** 2026-03-04
**Research mode:** Pitfalls dimension (greenfield project)

**Note on confidence:** WebSearch and WebFetch were unavailable during this research session.
Findings draw on training knowledge of pikepdf, PyMuPDF, Ghostscript, and Claude API,
cross-checked against the project's own planning document (pdf-seo-llm-optimization-plan.html).
Confidence levels reflect this limitation honestly.

---

## Critical Pitfalls

Mistakes that cause silent data corruption, rewrites, or irreversible file damage.

---

### Pitfall 1: In-Place PDF Overwrite Without Backup

**What goes wrong:** The pipeline writes modified PDFs back to the same path, overwriting the original. One bad run (malformed XMP, botched footer injection, corrupted compression) leaves no recovery path. Final PDFs with no source files means permanent data loss.

**Why it happens:** `pikepdf.save()` defaults to in-place or same-directory output. Developers test on a few files, assume the pipeline is safe, and skip backup logic.

**Consequences:** Irreversible loss of the original PDFs. DGS has no Word/InDesign sources to regenerate them. This is a project-ending mistake.

**Prevention:**
- Never overwrite originals. Always write to an `output/` subdirectory.
- Create a timestamped backup before any write operation: `backup/YYYYMMDD-HHMMSS/filename.pdf`
- Structure pipeline as: `input/ (read-only)` → `output/ (written)` → `backup/ (pre-write snapshots)`
- Add a CLI flag `--dry-run` that skips all writes and reports what would change.

**Detection (warning signs):**
- Any code path that calls `pdf.save(original_path)` without first copying to backup
- Missing `output/` directory in project structure
- No backup verification step in pipeline logs

**Phase:** Address in Phase 1 (project setup). This is a structural decision, not an afterthought.

**Confidence:** HIGH — general software engineering principle, verified by project's own planning doc ("所有修改 PDF 的操作必須先備份原始檔案").

---

### Pitfall 2: XMP Metadata Namespace Conflicts and Malformed XML

**What goes wrong:** pikepdf allows writing arbitrary XMP XML. If the namespace prefix (`dc:`, `xmp:`, `pdf:`) is declared incorrectly, or the same namespace is declared twice with different prefixes, some PDF readers (Adobe Acrobat in particular) reject or silently strip the XMP block. Some tools produce XMP that parses fine in Python's `lxml` but fails in Acrobat's strict XMP parser.

**Why it happens:** Developers construct XMP XML strings manually or copy templates from Stack Overflow. XMP has strict namespace requirements (XML 1.0, specific RDF wrapper structure). Small deviations produce valid-looking XML that is technically non-conformant XMP.

**Consequences:**
- Metadata appears written but is invisible to Google, Acrobat, and PDF readers
- AI content pipeline reads empty metadata fields → incorrect behavior
- Audit tool reports PASS, but real-world result is FAIL

**Prevention:**
- Use pikepdf's built-in XMP API (`pdf.open_metadata()` context manager) rather than constructing XML strings manually. pikepdf handles namespace declarations correctly.
- After writing, immediately read back the XMP and verify field values programmatically.
- Test with `pdfinfo` (Poppler CLI) and Adobe Acrobat Reader, not just pikepdf read-back.
- Do not mix PDF Info Dictionary fields with XMP fields for the same value without keeping them in sync (Title must match in both).

**Detection (warning signs):**
- XMP written as a raw string rather than via `pdf.open_metadata()`
- No read-back verification step after writing metadata
- Metadata shows correctly in pikepdf but not in Acrobat or browser PDF viewer

**Phase:** Phase 2 (metadata writing). Validate with a cross-reader test fixture early.

**Confidence:** MEDIUM — pikepdf XMP API behavior based on training knowledge; namespace strictness is standard XMP spec behavior. Verify with pikepdf docs before implementation.

---

### Pitfall 3: Traditional Chinese Characters Corrupted in PDF Info Dictionary

**What goes wrong:** The PDF Info Dictionary uses PDFDocEncoding (a Latin-1 variant) for legacy string fields (Title, Author, Subject, Keywords). Writing CJK characters (Traditional Chinese zh-TW) directly as UTF-8 into these fields via naive string assignment corrupts the values. Characters either become mojibake or are silently truncated.

**Why it happens:** Python strings are Unicode internally, but pikepdf must encode them for the PDF binary format. PDF Info strings require either PDFDocEncoding (limited to Latin-1 range) or explicit UTF-16-BE with a BOM prefix. Developers assume Python's Unicode handling "just works" without knowing this requirement.

**Consequences:**
- Title, Author, Keywords fields contain garbage characters or are empty in PDF readers
- SEO metadata is broken — the entire point of the pipeline is defeated
- No exception is raised; the file saves "successfully"

**Prevention:**
- Use pikepdf's `pikepdf.String()` for Info Dictionary values — it handles UTF-16-BE encoding for non-ASCII characters automatically when constructed correctly.
- Alternatively, store all Chinese metadata in XMP only (dc:title, dc:description, dc:subject), which is always UTF-8 XML. The XMP values are what modern tools (Google, Acrobat) actually read.
- Test with: read back every written field and assert `value == original_unicode_string` — do not just check that the field is non-empty.
- Validate with a PDF reader that renders the UI: does the Title bar show correct Traditional Chinese characters?

**Detection (warning signs):**
- Writing metadata with `pdf.docinfo['/Title'] = "中文標題"` without using `pikepdf.String()`
- No round-trip encoding test in the test suite
- Keywords field appears empty or as `?` in Acrobat Properties dialog

**Phase:** Phase 2 (metadata writing). This is the single highest-risk metadata operation.

**Confidence:** MEDIUM — PDF string encoding rules are from the PDF specification; pikepdf's handling is based on training knowledge. Verify pikepdf docs on String type and PDFDocEncoding before writing metadata code.

---

### Pitfall 4: Footer Injection Causes Content Overlap on Variable-Height Pages

**What goes wrong:** The pipeline injects a footer image at a fixed bottom-y coordinate (e.g., 40 points from page bottom). Some DGS PDFs have content (tables, figures, text blocks) that extends close to the bottom margin, causing the footer to visually overlap existing content. Since the footer is a new PDF graphics layer added via pikepdf/PyMuPDF, it does not reflow the original content.

**Why it happens:** PDF pages do not have a "safe margin" property. Each PDF was designed for its original bottom margin, which varies between documents (some technical whitepapers have cramped bottom content, spec sheets may have dense tables). A single hardcoded offset fails across the mix of 20-100 PDFs.

**Consequences:**
- Footer visually covers existing content — unprofessional, potentially hides technical data
- Overlap is not detectable programmatically without visual rendering
- Requires manual review of every output PDF

**Prevention:**
- Implement dynamic bottom-margin detection: use PyMuPDF to scan each page and find the y-coordinate of the lowest text/image element. Set footer top-edge = (lowest_element_y + safe_gap). This is already called out in PROJECT.md as a constraint ("Dynamic bottom_margin detection to avoid overlapping existing content").
- Test with the actual DGS PDFs before finalizing footer positioning logic.
- During audit phase, measure and log each PDF's minimum bottom clearance to understand the distribution.
- Provide a per-PDF override in the config CSV for edge cases that cannot be handled automatically.

**Detection (warning signs):**
- Footer Y coordinate is hardcoded as a constant across all PDFs
- No per-page content bounding box analysis before footer placement
- Test suite uses synthetic PDFs with empty bottom margins rather than real DGS PDFs

**Phase:** Phase 3 (footer injection). This is the most domain-specific risk in this pipeline.

**Confidence:** HIGH — this is a fundamental constraint of PDF content model, confirmed explicitly in PROJECT.md.

---

### Pitfall 5: Ghostscript Compression Strips Embedded Fonts or Breaks CJK CMap

**What goes wrong:** Ghostscript's PDF/A or ebook compression presets aggressively subset and may re-encode fonts. For Traditional Chinese PDFs with large CJK fonts, this can produce PDFs where text is visually correct but no longer extractable as Unicode (CMap is lost or corrupted). The PyMuPDF extraction then returns empty strings or garbled characters.

**Why it happens:** Ghostscript's `-dPDFSETTINGS=/ebook` or `/screen` presets prioritize file size over font integrity. CJK fonts are expensive in size; Ghostscript may downsample or strip the CMap tables that map glyph codes to Unicode codepoints.

**Consequences:**
- Post-compression PDFs fail text extraction → Claude API receives empty or corrupt input
- Audit check "text is extractable" passes on original but fails after compression
- The SEO value of text content is destroyed while the visual PDF looks fine

**Prevention:**
- Never run Ghostscript compression before validating text extractability on the output.
- Use `-dPDFSETTINGS=/printer` or `/prepress` instead of `/ebook`/`/screen` if CJK fonts must be preserved. These are less aggressive.
- Add `-dEmbedAllFonts=true` and `-dSubsetFonts=false` flags to Ghostscript invocation to prevent font stripping.
- Pipeline order must be: compress → re-audit text extraction → fail loudly if extraction degrades.
- Consider using pikepdf's built-in `linearize=True` and object stream compression as a gentler alternative that does not touch fonts.

**Detection (warning signs):**
- PyMuPDF `page.get_text()` returns empty string or `?` characters after compression
- Ghostscript flags do not include font preservation options
- Compression step is at end of pipeline with no post-compression validation

**Phase:** Phase 4 (compression). Run compression validation as part of the audit step.

**Confidence:** MEDIUM — Ghostscript font handling behavior based on training knowledge; specific flag behavior should be validated in test environment.

---

## Moderate Pitfalls

Mistakes that cause delays, incorrect output, or technical debt.

---

### Pitfall 6: PyMuPDF Text Extraction Order Does Not Match Reading Order

**What goes wrong:** `page.get_text("text")` returns text blocks in internal PDF object order, which is often not left-to-right, top-to-bottom reading order. This is especially common in multi-column layouts, spec sheets with tables, and PDFs generated from InDesign or complex Word documents. The Claude API receives text with paragraphs interleaved from different columns, producing incoherent input.

**Why it happens:** PDF has no inherent reading order — text strings are placed at absolute coordinates. PyMuPDF's default extraction order reflects the order objects appear in the PDF file stream, which depends on the originating authoring tool.

**Prevention:**
- Use `page.get_text("blocks")` to get positioned blocks, then sort by (y, x) coordinates to approximate reading order.
- For complex layouts, use `page.get_text("dict")` which provides span-level positioning — allows custom reading order reconstruction.
- Use `page.get_text("rawdict")` and check for overlapping bounding boxes indicating multi-column layout.
- Test extraction on a representative sample of the actual DGS PDFs before building the AI pipeline on top.

**Phase:** Phase 5 (AI content extraction). Validate extraction quality before spending Claude API budget.

**Confidence:** MEDIUM — PyMuPDF extraction behavior based on training knowledge. Verify with actual DGS PDFs.

---

### Pitfall 7: Claude API Prompt Contains Full PDF Text Exceeding Context Window

**What goes wrong:** A 40-page technical whitepaper extracted with PyMuPDF can produce 30,000-80,000 tokens of text. Sending the full document to Claude Sonnet in a single request exceeds the practical context window, causes API errors, or produces degraded output where the model ignores the middle sections ("lost in the middle" phenomenon).

**Why it happens:** Developers extract all text and concatenate it directly into a prompt template without measuring token count.

**Consequences:**
- API calls fail with context length errors
- Summary and FAQ quality degrades on long documents
- API costs balloon unexpectedly

**Prevention:**
- Measure token count before sending: use `anthropic.count_tokens()` or estimate at ~4 chars/token.
- For documents over ~60,000 characters (~15,000 tokens of extracted text): chunk by section using PyMuPDF's block structure, process sections separately, then aggregate.
- For summary generation specifically: extract only the first/last N pages + headers/section titles rather than full body text.
- Set a hard token budget per document and log it. PROJECT.md already requires token usage tracking.
- Use a chunking strategy that preserves semantic boundaries (section headers) rather than fixed character counts.

**Phase:** Phase 5 (AI content generation). Design the prompt architecture before writing a single API call.

**Confidence:** HIGH — Claude API context window limits and "lost in the middle" are well-documented behaviors.

---

### Pitfall 8: PDF Info and XMP Metadata Fields Are Out of Sync

**What goes wrong:** The PDF Info Dictionary (legacy) and XMP metadata (modern) are two separate metadata stores in the same PDF. If only one is updated, PDF readers and search engines that read the other see stale or missing data. Google's PDF parser reads XMP; older tools (and some library APIs) read PDF Info. Having `Title` in PDF Info say "DGS HPLC Column Spec" and `dc:title` in XMP say nothing is a split-brain state.

**Why it happens:** Developers implement one store (usually XMP via pikepdf's modern API) and forget the other, or vice versa.

**Prevention:**
- Always write both stores in every metadata write operation. Create a `write_metadata(pdf, title, author, ...)` function that writes to both PDF Info Dictionary AND XMP atomically.
- Audit tool should check both stores independently and flag divergence.
- After every write, assert `pdf.docinfo['/Title'] == xmp['dc:title']` (accounting for encoding differences).

**Phase:** Phase 2 (metadata writing).

**Confidence:** HIGH — dual metadata store is a known PDF specification behavior.

---

### Pitfall 9: Transparent Text Overlay Is Selectable But Not Accessible to Screen Readers

**What goes wrong:** The transparent text overlay on the footer image (for copyability + hyperlinks) adds invisible text at coordinates. If positioned slightly off from the visual footer image, users selecting text in Acrobat will grab unexpected text. If not tagged as an Artifact in the PDF structure tree, it pollutes the reading order for screen readers and RAG text extraction.

**Why it happens:** Adding a transparent text layer is a PDF graphics operation. It's easy to add text; it's harder to add correctly-positioned, correctly-tagged text that behaves consistently across all viewers.

**Consequences:**
- Text extraction includes footer text in body content, polluting AI input (footer URL appears in every document's extracted text)
- Screen reader reads footer as part of body text
- Hyperlink annotation bounding boxes may not match visible clickable region

**Prevention:**
- After injecting footer text and hyperlink annotations, tag the entire footer as an Artifact in the PDF structure tree. This signals to extractors (including PyMuPDF) to skip it.
- In the text extraction step, explicitly filter out Artifact-tagged elements: `page.get_text("dict", flags=fitz.TEXT_INHIBIT_SPACES)` and check span flags.
- Verify hyperlink click regions with actual Acrobat Reader, not just by reading annotation coordinates programmatically.
- Test that PyMuPDF extraction of the processed PDF does NOT include the footer URL text.

**Phase:** Phase 3 (footer injection). Build the Artifact tagging into the footer injection step from the start, not as a post-fix.

**Confidence:** MEDIUM — PDF Artifact tagging behavior and PyMuPDF filter flags based on training knowledge. Verify flag names in PyMuPDF docs.

---

### Pitfall 10: Filename Normalization Creates URL Collisions

**What goes wrong:** Two PDFs with different Chinese filenames can normalize to the same SEO-friendly ASCII filename. Example: "DGS-分光光度計-型號A.pdf" and "DGS-分光光度計-型號B.pdf" both become "dgs-spectrophotometer.pdf" after transliteration + kebab-case normalization, causing one to overwrite the other.

**Why it happens:** Normalization logic uses transliteration libraries (pinyin, unidecode) that map different characters to the same Latin representation, or truncates at a character limit that erases the distinguishing suffix.

**Prevention:**
- Deduplicate normalized names during dry-run: detect collisions before executing renames.
- Never use transliteration without appending a distinguishing suffix (product model number, sequence ID, or hash of original name).
- Preferred naming pattern from PROJECT.md: `[category]-[topic]-[type]-[year].pdf` — the model number or product identifier should be the distinguishing field.
- Log all rename operations to a CSV (old_name → new_name) for generating 301 redirect rules.

**Phase:** Phase 2 (filename normalization).

**Confidence:** HIGH — filename collision is a deterministic logical consequence of lossy normalization.

---

### Pitfall 11: AI-Generated Content Contains Technical Errors for Niche Instruments

**What goes wrong:** Claude Sonnet generates summaries and FAQs for scientific instrument PDFs (HPLC columns, spectrophotometers, water purification systems). For highly specialized equipment, the model may hallucinate specifications, confuse product models, or generate plausible-sounding but incorrect technical claims. This is especially dangerous if the generated content feeds into landing pages that users reference for purchasing decisions.

**Why it happens:** Niche scientific instruments are underrepresented in training data. The model fills gaps with confident-sounding plausible content.

**Consequences:**
- DGS landing pages contain factually incorrect technical specifications
- Trust and SEO authority damaged if discovered
- Legal/commercial risk from misstated instrument capabilities

**Prevention:**
- All AI-generated content for landing pages must go through the human review checkpoint (this is already designated the single human blocking point in PROJECT.md).
- Prompt engineering: instruct Claude explicitly to say "I cannot determine this from the document" rather than inferring. Use `"Only use information explicitly stated in the provided text. Do not add information from outside sources."` in system prompt.
- Provide full relevant PDF text as context — don't summarize before sending, which loses precision.
- Post-generation: add a structured review template that explicitly asks the reviewer to check every numerical specification against the source PDF.

**Phase:** Phase 5 (AI content generation) and Phase 6 (human review interface design).

**Confidence:** HIGH — Claude's tendency to hallucinate in specialized technical domains is well-documented.

---

## Minor Pitfalls

Mistakes that cause annoyance or inconsistency but are fixable without rewrites.

---

### Pitfall 12: Ghostscript Not Found on PATH in Target Environment

**What goes wrong:** Ghostscript is a system-level dependency, not a Python package. On Windows, the Ghostscript executable (`gswin64c.exe`) must be on PATH or its path hardcoded/configured. On macOS/Linux, `gs` must be installed. CI/CD or deployment environments may not have Ghostscript.

**Prevention:**
- Add a startup check: `subprocess.run(["gs", "--version"])` — fail loudly with a clear error message and installation instructions if not found.
- Document Ghostscript as a required system dependency in the project README (if created).
- On Windows specifically, provide both `gs` and `gswin64c` detection fallbacks.
- Consider `pikepdf` + `pillow` image optimization as a pure-Python fallback for environments without Ghostscript, even if less aggressive.

**Phase:** Phase 1 (project setup).

**Confidence:** HIGH — subprocess dependency on system tools is a standard operational concern.

---

### Pitfall 13: CSV Config Encoding Mismatch for Chinese Metadata

**What goes wrong:** The metadata config CSV (containing Traditional Chinese titles, subjects, keywords) is saved in Windows-1252 or Big5 encoding by Excel, but read by Python with `encoding='utf-8'`, producing garbled metadata values. This is common when editing CSVs on Windows with Microsoft Excel.

**Prevention:**
- Always read CSV with `encoding='utf-8-sig'` (handles UTF-8 BOM from Excel).
- Validate on load: attempt to encode the first Chinese field as UTF-8; if an error occurs, detect and report the encoding issue before any writes.
- Provide a CSV template with clear instructions: "Save as CSV UTF-8 (with BOM) from Excel."
- Alternative: use a `.toml` config file instead of CSV — avoid encoding ambiguity entirely for small datasets (<100 files).

**Phase:** Phase 2 (metadata writing).

**Confidence:** HIGH — Windows Excel CSV encoding issues are a well-known Python community pain point.

---

### Pitfall 14: Sitemap lastmod Date Reflects File System mtime, Not PDF Content Date

**What goes wrong:** Sitemap generation uses `os.path.getmtime()` for `<lastmod>`. On Windows, copying or moving a PDF resets its mtime to the copy date, not the original creation/modification date. Google uses `lastmod` to prioritize recrawling; stale or incorrect dates mislead the crawler.

**Prevention:**
- Read `lastmod` from PDF Info Dictionary `ModDate` field (set by the pipeline during metadata writing), not file system mtime.
- If ModDate is not set by the pipeline yet, use the file's mtime as a fallback and log a warning.
- When writing metadata, always set `ModDate` to the pipeline run date (ISO 8601 format).

**Phase:** Phase 4 (sitemap generation).

**Confidence:** MEDIUM — PDF ModDate field behavior and sitemap best practices based on training knowledge.

---

### Pitfall 15: Footer Image RGBA Transparency Not Handled Correctly in PDF

**What goes wrong:** The footer uses the existing PNG `20211217-德記-報價單_FA.png`. If this PNG has an alpha channel (RGBA), placing it directly into a PDF via pikepdf/PyMuPDF may render the transparent areas as black (opaque black fill) on some PDF viewers, obscuring the page content underneath the footer.

**Why it happens:** PDF has its own transparency model (XObject with SMask). A naive PNG-to-PDF image placement may not correctly set up the SMask for the alpha channel.

**Prevention:**
- Check the actual PNG file's mode before integration: `PIL.Image.open(...).mode` — if `RGBA`, handle transparency explicitly.
- When embedding via PyMuPDF: use `page.insert_image(rect, filename=..., keep_proportion=True)` — PyMuPDF handles PNG alpha channel to PDF SMask conversion.
- Verify in multiple viewers: Acrobat, Chrome's PDF viewer, browser preview.
- If using pikepdf directly for image embedding, the XObject must include a correct SMask stream for the alpha channel.

**Phase:** Phase 3 (footer injection).

**Confidence:** MEDIUM — PNG alpha handling in PDF embedding is a known issue; PyMuPDF's behavior based on training knowledge.

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| Project setup | No backup strategy defined | Establish read-only input dir, versioned output dir, before any code |
| Metadata writing | CJK encoding in PDF Info Dictionary | Use `pikepdf.String()` for all non-ASCII values; test round-trip |
| Metadata writing | XMP/Info sync | Write both stores in one atomic function; audit verifies both |
| Metadata writing | Excel CSV encoding | Read with `utf-8-sig`; validate CJK fields on load |
| Filename normalization | Collision after transliteration | Dry-run deduplication before executing renames |
| Footer injection | Content overlap | Per-page dynamic bottom margin; measure before placing |
| Footer injection | PNG alpha → black fill | Verify PyMuPDF handles RGBA correctly; test in Acrobat |
| Footer injection | Footer text pollutes extraction | Tag footer as PDF Artifact; verify extraction excludes it |
| Compression | CJK font/CMap stripped | Add `-dEmbedAllFonts=true`; validate text extractability post-compression |
| Compression | Ghostscript not on PATH | Startup check with clear error; fallback to pikepdf-only compression |
| AI extraction | Garbled reading order | Sort text blocks by (y, x); test on real DGS PDFs before API integration |
| AI generation | Context window exceeded | Measure tokens before sending; chunk by section for long docs |
| AI generation | Technical hallucinations | Strict prompt ("only from document"); mandatory human review |
| Sitemap | Wrong lastmod from file mtime | Read ModDate from PDF metadata, not filesystem |

---

## Sources

- Project planning document: `C:/Users/Abby-NB/Desktop/CLAUDE_PDF/pdf-seo-llm-optimization-plan.html` (HIGH confidence — DGS's own risk analysis)
- Project context: `C:/Users/Abby-NB/Desktop/CLAUDE_PDF/.planning/PROJECT.md` (HIGH confidence — authoritative constraints)
- PDF specification (ISO 32000) — string encoding, XMP, Artifact tagging (HIGH confidence — standards-based)
- pikepdf documentation — XMP API, String type, metadata handling (MEDIUM confidence — training knowledge, verify at https://pikepdf.readthedocs.io)
- PyMuPDF documentation — text extraction modes, block ordering, Artifact flags (MEDIUM confidence — training knowledge, verify at https://pymupdf.readthedocs.io)
- Ghostscript documentation — font embedding flags, PDF settings presets (MEDIUM confidence — training knowledge, verify at https://ghostscript.com/docs)
- Claude API documentation — context window behavior, technical domain limitations (HIGH confidence — first-party knowledge)
