# Project State

**Last updated:** 2026-03-04
**Current phase:** Not started

---

## Project Reference

See: `.planning/PROJECT.md` (updated 2026-03-04)

**Core value:** Every PDF published by DGS must be discoverable by search engines, citable by LLMs, and properly branded — achieved through a single command that processes all files automatically.

**Current focus:** Ready to start Phase 1 — Audit Engine

**Stack:** Python 3.14, pikepdf 10.3.0, PyMuPDF 1.27.1, click 8.x, rich, anthropic SDK, pandas, lxml, Jinja2, pydantic, google-api-python-client

---

## Phase Status

| Phase | Status | Plans | Progress |
|-------|--------|-------|----------|
| 1 — Audit Engine | Pending | 0/0 | 0% |
| 2 — Metadata Writer | Pending | 0/0 | 0% |
| 3 — Footer Injector | Pending | 0/0 | 0% |
| 4 — Publish Pipeline | Pending | 0/0 | 0% |
| 5 — AI Content Engine | Pending | 0/0 | 0% |

---

## Performance Metrics

| Metric | Value |
|--------|-------|
| Phases complete | 0 / 5 |
| Requirements complete | 0 / 27 |
| Plans executed | 0 |
| Decisions made | 6 (see PROJECT.md) |

---

## Accumulated Context

### Key Decisions (from research)

- **pikepdf writes, PyMuPDF reads/renders** — never mix write operations from both libraries on the same file; mixing risks corruption.
- **Backup before any write** — non-negotiable structural rule; all inputs go to read-only `input/`, all outputs to `output/`, with timestamped backups before every write.
- **`--dry-run` flag is global** — established in Phase 1, honored by all subsequent commands.
- **Draft file format TBD** — YAML vs Markdown frontmatter must be decided before writing any Phase 5 API code; changing format invalidates existing drafts.
- **GSC API endpoint TBD** — use `sitemaps.submit`, not Indexing API (which requires Job Posting / BroadcastEvent schema); confirm before building OAuth.
- **Human review is the only blocking gate** — all other pipeline steps are fully automated; only AI content (Phase 5) requires human approval before rendering.

### Active Todos

- [ ] Decide draft file format (YAML vs Markdown frontmatter) before Phase 5 planning
- [ ] Verify GSC API endpoint scope before Phase 4 planning
- [ ] Test `python-slugify` CJK transliteration quality on actual DGS product names before committing to auto-generated slugs (v2 / FILE-01)

### Known Blockers

- None currently. Phase 1 has no external dependencies.

---

## Open Questions (from research)

1. **pikepdf 10.x XMP API** — Does `pdf.open_metadata()` context manager behavior match training knowledge? Must verify against current pikepdf 10.x docs before implementing META-02/META-03. (Blocks Phase 2 planning.)

2. **PyMuPDF Artifact tagging** — What are the exact flag names and method signatures for marking content as PDF Artifact in PyMuPDF 1.27.x? Training knowledge may be out of date. (Blocks Phase 3 planning.)

3. **Ghostscript CJK font flags** — Do `-dEmbedAllFonts=true -dSubsetFonts=false` reliably preserve CJK CMap tables on actual DGS PDFs? Must test before relying on compression in production. (v2, COMP-01.)

4. **GSC Indexing API scope** — Does `sitemaps.submit` cover the DGS use case, or is a different endpoint needed? Verify before building OAuth flow. (Blocks Phase 4 planning.)

5. **Dynamic bottom-margin accuracy** — Does the per-page bounding box scan correctly identify the lowest content position across the full mix of DGS PDFs? Must test before finalizing footer engine. (Blocks Phase 3 completion.)

6. **AI draft chunking strategy** — For PDFs longer than Claude Sonnet's effective context, should chunking be by chapter heading, by fixed word count, or recursive? Must decide before writing first API call. (Blocks Phase 5 planning.)

---

## Session Continuity

### Last Session

- Date: 2026-03-04
- Work done: Project initialization — PROJECT.md, REQUIREMENTS.md, research, ROADMAP.md, STATE.md created.
- Files written: `.planning/PROJECT.md`, `.planning/REQUIREMENTS.md`, `.planning/config.json`, `.planning/research/SUMMARY.md`, `.planning/ROADMAP.md`, `.planning/STATE.md`
- Stopped at: Roadmap complete, ready for Phase 1 planning.

### Next Session Entry Point

Run: `/gsd:plan-phase 1`

Context to load:
- `.planning/ROADMAP.md` — Phase 1 goal, requirements (AUDIT-01 to AUDIT-11), success criteria
- `.planning/REQUIREMENTS.md` — full requirement text for AUDIT-01 to AUDIT-11
- `.planning/research/SUMMARY.md` — Phase 1 architecture approach, no deeper research needed

Phase 1 has no research flags. Standard patterns only. Ready to plan immediately.

---

*State initialized: 2026-03-04*
