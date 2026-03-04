# Project Research Summary

**Project:** DGS PDF SEO & LLM Optimization Pipeline CLI
**Domain:** Python CLI — batch PDF metadata, audit, footer injection, compression, AI content generation
**Researched:** 2026-03-04
**Confidence:** HIGH (stack/pitfalls), MEDIUM-HIGH (features)

## Executive Summary

This project is a private internal CLI tool for Dogger Instruments (DGS) that batch-processes 20-100 existing finalized PDFs to improve their SEO and LLM-citation readiness. The tool is not a general-purpose PDF editor — it augments metadata, normalizes filenames, injects a branded footer, compresses oversized files, and uses Claude Sonnet to generate keyword candidates and HTML landing page drafts for human review. The core constraint is that source documents cannot be modified at the body-text level; all content improvements live in metadata and generated HTML, not in the PDF bodies themselves.

The recommended approach is a layered plugin-style CLI built on click 8.x with a clear separation between the CLI layer (commands, options, output), the engine layer (stateless processing functions), and the AI layer (Claude API calls with token tracking). Two PDF libraries are required and must not be mixed for write operations: pikepdf 10.3.0 handles all metadata writes (PDF Info + XMP) and pikepdf-level saves; PyMuPDF 1.27.1 handles text extraction, structure tree auditing, and footer rendering. Ghostscript (external binary) is required only for PDFs that must be compressed below 5MB and cannot be treated as a Python package dependency.

The critical risk profile for this project is data integrity, not scalability. DGS holds no source files (Word/InDesign) for these PDFs — any corruption of the originals is permanent and unrecoverable. The backup-before-write constraint is non-negotiable and must be established as a structural rule in Phase 1, not added later. Secondary risks are encoding-related: Traditional Chinese characters require careful handling in both PDF Info Dictionary fields (UTF-16-BE via `pikepdf.String()`) and CSV config files (UTF-8 BOM from Excel). AI-generated content for niche scientific instruments will hallucinate specifications; a mandatory human review checkpoint is the single human gate before any AI content is persisted.

---

## Key Findings

### Recommended Stack

The stack is entirely Python-based with two external system dependencies (Python 3.14 already present, Ghostscript requires install). All Python packages ship binary wheels compatible with Python 3.14 / win_amd64 — no source compilation required. The pikepdf/PyMuPDF split is the central library decision: these two libraries are complementary, not alternatives. Mixing write operations from both on the same file risks corruption; the rule is pikepdf writes, PyMuPDF reads and renders.

**Core technologies:**

| Technology | Version | Role |
|------------|---------|------|
| pikepdf | 10.3.0 | PDF Info + XMP metadata write, lossless save, password removal |
| PyMuPDF (fitz) | 1.27.1 | Text extraction, CJK CMap audit, structure tree inspection, footer overlay |
| click | 8.3.1 | CLI command group with global context pass-through |
| rich | 14.3.3 | Progress bars, audit report tables in terminal |
| anthropic SDK | 0.84.0 | Claude Sonnet calls for keyword + landing page generation |
| pandas | 3.0.1 | CSV config read/write, encoding normalization |
| lxml | 6.0.2 | XMP XML construction, sitemap-pdf.xml generation |
| python-slugify | 8.0.4 | CJK filename transliteration to SEO-friendly ASCII slugs |
| Jinja2 | 3.1.6 | Landing page HTML templates (Schema.org JSON-LD, OG tags) |
| pydantic | 2.12.5 | CSV config row validation; fail-fast before batch starts |
| google-api-python-client | 2.191.0 | GSC sitemap submission and URL inspection |
| Ghostscript | 10.x (system) | Lossy image compression to reach <5MB target |

**Not recommended:** pypdf (limited XMP write), pdfplumber (poor CJK), typer (wraps click, no net gain), the `ghostscript` PyPI wrapper (use subprocess directly).

See `STACK.md` for full rationale and verified wheel compatibility.

### Expected Features

**Must have (table stakes) — deliver in Phase 1-2:**
- PDF Info metadata read/write (Title, Author, Subject, Keywords)
- XMP metadata read/write (dc:title, dc:description, dc:language, dc:subject)
- Batch processing over an input directory
- Text extractability validation (gating dependency for all AI features)
- Filename normalization with preview-before-commit and redirect mapping
- Audit report output (CSV + HTML, 40+ checks, PASS/FAIL/WARNING per file)
- File size check and Ghostscript compression for >5MB files
- Password protection detection and removal
- Sitemap generation (sitemap-pdf.xml)
- robots.txt validation
- Font embedding check (critical for CJK content)
- Backup before any write operation (mandatory, structural)

**Should have (differentiators) — deliver in Phase 2-3:**
- Branded footer injection (PNG + transparent text + clickable hyperlinks)
- Footer tagged as PDF Artifact (prevents footer text polluting RAG extraction)
- AI-generated keyword candidates (Claude Sonnet, human review gate)
- AI-generated landing page drafts (Claude + Jinja2, human review gate)
- Human review interface for AI content (structured YAML/Markdown draft files)
- CMap/encoding validation for CJK characters
- Version metadata injection (XMP ModifyDate, custom dgs:version)
- Redirect mapping output (Nginx/Vercel config snippet)

**Defer to Phase 3 / v2:**
- RAG chunk quality assessment (internal RAG system is Priority C)
- Google Search Console API submission (needs OAuth setup, lower urgency)
- Artifact marking refinement (complex edge cases in Tagged PDF structure)

**Do not build:**
- GUI, web dashboard, real-time file watcher, OCR for scanned PDFs, multi-language UI, body text modification, external backlink automation.

See `FEATURES.md` for automation class (A/B/C) breakdown and full dependency graph.

### Architecture Approach

The tool follows a layered plugin-style CLI: one click group entry point, one file per CLI command, one file per engine, clean models for shared state. The central pattern is the `PdfRecord` Pydantic model that accumulates per-PDF state as it flows through engines — avoiding long argument lists while keeping pipeline state inspectable. Engines are pure functions (no file I/O); the CLI layer owns all side effects including file writes. The pipeline has two tracks: C-class (fully automated, runs without human intervention) and B-class (AI generates drafts to `/drafts/`, human reviews, `landing` command renders reviewed content).

**Major components:**

| Component | Responsibility |
|-----------|---------------|
| `cli/` (8 command files) | Click commands, option parsing, orchestration of engine calls |
| `engines/` (8 engine files) | Stateless processing: audit, metadata, rename, compress, footer, sitemap, AI, landing |
| `io/` (4 files) | File discovery, CSV read/write, HTML report output |
| `models/` (3 Pydantic models) | PdfRecord, AuditResult, AiOutput — typed shared state |
| `config.py` | Env var loading, Ghostscript binary detection, typed constants |
| `pipeline.py` | Full-run orchestration, C-class auto + B-class draft split |

See `ARCHITECTURE.md` for the full component dependency graph and 10-phase build order.

### Critical Pitfalls

1. **In-place PDF overwrite without backup** — write originals to a read-only `input/` dir; all outputs go to `output/`; create timestamped backup before any write. Implement `--dry-run` flag. Establish this in Phase 1 before any PDF write code is written.

2. **Traditional Chinese encoding in PDF Info Dictionary** — use `pikepdf.String()` for all non-ASCII Info Dictionary values; write Chinese metadata to XMP (UTF-8) as primary store; round-trip test every written field.

3. **Footer content overlap on variable-height pages** — implement per-page dynamic bottom-margin detection via PyMuPDF bounding box scan before placing footer; never hardcode a fixed Y offset across all PDFs.

4. **Ghostscript compression strips CJK CMap tables** — add `-dEmbedAllFonts=true -dSubsetFonts=false` flags; run text extractability audit after every compression; fail loudly if post-compression extraction degrades.

5. **AI technical hallucinations for niche instruments** — system prompt must say "only use information explicitly stated in the provided text"; structured human review template must check every numerical specification against source PDF; no AI content is persisted without human approval.

See `PITFALLS.md` for all 15 pitfalls with per-phase warnings.

---

## Implications for Roadmap

### Phase 1: Foundation and Safety Infrastructure
**Rationale:** All downstream phases write to PDFs. Backup, config, and shared models must exist before any write operation is possible. Establishing the read-only input / output / backup directory structure is a structural decision that cannot be retrofitted.
**Delivers:** Project skeleton, config with env var loading and Ghostscript detection, PdfRecord/AuditResult models, file discovery, CSV reader, CLI entry point with `--dry-run` and `--input-dir` global flags.
**Features:** Backup system, batch directory processing, `--dry-run` mode.
**Avoids:** In-place overwrite (Pitfall 1), hardcoded paths (Pitfall referenced in ARCHITECTURE.md anti-patterns).
**Research flag:** Standard patterns — no deeper research needed.

### Phase 2: Audit Engine
**Rationale:** Audit is the highest-value deliverable with zero dependencies on external tools (no pikepdf write, no Ghostscript, no Claude API). It answers "what's wrong with our current PDFs?" immediately. It also produces the baseline measurements (bottom margin clearance, text extractability, file sizes) that subsequent phases depend on.
**Delivers:** 40+ compliance checks, CSV + HTML audit report, PASS/FAIL/WARNING per file.
**Features:** Text extractability validation, font embedding check, file size check, password detection, metadata read, CMap/encoding validation.
**Uses:** PyMuPDF (text extraction + structure tree), Rich (progress bars), Jinja2 or f-strings (HTML report).
**Avoids:** Building AI features before establishing text extractability (FEATURES.md dependency graph).
**Research flag:** Standard patterns — PyMuPDF audit patterns are well-documented.

### Phase 3: Metadata Write and Filename Normalization
**Rationale:** Metadata write requires pikepdf (not yet installed at time of research) and must handle CJK encoding correctly. Filename normalization must come after audit (need confirmed text status) and before sitemap generation (sitemap URLs must use final filenames). Both operations require the backup system from Phase 1.
**Delivers:** PDF Info + XMP metadata written from CSV config, SEO-friendly filenames, redirect-map.csv.
**Features:** PDF Info write, XMP write, filename normalization, redirect mapping, version metadata injection, CSV config with Pydantic validation.
**Uses:** pikepdf 10.3.0, lxml 6.0.2, pandas 3.0.1, python-slugify 8.0.4, pydantic 2.12.5.
**Avoids:** CJK encoding corruption (Pitfall 3), Info/XMP sync divergence (Pitfall 8), filename collision after transliteration (Pitfall 10), Excel CSV encoding mismatch (Pitfall 13).
**Research flag:** Needs validation — pikepdf XMP API and `pikepdf.String()` UTF-16-BE behavior should be verified against current pikepdf 10.x docs before writing metadata code.

### Phase 4: Footer Injection and Compression
**Rationale:** Footer must come before compression (compress after footer to include it in the final file size). Both are write operations that require Phase 1 backup infrastructure. Footer injection is the most complex engine; compression has the Ghostscript dependency. Group together because both share the "write modified PDF" pattern.
**Delivers:** Branded footer on all PDFs (PNG + transparent text + clickable hyperlinks + Artifact tagging), PDFs compressed to <5MB where needed.
**Features:** Branded footer injection, footer Artifact marking, file size compression, post-compression text extractability re-validation.
**Uses:** PyMuPDF 1.27.1 (footer rendering, PNG embedding, annotation objects), Ghostscript subprocess wrapper, pikepdf (final save).
**Avoids:** Content overlap from hardcoded Y offset (Pitfall 4), Ghostscript CJK font stripping (Pitfall 5), PNG alpha channel rendering as black fill (Pitfall 15), footer text polluting AI extraction (Pitfall 9).
**Research flag:** Needs deeper research — dynamic bottom-margin detection logic and PyMuPDF Artifact tagging API details need verification against PyMuPDF 1.27.x docs. Footer engine is the most domain-specific component.

### Phase 5: Sitemap and Server Config
**Rationale:** Must come after filename normalization (Phase 3) — sitemap URLs must use the final normalized filenames. Low complexity; standard XML generation.
**Delivers:** sitemap-pdf.xml, robots.txt validation report, Nginx/Vercel redirect config snippets, GSC sitemap submission.
**Features:** Sitemap generation, robots.txt validation, redirect mapping output, Google Search Console submission.
**Uses:** lxml 6.0.2, google-api-python-client 2.191.0.
**Avoids:** lastmod from filesystem mtime (Pitfall 14) — read ModDate from PDF metadata written in Phase 3.
**Research flag:** GSC submission needs validation — Indexing API officially supports only Job Posting / BroadcastEvent schemas; sitemap submission is the safe fallback. Verify GSC account permissions before building OAuth flow.

### Phase 6: AI Content Generation and Landing Pages
**Rationale:** AI features depend on confirmed text extractability (Phase 2). Must follow human review architecture — never pipe AI output directly to rendered HTML. Landing page rendering comes last after human review gate.
**Delivers:** Keyword candidate JSON files, AI draft YAML files for summaries/FAQs, rendered HTML landing pages (Schema.org JSON-LD + OG tags + FAQPage), RAG chunk quality assessment.
**Features:** AI keyword research, AI landing page drafts, human review interface, landing page HTML generation, RAG chunk assessment.
**Uses:** anthropic SDK 0.84.0 (claude-sonnet-4-6), Jinja2 3.1.6, pydantic 2.12.5.
**Avoids:** Raw PDF text in prompts (sanitize + truncate first), context window overflow (measure tokens before sending, chunk long docs by section), technical hallucinations (strict "only from document" system prompt + mandatory human review gate).
**Research flag:** Prompt architecture needs design before coding — decide chunking strategy (by-section vs fixed-size), token budget per document, and draft file format (YAML vs Markdown) before writing the first API call.

### Phase 7: Pipeline Orchestrator
**Rationale:** Comes last because it wires all engines together. Implementing it first would require stubs that mask real behavior.
**Delivers:** `pdf_optimizer run-all` command, C-class fully automated pipeline, B-class draft generation split.
**Features:** Full pipeline run, C-class / B-class split, per-PDF error isolation (no single corrupt PDF stops the run).
**Avoids:** Blocking the whole pipeline on one PDF failure (ARCHITECTURE.md anti-pattern 5).
**Research flag:** Standard patterns — click orchestration patterns are well-documented.

### Phase Ordering Rationale

- Phases 1-2 establish safety and visibility before any mutations.
- Phase 3 (metadata + rename) must precede Phase 5 (sitemap) because sitemap URLs depend on final filenames.
- Phase 4 (footer + compression) must follow Phase 2 (audit establishes baseline) and precede Phase 5 (final file sizes confirmed).
- Phase 6 (AI) must follow Phase 2 (text extractability confirmed) and is independent of Phases 3-5.
- Phase 7 (orchestrator) comes last as a wiring layer.

### Research Flags

Phases needing deeper research during planning:
- **Phase 3 (Metadata Write):** pikepdf 10.x XMP API and `pikepdf.String()` UTF-16-BE behavior — verify against current docs before writing metadata code. CJK encoding is the single highest-risk metadata operation.
- **Phase 4 (Footer + Compression):** PyMuPDF 1.27.x Artifact tagging API and dynamic bottom-margin detection — most domain-specific engine with no standard pattern to follow.
- **Phase 5 (Sitemap/GSC):** Google Search Console Indexing API scope limitations — confirm which endpoint to use before building OAuth flow.
- **Phase 6 (AI Content):** Prompt architecture and chunking strategy — design token budget, chunking approach, and draft file format before writing any API calls.

Phases with standard patterns (skip deeper research):
- **Phase 1 (Foundation):** Click group patterns, Pydantic models, env var loading — all well-documented.
- **Phase 2 (Audit):** PyMuPDF text extraction and PDF audit patterns — extensive documentation available.
- **Phase 7 (Orchestrator):** Click pipeline wiring — standard pattern, no novel decisions.

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | All versions verified via `pip index versions` on 2026-03-04; wheel compatibility confirmed for Python 3.14 / win_amd64. One gap: Ghostscript must be installed separately (not a Python package). |
| Features | MEDIUM-HIGH | Primary source is DGS's own planning doc (pdf-seo-llm-optimization-plan.html), which is authoritative for this specific project. Google/LLM crawler behavior claims are LOW confidence (unverified external behavior). |
| Architecture | HIGH | Click command group patterns, subprocess subprocess timeout, Pydantic models — all well-established. One MEDIUM area: pikepdf vs PyMuPDF responsibility split for write operations; validate pikepdf XMP API before implementing. |
| Pitfalls | HIGH (structural), MEDIUM (library-specific) | Backup, data integrity, and encoding pitfalls are HIGH confidence (standards-based and project-confirmed). Library-specific behavior (PyMuPDF Artifact flags, Ghostscript font flags) is MEDIUM — verify against current docs. |

**Overall confidence:** HIGH for Phase 1-2 delivery; MEDIUM for Phase 3-6 (library API details need verification).

### Gaps to Address

- **pikepdf XMP API current behavior:** Research used training knowledge; verify `pdf.open_metadata()` context manager API in pikepdf 10.x docs before writing metadata engine.
- **PyMuPDF Artifact tagging:** `fitz.TEXT_INHIBIT_SPACES` and Artifact filter flags — verify exact flag names and behavior in PyMuPDF 1.27.x docs before writing footer engine.
- **Ghostscript font preservation flags:** `-dEmbedAllFonts=true -dSubsetFonts=false` behavior — test on actual DGS PDFs with CJK fonts before relying on them in production pipeline.
- **GSC API endpoint:** Indexing API officially supports only Job Posting / BroadcastEvent; confirm whether `sitemaps.submit` is sufficient for DGS's use case before building OAuth.
- **python-slugify CJK transliteration quality:** Test actual DGS product names through the transliterator before committing to auto-generated slugs; manual overrides in CSV may be necessary for proper nouns.
- **Dynamic bottom-margin detection accuracy:** The algorithm that detects lowest page content to position the footer must be tested against the actual mix of 20-100 DGS PDFs before footer engine is finalized.

---

## Sources

### Primary (HIGH confidence)
- `C:/Users/Abby-NB/Desktop/CLAUDE_PDF/pdf-seo-llm-optimization-plan.html` — DGS internal guide; authoritative for feature classification (A/B/C), risk analysis, and project scope.
- `C:/Users/Abby-NB/Desktop/CLAUDE_PDF/.planning/PROJECT.md` — project requirements, constraints, key decisions.
- PyPI version data — verified via `pip index versions [package]` on 2026-03-04 for all listed packages.
- PDF specification (ISO 32000) — string encoding, XMP structure, Artifact tagging.

### Secondary (MEDIUM confidence)
- pikepdf documentation — XMP API, `pikepdf.String()`, metadata context manager (training knowledge; verify at https://pikepdf.readthedocs.io).
- PyMuPDF documentation — text extraction modes, block ordering, Artifact flags (training knowledge; verify at https://pymupdf.readthedocs.io).
- Ghostscript documentation — font embedding flags, PDF settings presets (training knowledge; verify at https://ghostscript.com/docs).
- Installed environment state — click 8.3.0, pypdf 6.7.3, anthropic 0.76.0, rich 13.7.1, pydantic 2.12.3, Jinja2 3.1.6, lxml 6.0.2 confirmed present.

### Tertiary (LOW confidence)
- Google crawler behavior toward PDF metadata Title/Subject/Keywords fields — no official weighting documentation; behavior may have changed.
- LLM citation preference for HTML vs PDF — widely reported in SEO community but not officially documented; treat as directional hypothesis.
- Google Search Console Indexing API scope for general PDFs — may have expanded since training cutoff.

---
*Research completed: 2026-03-04*
*Ready for roadmap: yes*
