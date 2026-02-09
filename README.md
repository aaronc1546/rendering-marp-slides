# rendering-marp-slides

A [Claude Code](https://claude.ai/code) skill that converts structured presentation outlines into Marp slides and exports to HTML/PDF.

## What it does

Takes a structured presentation outline (from [shaping-presentations](https://github.com/aaronc1546/shaping-presentations) or any compatible markdown) and:

1. Parses slide assertions, evidence, visuals, and speaker notes
2. Lets you pick a theme (default, gaia, uncover, or custom CSS)
3. Converts to Marp-compatible markdown with proper directives
4. Exports to HTML (and optionally PDF) via Marp CLI
5. Opens in browser with presenter view support

## Install

```
/install-skill https://github.com/aaronc1546/rendering-marp-slides
```

## Prerequisites

[Marp CLI](https://github.com/marp-team/marp-cli) must be installed:

```bash
npm install -g @marp-team/marp-cli
```

## Usage

Say any of:
- "render slides"
- "make slides"
- "build the deck"
- "convert to Marp"
- "export slides"

The skill will find your presentation outline, convert it, and open the result in your browser. Press `P` to toggle presenter view with speaker notes.

## Visual mapping

| Outline field | Rendered as |
|---|---|
| `## Opening:` / `## Closing:` | Title slide with `lead` class |
| `## [Assertion]` | Slide heading |
| `Evidence:` | Body text / bullets |
| `Visual: chart` | Background image placeholder |
| `Visual: stat` | Large centered number |
| `Visual: table` | Markdown table |
| `Visual: quote` | Blockquote |
| `Notes:` | Speaker notes (hidden, visible in presenter view) |

## Pairs with

[shaping-presentations](https://github.com/aaronc1546/shaping-presentations) — shapes the narrative and outline that this skill renders.
