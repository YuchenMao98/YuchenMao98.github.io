# Yuchen Mao — Academic Homepage

Source of <https://yuchenmao98.github.io/>, a small static site served by GitHub Pages
from the `main` branch. There is no build step: editing a file and pushing publishes it.

## Pages

| File | Content |
| --- | --- |
| `index.html` | Profile, short biography, contact and structured profile data |
| `research.html` | Research overview |
| `publications.html` | Journal articles and working papers |
| `404.html` | Shown for unknown addresses |
| `about.html` | Redirect to the home page, kept for old links |
| `styles.css` | Shared responsive styles |
| `robots.txt`, `sitemap.xml` | Search-engine discovery |

## Release checklist

1. Update the footer month on all three pages, `lastmod` in `sitemap.xml`, and `dateModified` in `index.html`.
2. If `styles.css` changed, change the `?v=` cache key in every page.
3. Check that structured data parses, local links resolve, and the pages do not overflow at 390 px and 1440 px.

Fonts under `assets/fonts/` are covered by `assets/fonts/LICENSE-charter.txt`.
