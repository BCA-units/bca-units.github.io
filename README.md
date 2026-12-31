# BCA units landing page

The front page of <https://bca-units.github.io/>. It lists every BCA unit and links to each unit's own site.

## Add or change a unit

1. Open `units.yml` on github.com and click the pencil.
2. Edit the unit. To link its site, add a `site:` line under the semester.
3. Commit. The page rebuilds itself and is live a few minutes later. The **Actions** tab shows progress and any error.

At the start of each semester, check the coordinators against the current BCA Program Outline.

## Files

| File | What it does |
|---|---|
| `units.yml` | The list of units. The only file that needs regular editing |
| `index.qmd` | The heading, introduction and footer |
| `units.ejs` | Turns `units.yml` into the table |
| `styles.scss`, `_brand.yml` | Layout, colours and fonts |
| `.github/workflows/publish.yml` | Builds and publishes the page |

To preview on your computer, run `quarto preview` in this folder (Quarto 1.10 or later).
