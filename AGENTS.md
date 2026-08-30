# AGENTS.md

## Project architecture

This is a single static HTML page (`index.html`) with inlined `<style>` and `<script>` blocks — there is no build step, bundler, or framework. Netlify serves the repository root directly as configured in `netlify.toml` (`publish = "."`).

## Key files

- `index.html` — the entire site: markup, CSS, and the JavaScript that renders the "Experience" timeline from an in-page `experience` array.
- `netlify.toml` — publish directory configuration for static deployment.

## Conventions

- All content (bio, skills, experience, education, research, awards, referees) lives directly in `index.html`. The work-experience timeline is rendered client-side from the `experience` array near the bottom of the file — add/edit roles there rather than hand-writing timeline markup.
- Icons come from the Lucide CDN script and are instantiated via `lucide.createIcons()`; inline `<svg>` tags using Lucide's stroke-based icon paths are used elsewhere for icons that don't need JS instantiation.
- Fonts and the Lucide script are loaded from external CDNs (Google Fonts, unpkg) — there are no local font or icon assets.

## Non-obvious decisions

- No JS framework or bundler was introduced because the content is fixed and does not require interactivity beyond the timeline accordion and smooth-scroll navigation — keeping it a single static file simplifies hosting and maintenance.
