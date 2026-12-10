# kwekings.github.io

Personal website built with R Markdown (`rmarkdown::render_site()`); `_site.yml` sets `output_dir: docs`, and GitHub Pages serves `docs/`.

## Updating pages

- Never edit the HTML in `docs/` by hand. Edit the source `.Rmd`, knit it, then commit both the `.Rmd` and the regenerated files in `docs/` and push.
- Knit a single page with:

  ```bash
  Rscript -e 'rmarkdown::render_site("publications.Rmd")'
  ```

- If R or rmarkdown is not available, install it (cloud sessions: the environment's setup script should already have done so) rather than falling back to editing HTML. If that is impossible, stop and tell the user.
- For routine content updates (e.g. adding publications, editing text), commit and push directly to `main`; no feature branch or pull request needed. The user checks the live page themselves.
- After knitting, check `git status` for stray changes to `docs/site_libs/`; only commit library files the rendered page actually references.
- `floraSG.Rmd` reads the vignette from the sister repo `../floraSG`, so it only knits when both repos are cloned side by side.

## Publications page

- Before adding or updating a reference, look up its details from the DOI (e.g. `https://api.crossref.org/works/<doi>`) rather than relying on earlier "in review" entries, as titles and author lists often change at publication.
- Newest first; online-only papers without volume or issue are marked "(in press)" with the article number or DOI linked; bold **K.Y. Chong**; `\*` marks corresponding authorship.
