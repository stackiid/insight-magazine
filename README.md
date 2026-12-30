# Insight - Technology & Ideas

![HTML5](https://img.shields.io/badge/HTML-5-E34F26)
![CSS3](https://img.shields.io/badge/CSS-3-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-none-lightgrey)

Insight is the homepage of a fictional digital magazine covering technology, design, startups, and culture. The issue opens with _The Intelligence Architects_, a cover story about the science of machine consciousness.

The entire layout uses HTML and CSS, including the scrolling headlines, sticky sidebar, and responsive story grids.

## Live Demo

[https://stackiid.github.io/insight-magazine/](https://stackiid.github.io/insight-magazine/)

## Table of Contents

- [Features](#features)
- [Page Sections](#page-sections)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Design System](#design-system)
- [Responsive Design](#responsive-design)
- [Accessibility](#accessibility)
- [SEO](#seo)
- [Performance Considerations](#performance-considerations)
- [Known Limitations](#known-limitations)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Features

- A sticky masthead with the issue date, a centered wordmark, and a topic bar that scrolls horizontally on narrow screens
- A full-width cover photograph with a gradient behind the headline, summary, and byline
- A featured grid that pairs one lead article with two smaller stories
- A CSS news ticker that pauses when the pointer rests over the headlines
- A reading column with article summaries beside a sticky sidebar for ranked stories and editorial picks
- Four illustrated topic panels with article counts and headline links
- Staggered entrances for the cover and cards, with shorter animations for readers who prefer reduced motion

## Page Sections

| Order | Section     | Content                                                                      |
| ----- | ----------- | ---------------------------------------------------------------------------- |
| 1     | Navigation  | Masthead, reader controls, seven topics, and This Week                       |
| 2     | Cover story | Issue number, headline, summary, author, date, and reading time              |
| 3     | Featured    | A lead article and two supporting stories                                    |
| 4     | Breaking    | Six headlines on a continuous loop                                           |
| 5     | Latest      | Four article summaries and a Load More Stories button                        |
| 6     | Sidebar     | Five trending stories, Editor's Pick, and The Weekly Brief                   |
| 7     | Explore     | Artificial Intelligence, Design, Startups, and Hardware                      |
| 8     | Footer      | Publication details, social links, Topics, Company, Readers, and legal links |

## Tech Stack

| Component   | Implementation                                                                     |
| ----------- | ---------------------------------------------------------------------------------- |
| Markup      | HTML5 with `nav`, `section`, `main`, `article`, `aside`, and `footer`              |
| Styling     | CSS Grid, Flexbox, custom properties, `clamp()`, sticky positioning, and keyframes |
| Type        | Cormorant Garamond and Syne from Google Fonts                                      |
| Icons       | Font Awesome from cdnjs                                                            |
| Photography | Pexels                                                                             |

The page runs without JavaScript, a build step, or a backend.

## Project Structure

| Path                                                     | Purpose                                                       |
| -------------------------------------------------------- | ------------------------------------------------------------- |
| [index.html](index.html)                                 | Homepage content, search metadata, and sharing cards          |
| [styles/style.css](styles/style.css)                     | Design tokens, components, animations, and responsive layouts |
| `assets/favicon.png`                                     | Browser tab icon                                              |
| `assets/insight-magazine.png`                            | Full-page screenshot for reference                            |
| `assets/social-preview.jpg`                              | Cover artwork for shared links                                |
| [sitemap.xml](sitemap.xml)                               | Public homepage URL                                           |
| [robots.txt](robots.txt)                                 | Crawler directives and sitemap location for root hosting      |
| [CONTRIBUTING.md](CONTRIBUTING.md)                       | Change review and testing checklist                           |
| [SUPPORT.md](SUPPORT.md)                                 | Troubleshooting and issue reports                             |
| [docs/CONTENT_MANAGEMENT.md](docs/CONTENT_MANAGEMENT.md) | Editing the issue, stories, and ticker                        |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)                 | GitHub Pages setup and preview checks                         |
| [LICENSE](LICENSE)                                       | MIT license terms                                             |

## Prerequisites

Use a modern browser with internet access to load the photographs, fonts, and icons. Python 3 is optional for local serving.

## Getting Started

Clone the repository or extract the ZIP and open the folder containing `index.html`.

```bash
git clone https://github.com/stackiid/insight-magazine.git
cd insight-magazine
```

Open `index.html` directly in a browser. To preview the site over HTTP, run the following command from the project folder.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit [the local homepage](http://127.0.0.1:8000/). Press `Ctrl+C` in the terminal to stop the server.

## Design System

The `:root` block in [styles/style.css](styles/style.css) defines the shared palette, typefaces, spacing, and motion.

| Group      | Defaults                                                                         |
| ---------- | -------------------------------------------------------------------------------- |
| Color      | Warm paper (`#f7f3ec`), dark ink (`#0e0c0a`), and red accents (`#c8392b`)        |
| Typography | Cormorant Garamond for the masthead and headlines, Syne for body copy and labels |
| Layout     | 1,240 px maximum content width, 24 px gutters, and 72 px between sections        |
| Motion     | `--t-fast`, `--t-mid`, and `--t-slow` set transition speeds                      |
| Depth      | `--shadow-sm` through `--shadow-lg` and `--shadow-lift` control elevation        |

Size modifiers such as `card--large` determine layout. Topic modifiers such as `article-row-cat--design` and `cat-block--design` carry the same topic color across sections.

## Responsive Design

| Viewport       | Layout                                                                                                                              |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Above 1,100 px | The large feature sits beside two stacked cards. Latest shares a row with a 320 px sidebar. Explore has four columns.               |
| Up to 1,100 px | The large feature spans both columns above the smaller cards. The sidebar narrows to 280 px and Explore uses two columns.           |
| Up to 860 px   | The date disappears from the masthead. Featured stacks vertically and the sidebar moves below Latest. Footer links use two columns. |
| Up to 600 px   | The cover summary disappears, article thumbnails shrink to 100 × 72 px, and Explore becomes a single column.                        |

## Accessibility

- The document declares English as its language and uses named landmarks, descriptive image alternatives, and machine-readable dates.
- Icon links have accessible names. Decorative separators and icons use `aria-hidden`.
- Keyboard users can focus cards, article rows, and trending items. The stylesheet highlights keyboard focus with `:focus-visible`.
- The `prefers-reduced-motion` rule shortens transitions and limits animations to one brief pass.

The ticker pauses on hover. It has no dedicated pause control for keyboard or touch users.

## SEO

The canonical URL is [https://stackiid.github.io/insight-magazine/](https://stackiid.github.io/insight-magazine/). The sitemap lists this single page. The description identifies the site as a magazine demo.

Open Graph and X cards share a 2400 × 1260 JPEG. The JSON-LD describes the site and its homepage as `WebSite` and `WebPage`. See the [deployment guide](docs/DEPLOYMENT.md) for image checks and hosting details.

## Performance Considerations

- The browser requests the cover photograph eagerly and lazy-loads the other 12 photographs.
- The page opens early connections to Google Fonts and uses `display=swap` so fallback text can appear while fonts load.
- The stylesheet controls image dimensions. The `img` elements omit explicit width and height attributes.
- The screenshot and sharing artwork are separate from the photographs displayed on the homepage.

## Known Limitations

- Headlines, bylines, dates, article counts, and rankings are sample content. Some stories mention real people and companies. Replace the fictional material before publishing it as reporting.
- All page links point to `#`. Article pages, topic archives, search, saved stories, and pagination are outside the demo.
- Subscribe and The Weekly Brief show the signup design. The page does not submit or store email addresses.
- On narrow phones, the Subscribe button can extend past the right edge of the masthead.
- The issue date and the ticker headlines stay the same until someone [edits the HTML](docs/CONTENT_MANAGEMENT.md).

## License

[MIT License](LICENSE). Copyright © 2026 Ubaid Ahmad.

## Acknowledgements

- [Pexels](https://www.pexels.com) for photography
- [Google Fonts](https://fonts.google.com) for Cormorant Garamond and Syne
- [Font Awesome](https://fontawesome.com) for icons
