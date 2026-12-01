# Resume (Markdown → PDF)

The resume is written in Markdown (`resume.md`) and styled with CSS (`style.css`).
The layout is matched to the original LaTeX "Deedy / resume-openfont" version: same
fonts (Lato, Lato Hairline, Raleway), colours, Letter page size, margins, font sizes
and spacing.

```
resume.md               ← the content (edit this)
style.css               ← the look (fonts, colours, spacing)
md-to-pdf.config.json   ← page size, margins, PDF title
fonts/                  ← Lato + Raleway font files used by style.css
resume.pdf              ← generated output
```

## Building the PDF

Requirements: [Node.js](https://nodejs.org/) 18 or newer.

```bash
# 1. Install dependencies (once). Also downloads a headless Chromium for Puppeteer.
npm install

# 2. Build resume.pdf
npm run build
```

`resume.pdf` is written next to `resume.md`.

Other scripts:

| Command          | What it does                                                    |
| ---------------- | --------------------------------------------------------------- |
| `npm run build`  | Generate `resume.pdf` once                                      |
| `npm run watch`  | Rebuild `resume.pdf` every time `resume.md` changes             |
| `npm run html`   | Generate `resume.html` instead (handy for tweaking CSS in a browser) |

Without npm scripts, the equivalent command is:

```bash
npx md-to-pdf --config-file md-to-pdf.config.json resume.md
```

### Using an already-installed Chrome

If you don't want Puppeteer to download its own Chromium, skip the download and
point md-to-pdf at your browser:

```bash
PUPPETEER_SKIP_DOWNLOAD=1 npm install
```

then add this to `md-to-pdf.config.json`:

```json
"launch_options": {
  "executablePath": "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
}
```

## Editing the content

Most of `resume.md` is plain Markdown. A few HTML `<span>`s are used where the
layout needs them:

| Section            | How to write it |
| ------------------ | --------------- |
| Section title      | `## Work Experience` |
| Skills row         | `- **Label:** <span>item, item, item</span>` |
| Job / achievement  | `### Company <span class="role">\| [Role](link)</span> <span class="meta">Location \| Dates</span>` followed by a `-` bullet list |
| Project            | `### [<i class="fas fa-leaf"></i> Name <i class="fas fa-external-link-alt"></i>](link) <span class="stack">Tech, stack</span>`, then a one-line description paragraph, then a `-` list (rendered as hyphen lines) |
| Education          | `### Degree <span class="meta">Location \| Date</span>` followed by `<div class="school">University</div>` |

Icons are [Font Awesome 5 Free](https://fontawesome.com/v5/search?m=free) (`fas` = solid,
`fab` = brands), e.g. `<i class="fab fa-react"></i>`.

Notes:

- Upper-casing of company and project names is done by CSS, so write them normally.
- Experience bullets (`•`) and project bullets (`-`) are both plain Markdown lists;
  the CSS chooses the style from the heading above them.
- Spacing values in `style.css` were measured against the original LaTeX PDF, so
  change them only if you want a different look.
