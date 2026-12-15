# Repository Instructions

## Project overview

- This is a standalone Jekyll user site for `https://unhurriedmiles.github.io/`.
- The site is primarily static HTML, Liquid templates, Markdown, CSS, and YAML; there is no JavaScript or application framework.
- The repository uses `_config.yml`, `_layouts/default.html`, `index.html`, `travel/`, and `assets/css/site.css`.
- Keep changes compatible with GitHub Pages and preserve the empty `baseurl` configuration.

## Code conventions

- Add HTML pages with YAML front matter and use `layout: default` unless a change explicitly requires a different layout.
- Preserve the existing semantic structure: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, and accessible heading order.
- Use Liquid's `relative_url` filter for internal URLs, including page links, assets, and anchor-adjacent navigation.
- Use `/travel/` and `/travel/<entry>/` conventions for journal routes. When adding a monthly entry, add it to the homepage and journal index through the existing feature-card pattern.
- Keep shared visual styling in `assets/css/site.css`; use existing CSS variables and component classes before introducing new ones.
- Maintain the responsive layout, with the existing mobile breakpoint and two-column-to-one-column contact-form behavior.
- Preserve labels and `id`/`for` pairs for form fields. Keep duplicate forms on the homepage and travel page visually and structurally consistent.
- Do not alter the Formspree action, hidden subject, field names, or privacy text without an explicit requirement.
- Do not introduce tracking, account-specific, employer, or external referral links; external links should remain minimal and privacy-preserving.
- Avoid unnecessary JavaScript and build dependencies.

## Content and copy

- Preserve the site's slow-living, thoughtful, personal tone.
- Prefer concise, warm prose over promotional or highly energetic language.
- Do not rewrite or factually alter existing personal travel or sitting content unless asked.
- README migration notes are repository context, not page content.

## Validation

- Build the site with `jekyll build --destination /tmp/unhurriedmiles-jekyll-build`.
- For a local preview, run `jekyll serve --host 127.0.0.1`; stop the server when validation is complete.
- For content or layout changes, also inspect the generated HTML and key routes:
  - `/`
  - `/travel/`
  - `/travel/august-2026/`
- Check internal links and asset paths, responsive behavior, heading structure, form labels, keyboard focus, and the mobile breakpoint.
- Run `git --no-pager diff --check` after editing.

## Change boundaries

- Make surgical changes and avoid unrelated cleanup.
- Do not add or commit generated `_site` output.
- Do not remove or modify the migration limitations in `README.md` unless specifically updating them.
- Do not copy missing travel photographs or unrelated binary assets unless the user provides or asks for them.
