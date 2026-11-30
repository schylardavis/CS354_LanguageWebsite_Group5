# LiquidHaskell Career Opportunities

A one-page informational website about the jobs that LiquidHaskell and refinement-type skills can lead to. It is a static site, built with plain HTML and CSS. There are no build steps and no dependencies.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Page content and structure |
| `styles.css` | All styling (colors are set as variables at the top) |
| `README.md` | This file |

## Run locally

Open `index.html` in a browser. Nothing needs to be installed.

## Publish with GitHub Pages

1. Push these files to the root of the repository (or to a subfolder; all links are relative).
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**. Select `main` and `/ (root)`, then save.
4. After a minute or two, the site is live at `https://<username>.github.io/<repo>/`.

## Fitting into a team site

- **As a subpage:** put the folder in the team repo (for example `/liquidhaskell/`) and link to `liquidhaskell/index.html` from the team's main page.
- **Shared styling:** to match the team's look, edit the `:root` variables at the top of `styles.css`, or swap in the team's stylesheet.
- **Navigation:** the header links point to sections on this page. Add a link back to the team home page in `<nav>` if needed.

## Credits

Content was researched in November 2026. Job listings change often, so check employer career pages for current openings. Sources are listed at the bottom of the page.
