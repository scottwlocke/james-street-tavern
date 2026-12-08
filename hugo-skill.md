
# Name: hugo

Description: Best practices and workflows for Hugo static site generator projects. Use when creating, configuring, structuring, optimizing, theming, deploying, or troubleshooting Hugo sites, content, templates, assets, modules, performance, SEO, or builds.

## Hugo Static Site Best Practices

Apply these practices when creating, editing, reviewing, or optimizing any Hugo project. Prefer modern Hugo (v0.120+) features. Always check the project’s Hugo version before using version-specific APIs.

## Project Structure

Use the standard Hugo layout. Prefer the `config/` directory style for larger sites.

```txt

Project/ 

├── archetypes/          # Content templates for `hugo new` 

├── assets/              # Processable resources (SCSS, JS, images for pipeline) 

├── config/              # Preferred for multi-env / multi-file config 

│   └── _default/ 

│       ├── hugo.toml 

│       ├── params.toml 

│       ├── menus.toml 

│       └── module.toml 

├── content/             # Markdown (and other) content — mirrors URL structure 

├── data/                # Structured data (YAML/JSON/TOML) 

├── i18n/                # Translation files 

├── layouts/             # Templates (project overrides themes/modules) 

├── static/              # Files copied as-is (favicon, robots.txt, CNAME) 

├── themes/ or modules   # Prefer Hugo Modules over themes/ git submodules 

├── resources/           # Generated (image cache etc.) — usually gitignored or cached in CI 

└── public/              # Build output — never commit 

```

- Put configuration in `hugo.toml` (root) for simple sites, or `config/_default/` for complex ones.

- Never edit files inside `themes/` or downloaded modules directly. Override via project `layouts/`, `assets/`, `static/`, and config.

- Use page bundles for content that has associated resources (images, data files).

## Content Organization

### Page Bundles (preferred)

- **Leaf bundle**: directory with `index.md` (or `index.html`) + resources. Renders as a single page. Ideal for posts/pages with images.

- **Branch bundle**: directory with `_index.md` + optional child pages. Renders as a section/list page.

```text
Content/ 

├── posts/ 

│   ├── _index.md                    # Section list 

│   └── my-post/                     # Leaf bundle 

│       ├── index.md 

│       ├── featured.jpg 

│       └── diagram.png 

├── about/ 

│   └── index.md                     # Leaf bundle for standalone page 

└── _index.md                        # Home page 

```

Keep images and other resources next to the content that uses them. This enables Hugo image processing and keeps content self-contained.

### Front Matter

Always include at minimum:

```yaml

Title: “Clear, descriptive title” 

Date: 2025-01-15T10:00:00-05:00 

Draft: false 

```

Recommended additional fields:

- `description` or `summary` — for SEO and listings

- `tags` / `categories` (or custom taxonomies)

- `slug` or `url` when the filename should not dictate the URL

- `images` or `featured_image` for Open Graph / social cards

- `build` options when needed (headless pages, list control)

Use archetypes so `hugo new content posts/my-post.md` (or bundle form) produces consistent front matter.

### Headless Content

For content that should not be published as its own page but is reusable:

```yaml

Title: “Reusable block” 

Build: 

  List: never 

  Render: never 

  publishResources: false 

```

Access via `site.GetPage` or `.Resources`.

## Configuration Essentials

Minimal solid starting point (`config/_default/hugo.toml` or root `hugo.toml`):

```toml

baseURL = https://example.com/ 

title = “Site Title” 

languageCode = “en-us” 

enableRobotsTXT = true 

enableGitInfo = true          # useful for lastmod 

 

[pagination] 

  pagerSize = 10 

 

[markup] 

  [markup.goldmark] 

    [markup.goldmark.renderer] 

      Unsafe = false            # only enable if you trust content 

  [markup.highlight] 

    Style = “github” 

    lineNos = true 

 

[outputs] 

  Home = [“HTML”, “RSS”, “JSON”]  # add as needed 

 

[params] 

  Description = “Site-wide description” 

```

- Always set a correct production `baseURL`. Never let preview/deploy URLs leak into production builds (pass via `--baseURL` or environment-specific config).

- Prefer `disableKinds` for unused kinds (e.g. `taxonomy`, `term`, `RSS` if not needed) to reduce build work and avoid thin taxonomy pages.

- For multilingual sites use the languages configuration and keep content under language directories or use content adapters carefully.

## Templates & Partials

- Use `baseof.html` + blocks (`{{ define “main” }}`) for layout inheritance.

- Prefer `partialCached` for any partial whose output does not depend on the current page (header, footer, nav, sidebar, common meta). Provide a meaningful cache key when the partial has variants.

- Keep render hooks (`layouts/_markup/`) lightweight. Heavy logic inside image/link/heading hooks multiplies across every occurrence and slows builds.

- Avoid iterating `.Site.RegularPages` or large collections inside per-page partials without caching — this creates O(n²) work on large sites.

- Profile with `hugo –templateMetrics –templateMetricsHints`.

## Assets & Performance

### CSS / JS pipeline

```go-html-template

{{ $css := resources.Get “scss/main.scss” | toCSS | minify | fingerprint }} 

<link rel=”stylesheet” href=”{{ $css.RelPermalink }}” integrity=”{{ $css.Data.Integrity }}” crossorigin=”anonymous”> 

 

{{ $js := resources.Get “js/main.js” | js.Build | minify | fingerprint }} 

<script src=”{{ $js.RelPermalink }}” integrity=”{{ $js.Data.Integrity }}” defer></script> 

```

- Always `minify` + `fingerprint` (and prefer SRI via `.Data.Integrity`) for production assets.

- Prefer `resources.Concat` then process once rather than many small files.

- For very small critical CSS, consider inlining with `resources.Get … | minify` into a `<style>` tag (trade-off vs caching).

### Images

- Store originals in page bundles or `assets/`.

- Process with Hugo’s image methods (`.Resize`, `.Fit`, `.Fill`, `.Process`) and generate only the widths/formats you actually use in `srcset`.

- Prefer modern formats (WebP, and AVIF when supported) and limit variants.

- Use `loading=”lazy”` and explicit `width`/`height` (or aspect-ratio) to avoid CLS.

- Cache processed images: keep `resources/_gen` warm in CI (restore cache between runs).

### Build flags

Production build:

```bash

Hugo –gc –minify 

```

- `--gc` removes unused cache files.

- Use `--minify` only for production (it has a cost).

- In CI, restore `resources/` (or at least `resources/_gen`) and the module cache for fast warm builds.

## Modules vs Themes

Prefer **Hugo Modules** over the older `themes/` + git submodule pattern:

```toml

[module] 

  [[module.imports]] 

    Path = “github.com/owner/theme-or-module” 

```

- Modules support versioning, recursive imports, and clean overrides.

- Project files always take precedence over module/theme files.

- Use `hugo mod get`, `hugo mod tidy`, `hugo mod graph` for dependency management.

## SEO & Metadata

- Emit a proper canonical URL on every page (many themes omit this).

- Set Open Graph and Twitter Card tags (title, description, image, url). Prefer absolute URLs derived from `baseURL`.

- Generate `sitemap.xml` (built-in) and a sensible `robots.txt`.

- Decide explicitly what to do with taxonomy/term pages: disable, noindex, or invest in them as landing pages.

- Add JSON-LD structured data for articles, organization, breadcrumbs when appropriate.

- Ensure `baseURL` is production-correct at build time so canonicals, sitemaps, and social images do not point at preview domains.

## Development & Deployment Workflow

- Develop with `hugo server -D` (or `--buildDrafts`) and live reload.

- Keep content in Git. Treat `public/` as disposable build output.

- Use CI (GitHub Actions, Cloudflare Pages, Netlify, etc.) to build on push. Cache Hugo modules and `resources/_gen`.

- Pass production `baseURL` and any secrets via environment or config overrides.

- Consider pre-compressing static assets (gzip/brotli) at deploy time if the host does not do it automatically.

- Set long cache TTLs for fingerprinted assets; short or no-cache for HTML.

## Common Pitfalls to Avoid

- Editing theme/module files in place instead of overriding.

- Forgetting page bundles and scattering images in `static/`.

- Running heavy image processing or large page loops on every build without caching.

- Shipping with a preview `baseURL`.

- Leaving unused taxonomies and output formats enabled on large sites.

- Putting business logic or expensive queries inside Markdown render hooks.

- Committing `public/` or large generated `resources/` without a clear caching strategy.

## Quick Reference Commands

```bash

Hugo new project my-site 

Hugo new content posts/my-post/index.md   # leaf bundle 

Hugo server -D 

Hugo –gc –minify 

Hugo –templateMetrics 

Hugo mod tidy 

Hugo mod graph 

```

When in doubt, consult the official docs at <https://gohugo.io/> and prefer built-in features over external build tools unless there is a clear need.
