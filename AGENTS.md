# AGENTS.md

## Cursor Cloud specific instructions

This is a Jekyll-based GitHub Pages static site using the `jekyll-theme-merlot` theme.

### Running the dev server

```bash
bundle exec jekyll serve --host 0.0.0.0 --port 4000
```

Jekyll auto-regenerates the site when Markdown or config files change. New pages (`.md` files with front matter) are picked up automatically.

### Building the site

```bash
bundle exec jekyll build
```

Output goes to `_site/`.

### Notes

- The `github-pages` gem pin is defined in `Gemfile`. Dependencies are installed to `vendor/bundle` (configured via `.bundle/config`).
- The warning `GitHub Metadata: No GitHub API authentication could be found` is expected in local development and does not affect site rendering.
- There is no linter or test suite configured for this repository — it is a minimal static content site.
- Ruby 3.2+ is required (installed via `apt`; system Ruby, not rbenv/rvm).
