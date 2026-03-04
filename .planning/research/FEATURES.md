# Feature Landscape

**Domain:** PDF batch optimization pipeline (SEO + LLM citation readiness + branding)
**Researched:** 2026-03-04
**Confidence:** MEDIUM-HIGH — primary source is the DGS internal guide (pdf-seo-llm-optimization-plan.html, analyzed 2026-03-04), cross-referenced with training knowledge of PDF tooling. WebSearch and WebFetch unavailable; external ecosystem verification not possible. Claims tied to Google/LLM behavior marked LOW confidence where unverified.

---

## Table Stakes

Features users expect from a PDF SEO/LLM pipeline tool. Missing any of these makes the tool feel incomplete for its stated purpose.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **PDF metadata read/write (PDF Info)** | Core SEO signal. Title, Author, Subject, Keywords fields are what crawlers read. Any PDF optimizer that skips this is useless. | Low | pikepdf handles this cleanly. Both read (audit) and write (fix) modes needed. |
| **XMP metadata read/write** | Modern standard alongside PDF Info. Google and other parsers read XMP. dc:title, dc:description, dc:language, dc:subject required. | Low | Also pikepdf. XMP is XML embedded in the PDF stream. |
| **Batch processing over a directory** | Target is 20-100 files. Single-file tooling is worthless at scale. Batch is the baseline. | Low | CLI `--dir` argument, walk all `.pdf` files. |
| **Text extractability validation** | LLMs and crawlers can only read selectable text. Image-only PDFs silently fail. Must detect and flag. | Low | pymupdf/fitz: extract text, check non-empty, check encoding consistency. |
| **Filename normalization** | Keyword-bearing, lowercase, hyphenated filenames are a direct SEO signal. Filenames like `DGS_SPEC_v3_FINAL.pdf` are suboptimal. | Low | Regex-based rename + preview-before-commit flow. |
| **Audit report output** | Users need to understand current state before fixing anything. A tool that only fixes without showing what was wrong provides no insight. | Low | CSV or JSON output with PASS/FAIL/WARNING per check per file. |
| **File size check and compression** | Google and crawlers deprioritize large files. >5MB is a warning threshold. Compression must not corrupt text or metadata. | Low | Ghostscript or pikepdf for compression; verify text still extractable after. |
| **Password protection detection and removal** | Password-locked PDFs cannot be crawled. Any SEO audit must flag these. | Low | pikepdf detects and removes if no password needed. |
| **Sitemap generation (sitemap-pdf.xml)** | PDFs not in sitemap may not be discovered by crawlers. Standard practice since Google's PDF sitemap support. | Low | Generate XML with lastmod, changefreq, priority. Must include correct Content-Type hint. |
| **robots.txt validation** | Blocking PDF paths in robots.txt is a silent killer. Common mistake: /downloads/ blocked. | Low | Parse robots.txt and check PDF URL paths not excluded. |
| **Font embedding check** | Unembedded fonts can cause character extraction failures, especially for CJK characters (Traditional Chinese in DGS docs). | Low | pymupdf reports font list + embedding status. |
| **Backup before modification** | Any tool that writes to PDFs without backup will destroy irreplaceable files. This is not optional. | Low | Copy original to ./backups/ before any write operation. |

---

## Differentiators

Features that go beyond baseline PDF metadata tools and provide real competitive or mission-specific value for this project.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Branded footer injection** | Every published DGS PDF carries company identity (image + contact info + UTM-tagged hyperlinks). Retroactively applies to all existing PDFs. The footer uses the existing approved PNG; transparent text overlay preserves visual design while enabling text selection and hyperlink clicking. | High | Hardest feature in the pipeline. Dynamic bottom_margin detection required to avoid overlapping existing page content. Transparent text layer must be rendered above the image. PDF annotation required for clickable hyperlinks. |
| **Footer marked as Artifact in Tagged PDF** | Proper Tagged PDF accessibility: footers marked as Artifact are excluded from reading order and RAG text extraction. Without this, footer text pollutes every extracted chunk ("visit www.example.com" appears in every chunk). | Medium | Requires pymupdf structure tree manipulation or pikepdf low-level Tagged PDF editing. |
| **AI-generated keyword research** | For niche instruments (HPLC columns, spectrophotometers), standard keyword tools return zero volume. Claude extracts meaningful long-tail terms and industry synonyms directly from the PDF content — terms that practitioners actually search for. | Medium | Claude API call per PDF. Extract full text, prompt for long-tail + related terms. Output structured JSON for human review. |
| **AI-generated landing page drafts** | HTML landing pages dramatically improve LLM citation rates: LLMs prefer to cite HTML over raw PDF. Auto-generating title, meta description, executive summary, table of contents, FAQ, and Schema.org JSON-LD from PDF content reduces manual work from hours to minutes. | Medium | Claude API + Jinja2 template. Human review gate before saving. Schema.org TechArticle and FAQPage types most relevant for whitepapers and spec sheets. |
| **RAG chunk quality assessment** | Validates how well PDFs will perform in internal RAG systems. Tests multiple chunking strategies (by-chapter, fixed-size, recursive), scores each chunk for self-sufficiency. Prevents deploying PDFs that produce useless RAG chunks. | Medium | Claude API for scoring. Multiple chunk strategies via langchain text splitters or custom logic. |
| **40+ compliance check suite** | Far beyond typical metadata checkers. Covers heading hierarchy (H1→H2→H3 no skips), table tagging (Table/TR/TH/TD), Artifact marking, CMap/encoding integrity, duplicate content risk, anchor text quality, cross-page sentence detection. | Medium | Requires both pikepdf (structure tree) and pymupdf (text/content analysis). |
| **Redirect mapping output** | When filenames are normalized, old URLs break unless 301 redirects are configured. Auto-generating the redirect map (old→new path) and the server config snippet (Nginx/Vercel) removes a friction point that often causes SEO regression after renaming. | Low | Simple dict output after rename; template to Nginx `rewrite` or Vercel `redirects` JSON. |
| **Google Search Console API submission** | After publishing, submitting URLs for re-crawl shortens indexation lag. Manual submission is tedious across 20-100 files. | Low | GSC API `urlInspection.index.inspect` or `sitemaps.submit`. Requires OAuth setup. |
| **Human review interface for AI content** | AI-generated summaries and FAQs will have factual errors in technical domains. The pipeline must produce a reviewable artifact (Markdown or structured HTML) where a human can approve/reject/edit each generated item before it is used. Not a GUI — just a well-structured file or simple terminal diff. | Medium | Structured Markdown output with clear `[PENDING REVIEW]` / `[APPROVED]` markers. The tool re-reads this file on next run to skip already-approved items. |
| **CMap/encoding validation for CJK** | DGS documents contain Traditional Chinese. Broken CMap means garbled text when extracted — a silent failure that breaks LLM readability but doesn't crash the tool. Detecting this proactively prevents invisible quality problems. | Low | pymupdf text extraction + heuristic check for replacement characters (U+FFFD) or zero-length strings in CJK pages. |
| **Version metadata injection** | Technical whitepapers have versions (v1.2, 2024-03 revision). Embedding version+date in XMP metadata enables LLMs and RAG systems to prefer newer documents in retrieval. | Low | Simple field added to XMP template: `xmp:ModifyDate`, `xmp:MetadataDate`, custom `dgs:version`. |

---

## Anti-Features

Features that seem useful but should be explicitly avoided for this project.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| **Body text modification of existing PDFs** | Out of scope by constraint: only final PDFs available. Attempting to rewrite body text in existing PDFs risks corrupting layout, breaking fonts, and destroying vector content. PDF is not a word processor. | Generate landing page HTML with improved content instead. The HTML is where text changes live. |
| **OCR for scanned PDFs** | Scope explicitly excludes scanned/image PDFs. OCR is a 2-10x complexity multiplier: adds Tesseract/EasyOCR dependency, output quality is unpredictable, Chinese OCR is poor without fine-tuning. | Flag scanned PDFs as out-of-scope in the audit report. List them for manual handling. |
| **GUI or web dashboard** | Explicitly out of scope. A web frontend triples build time and adds frontend framework, auth, state management. The user is Abby (developer), not end-users. | CLI with clear output is sufficient. HTML reports for viewing audit results are fine (no server). |
| **Real-time / watched folder processing** | Batch mode only. File system watchers add complexity (race conditions, incomplete writes, deduplication). The 20-100 PDF scale does not justify it. | Run CLI on demand or via cron/CI. |
| **Attempting Tagged PDF repair from scratch** | Existing PDFs that are not Tagged PDFs cannot be reliably retroactively tagged without the source document. The PDF structure tree is generated at creation time. Attempting to inject H1/H2/H3 tags post-hoc produces malformed structure trees. | Audit reports identify non-Tagged PDFs. For future documents: fix at source (Word export settings). For existing: accept limitation, compensate with good landing page HTML. |
| **Multi-language UI or i18n for generated content** | DGS operates in Traditional Chinese (zh-TW). Hard-coding language assumptions for one company's pipeline is fine. Building a generic multilingual system adds complexity with zero ROI. | Set `dc:language=zh-TW` in XMP. Prompts to Claude use Traditional Chinese output where needed. |
| **PDF version upgrading (PDF 1.4 → PDF 2.0)** | pikepdf can technically change PDF versions, but doing so risks breaking rendering in some viewers. PDF version does not significantly affect SEO or LLM readability. | Leave PDF version as-is. Focus metadata and structure improvements stay version-agnostic. |
| **Automatic metadata generation without human keyword input** | For the metadata write step, auto-generating Title and Keywords from Claude without human-reviewed keyword strategy produces generic, low-quality metadata. Keyword research is explicitly Class A (requires human judgment per DGS guide). | Generate keyword candidates via AI, but require human to select and approve before writing to PDF metadata. Provide a CSV template for the human to fill. |
| **External backlink building automation** | Out of scope (Class A: requires human relationships). Any attempt to automate outreach is spam risk. | List it in the audit report as a recommendation, not a CLI action. |

---

## Feature Dependencies

```
PDF text extractability check
  -> Required before: AI keyword research, AI landing page, RAG assessment
     (if text extraction fails, all AI features fail silently)

Filename normalization
  -> Required before: Sitemap generation, redirect mapping
     (sitemap URLs must use the final filenames)

Human keyword review/approval
  -> Required before: PDF Info metadata write (Title, Keywords fields)
     (metadata quality depends on human-selected keywords)

Metadata write (PDF Info + XMP)
  -> Required before: Audit report final validation
     (post-write re-read verifies values were persisted correctly)

Footer injection
  -> Required before: Compression step
     (compress after footer to include footer in final size)
  -> Depends on: Dynamic margin detection (footer must not overlap content)

AI landing page draft generation
  -> Depends on: Text extraction (need readable PDF content)
  -> Required before: Human review gate
  -> Required before: Schema.org / OG tags (template pulls approved content)

Backup
  -> Required before: Any write operation (metadata write, footer injection, compression)
```

---

## Feature Classification by Automation Class

Based on DGS internal guide classification (pdf-seo-llm-optimization-plan.html):

**Class C — Fully Automatic (no human needed):**
- PDF Info metadata write
- XMP metadata write
- Filename normalization
- Font embedding check
- File compression
- Password removal
- Text extractability validation
- Heading hierarchy validation (H1→H2→H3)
- Table tag validation
- Sitemap generation
- HTTP header config generation
- robots.txt validation
- Redirect mapping
- GSC URL submission
- Backup creation
- Version metadata injection
- CMap/encoding validation
- Duplicate content detection

**Class B — Semi-automatic (AI generates, human reviews):**
- Keyword candidate generation (AI extracts, human selects)
- Landing page HTML draft (AI drafts, human approves)
- RAG chunk quality assessment (AI scores, human decides)
- Anchor text analysis (AI flags, human confirms)
- Alt text generation for images (AI drafts, human reviews)

**Class A — Must be human (out of tool scope):**
- Keyword strategy decisions (which keywords to target)
- Body text writing or editing
- External backlink acquisition
- Content structure decisions for future documents

---

## MVP Recommendation

**For MVP (Week 1-2), prioritize the Class C audit + fix pipeline:**

1. Audit engine: 40+ checks, PASS/FAIL/WARNING per file, CSV output
2. Metadata batch write: PDF Info + XMP from CSV config
3. Filename normalization: preview → confirm → rename + redirect map
4. Text extractability check (gating dependency for all AI features)
5. File size check (flag >5MB, compression optional in MVP)
6. Backup system (mandatory before any write)

These 6 items have zero dependency on Claude API, zero risk of data loss (with backup), and immediately answer "what's wrong with our current PDFs?" — the highest-value question for DGS.

**Defer to Phase 2 (Week 3-5):**
- Footer injection: High complexity, needs dynamic margin detection. Don't rush.
- AI keyword research + landing page: Needs Claude API integration, human review interface.
- Sitemap + server config generation: Low complexity but needs confirmed final filenames first.

**Defer to Phase 3 (Week 6-8):**
- RAG chunk quality assessment: Internal RAG system is Priority C (lowest).
- GSC API submission: Needs OAuth setup, lower urgency than content fixes.
- Artifact marking for footer: Requires Tagged PDF manipulation, complex edge cases.

**Do not build:**
- GUI, web dashboard, real-time watcher, OCR, multi-language UI.

---

## Sources

- **PRIMARY (HIGH confidence):** `C:/Users/Abby-NB/Desktop/CLAUDE_PDF/pdf-seo-llm-optimization-plan.html` — DGS internal guide, analyzed 2026-03-04. Contains 40-item automation classification, 8-phase checklist, and risk analysis specific to this project's domain.
- **PRIMARY (HIGH confidence):** `C:/Users/Abby-NB/Desktop/CLAUDE_PDF/.planning/PROJECT.md` — requirements, constraints, and key decisions for this project.
- **Training knowledge (MEDIUM confidence):** pikepdf, pymupdf/fitz capabilities for PDF metadata and structure parsing. Known correct as of mid-2025; verify current versions before implementation.
- **Training knowledge (LOW confidence):** Google crawler behavior toward PDF metadata fields (Title, Subject, Keywords). Google does not publish precise weighting documentation; behavior may have changed.
- **Training knowledge (LOW confidence):** LLM citation preference for HTML vs PDF. Widely reported in SEO community but not officially documented by any LLM provider. Treat as directional hypothesis, not proven fact.
