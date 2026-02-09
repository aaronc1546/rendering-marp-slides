---
name: rendering-marp-slides
description: Render structured presentation outlines to Marp slides (HTML/PDF). Use when user says "render slides", "make slides", "build the deck", "convert to Marp", "export slides", "generate slides", or any request to turn a presentation outline into viewable slides.
---

# Rendering Marp Slides

Convert a structured presentation outline (from shaping-presentations or any compatible markdown) into Marp slides and export to HTML/PDF.

**Prerequisite:** Marp CLI must be installed (`npm install -g @marp-team/marp-cli`).

## Workflow

### Phase 1: Input

Find the presentation outline. In order of preference:

1. User provides a path directly
2. Search `Drafts/` for recent `Presentation - *.md` files:
   ```
   Glob: Drafts/Presentation - *.md
   ```
3. Ask user to specify

Read the file. Parse:
- **Frontmatter** — title, audience, type, framework, duration, version
- **Slides** — each `## ` heading is a slide with Evidence, Visual, Notes, Transition fields

### Phase 2: Theme Selection

Use AskUserQuestion with 4 options:

| Theme | Description |
|-------|-------------|
| default | Clean, minimal — good for most presentations |
| gaia | Colorful with dark/light variants — good for talks |
| uncover | Modern, bold typography — good for pitches |
| custom CSS | Provide your own theme file |

If custom: ask for path to `.css` file.

Read [docs/marp-features.md](docs/marp-features.md) for theme details and syntax reference.

### Phase 3: Render to Marp Markdown

Convert the structured outline into Marp-compatible markdown:

**Global frontmatter:**
```yaml
---
marp: true
theme: [selected theme]
paginate: true
---
```

**Slide conversion rules:**

| Source field | Marp output |
|-------------|-------------|
| `## Opening:` or `## Closing:` | `<!-- _class: lead -->` + `# Heading` |
| `## [Assertion]` | `## Heading` |
| `Evidence:` | Body text, bullet points, or formatted content |
| `Visual: chart` | `![bg right:40%](placeholder-chart.png)` with note to replace |
| `Visual: stat` or large number | Centered large text: `<div style="font-size: 3em; text-align: center;">` |
| `Visual: table` | Markdown table |
| `Visual: quote` | `> Blockquote` |
| `Visual: image [desc]` | `![bg right:40%](placeholder.png)` with description note |
| `Visual: diagram` | Text description with note to add diagram |
| `Notes:` | `<!-- Speaker notes content -->` |
| `Transition:` | Omitted (speaker reference only, not rendered) |

**Slide separators:** `---` between each slide.

**Slide count check:** Compare generated slides against duration from frontmatter:
- 5 min → ~5 slides
- 15 min → ~10 slides
- 30 min → ~20 slides
- 60 min → ~30 slides

Warn if count is significantly off.

### Phase 4: Export

Save the Marp markdown alongside the input file:
```
# If input is: Drafts/Presentation - 2026-02-09 - Mobile Web.md
# Output:      Drafts/Presentation - 2026-02-09 - Mobile Web - slides.md
```

Run Marp CLI to generate HTML:
```bash
marp "path/to/slides.md" --html --allow-local-files
```

Optionally export PDF if user requests:
```bash
marp "path/to/slides.md" --html --allow-local-files --pdf
```

### Phase 5: Open

Open the HTML in the default browser:
```bash
open "path/to/slides.html"
```

Tell user:
- "Slides rendered and opened in browser."
- "Press `P` in the browser to toggle presenter view (shows speaker notes)."
- "To edit: modify the `-slides.md` file and re-run `marp` to regenerate."

## Visual Mapping Reference

When converting Visual fields, apply these patterns:

**Stats/Numbers:**
```html
---
<!-- _class: lead -->

# 40%
## Revenue growth driven by enterprise expansion
```

**Split layout (image + text):**
```markdown
![bg right:40%](image.png)

## Assertion heading

- Point 1
- Point 2
- Point 3
```

**Quote:**
```markdown
## Customer feedback confirms the shift

> "We switched because mobile was unusable on competitor X."
> — VP Engineering, Acme Corp

Supporting data: 73% of churned users cited mobile experience.
```

**Table:**
```markdown
## Mobile converts at 1/4 the desktop rate

| Metric | Desktop | Mobile | Gap |
|--------|---------|--------|-----|
| CVR | 4.2% | 1.1% | 3.8x |
| LTV | $240 | $85 | 2.8x |
```

## Troubleshooting

- **Marp not found:** Run `npm install -g @marp-team/marp-cli`
- **Images not loading:** Use `--allow-local-files` flag (included by default)
- **PDF export fails:** Requires Chromium. Marp will auto-download on first PDF export.
- **Custom theme not applying:** Ensure `--theme path/to/theme.css` is passed to CLI
- **Dark theme tables unreadable:** Default Marp tables have white/light row backgrounds. Override with `table td { background: #1a1a2e; color: #e0e0e8; }` and alternating rows via `table tr:nth-child(even) td { background: #22223a; }`
- **Background Bash builds unreliable:** `marp` commands run via `run_in_background` sometimes don't generate output files. Always run `marp` in foreground, then open the file in a separate call
