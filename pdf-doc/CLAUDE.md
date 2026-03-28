# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Claude Code skill containing a single-file ReportLab-only PDF generator (`scripts/pdf_engine_v4.py`) that produces polished A4 technical documents. The skill definition lives in `SKILL.md` and an example content model in `references/example_content.json`.

## Running the Script

```bash
# Ensure reportlab is installed
python -c "import reportlab" 2>/dev/null || pip install reportlab -q

# From JSON
python scripts/pdf_engine_v4.py content.json -o output.pdf

# From Markdown/text
python scripts/pdf_engine_v4.py guide.md -o guide.pdf

# From stdin
echo '{"title":"Test","blocks":[]}' | python scripts/pdf_engine_v4.py --stdin -o test.pdf
```

There are no tests, linter config, or build system — this is a standalone script.

## Architecture

The script (`pdf_engine_v4.py`, ~2260 lines) is organized into these sections:

1. **Font setup** (lines 100–138): Optional symbol font registration for PDF-safe icons. Falls back to Helvetica glyphs.

2. **Theme constants** (lines 144–283): Colors, callout configs, supported block types, metadata aliases. All visual tuning happens here.

3. **Style system** (lines 290–485): `make_style()` factory + `STYLES` dict. Every text style (title, body, headings, TOC levels, table cells, footnotes) is defined once.

4. **Custom Flowables** (lines 710–912): `Callout`, `CodeBlock`, `BoxDiagram` — three custom ReportLab Flowables that handle their own `wrap()` and `draw()`.

5. **Document template** (lines 920–1000): `PDFDoc(BaseDocTemplate)` — manages page chrome (header/footer lines), PDF metadata, bookmarks, and TOC entry notifications via `afterFlowable`.

6. **Input loading** (lines 1008–1058): Reads from file path, stdin, or paste mode. Auto-detects JSON vs text format.

7. **Plain-text parser** (lines 1066–1734): The largest section. Parses Markdown-lite input into the JSON content model. Handles front matter, metadata lines, headings, fenced code, pipe/TSV tables, callouts, bullet/step lists, box diagram blocks, and paragraph inference.

8. **Content normalization + validation** (lines 1743–1849): `normalize_content()` sets defaults; `validate_content()` enforces required fields and type constraints on every block.

9. **Story builders** (lines 1951–2136): `build_lead()` renders the title page, `render_block()` dispatches each block type to ReportLab flowables, `build_pdf()` assembles the full story and calls `doc.multiBuild()`.

10. **CLI** (lines 2144–2259): argparse interface with overrides for title, lang, toc, numbering, emoji budget, target pages.

## Content Model

The JSON content model is a flat structure: top-level metadata fields + a `blocks` array. Each block has a `type` field. Supported types: `h1`, `h2`, `h3`, `p`, `bullets`, `steps`, `table`, `code`, `boxes`, `note`, `tip`, `warning`, `caution`, `important`, `spacer`, `hr`, `footnotes`, `pagebreak`.

Key constraint: blocks are flat — no nesting (e.g., you cannot put a code block inside a step).

## Known Limitations

- No embedded images (text-based content only)
- No clickable hyperlinks (URLs render as plain text)
- No tagged PDF/UA accessibility compliance
- Inline formatting limited to bold, italic, inline code, and `<br/>`

## Key Functions to Know

- `sanitize_inline()` — the inline formatting pipeline (escapes XML, preserves allowed tags, converts Markdown bold/italic/code)
- `parse_text_input()` — entry point for Markdown-lite parsing
- `normalize_content()` / `validate_content()` — always called before PDF generation
- `build_pdf()` — orchestrates the full PDF build
