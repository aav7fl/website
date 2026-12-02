# My Personal Website

![Build Status](https://github.com/aav7fl/website/actions/workflows/github-pages.yml/badge.svg)

[![Kyle Niewiada logo](https://user-images.githubusercontent.com/3487107/63467880-73b38880-c434-11e9-97d9-46c6d3e2f1ec.png)](https://www.kyleniewiada.org/)

https://www.kyleniewiada.org/

This is my personal website that I tweak and write about projects I have worked on.

**Check out [the repo Wiki](https://github.com/aav7fl/website/wiki) for the latest documentation and information.**

## Features
- Mobile responsive
- Uses modern HTML5 and CSS3
- AMP validated ([Accelerated Mobile Pages](https://amp.dev/))
- Ready for GitHub Actions continuous integration
- Basic Testing

---

`main` [default] branch contains the website source code.

`gh-pages` branch contains the generated website.

## Testing & Link Checking

Link checks are split so that third-party downtime or bot-blocking never flakes pull requests (including automated Dependabot PRs):

- **Pull requests (`.github/workflows/build-pr.yml`):** Builds the site and runs `bundle exec rake html_proofer` in **internal-only mode** (`disable_external: true`). This stays fast and deterministic while still catching broken internal links, missing images, bad anchors, AMP issues, stale Mermaid diagrams, and bird pipeline test failures.
- **Weekly external link check (`.github/workflows/external-links.yml`):** Runs every Monday (and can be triggered manually from **Actions → External link check → Run workflow**). It runs `bundle exec rake html_proofer:external`, which:
  - Retries failing links up to **3 times** (5s / 10s / 20s backoff), reusing a temporary per-run cache so already-passing URLs are skipped on retries.
  - Ignores HTTP `403`, `429`, `502`, `503`, and `999` globally so WAF bot challenges and rate limits don't trigger false alarms, keeping the focus on real link rot (`404`, `410`, dead domains).
  - Opens (or updates) a single GitHub issue labeled `broken-links` when failures persist after retries, and closes it automatically once a later run passes.
  - Keeps `ignore_urls` in `Rakefile` limited to client-side/JS-rendered anchors and sites that fail with non-403 crawler quirks (such as `406`, `415`, or TLS errors).

### Common Commands

```bash
bundle exec rake build                  # Build the site into _site/
bundle exec rake html_proofer           # Check internal links, images, and scripts (alias: html_proofer:internal)
bundle exec rake html_proofer:external  # Check internal + external links (with 3 retries)
bundle exec rake birds:test             # Run bird pipeline unit tests
```

## Develop Locally

- Open in VSCode
- Open in dev container
- After container is built run `bundle exec rake`

## Diagrams

Write Mermaid in a fenced ` ```mermaid ` block. `bundle exec rake` renders it to
a static SVG under `assets/img/<YEAR>/<MONTH>/`, catalogued in
`_data/mermaid.json`, and swaps the block for an `<img>` — no Mermaid
JavaScript is served, and the AMP layout gets a valid `<amp-img>`.

- Commit the generated SVGs and `_data/mermaid.json` alongside the post.
- Adding, editing, and deleting diagrams all sync automatically on build.
- Alt text comes from the diagram's own `accDescr:` (or `accTitle:`).
- CI only verifies (`npm run mermaid:check`); it never renders.

Re-rendering reports whether a diagram changed structurally (labels, connectors,
shapes) or only cosmetically, so a few pixels of font drift stays quiet while a
moved arrow prints `REVIEW:` and lists the file. Upgrading `mermaid-cli` does not
re-render on its own; run `npm run mermaid:force` if you want every diagram on
the new renderer, and review what it reports.

## License

This repository is split-licensed:

- **Source code** is under the [MIT License](LICENSE.txt).
- **Bird photographs** in [`assets/img/birds/`](assets/img/birds/) are
  © Kyle Niewiada, **all rights reserved**. They are not covered by the MIT
  License and may not be copied, reused, or redistributed without written
  permission. See [`assets/img/birds/LICENSE.txt`](assets/img/birds/LICENSE.txt).