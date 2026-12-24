# CLAUDE.md — Maurizio Filippone's academic website

Jekyll site (Academic Pages / Minimal Mistakes theme) deployed on GitHub Pages at
https://mauriziofilippone.github.io. Repo: `mauriziofilippone/mauriziofilippone.github.io`
(local clone: `/Users/filippm/git/me/webpage`). Pushing to `main` triggers the GitHub Pages build (1-2 min).

## Workflow

- Edit files, commit, `git push`. Never push `_site/`, `.sass-cache/`, `*~` backup files or `_to_delete/`.
- Local preview (optional): `bundle exec jekyll serve -l -H localhost`. `_config.yml` is not hot-reloaded.
- The site builds with the `github-pages` gem, so only whitelisted plugins work.

## Pages (`_pages/`)

| File | Notes |
|---|---|
| `about.md` | Home (`permalink: /`). Intro, daily "Research Highlight" card, News from `_posts/` |
| `research.md` | Main research page, inline HTML entries (see below) |
| `publications.md`, `teaching.md`, `contact.md` | `layout: single`, no `title:` on purpose |
| `cv.md` | `layout: archive`, no `title:` on purpose |
| `team.md`, `software.md`, `news.md` | Other pages |

## Research page conventions (`_pages/research.md`)

- 9 sections, each opened by `<h2 id="slug" class="research-section">Name</h2>`: Bayesian Neural Networks, Deep Gaussian Processes, Data Augmentation, Foundation Models, Measuring Dependencies, Diffusion Models, Gaussian Processes, Neuroscience Applications, Novelty Detection.
- Within each section, entries are ordered by year, newest first.
- Each entry is `<div class="research-entry">` (add `reverse` on alternate entries to put the figure on the right) containing: `<h3>` title, `<p>` citation, `<div class="research-figure"><img ...></div>`, `<p>` description, `<div class="research-links">` with links.
- The links block ends with two back-links (`↑ Section` pointing to the section id, `↑ Top`). If an entry moves to another section, update the `↑ Section` href.
- Figures live in `/images/research/`.
- **Do not reword paper titles, citations or descriptions** unless asked. Moving or reordering blocks must leave the text untouched.
- Adding a paper: copy an existing block into the right section at the right year position. It automatically enters the home-page highlight rotation.

## Home-page research highlight

- The card on `about.md` is filled by `assets/js/research-highlight.js`, which fetches `/research/`, parses `h2.research-section` and `.research-entry`, and picks `papers[dayOfYear % N]`.
- It depends on the class names and block structure above. Keep them intact.
- The script **must stay in an external file**. `compress_html: clippings: all` in `_config.yml` truncated the inline `<script>` ("Unexpected end of script"). Do not inline scripts in pages or layouts.

## Gotchas learned

- `jekyll-titles-from-headings` (bundled in `github-pages`) auto-promotes the first heading to the page title, which duplicated headings. It is disabled in `_config.yml` (`titles_from_headings: enabled: false`).
- Teaching, Publications, CV and Contact intentionally show no page title. `_layouts/archive.html` has an `{% if page.title %}` guard on the h1 (the CV uses that layout); `single.html` already had one. Do not add `title:` back to those pages.
- GitHub Pages renders every Markdown file, even without front matter (`jekyll-optional-front-matter`). CLAUDE.md quoted a Liquid tag and broke every build until it was added to `exclude:` in `_config.yml`. Keep repo-only Markdown files in that list. A local build does not catch this.
- After pushing, check that the "pages build and deployment" run succeeded (public API: `https://api.github.com/repos/mauriziofilippone/mauriziofilippone.github.io/actions/runs?per_page=3`); a failed build leaves the old site live with no other sign.
- Styling tweaks (h2 accent bar, spacing) are in `assets/css/main.scss`; page-specific CSS for research and the highlight card sits in `<style>` blocks inside `research.md` and `about.md`.

## Style

- Plain academic tone, no marketing language. No emojis in site content.
- Keep file edits minimal and in place; do not restructure the theme.
