# Marp Features Reference

Quick reference for Marp markdown syntax and CLI options. Read during Phase 2-3 of the rendering workflow.

---

## Frontmatter (Global Directives)

```yaml
---
marp: true           # Required — enables Marp rendering
theme: default       # default | gaia | uncover | custom path
paginate: true       # Show page numbers
header: "Title"      # Header text on every slide
footer: "Footer"     # Footer text on every slide
size: 16:9           # 16:9 (default) | 4:3
style: |             # Inline CSS overrides
  section { font-size: 24px; }
---
```

## Local Directives (Per-Slide)

Place as HTML comments before or within a slide:

```markdown
<!-- _class: lead -->        # Apply class to THIS slide only
<!-- _backgroundColor: #123 -->
<!-- _color: white -->
<!-- _paginate: false -->     # Hide page number on this slide
<!-- _header: "" -->          # Remove header on this slide
```

Without underscore = applies to this slide AND all following:
```markdown
<!-- class: lead -->          # All slides from here get "lead" class
<!-- backgroundColor: #123 -->
```

## Slide Separation

```markdown
---
```

Three dashes on their own line = new slide. First slide doesn't need a separator.

## Images

**Inline image:**
```markdown
![alt text](image.png)
![width:300px](image.png)
![height:200px](image.png)
```

**Background image:**
```markdown
![bg](image.png)              # Full background
![bg contain](image.png)      # Fit within slide
![bg cover](image.png)        # Cover entire slide
![bg fit](image.png)          # Same as contain
```

**Split backgrounds:**
```markdown
![bg left](image.png)         # Image on left half
![bg right](image.png)        # Image on right half
![bg left:30%](image.png)     # Image on left 30%
![bg right:40%](image.png)    # Image on right 40%
```

**Multiple backgrounds:**
```markdown
![bg](image1.png)
![bg](image2.png)
```
Multiple `bg` on same slide = side-by-side or layered.

**Image filters:**
```markdown
![bg blur:5px](image.png)
![bg brightness:0.5](image.png)
![bg grayscale](image.png)
![bg opacity:0.5](image.png)
![bg sepia](image.png)
```

## Speaker Notes

HTML comments at the end of a slide:

```markdown
## Slide Title

Content here.

<!-- This is a speaker note. It appears in presenter view (press P) but not on the slide. Multiple lines are supported. -->
```

## Built-in Themes

### default
- Clean, minimal
- White background, dark text
- Good baseline for customization

### gaia
- Two variants: `<!-- _class: lead -->` (dark) and default (light)
- Colorful accent palette
- `<!-- _class: invert -->` for dark background

### uncover
- Bold typography
- Minimal decoration
- `<!-- _class: lead -->` for title slides

## Common Classes

```markdown
<!-- _class: lead -->    # Title/section slide (large centered text)
<!-- _class: invert -->  # Dark background variant
```

## Custom Styling

**Inline in frontmatter:**
```yaml
style: |
  section {
    background-color: #fefefe;
    font-family: 'Helvetica Neue', sans-serif;
  }
  h1 { color: #333; }
  h2 { color: #555; }
```

**External theme file:**
```bash
marp slides.md --theme custom-theme.css
```

Theme CSS structure:
```css
/* @theme custom-name */
@import 'default';

section {
  background: white;
  color: #333;
}

section.lead {
  background: #2d3436;
  color: white;
}
```

## Large Text for Stats

```html
<div style="font-size: 3em; font-weight: bold; text-align: center; margin-top: 1em;">
40%
</div>
<div style="text-align: center; color: #666;">
Revenue growth YoY
</div>
```

## CLI Commands

**HTML export (default):**
```bash
marp slides.md --html --allow-local-files
# Output: slides.html
```

**PDF export:**
```bash
marp slides.md --pdf --allow-local-files
# Output: slides.pdf
```

**PPTX export:**
```bash
marp slides.md --pptx --allow-local-files
# Output: slides.pptx
```

**Watch mode (live reload):**
```bash
marp -w slides.md --html --allow-local-files
```

**Server mode (live preview):**
```bash
marp -s slides.md
# Opens browser with live preview
```

**Custom output path:**
```bash
marp slides.md -o output/presentation.html
```

**With custom theme:**
```bash
marp slides.md --theme path/to/theme.css --html
```

## Pagination Options

```yaml
paginate: true       # Show page numbers
```

```markdown
<!-- _paginate: false -->    # Hide on specific slide (e.g., title)
<!-- _paginate: skip -->     # Hide AND don't count this slide
```
