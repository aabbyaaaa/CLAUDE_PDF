# PDF Optimizer — DGS PDF SEO & LLM Pipeline

## What This Is

A Python CLI tool that batch-processes DGS (Dogger Instruments) PDF documents to optimize them for search engines, LLM citation, and RAG systems. It handles metadata injection, file compression, footer branding, filename normalization, sitemap generation, AI-powered content analysis, and HTML landing page generation — all in a single pipeline run.

## Core Value

Every PDF published by DGS must be discoverable by search engines, citable by LLMs, and properly branded — achieved through a single command that processes all files automatically.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Batch audit all PDFs for SEO/LLM compliance (40+ checks)
- [ ] Batch write PDF Info + XMP metadata from CSV config
- [ ] Batch normalize filenames to SEO-friendly format
- [ ] Batch compress PDFs to under 5MB
- [ ] Batch add branded footer (company image + transparent text + hyperlinks)
- [ ] Mark footer as Artifact in Tagged PDF structure
- [ ] Generate sitemap-pdf.xml with lastmod/changefreq/priority
- [ ] Generate web server config (Nginx/Vercel headers, redirects)
- [ ] AI-generate landing page drafts (title, meta, summary, FAQ, Schema.org)
- [ ] AI-generate keyword candidates (long-tail + industry terms) from PDF content
- [ ] Provide human review interface for AI-generated content
- [ ] Submit URLs to Google Search Console API

### Out of Scope

- Modifying PDF body text content — only final PDFs available, no source files
- Building a web frontend/dashboard — CLI tool only
- Hosting or deploying landing pages — generate HTML files, deployment is separate
- Real-time processing — batch mode only
- OCR for scanned PDFs — only native text PDFs in scope

## Context

- Company: DGS (Dogger Instruments / 德記儀器有限公司), scientific instruments
- Products are niche (laboratory water purification, spectrophotometers, HPLC columns)
- Google Keyword Planner returns low/zero volume for many product terms
- Long-tail keywords and LLM citation are higher value than traditional SEO volume
- ~20-100 PDFs to process, mix of technical whitepapers and product spec sheets
- All PDFs are final (no Word/InDesign source files)
- Footer design uses existing company image: 20211217-德記-報價單_FA.png
- Footer requires transparent text overlay for copyability + hyperlink annotations
- Footer hyperlinks: company website (with UTM), email (mailto), phone (tel)
- Priority order from source doc: B (LLM citation) > A (search ranking) > C (internal RAG)
- Reference document: pdf-seo-llm-guide.docx (DGS internal SEO guide)

## Constraints

- **Tech stack**: Python 3.14, pikepdf + pymupdf for PDF ops, Claude API (Sonnet) for AI tasks
- **PDF limitation**: Cannot modify body text in existing PDFs, only add metadata/footer/bookmarks
- **Cost**: Claude API token usage must be tracked; use Sonnet, not Opus
- **Footer positioning**: Dynamic bottom_margin detection to avoid overlapping existing content
- **Human review**: Landing page content is the only blocking review point in the pipeline

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Use existing PNG as footer, not regenerate | Preserves brand consistency, already approved design | — Pending |
| Transparent text overlay on footer image | Enables text selection/copy + hyperlinks while keeping visual design | — Pending |
| B + C class items built together | User wants full pipeline, not incremental | — Pending |
| Landing page review is only human checkpoint | Minimizes friction; all other steps are fully automated or non-blocking | — Pending |
| AI keyword research despite low search volume | Niche products benefit from long-tail + LLM-focused terms | — Pending |
| UTM tracking on footer links | utm_source=pdf&utm_medium=footer for GA tracking | — Pending |

---
*Last updated: 2026-03-04 after initialization*
