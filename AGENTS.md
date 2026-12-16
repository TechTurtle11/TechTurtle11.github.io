# Agent guide

This repository is Thomas Barker's Jekyll portfolio and CV. It is built with GitHub Pages and published from the `master` branch; the Actions workflow validates builds but does not deploy.

## Project map

- `_config.yml`: site metadata, profile, grouped skills, experience, education, projects, and interests.
- `_includes/` and `_layouts/`: Liquid markup and shared page structure.
- `_sass/` and `assets/main.scss`: styles.
- `assets/js/index.js`: browser interactions.
- `assets/` and `images/`: published images, PDFs, and other static assets.
- `Gemfile` and `Gemfile.lock`: GitHub Pages build dependencies.

## Build and preview

Use the latest Ruby 3.4.x patch and the locked dependencies. Ruby 4.x is not yet compatible with the GitHub Pages dependency set.

- Preview: `docker compose up` and open `http://localhost:4000`.
- Build: `docker compose run --rm jekyll sh -c "bundle install && bundle exec jekyll build"`.
- After changing `Gemfile`, update and commit `Gemfile.lock`; verify with the Docker build above.

Jekyll does not automatically reload `_config.yml`; restart the preview after editing it. The CI workflow runs `bundle exec jekyll build` for pushes and pull requests targeting `master`.

## Change guidance

- Keep CV details factual; do not invent impact, credentials, or technical ownership.
- Do not add confidential employer, client, trading, or workstation information.
- Keep the print-to-PDF view and static downloadable CV in mind when changing content or layout.
- Preserve branch-based GitHub Pages publishing. Do not add a separate deployment workflow unless asked.
- Avoid reintroducing removed theme compatibility fixtures, gem publishing, or Heroku setup.
- Keep dependencies minimal and update the lockfile whenever dependencies change.
