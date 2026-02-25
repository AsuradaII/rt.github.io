# AGENTS.md

## Cursor Cloud specific instructions

This is a Jekyll/GitHub Pages static site using the **Merlot** theme.

### Project structure

- `_config.yml` — Jekyll configuration (theme: `jekyll-theme-merlot`)
- `index.md` — The single content page (Markdown)
- `Gemfile` — Ruby dependency file for local development (uses `github-pages` gem)

### Development commands

| Task | Command |
|------|---------|
| Install dependencies | `bundle config set --local path 'vendor/bundle' && bundle install` |
| Build site | `bundle exec jekyll build` |
| Dev server (with live reload) | `bundle exec jekyll serve --host 0.0.0.0 --port 4000` |

### Notes

- Ruby 3.2+ and Bundler are required system dependencies (installed via `apt-get install ruby-full build-essential zlib1g-dev`; Bundler via `sudo gem install bundler`).
- Gems are installed to `vendor/bundle` (local path) to avoid permission issues with the system gem directory. The `bundle config set --local path 'vendor/bundle'` command persists this setting in `.bundle/config`.
- Jekyll `serve` with `--watch` (default) auto-regenerates on file changes, but you must manually refresh the browser.
- The GitHub Metadata warning ("No GitHub API authentication could be found") during build is harmless and expected in local development.
- No automated tests exist for this project. Validation is done by building (`jekyll build`) and visually inspecting the rendered site.
