---
name: portfolio-site-maintenance
description: Maintain this Jekyll portfolio's content, layouts, styles, assets, and build workflow. Use when editing or validating the portfolio website.
---

# Portfolio site maintenance

## Content

1. Read the relevant section in `_config.yml` before editing. The page content is driven by its `about_content`, `about_skills`, and `content` values.
2. Keep factual details consistent across the profile, experience, education, downloadable CV, and print view. Do not invent achievements or disclose confidential employer or client information.
3. Use existing Liquid includes and Sass patterns before adding new templates or styles.
4. Preserve accessible labels, image alt text, responsive behavior, dark mode, and print styling.

## Build and review

1. For a live preview, run `docker compose up` and check `http://localhost:4000`.
2. To validate a change without starting the server, run:

   ```sh
   docker compose run --rm jekyll sh -c "bundle install && bundle exec jekyll build"
   ```

3. Restart the preview after changes to `_config.yml`; Jekyll's watcher does not reload configuration changes.
4. For visual or content changes, check desktop, mobile, and print-to-PDF output.
5. If dependencies change, update `Gemfile.lock` using the project Ruby version and confirm the Docker build succeeds.

## Publishing

GitHub Actions builds the site on pushes and pull requests to `master`, and deploys only successful pushes to `master`. Keep **Pages → Build and deployment → Source** set to **GitHub Actions**. Do not switch back to branch-based publishing unless specifically requested.
