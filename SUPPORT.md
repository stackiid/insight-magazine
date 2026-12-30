# Support

Start with the [live demo](https://stackiid.github.io/insight-magazine/) or open a [local copy](README.md#getting-started). The homepage presents a single sample issue.

## Common questions

### Why does a story link return to the top?

The story, navigation, and footer links use `href="#"`. The repository contains one homepage. There are no separate articles or topic archives to open.

### Why can I enter an email address but never receive a newsletter?

The Weekly Brief shows the signup layout. Its input and button sit outside a form and have no submission handler. The site collects no addresses. Search, Saved articles, Subscribe, and Load More Stories are also display controls.

### Why do the photos or icons disappear?

If the layout is intact, check the browser's Network panel for failed requests to Pexels, Google Fonts, or cdnjs. If the page has lost all styling, check that the `styles` folder sits next to `index.html` and contains `style.css`. Extract the whole ZIP before opening the page.

### Why is the cover summary missing?

The layout hides the cover summary at 600 px and below. Widen the window to see it beneath the headline.

### Why do breaking headlines repeat?

The Breaking strip repeats its six headlines so it can loop. If the two sets differ, follow the [ticker instructions](docs/CONTENT_MANAGEMENT.md#breaking-headlines).

### Why does a shared link show an older cover?

Check the [published image and page source](docs/DEPLOYMENT.md#verification) first. A social platform may keep a cached copy after the site changes. The GitHub repository preview has its own upload.

## Reporting a problem

[Open an issue](https://github.com/stackiid/insight-magazine/issues) with the affected section, page URL or local setup, browser, viewport width, and steps to reproduce it. Include what you expected and what appeared. For missing assets, include the failing URL and response status.
