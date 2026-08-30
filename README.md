# SEO Inspector

A single-file SEO audit panel that runs on any page from a browser bookmark. No extension, no permissions, no build step, no tracking.

Click the bookmark and an audit panel opens over the current page: on-page metadata, indexability, structured data, social tags, heading structure, image alt coverage, `robots.txt` rules, and the live redirect chain for the canonical URL.

Click it again to close.

## Why a bookmarklet

SEO extensions want broad host permissions, run on every tab, and break when a vendor changes their pricing model. This is ~12 KB of vanilla JavaScript that only executes when you deliberately click it, on the one page you are looking at. Nothing is sent anywhere.

## What it checks

**Core metadata** — title and length, meta description and length, canonical (with self-reference check), meta robots, viewport, charset, `lang`.

**Indexability** — `noindex` / `nofollow` directives from both the meta tag and the `X-Robots-Tag` response header, plus whether the canonical actually resolves.

**robots.txt** — fetches and parses `/robots.txt`, resolves which rules apply to the current path, and surfaces declared sitemaps.

**Redirect chain** — follows the canonical URL and reports the hops, so you can see silent 301 chains and canonical targets that redirect away.

**Structured data** — every `application/ld+json` block, parsed, with `@type` surfaced.

**Social** — Open Graph and Twitter card tags, flagging what is missing.

**Content structure** — heading outline (H1 through H6, with multiple-H1 and skipped-level warnings), approximate word count, image count and how many lack `alt` text.

**hreflang** — declared alternates and whether a self-reference and `x-default` are present.

## Install

Open [`install.html`](install.html) in a browser and drag the button to your bookmarks bar.

Or do it manually: create a new bookmark and paste the contents of [`dist/bookmarklet.txt`](dist/bookmarklet.txt) as the URL.

## Notes on how it works

The panel renders inside a **shadow root**. Early versions injected plain DOM and inherited the host page's CSS, which broke the layout on sites with aggressive global styles (wide tables, forced `box-sizing`, resets on `*`). Shadow DOM isolation fixed it: host styles cannot reach in, and the panel's styles cannot leak out onto the page being audited.

`robots.txt` and the redirect chain are fetched same-origin with `cache: 'no-store'`, so results reflect the live server response rather than anything the browser had cached.

The panel is responsive and constrains its own width, so it stays usable on narrow viewports and does not force horizontal scroll on the underlying page.

## Limitations

- Cross-origin canonical targets cannot always be followed, since the redirect trace is subject to CORS.
- It reads the **rendered** DOM. For a JavaScript-heavy page this is usually what you want, but it is not what a non-rendering crawler sees.
- It does not crawl. It audits the single page you are on.

## License

MIT. See [LICENSE](LICENSE).
