---
name: colloquium
description: "Create, build, visually inspect, and export Markdown-based research presentations with Colloquium through the installed uv tool."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-11T05:02:15.831Z
  updated: 2026-12-11T05:02:15.831Z
  sessions:
    - 01a26366-6aea-771f-8071-b3fe5e53fa88
  projects:
    - /home/akbrubin/tax-technology-transformation
---

# Colloquium presentations

Use Colloquium for stakeholder and research presentations authored in Markdown and delivered as self-contained HTML, PDF, PPTX, or slide images.

## Prerequisites

- Read the current repository README before using unfamiliar directives: https://github.com/natolambert/colloquium
- Colloquium is installed as a uv tool. Invoke it directly with `uv tool run colloquium ...`; do not reinstall it or create a project dependency solely to run the CLI.
- Python support scripts still run with `uv run python <script.py>`.

## Authoring

1. Create a `.md` deck with YAML frontmatter (`title`, `author`, `date`, `theme`, `aspect_ratio`, optional fonts/footer/custom CSS).
2. Start the title slide with `#`; use `##` for content slides and separate slides with `---` on its own line.
3. Use HTML-comment directives for layout, columns, rows, sizing, padding, speaker notes, and classes. Keep stakeholder slides concise and cite primary sources on the relevant slide.
4. Keep styles and assets beside the deck or reference them with relative paths.

## Build and inspect

```bash
uv tool run colloquium build path/to/deck.md
uv tool run colloquium capture path/to/deck.md
```

- Build produces `deck.html` beside the Markdown source.
- Capture produces per-slide PNGs; inspect representative title, dense, table, and closing slides for clipping, overflow, and legibility.
- For interactive development, `uv tool run colloquium serve path/to/deck.md` rebuilds and reloads the browser.

## Export

```bash
uv tool run colloquium export path/to/deck.md
```

PDF export and PNG capture require a Chromium-based browser. PPTX export is experimental; consult the README for its template settings and limitations.

## Completion checks

- The build command exits 0 and the HTML artifact exists.
- Every requested market finding appears in the deck with its source.
- Captured slides are visually inspected when the browser runtime is available.
- Do not claim PDF/PNG outputs unless their commands succeed and files exist.
