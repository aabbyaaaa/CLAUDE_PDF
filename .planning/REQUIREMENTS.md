# Requirements: PDF Optimizer — DGS PDF SEO & LLM Pipeline

**Defined:** 2026-03-04
**Core Value:** Every PDF published by DGS must be discoverable by search engines, citable by LLMs, and properly branded — achieved through a single command that processes all files automatically.

---

## v1 Requirements

### Audit

- [ ] **AUDIT-01**: System scans all PDFs in a given directory and runs 40+ compliance checks per file
- [ ] **AUDIT-02**: System checks PDF Info metadata completeness (Title, Author, Subject, Keywords)
- [ ] **AUDIT-03**: System checks XMP metadata completeness (dc:title, dc:description, dc:language, dc:subject)
- [ ] **AUDIT-04**: System validates heading hierarchy in Tagged PDF structure (H1→H2→H3, no skipping)
- [ ] **AUDIT-05**: System validates table tags in Tagged PDF structure (Table/TR/TH/TD)
- [ ] **AUDIT-06**: System checks font embedding and CJK CMap completeness
- [ ] **AUDIT-07**: System verifies text extractability (text layer is present and selectable)
- [ ] **AUDIT-08**: System checks file size and flags PDFs over 5MB
- [ ] **AUDIT-09**: System detects password-protected PDFs and flags them
- [ ] **AUDIT-10**: System validates filename against SEO naming convention (lowercase, hyphens, keyword-type-year pattern)
- [ ] **AUDIT-11**: System outputs audit results as CSV report and HTML dashboard with PASS/FAIL/WARNING per check per file

### Metadata

- [ ] **META-01**: System reads metadata config from a CSV file (supports UTF-8 BOM output from Excel)
- [ ] **META-02**: System batch-writes PDF Info Dictionary fields (Title, Author, Subject, Keywords, CreationDate, ModDate) to all PDFs in config
- [ ] **META-03**: System batch-writes XMP metadata (dc:title, dc:description, dc:subject, dc:language, dc:creator) to all PDFs in config
- [ ] **META-04**: After writing, system re-reads metadata and verifies values match config
- [ ] **META-05**: System automatically backs up original PDF before any write operation

### Footer

- [ ] **FOOT-01**: System embeds company PNG image (20211217-德記-報價單_FA.png) at the bottom of every page
- [ ] **FOOT-02**: System detects the lowest text position on each page and positions footer to avoid overlap
- [ ] **FOOT-03**: System adds transparent text overlay on top of the footer image, matching image text positions, so all text is selectable and copyable
- [ ] **FOOT-04**: System adds clickable hyperlink over website URL area pointing to https://www.dgs.com.tw/?utm_source=pdf&utm_medium=footer&utm_campaign=pdf-footer
- [ ] **FOOT-05**: System adds clickable mailto hyperlink over email area (doggerco@ms42.hinet.net)
- [ ] **FOOT-06**: System adds clickable tel hyperlink over phone area (tel:+886226841142)
- [ ] **FOOT-07**: System marks the footer layer as an Artifact in Tagged PDF structure tree (prevents footer text from polluting search engine and RAG text extraction)

### Publish

- [ ] **PUB-01**: System generates sitemap-pdf.xml containing all processed PDF URLs with lastmod, changefreq, and priority elements
- [ ] **PUB-02**: System validates that robots.txt does not block PDF paths
- [ ] **PUB-03**: System generates web server configuration snippet (Content-Type, Content-Disposition, Cache-Control, X-Robots-Tag headers + 301 redirect rules)
- [ ] **PUB-04**: System submits PDF URLs to Google Search Console API for indexing

### AI Content

- [ ] **AI-01**: System extracts full text from each PDF using PyMuPDF for use in AI analysis
- [ ] **AI-02**: System calls Claude Sonnet to generate keyword candidates per PDF (long-tail terms + industry/application context terms), supporting Traditional Chinese (zh-TW)
- [ ] **AI-03**: System calls Claude Sonnet to generate landing page draft per PDF (page title, meta description, executive summary 200-300 words, FAQ section, Schema.org JSON-LD for TechArticle + FAQPage, Open Graph tags)
- [ ] **AI-04**: System tracks token usage per API call and logs cumulative cost
- [ ] **AI-05**: System outputs AI-generated drafts as structured review files with PENDING/APPROVED markers; pipeline pauses for human review before publishing

---

## v2 Requirements

### Filename

- **FILE-01**: System renames PDF files to SEO-friendly format ([category]-[topic]-[type]-[year].pdf)
- **FILE-02**: System generates rename preview table (old name → new name) before executing
- **FILE-03**: System outputs URL redirect mapping (old path → new path) after renaming

### Compression

- **COMP-01**: System compresses PDFs over 5MB using Ghostscript
- **COMP-02**: System validates text extractability is preserved after compression
- **COMP-03**: System logs file size before and after compression

### RAG Quality

- **RAG-01**: System splits PDF into chunks using multiple strategies (by chapter, by word count, recursive)
- **RAG-02**: System uses Claude Sonnet to score each chunk for self-sufficiency (1-5) and context completeness
- **RAG-03**: System outputs RAG quality report with improvement suggestions per document

---

## Out of Scope

| Feature | Reason |
|---------|--------|
| PDF body text modification | Only final PDFs available — no source files (Word/InDesign). Modifying body text in existing PDFs corrupts layout. |
| GUI / web dashboard | CLI tool only — adding a UI layer is out of scope for this milestone |
| OCR for scanned PDFs | Only native text PDFs are in scope; scanned PDFs require separate OCR pipeline |
| Real-time file watcher | Batch mode only — no continuous monitoring |
| Landing page hosting/deployment | Tool generates HTML files only; deployment to web server is out of scope |
| Multi-language UI | Tool output is English CLI; document content is zh-TW |
| External backlink automation | Requires human relationship-building; cannot be automated |

---

## Traceability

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

**Coverage:**
- v1 requirements: 27 total
- Mapped to phases: 27
- Unmapped: 0 ✓

---
*Requirements defined: 2026-03-04*
*Last updated: 2026-03-04 after initial definition*
