# Lakshmi Ramesh — Portfolio Site (Quarto)

This is a Quarto website scaffold, pre-filled with your content, ready to render and deploy to GitHub Pages — same stack as https://rroggenk.github.io/.

## 1. Install what you need

**Quarto** (the tool that turns these `.qmd` files into a website):
- Download the installer for your OS: https://quarto.org/docs/get-started/
- Verify it worked: open a terminal and run `quarto check`

**A code editor** (optional but recommended): VS Code with the Quarto extension.

You do *not* need R or Python installed just to build this site — plain Markdown `.qmd` files render fine on their own. You'd only need R/Python installed if you later want to embed live code/output (e.g., a chart generated at render time) instead of a static image.

**Git + GitHub account**, if you don't already have one: https://github.com/join
Also install Git locally: https://git-scm.com/downloads

## 2. Fill in the placeholders

- Add a headshot photo to `media/headshot.jpg` (replace the placeholder path in `index.qmd` if you name it differently).
- Add your resume PDF to a `files/` folder as `Lakshmi_Ramesh_Resume.pdf` (referenced in `resume.qmd`).
- Double check the LinkedIn/GitHub URLs in `_quarto.yml`, `index.qmd`, and `resume.qmd` match your real profiles.
- Optional: drop screenshots/charts into `media/` and uncomment the `![]()` image lines in the project pages (`nightmares.qmd`, `spotify_prediction.qmd`) to actually show your visualizations, not just describe them.
- Get the real embed code for your Tableau dashboard from Tableau Public (Share → Embed Code) and swap it into `election_dashboard.qmd`.

## 3. Preview it locally

From inside this folder, run:

```bash
quarto preview
```

This opens a live-reloading preview in your browser — edit any `.qmd` file and it updates instantly.

## 4. Render the site

```bash
quarto render
```

This builds static HTML into a `docs/` folder (already configured in `_quarto.yml` via `output-dir: docs`).

## 5. Push to GitHub Pages

1. Create a new GitHub repo named exactly `yourusername.github.io` (this is what makes GitHub serve it as a website automatically).
2. In this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```
3. On GitHub: go to the repo → **Settings → Pages** → under "Build and deployment," set **Source** to "Deploy from a branch," branch `main`, folder `/docs`.
4. Wait a minute or two — your site will be live at `https://yourusername.github.io`.

Every time you make changes: edit the `.qmd` files → `quarto render` → `git add . && git commit -m "update" && git push`.

## Notes on what's included

- `_quarto.yml` — site-wide config: nav bar, theme (light `flatly` / dark `darkly`, with the toggle built in automatically), footer.
- `index.qmd` — Home/About page.
- `resume.qmd` — resume content inline (good for SEO/accessibility) plus a download button for the PDF.
- `education.qmd` — trimmed coursework list (the original had 20+ course codes, which is hard to skim — this version keeps it to what's meaningful to a recruiter).
- `projects.qmd` — all 5 projects with short summaries and tags, linking out to detail pages.
- `nightmares.qmd`, `election_dashboard.qmd`, `job_tracker.qmd`, `spotify_prediction.qmd`, `dialogue_classification.qmd` — one detail page per project, same structure as your original "Learn More" pages (Overview → Goal → Methodology → Findings → Tools → Impact), with placeholders marked for adding real chart images.
- `styles.css` — small tweaks (rounded headshot, spacing between project blocks).
