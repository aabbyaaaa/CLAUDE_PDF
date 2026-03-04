# Technology Stack

**Project:** DGS PDF SEO/LLM Optimization Pipeline CLI
**Researched:** 2026-03-04
**Confidence:** HIGH — all versions verified via `pip index versions` against PyPI on research date

---

## Runtime

| Technology | Version | Why |
|------------|---------|-----|
| Python | 3.14.0 | Already installed, project baseline. Both pikepdf and PyMuPDF ship cp314 wheels for win_amd64 — no source compile needed. |

---

## Core PDF Libraries

### Primary: pikepdf 10.3.0

**Role:** Metadata write (PDF Info + XMP), PDF structure manipulation, password removal, lossless save.

**Why pikepdf over alternatives:**
- Only library that exposes a clean, type-safe Python API for both PDF Info dictionary AND XMP metadata in a single consistent object model.
- XMP is stored as a raw XML stream inside pikepdf; lxml (also in the stack) can construct compliant XMP packets directly.
- Lossless save by default — pikepdf does not re-render pages, so text extractability is never damaged during metadata writes.
- QPDF backend (C++) is the reference implementation used by PDF/A validators; it correctly handles Tagged PDF structure trees without corrupting them.
- Version 10.x ships a Python 3.14 cp314 win_amd64 wheel (verified: `pikepdf-10.3.0-cp314-cp314-win_amd64.whl`).

**What NOT to do with pikepdf:** Do not use it for text extraction or page rendering — it reads raw PDF objects, not rendered text. Use PyMuPDF for text work.

### Primary: PyMuPDF 1.27.1

**Role:** Text extraction, audit checks (font embedding, CMap, structure tree inspection, table tag validation, Artifact marking), footer overlay rendering.

**Why PyMuPDF over alternatives:**
- MuPDF engine has the best CJK (Traditional Chinese) text extraction accuracy of any open-source PDF library. pdfplumber and pypdf both struggle with complex CJK CMap tables.
- The only Python library that can both read Tagged PDF structure trees (for audit checks: H1/H2/H3 hierarchy, Table/TR/TH/TD, Artifact markers) AND draw vector graphics and images on pages in a single API.
- Foot overlay with PNG image + transparent text + clickable hyperlinks: `page.insert_image()` + `page.insert_text()` + `page.insert_link()` is the correct API. Verified in PyMuPDF docs.
- `abi3` wheel (`cp310-abi3-win_amd64`) works with Python 3.14 — confirmed download of `pymupdf-1.27.1-cp310-abi3-win_amd64.whl`.
- Significantly faster than pdfplumber for batch processing of 20-100 files.

**Import name:** `import fitz` (PyMuPDF uses the fitz module name internally — this is not a different library).

**Licensing note:** PyMuPDF is dual-licensed AGPL-3.0 / commercial. For a private internal CLI tool this is acceptable. If distributing externally, a commercial license is needed.

### When to Use Which

| Task | Library |
|------|---------|
| Read PDF Info metadata | pikepdf |
| Write PDF Info metadata | pikepdf |
| Read/write XMP metadata | pikepdf + lxml |
| Extract text | PyMuPDF |
| Audit structure tree (Tagged PDF) | PyMuPDF |
| Check font embedding | PyMuPDF |
| Add footer overlay (image + text + links) | PyMuPDF |
| Remove password | pikepdf |
| Save with lossless rewrite | pikepdf |
| Compress image streams | pikepdf (lossless) OR Ghostscript (lossy) |

---

## PDF Compression

### Ghostscript (external binary) — for lossy image compression to reach < 5MB

**Why Ghostscript is required:**
- pikepdf can recompress losslessly and remove unused objects, but it cannot re-encode JPEG images at lower quality. For PDFs with high-DPI embedded images, only Ghostscript achieves the 5MB target reliably.
- The Python `ghostscript` package (0.8.1 on PyPI) is a thin ctypes wrapper — use `subprocess` to call `gswin64c.exe` directly instead. The wrapper has poor error handling and limited cross-platform support.

**Ghostscript is NOT in PATH on this machine.** This is a setup dependency. Options:
1. Install Ghostscript 10.x from https://www.ghostscript.com/releases/ and add to PATH.
2. Use chocolatey: `choco install ghostscript`
3. Ship a portable Ghostscript binary with the project.

**Recommended subprocess call:**
```python
import subprocess

def compress_pdf_ghostscript(input_path: Path, output_path: Path, dpi: int = 150) -> None:
    cmd = [
        "gswin64c",
        "-sDEVICE=pdfwrite",
        "-dCompatibilityLevel=1.7",
        "-dPDFSETTINGS=/ebook",
        f"-r{dpi}",
        "-dNOPAUSE",
        "-dBATCH",
        "-dQUIET",
        f"-sOutputFile={output_path}",
        str(input_path),
    ]
    result = subprocess.run(cmd, capture_output=True, text=True, timeout=120)
    if result.returncode != 0:
        raise RuntimeError(f"Ghostscript failed: {result.stderr}")
```

**Fallback without Ghostscript:** pikepdf's `linearize=True` + `compress_streams=True` on save removes unused objects and recompresses streams. Use this as Phase 1 compression before calling Ghostscript, and as the sole tool for PDFs already under 5MB.

---

## CLI Framework

### click 8.3.1

**Why click over typer:**
- Project spec already states click. Both are valid.
- click is more mature, has stable API (8.x has been stable for 3+ years), excellent Windows terminal support.
- typer (0.24.1) wraps click anyway and adds type annotation-driven CLI generation — it is a convenience layer, not a different tool. For a pipeline with complex nested commands and groups, raw click gives finer control over help formatting and error handling.
- click integrates naturally with Rich for progress bars.

**Rich 14.3.3** — add for progress display and audit report tables in terminal. click alone has no progress bar; Rich's `Progress` context manager fills this gap cleanly.

---

## AI Integration

### anthropic SDK 0.84.0

**Why:** Official Python SDK for Claude API. Already specified in project context.

**Model selection:**
- `claude-sonnet-4-6` for: keyword extraction, landing page draft generation, FAQ generation, content summarization. Matches project spec.
- Do NOT use `claude-opus-4-6` for batch operations — cost is prohibitive for 20-100 PDFs with multiple LLM passes each.
- Do NOT use Haiku for landing page drafts — output quality for long-form structured HTML (Schema.org, FAQ, meta descriptions) is noticeably lower.

**Key SDK patterns for this project:**
```python
import anthropic

client = anthropic.Anthropic(timeout=30.0)  # mandatory per Abby's rules

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    messages=[{"role": "user", "content": prompt}],
)
# Always track usage
usage = response.usage  # input_tokens, output_tokens
```

**Streaming:** Use streaming for long landing page generation to avoid timeout. Use non-streaming for short keyword extraction tasks.

---

## Data I/O

### pandas 3.0.1

**Role:** Read metadata_config.csv, write audit report CSVs, join results across files.

**Why pandas over csv module:** The CSV config will have complex multi-value fields (keywords comma-separated within a cell) requiring normalization. pandas handles encoding edge cases (UTF-8 BOM from Excel exports, Traditional Chinese in cells) reliably via `encoding_errors='replace'`.

**Note:** Pandas 3.0 dropped some deprecated APIs from 2.x. Pin to `>=2.2.0` minimum to avoid breaking changes from 1.x era code examples online.

### openpyxl 3.1.5

**Role:** Optional — if stakeholders provide metadata config as .xlsx instead of CSV.

**Install only if needed.** It is a pandas optional dependency, not a direct import.

### lxml 6.0.2

**Role:** XMP metadata XML construction and parsing.

**Why lxml over stdlib xml.etree:** XMP packets must be valid XML with correct namespace declarations (`dc:`, `xmp:`, `pdf:`, `x:`). lxml's ElementMaker API produces namespace-clean XML without the manual prefix wrestling that stdlib xml.etree requires. pikepdf exposes the raw XMP bytes as a string — parse with lxml, modify nodes, serialize back.

---

## Filename Normalization

### python-slugify 8.0.4

**Role:** Convert Chinese/mixed filenames to SEO-friendly ASCII slugs.

**Why:** python-slugify uses `text-unidecode` under the hood to transliterate CJK characters to ASCII pinyin/romanization, then normalizes to lowercase-hyphen format. This is exactly the `[category]-[topic]-[type]-[year].pdf` naming pattern required.

**Caveat:** Transliteration of Traditional Chinese is Mandarin pinyin, not Cantonese or Hokkien romanization. For DGS product names that are proper nouns, the slug should be manually overridden in the CSV config rather than auto-generated. Build the rename preview table first (as the existing plan specifies) before applying.

**Alternative if transliteration is unwanted:** Set `allow_unicode=False` and use the English portion of filenames only, with the CSV config providing the canonical English name per file.

---

## XML / Sitemap Generation

### lxml 6.0.2 (same as above)

**Role:** Generate sitemap-pdf.xml with proper namespace declarations.

**Why lxml over stdlib:** The PDF sitemap requires correct XML declaration, UTF-8 encoding header, and potentially `image:` namespace extensions. lxml's `etree.tostring(xml_tree, pretty_print=True, xml_declaration=True, encoding='UTF-8')` handles all of this in one call.

---

## HTML Generation

### Jinja2 3.1.6

**Role:** Landing page HTML generation from Claude API output + metadata.

**Why Jinja2 over f-strings:** Landing pages contain Schema.org JSON-LD blocks, conditional FAQ sections, Open Graph tags, and repeated structured sections. Jinja2 templates make these maintainable and testable independently of the Python logic. f-strings at this complexity become unreadable.

**Template location:** `src/templates/landing_page.html.j2` — a single base template with blocks for: meta tags, JSON-LD, hero section, PDF summary, FAQ section, download CTA.

---

## Google Search Console Integration

### google-api-python-client 2.191.0
### google-auth 2.48.0
### google-auth-oauthlib 1.3.0

**Role:** Submit PDF URLs to Google Search Console for indexing via the URL Inspection API.

**Why these three together:** This is the standard Google API Python client stack. `google-auth` handles service account credentials (recommended for automation), `google-auth-oauthlib` handles OAuth2 user flow (for initial setup), and `google-api-python-client` wraps the REST API calls.

**API endpoint:** `searchconsole.urlTestingTools.mobileFriendlyTest` is NOT what we want. The correct endpoint is `searchconsole.sitemaps.submit` for sitemap submission and `indexing.urlNotifications.publish` for individual URL indexing requests.

**Note:** The Indexing API officially supports only Job Posting and BroadcastEvent schema types. For general PDFs, use sitemap submission + URL Inspection API inspection triggers rather than the Indexing API directly. This is a known limitation — document it.

---

## Configuration and Environment

### python-dotenv 1.2.2

**Role:** Load `ANTHROPIC_API_KEY`, `GOOGLE_SERVICE_ACCOUNT_JSON`, etc. from `.env`.

### pydantic 2.12.5

**Role:** Validate the metadata CSV config rows as typed models before processing. Catches missing required fields (title, language, keywords) before the batch run starts — fail-fast validation.

**Config model example:**
```python
from pydantic import BaseModel, Field

class PDFMetadata(BaseModel):
    filename: str
    title: str = Field(min_length=10, max_length=70)
    subject: str
    keywords: str
    author: str = "Dogger Instruments"
    language: str = "zh-TW"
    version: str
    url: str
```

---

## Full Recommended Stack

### requirements.txt

```
# PDF core
pikepdf==10.3.0
pymupdf==1.27.1

# CLI and terminal
click==8.3.1
rich==14.3.3

# AI
anthropic==0.84.0

# Data
pandas==3.0.1
openpyxl==3.1.5
lxml==6.0.2

# Filename
python-slugify==8.0.4

# HTML generation
jinja2==3.1.6

# Google APIs
google-api-python-client==2.191.0
google-auth==2.48.0
google-auth-oauthlib==1.3.0

# Config
python-dotenv==1.2.2
pydantic==2.12.5

# HTTP (used by anthropic SDK, not direct use)
httpx==0.28.1
```

### External system dependencies

| Dependency | Version | Install | Required for |
|------------|---------|---------|-------------|
| Ghostscript | 10.x | `choco install ghostscript` | PDF compression to <5MB |
| Python | 3.14.0 | Already present | Runtime |

---

## Alternatives Considered and Rejected

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Metadata write | pikepdf | pypdf | pypdf XMP support is limited; cannot write arbitrary XMP namespaces cleanly |
| Metadata write | pikepdf | PyMuPDF | PyMuPDF cannot write PDF Info dict or XMP without going through pikepdf or raw stream manipulation |
| Text extraction | PyMuPDF | pdfplumber | pdfplumber is excellent for table extraction but inferior for CJK text and Tagged PDF structure tree traversal |
| Text extraction | PyMuPDF | pypdf | pypdf text extraction is basic; no CJK CMap handling, no structure tree access |
| Text extraction | PyMuPDF | pdfminer.six | Older architecture, slower, actively in maintenance mode |
| CLI | click | typer | typer wraps click; no net gain for this project; adds a dependency for marginal DX benefit |
| CLI | click | argparse | argparse produces inferior help formatting; no built-in group commands |
| Compression | Ghostscript | pikepdf alone | pikepdf cannot re-encode JPEG images at lower DPI; cannot reach 5MB target for image-heavy PDFs |
| Compression | Ghostscript | img2pdf + PIL | Cannot recompress existing PDFs; only creates PDFs from images |
| HTML templates | Jinja2 | string templates | Not maintainable at landing page complexity; no auto-escaping (XSS risk in output HTML) |
| XML/XMP | lxml | stdlib xml.etree | Namespace handling is fragile in stdlib for multi-namespace XMP documents |
| Config validation | pydantic | dataclasses | dataclasses have no built-in field validation; a missing `title` field would fail mid-batch instead of at load time |

---

## Installation

```bash
# Create virtual environment
python -m venv .venv
.venv/Scripts/activate  # Windows

# Install dependencies
pip install pikepdf==10.3.0 pymupdf==1.27.1 click==8.3.1 rich==14.3.3
pip install anthropic==0.84.0
pip install pandas==3.0.1 openpyxl==3.1.5 lxml==6.0.2
pip install python-slugify==8.0.4 jinja2==3.1.6
pip install google-api-python-client==2.191.0 google-auth==2.48.0 google-auth-oauthlib==1.3.0
pip install python-dotenv==1.2.2 pydantic==2.12.5

# External: Ghostscript (required for compression)
# Run as Administrator:
choco install ghostscript
# Or download from: https://www.ghostscript.com/releases/
```

---

## Confidence Assessment

| Library | Confidence | Basis |
|---------|------------|-------|
| pikepdf 10.3.0 | HIGH | PyPI version confirmed via `pip index versions`, cp314 win_amd64 wheel download verified |
| PyMuPDF 1.27.1 | HIGH | PyPI version confirmed, abi3 wheel download verified for Python 3.14 |
| click 8.3.1 | HIGH | PyPI confirmed |
| anthropic 0.84.0 | HIGH | PyPI confirmed |
| pandas 3.0.1 | HIGH | PyPI confirmed |
| lxml 6.0.2 | HIGH | PyPI confirmed |
| Ghostscript for compression | HIGH | Standard tool; subprocess approach avoids the unmaintained Python wrapper |
| Google Search Console via Indexing API | MEDIUM | Known limitation: Indexing API officially supports only Job Posting / BroadcastEvent schemas; sitemap submission is the safe fallback. Needs validation against actual GSC account permissions. |
| python-slugify CJK transliteration quality | MEDIUM | Works for Mandarin pinyin; quality for proper nouns (DGS product names) requires manual override in CSV |

---

## Sources

- PyPI version data: verified via `pip index versions [package]` on 2026-03-04
- pikepdf wheel compatibility: `pip download pikepdf --python-version 3.14 --platform win_amd64` — successful
- PyMuPDF wheel compatibility: `pip download pymupdf --python-version 3.14 --platform win_amd64` — successful (abi3 wheel)
- Project context: `.../pdf-seo-llm-optimization-plan.html` — existing automation design document
- Google Search Console Indexing API scope limitation: official Google documentation (known constraint, MEDIUM confidence as it may have changed)
