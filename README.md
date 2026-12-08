# Resume (Markdown → PDF)

The resume is written in Markdown (`resume.md`) and styled with CSS (`style.css`).
The layout is matched to the original LaTeX "Deedy / resume-openfont" version: same
fonts (Lato, Lato Hairline, Raleway), colours, Letter page size, margins, font sizes
and spacing.

```
resume.md               ← the default resume (edit this)
resumes/backend.md      ← backend-focused variant
resumes/devops.md       ← DevOps-focused variant
style.css               ← the look (fonts, colours, spacing), shared by all resumes
md-to-pdf.config.json   ← page size, margins, default PDF title
fonts/                  ← Lato + Raleway font files used by style.css
*.pdf                   ← generated next to each .md file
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

| Command                 | What it does                                               |
| ----------------------- | ---------------------------------------------------------- |
| `npm run build`         | Generate the default `resume.pdf`                          |
| `npm run build:backend` | Generate `resumes/backend.pdf`                             |
| `npm run build:devops`  | Generate `resumes/devops.pdf`                              |
| `npm run build:all`     | Generate all three PDFs                                    |
| `npm run watch`         | Rebuild `resume.pdf` on every save (`watch:backend` / `watch:devops` for the variants) |
| `npm run html`          | Generate `resume.html` instead (handy for tweaking CSS in a browser) |

Without npm scripts, the equivalent command is (run it from the project root):

```bash
npx md-to-pdf --config-file md-to-pdf.config.json resume.md
```

## Multiple resumes

`resume.md` is the default. Role-specific variants live in `resumes/` and share the
same `style.css`, fonts and page settings, so they always look identical; only the
content differs. Each variant started as a copy of `resume.md`. Tailor it by
rewording the summary, reordering skills, and picking the projects that fit the role.

To add another variant (e.g. `resumes/fullstack.md`):

1. Copy an existing resume: `cp resume.md resumes/fullstack.md`
2. Add a script to `package.json`, and add it to `build:all`:
   ```json
   "build:fullstack": "md-to-pdf --config-file md-to-pdf.config.json --document-title 'Md Abdul Aziz Zisan - Full Stack Resume' resumes/fullstack.md"
   ```

Notes:

- Always build from the project root (npm scripts do this for you). Shared files are
  served from there, which is why the config imports `/style.css` with a leading slash.
- Content such as job titles and dates is duplicated across the resumes. When
  it changes, update every file (`grep -rn "Nov 2025" resume.md resumes/` helps).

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
