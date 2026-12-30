# Publishing Insight

The project uses [GitHub Pages](https://stackiid.github.io/insight-magazine/) at the path `/insight-magazine/`. It serves static files directly.

## Repository layout

Place `index.html` at the root of the publishing source, alongside `styles/`, `assets/`, `sitemap.xml`, and `robots.txt`. If you extracted the ZIP, copy the contents of its project folder into the repository. An extra enclosing folder changes the public paths.

For branch-based publishing, select the branch containing the site and its root folder under **Settings → Pages**. An existing deployment that already serves this directory can keep its current settings.

## Search metadata

The canonical link, `og:url`, and both JSON-LD records refer to the public homepage. The [sitemap](../sitemap.xml) contains that one address. Placeholder links have no separate pages to index.

Crawlers look for `/robots.txt` at the host root. The [project file](../robots.txt) under `/insight-magazine/` cannot set policy for `stackiid.github.io`. To advertise the sitemap from the host root, add its address to the host's own robots file if you manage it.

When moving to another host or path, update the absolute URLs in [index.html](../index.html), the sitemap, and the crawler directives together. Keep the trailing slash on the homepage URL.

## Sharing artwork

Open Graph and X cards point to [assets/social-preview.jpg](https://stackiid.github.io/insight-magazine/assets/social-preview.jpg). The 2400 × 1260 JPEG also appears as the homepage image in the structured data. The full-page screenshot in `assets/insight-magazine.png` serves as a separate reference.

When changing the cover, update both image descriptions and the sharing copy. If the file name or dimensions change, update the Open Graph fields, X image URL, and JSON-LD image record to match.

The GitHub repository has a separate **Social preview** setting. Upload the 1280 × 640 PNG there. The 1000 × 658 WebP is sized for the portfolio and belongs with the portfolio assets.

## Verification

1. Open the [homepage](https://stackiid.github.io/insight-magazine/) and check that the stylesheet and tab icon load from the project directory.
2. View the page source. Confirm the canonical link and `og:url` match the homepage and that `og:image` and `twitter:image` point to the same public JPEG.
3. Open the [preview image](https://stackiid.github.io/insight-magazine/assets/social-preview.jpg) directly. It should return an image with the cover story title.
4. Open the [published sitemap](https://stackiid.github.io/insight-magazine/sitemap.xml) and check that its only entry is the homepage.

For a missing image or a stale sharing card, see [Support](../SUPPORT.md).
