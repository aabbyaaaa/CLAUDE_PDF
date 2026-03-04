# Architecture Patterns: PDF SEO & LLM Optimization Pipeline

**Domain:** Python CLI batch PDF processing tool
**Researched:** 2026-03-04
**Confidence:** HIGH (verified against installed environment; click 8.3.0, pypdf 6.7.3, anthropic 0.76.0 confirmed present)

---

## Recommended Architecture

A **layered plugin-style CLI** built on click command groups. Each of the 8 modules is an independent click command registered under one top-level group. A shared `Pipeline` context object flows through all commands when the full pipeline is invoked.

The architecture separates four concerns:

1. **CLI layer** — click commands, options, help text, exit codes
2. **Engine layer** — stateless processing functions (audit, compress, rename, etc.)
3. **IO layer** — file discovery, CSV read/write, HTML/XML output
4. **AI layer** — Claude API calls, prompt templates, token tracking

This separation makes each module testable in isolation without invoking the CLI or the Claude API.

---

## System Overview

```
pdf_optimizer.py          <- Single entry point
    |
    +-- cli/
    |   +-- main.py       <- @click.group(), register all sub-commands
    |   +-- audit.py      <- click command: pdf_optimizer audit
    |   +-- metadata.py   <- click command: pdf_optimizer metadata
    |   +-- rename.py     <- click command: pdf_optimizer rename
    |   +-- compress.py   <- click command: pdf_optimizer compress
    |   +-- footer.py     <- click command: pdf_optimizer footer
    |   +-- sitemap.py    <- click command: pdf_optimizer sitemap
    |   +-- ai_content.py <- click command: pdf_optimizer ai-content
    |   +-- landing.py    <- click command: pdf_optimizer landing
    |
    +-- engines/
    |   +-- audit_engine.py      <- 40+ compliance check functions
    |   +-- metadata_engine.py   <- Info dict + XMP write via pikepdf
    |   +-- rename_engine.py     <- slug generation, collision detection
    |   +-- compress_engine.py   <- Ghostscript subprocess wrapper
    |   +-- footer_engine.py     <- pypdf overlay, annotation injection
    |   +-- sitemap_engine.py    <- XML generation, robots.txt check
    |   +-- ai_engine.py         <- Claude API, prompt dispatch, token tracking
    |   +-- landing_engine.py    <- Jinja2 template render
    |
    +-- io/
    |   +-- file_discovery.py    <- glob PDFs from input dir
    |   +-- csv_reader.py        <- CSV config parsing + validation
    |   +-- csv_writer.py        <- CSV report output
    |   +-- html_writer.py       <- HTML audit report
    |
    +-- models/
    |   +-- pdf_record.py        <- Pydantic model: per-PDF state
    |   +-- audit_result.py      <- Pydantic model: check result
    |   +-- ai_output.py         <- Pydantic model: AI-generated content
    |
    +-- config.py                <- Load env vars, constants, Ghostscript path
    +-- pipeline.py              <- Full-run orchestration (C-class auto, B-class draft)
```

---

## Component Boundaries

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| `cli/main.py` | Register all commands under one group, handle global flags (`--input-dir`, `--verbose`, `--dry-run`) | All `cli/*.py` commands |
| `cli/audit.py` | Parse CLI args, call `audit_engine`, call `csv_writer`/`html_writer` | `engines/audit_engine`, `io/` |
| `cli/metadata.py` | Read CSV config, call `metadata_engine` per PDF | `io/csv_reader`, `engines/metadata_engine` |
| `cli/rename.py` | Call `rename_engine`, emit redirect mapping CSV | `engines/rename_engine`, `io/csv_writer` |
| `cli/compress.py` | Call `compress_engine`, verify output size | `engines/compress_engine` |
| `cli/footer.py` | Call `footer_engine` with company PNG path | `engines/footer_engine` |
| `cli/sitemap.py` | Call `sitemap_engine`, verify robots.txt | `engines/sitemap_engine` |
| `cli/ai_content.py` | Extract PDF text, call `ai_engine`, write draft outputs | `engines/ai_engine`, `io/` |
| `cli/landing.py` | Read AI drafts or reviewed content, render Jinja2 templates | `engines/landing_engine`, `io/` |
| `pipeline.py` | Run all engines in dependency order; split C-class auto vs B-class draft | All engines, all CLI commands |
| `models/pdf_record.py` | Per-PDF state: path, metadata, audit results, rename mapping, AI outputs | All engines (passed by reference) |
| `config.py` | Load `.env`, validate required vars, expose typed constants | All engines, all CLI commands |

---

## Data Flow

### Per-PDF Processing Flow

```
[Input directory]
     |
     v
file_discovery.py
  glob("**/*.pdf")
  -> List[Path]
     |
     v
[For each PDF: create PdfRecord(path)]
     |
     +-------> audit_engine
     |            runs 40+ checks
     |            -> AuditResult (pass/fail per check)
     |            -> CSV + HTML report
     |
     +-------> metadata_engine (reads per-PDF CSV row)
     |            writes Info dict via pikepdf
     |            writes XMP stream via pikepdf
     |            -> modified PDF (in-place or to output dir)
     |
     +-------> rename_engine
     |            slug(title + product code)
     |            collision detection
     |            -> new filename, redirect mapping CSV row
     |
     +-------> compress_engine
     |            Ghostscript subprocess
     |            verify < 5MB
     |            -> compressed PDF
     |
     +-------> footer_engine
     |            detect bottom_margin
     |            stamp PNG image layer
     |            add invisible text layer (copyable)
     |            add hyperlink annotation objects
     |            mark as Artifact in tag tree
     |            -> footed PDF
     |
     +-------> ai_engine
     |            extract text (pypdf reader)
     |            build prompt (sanitize)
     |            Claude API call (Sonnet, 30s timeout)
     |            track tokens
     |            -> AiOutput (summary, FAQ, keywords, landing draft)
     |
     +-------> landing_engine
     |            render Jinja2 template
     |            inject Schema.org JSON-LD
     |            inject OG tags
     |            -> HTML file per PDF
     |
     v
[Output directory]
  modified PDFs, CSV reports, HTML report,
  redirect-map.csv, sitemap-pdf.xml, landing pages
```

### Pipeline Orchestration (C vs B Class)

```
pipeline run [--input-dir] [--output-dir] [--config]
     |
     +-- C-class (fully automated, no review):
     |   audit -> metadata -> rename -> compress -> footer -> sitemap
     |   All errors logged but do not block subsequent steps
     |
     +-- B-class (AI generates, human reviews):
         ai-content (generates drafts to /drafts/)
              |
              v
         [Human reviews /drafts/ YAML/JSON files]
              |
              v
         landing (renders reviewed content to /landing/)
```

---

## Component Build Order

Dependencies define the order. Build lower-dependency components first.

### Phase 1: Foundation (no dependencies)

Build these first — everything else depends on them.

1. **`config.py`** — env var loading, path constants, Ghostscript binary detection
2. **`models/pdf_record.py`** — PdfRecord Pydantic model; the shared state object
3. **`models/audit_result.py`** — AuditResult, AuditCheck models
4. **`io/file_discovery.py`** — glob PDFs, filter by extension
5. **`io/csv_reader.py`** — parse metadata config CSV, validate columns
6. **`io/csv_writer.py`** — write results CSV (audit, redirect map)
7. **`cli/main.py`** — click group, global options, entry point wiring

### Phase 2: Audit Engine (highest value, no external tool dependencies)

The audit engine only needs pypdf (already installed). Build first — proves the architecture and produces immediate value.

8. **`engines/audit_engine.py`** — 40+ check functions; pure functions, no side effects
9. **`io/html_writer.py`** — HTML report template (Jinja2 or f-string)
10. **`cli/audit.py`** — wire audit command: discover -> audit -> report

### Phase 3: Metadata Engine (pikepdf dependency)

11. **`engines/metadata_engine.py`** — Info dict write + XMP write via pikepdf
12. **`cli/metadata.py`** — wire metadata command

Note: pikepdf is NOT installed. Must be installed before building this phase. See STACK.md for pikepdf vs pypdf tradeoff for XMP writing.

### Phase 4: Rename Engine (no extra dependencies)

13. **`engines/rename_engine.py`** — slug generation (python-slugify or manual), collision handling
14. **`cli/rename.py`** — wire rename command, emit redirect-map.csv

### Phase 5: Compress Engine (Ghostscript subprocess dependency)

15. **`engines/compress_engine.py`** — subprocess wrapper for `gs`, size verification
16. **`cli/compress.py`** — wire compress command

Note: Ghostscript must be installed on the system. Windows path is typically `C:\Program Files\gs\gs*\bin\gswin64c.exe`. Must be detected at startup in `config.py`.

### Phase 6: Footer Engine (pypdf + Pillow, both installed)

17. **`engines/footer_engine.py`** — image stamp, invisible text layer, hyperlink annotations, Artifact tagging
18. **`cli/footer.py`** — wire footer command

This is the most complex engine. It requires:
- Dynamic bottom_margin detection per PDF
- PNG overlay at exact coordinates
- Transparent text positioned identically to PNG visuals
- Three annotation types: URI (website), mailto (email), tel (phone)
- Tagged PDF Artifact marking (for accessibility compliance)

### Phase 7: Sitemap Engine (lxml installed)

19. **`engines/sitemap_engine.py`** — XML generation with lastmod/changefreq/priority, robots.txt check
20. **`cli/sitemap.py`** — wire sitemap command

### Phase 8: AI Content Engine (anthropic installed)

21. **`engines/ai_engine.py`** — Claude API dispatch, prompt templates, token tracking, 30s timeout
22. **`models/ai_output.py`** — AiOutput Pydantic model (summary, FAQ, keywords, draft)
23. **`cli/ai_content.py`** — extract text, call AI, write drafts to `/drafts/`

### Phase 9: Landing Page Engine (Jinja2 installed)

24. **`engines/landing_engine.py`** — render HTML from templates, Schema.org JSON-LD, OG tags
25. **`cli/landing.py`** — read reviewed drafts, render HTML

### Phase 10: Pipeline Orchestrator

26. **`pipeline.py`** — full-run orchestration, C-class auto, B-class draft split
27. **`cli/pipeline_cmd.py`** (optional) — expose as `pdf_optimizer run-all`

---

## Patterns to Follow

### Pattern 1: PdfRecord as Shared State

Each PDF gets one `PdfRecord` that accumulates results as it passes through engines. Engines receive a `PdfRecord` and return a mutated copy (immutable update pattern).

```python
# models/pdf_record.py
from pathlib import Path
from pydantic import BaseModel
from typing import Optional

class PdfRecord(BaseModel):
    model_config = {"frozen": False}

    source_path: Path
    output_path: Optional[Path] = None
    new_filename: Optional[str] = None
    audit_passed: Optional[bool] = None
    audit_results: list = []
    metadata_written: bool = False
    compressed_size_bytes: Optional[int] = None
    footer_applied: bool = False
    ai_output: Optional[dict] = None
    landing_page_path: Optional[Path] = None
    errors: list[str] = []
```

**Why:** Avoids passing a dozen arguments through every function. Makes pipeline state inspectable and serializable. Pydantic validates types at assignment.

### Pattern 2: Engine Functions Are Pure (Side-Effect Free)

Each engine function takes inputs, returns outputs, does not touch disk unless explicitly writing to an output path parameter. The CLI layer handles all file writes.

```python
# engines/audit_engine.py
def run_audit(pdf_path: Path, checks: list[str]) -> list[AuditResult]:
    # reads pdf_path, returns results
    # does NOT write any files
    ...

# cli/audit.py
def audit_command(input_dir, output_dir, format):
    records = discover_pdfs(input_dir)
    for record in records:
        results = run_audit(record.source_path, ALL_CHECKS)
        record.audit_results = results
    write_csv_report(records, output_dir / "audit-report.csv")
    write_html_report(records, output_dir / "audit-report.html")
```

**Why:** Engines become unit-testable without filesystem setup. CLI layer owns the side effects.

### Pattern 3: Click Pass-Through Context for Global Options

Use `@click.pass_context` and `ctx.ensure_object(dict)` to pass global flags (input dir, output dir, dry-run, verbose) to all subcommands without repeating them.

```python
# cli/main.py
@click.group()
@click.option("--input-dir", type=click.Path(exists=True), required=True)
@click.option("--output-dir", type=click.Path(), default="output")
@click.option("--dry-run", is_flag=True, default=False)
@click.pass_context
def cli(ctx, input_dir, output_dir, dry_run):
    ctx.ensure_object(dict)
    ctx.obj["input_dir"] = Path(input_dir)
    ctx.obj["output_dir"] = Path(output_dir)
    ctx.obj["dry_run"] = dry_run
```

**Why:** Avoids repeating `--input-dir` on every subcommand. Consistent behavior across the CLI.

### Pattern 4: Subprocess Wrapper with Timeout and Error Capture

Ghostscript is invoked via subprocess. Wrap it in a function that captures stdout/stderr, enforces timeout, and raises a typed exception on failure.

```python
# engines/compress_engine.py
import subprocess
from pathlib import Path

def compress_pdf(input_path: Path, output_path: Path, target_dpi: int = 150) -> int:
    gs_cmd = [
        _find_ghostscript_binary(),
        "-sDEVICE=pdfwrite",
        "-dCompatibilityLevel=1.4",
        f"-dPDFSETTINGS=/ebook",
        "-dNOPAUSE", "-dBATCH", "-dQUIET",
        f"-sOutputFile={output_path}",
        str(input_path),
    ]
    result = subprocess.run(gs_cmd, capture_output=True, text=True, timeout=120)
    if result.returncode != 0:
        raise CompressError(f"Ghostscript failed: {result.stderr}")
    return output_path.stat().st_size
```

**Why:** Ghostscript has no Python bindings. subprocess is the only option. Timeout prevents hanging on corrupt PDFs. Captured stderr makes debugging feasible.

### Pattern 5: Token-Tracked Claude API Calls

Every Claude API call logs token usage. Never call the Claude API without tracking.

```python
# engines/ai_engine.py
import anthropic
from dataclasses import dataclass

client = anthropic.Anthropic()

@dataclass
class AiCallResult:
    content: str
    input_tokens: int
    output_tokens: int

def call_claude(prompt: str, system: str, model: str = "claude-sonnet-4-6") -> AiCallResult:
    response = client.messages.create(
        model=model,
        max_tokens=4096,
        system=system,
        messages=[{"role": "user", "content": prompt}],
        timeout=30,
    )
    return AiCallResult(
        content=response.content[0].text,
        input_tokens=response.usage.input_tokens,
        output_tokens=response.usage.output_tokens,
    )
```

**Why:** Niche domain (scientific instruments) + repetitive tasks = non-trivial token costs over 100 PDFs. Must track per-run totals.

### Pattern 6: Rich for CLI Progress Reporting

Use `rich` (already installed, v13.7.1) for progress bars and status tables during batch operations. Do not use bare `print()` in engine code.

```python
# cli/audit.py
from rich.progress import Progress
from rich.console import Console

console = Console()

with Progress() as progress:
    task = progress.add_task("Auditing PDFs...", total=len(records))
    for record in records:
        results = run_audit(record.source_path, ALL_CHECKS)
        record.audit_results = results
        progress.advance(task)
```

**Why:** Batch processing 100 PDFs with no progress output is a bad UX. Rich is already installed and provides professional output with no additional dependency.

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Monolithic Script

**What:** All 8 modules in one `pdf_optimizer.py` file with sequential top-level code.
**Why bad:** Untestable. A crash in footer injection kills the whole run. Cannot run individual modules in isolation. Grows to 3,000+ lines within two phases.
**Instead:** One file per engine, one file per CLI command, one entry point that imports and registers them.

### Anti-Pattern 2: Modifying Input PDFs In-Place

**What:** Opening the source PDF and writing changes back to the same path.
**Why bad:** A failed midway write corrupts the original. No rollback possible. Multiple passes (metadata then footer) require re-reading the already-modified file, creating version confusion.
**Instead:** Always write to a separate output path. Use a staging directory (`output/staged/`) for intermediate files. Copy to final output only on full success.

### Anti-Pattern 3: Chaining pikepdf + pypdf on the Same File

**What:** Writing metadata with pikepdf, then immediately reading the result with pypdf for footer injection.
**Why bad:** The file handle may not be fully flushed. Different libraries have different views of the PDF object tree. Subtle corruption is possible.
**Instead:** Complete one library's operation, close the file, then open with the next library. Or commit to one library per operation type and pass output paths explicitly.

### Anti-Pattern 4: Raw User Input in AI Prompts

**What:** Directly interpolating PDF text into Claude prompts without sanitization.
**Why bad:** PDF text can contain control characters, injection attempts, or excessively long content that blows the context window or produces unpredictable behavior.
**Instead:** Sanitize extracted text before interpolation: strip control characters, truncate to a max length (e.g., 8,000 tokens), validate encoding.

```python
def sanitize_pdf_text(raw_text: str, max_chars: int = 32_000) -> str:
    cleaned = "".join(ch for ch in raw_text if ch.isprintable() or ch in "\n\t")
    return cleaned[:max_chars]
```

### Anti-Pattern 5: Blocking the Whole Pipeline on Any Single Failure

**What:** Raising an unhandled exception if one PDF fails, stopping all subsequent PDFs.
**Why bad:** A single corrupt PDF stops processing of 99 valid PDFs. The user has to restart the whole run after fixing one file.
**Instead:** Wrap per-PDF processing in try/except, log the error to `PdfRecord.errors`, continue to next PDF. Summarize all failures at the end of the run.

```python
for record in records:
    try:
        result = run_engine(record)
    except Exception as e:
        record.errors.append(str(e))
        console.print(f"[red]SKIP[/red] {record.source_path.name}: {e}")
        continue
```

### Anti-Pattern 6: Hardcoded File Paths and Binary Locations

**What:** `gs_binary = "C:/Program Files/gs/gs10.02.0/bin/gswin64c.exe"` in source code.
**Why bad:** Breaks on any machine with a different Ghostscript version or install location. Breaks on macOS/Linux (`gs` vs `gswin64c`).
**Instead:** Detect at startup via `shutil.which("gs")` or `shutil.which("gswin64c")`, with a fallback to env var `GHOSTSCRIPT_PATH`. Fail fast at startup with a clear error if not found.

### Anti-Pattern 7: Generating Landing Pages Before Human Review of AI Content

**What:** Wiring `ai_content` output directly into `landing` with no intermediate step.
**Why bad:** AI-generated content for niche scientific products requires review. Wrong specifications or hallucinated claims published as HTML are worse than no page at all.
**Instead:** ai_content writes drafts to `/drafts/*.yaml`. Human edits them. `landing` reads from `/drafts/` only. Make this handoff explicit in the CLI (`pdf_optimizer landing --from-drafts`).

---

## Scalability Considerations

This tool processes 20-100 PDFs, so traditional scalability (10K users, distributed systems) is not the concern. The relevant scale dimension is **file count and Claude API cost**.

| Concern | At 20 PDFs | At 100 PDFs | Mitigation |
|---------|------------|-------------|------------|
| Claude API cost | ~$2-5 | ~$10-25 | Cache AI outputs to JSON; skip re-generation if output exists |
| Ghostscript time | <1 min total | ~5-10 min | Accept sequential; parallelism adds complexity without urgency |
| Memory usage | Negligible | Negligible for text; large if all PDFs loaded simultaneously | Stream one PDF at a time, never load all into memory |
| Output disk space | ~200MB | ~1GB compressed | Configurable output dir; document expected disk usage |
| Re-runs after changes | Fast if cached | Fast if cached | Output files act as cache keys; skip if output newer than input |

---

## Key Architectural Decision: pikepdf vs pypdf for PDF Modification

Both are installed or available. They have different roles:

| Operation | Library | Reason |
|-----------|---------|--------|
| Read text content for AI | pypdf (installed) | Sufficient for text extraction; no complex modification needed |
| Write Info metadata dict | pikepdf (must install) | pypdf 6.x has read-only metadata API for encrypted PDFs; pikepdf provides full write access |
| Write XMP metadata stream | pikepdf | pypdf does not expose XMP write API reliably; pikepdf has pikepdf.PdfMetadata context manager |
| Add footer image overlay | pypdf (PageObject merge) or reportlab | pypdf can merge page content streams; reportlab can generate overlay pages |
| Add hyperlink annotations | pypdf (annotation objects) or pikepdf | Both support annotation dict creation; pypdf 6.x added annotation API |
| Compress | Ghostscript (subprocess) | Neither Python library compresses as aggressively as Ghostscript |

**Recommendation:** Use pikepdf as the primary PDF modification library (metadata + XMP + annotations). Use pypdf for text extraction only. Do not mix write operations between the two on the same file.

**Confidence:** MEDIUM — pikepdf's XMP API is verified by its documentation. pypdf 6.7.3's annotation support is verified by the installed version's changelog. Ghostscript subprocess approach is HIGH confidence (standard practice, no Python-native alternative).

---

## Sources

- click 8.3.0 confirmed installed (py -m pip show click)
- pypdf 6.7.3 confirmed installed (py -m pip show pypdf)
- anthropic 0.76.0 confirmed installed (py -m pip show anthropic)
- reportlab 4.4.10 confirmed installed (py -m pip show reportlab)
- rich 13.7.1 confirmed installed (py -m pip show rich)
- pydantic 2.12.3 confirmed installed (py -m pip show pydantic)
- Jinja2 3.1.6 confirmed installed (py -m pip show jinja2)
- lxml 6.0.2 confirmed installed (py -m pip show lxml)
- pikepdf NOT installed — must be added to install requirements
- Ghostscript binary — must be confirmed present on target machine
- PROJECT.md: DGS PDF Optimizer requirements and constraints (read from .planning/PROJECT.md)
- Architecture patterns: derived from click command group documentation conventions (HIGH confidence — well-established click idiom)
- Subprocess timeout pattern: Python stdlib documentation (HIGH confidence)
