# Agent guide

This repository is Thomas Barker's Jekyll portfolio and CV. GitHub Actions builds it with Jekyll 4 and deploys successful `master` pushes to GitHub Pages. Pull requests are build-checked but not deployed.

## Project map

- `_config.yml`: site metadata, profile, grouped skills, experience, education, projects, and interests.
- `_includes/` and `_layouts/`: Liquid markup and shared page structure.
- `_sass/` and `assets/main.scss`: styles.
- `assets/js/index.js`: browser interactions.
- `assets/` and `images/`: published images, PDFs, and other static assets.
- `Gemfile` and `Gemfile.lock`: Jekyll, Dart Sass, and plugin dependencies.

## Build and preview

Use the latest Ruby 3.4.x patch and the locked dependencies.

- Preview: `docker compose up` and open `http://localhost:4000`.
- Build: `docker compose run --rm jekyll sh -c "bundle install && bundle exec jekyll build"`.
- After changing `Gemfile`, update and commit `Gemfile.lock`; verify with the Docker build above.

Jekyll does not automatically reload `_config.yml`; restart the preview after editing it. The workflow runs `bundle exec jekyll build` for pushes and pull requests targeting `master`; only pushes to `master` deploy.

## Change guidance

- Keep CV details factual; do not invent impact, credentials, or technical ownership.
- Do not add confidential employer, client, trading, or workstation information.
- Keep the print-to-PDF view and static downloadable CV in mind when changing content or layout.
- Keep GitHub Pages configured with **GitHub Actions** as its deployment source. Do not switch back to branch-based publishing unless asked.
- Avoid reintroducing removed theme compatibility fixtures, gem publishing, or Heroku setup.
- Keep dependencies minimal and update the lockfile whenever dependencies change.
