# Editing an issue

All stories, dates, rankings, and category counts are written directly in [index.html](../index.html). The sample issue includes fictional claims about real organizations. Verify and replace that copy before using the layout for reporting.

## Cover story

1. Update the masthead date in `.nav-date` and the issue number in `.hero-issue`. The masthead date and the story publication date are independent.
2. Edit the single `h1.hero-headline` and its summary in `.hero-deck`. Keep the headline understandable on its own because the summary disappears on small screens.
3. Update `.hero-author`, `.hero-date`, and `.hero-read`. Pair each visible date with a matching machine-readable value, as in `<time datetime="2026-05-03">May 3, 2026</time>`.
4. Replace the photograph and its `alt` text together. Keep eager loading on the cover and lazy loading on the other photographs. Check the subject and headline contrast at phone and desktop widths.

The sharing artwork carries the cover story title. When the lead changes, review the [preview image and its description](DEPLOYMENT.md#sharing-artwork).

## Story placement

| Section       | Markup           | Editing notes                                                                                |
| ------------- | ---------------- | -------------------------------------------------------------------------------------------- |
| Featured      | `.featured-grid` | Keep the lead in `.card--large` and the two supporting stories in `.card--small`.            |
| Latest        | `.article-row`   | Update the thumbnail, category, headline, summary, author, date, and reading time as a unit. |
| Trending      | `.trending-item` | Move the whole list item, then renumber `.trending-item-num` from 01 to 05.                  |
| Editor's Pick | `.pick-card`     | Review the image, category, headline, byline, and reading time.                              |
| Explore       | `.cat-block`     | Change the label, lead link, and `.cat-block-count` together. The count is entered by hand.  |

Match the topic label to its styling. For a Design story in Latest, keep `article-row-cat` and add `article-row-cat--design`. In Explore, the corresponding modifier is `cat-block--design`.

## Breaking headlines

The ticker moves half the width of `.ticker-inner` over 55 seconds. Its second half repeats the first so that the final frame lines up with the opening frame.

1. Edit the first six `.ticker-item` links. Keep the `.ticker-bullet` separator after each link, including the last one.
2. Copy the complete sequence over the second set. Match the order, text, destinations, and separators.
3. Preview one full loop with motion enabled. If the strip jumps, compare the two sets before changing the animation in [style.css](../styles/style.css).

Use the [review checklist](../CONTRIBUTING.md#reviewing-the-homepage) to check the issue at narrow and wide widths.
