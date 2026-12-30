# Contributing to Insight

Insight is a static magazine homepage. The entire issue lives in [index.html](index.html) and the layout lives in [styles/style.css](styles/style.css). There is no package installation or build command.

## Preparing a change

1. Follow [Getting Started](README.md#getting-started) to open a local copy.
2. Create a branch for the change. Keep unrelated formatting out of the diff.
3. For editorial changes, follow the [content guide](docs/CONTENT_MANAGEMENT.md). For layout changes, check the shared properties in `:root` before adding a new color or spacing value.
4. If the cover changes, review the [sharing metadata](docs/DEPLOYMENT.md#sharing-artwork) with it.

## Reviewing the homepage

Use the browser's responsive view to check both sides of each breakpoint. The project has no automated test suite.

| Check                 | What to look for                                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 1,101 px and 1,100 px | The lead feature moves above the two smaller cards.                                                                 |
| 861 px and 860 px     | The sidebar moves below Latest and the masthead date disappears.                                                    |
| 601 px and 600 px     | The cover summary disappears and Explore stacks vertically.                                                         |
| Phone width           | Scroll the topic bar to This Week. Check that long headlines wrap inside their cards.                               |
| Keyboard              | Use Tab and Shift+Tab to follow the focus outline through navigation, stories, and newsletter controls.             |
| Motion                | Hover over the moving headlines to pause them. With reduced motion enabled, reload and check that the ticker stops. |

## Submitting a pull request

Describe the reason for the change, the affected sections, and the checks you ran. For layout work, include the viewport widths you tried. For new photographs, include the source and review the alternative text against the actual crop.
