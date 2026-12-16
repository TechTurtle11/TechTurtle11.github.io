# Thomas Barker — Portfolio

Personal portfolio and CV website, built with Jekyll and hosted as a GitHub Pages site.

## Preview locally

The site uses Jekyll and GitHub Pages. CI builds with the latest Ruby 3.4 patch and the locked `github-pages` dependency. Docker Compose provides the recommended local preview (Docker Engine and Compose are required):

1. Start Docker (or your Docker runtime).
2. From the repository root, run:

   ```sh
   docker compose up
   ```

3. Open [http://localhost:4000](http://localhost:4000).

Compose mounts the repository into the Jekyll container, so edits to page content and styles are picked up automatically. Jekyll does not automatically reload `_config.yml`; restart the service after changing it:

```sh
docker compose restart jekyll
```

Stop the preview with `Ctrl+C`, or run `docker compose down` in another terminal.

## Where to make changes

- **Site content and metadata:** `_config.yml` — profile, grouped skills, experience, education, projects, and interests.
- **Page structure and shared copy:** `_includes/` and `_layouts/`.
- **Styles:** `_sass/` and `assets/main.scss`.
- **Interactive behavior:** `assets/js/index.js`.
- **Static files:** `assets/` and `images/`.

The “Save CV as PDF” button opens the browser print dialog. Choose **Save as PDF** and use the print layout for an A4 CV.

## Before publishing

- Check YAML changes by rebuilding the site.
- Preview the page at desktop and mobile widths, and check the print preview.
- Keep employment details accurate and do not publish confidential employer or client information.

The [GitHub Actions workflow](.github/workflows/ci-workflow.yml) checks that the site builds on pushes and pull requests to `master`. GitHub Pages publishes from `master` using the existing branch-based setup; keep **Pages → Build and deployment → Source** set to **Deploy from a branch**, with the `master` branch and `/ (root)` folder selected.

For repository-specific agent guidance, see [AGENTS.md](AGENTS.md) and the [portfolio maintenance skill](.github/skills/portfolio-site-maintenance/SKILL.md).
