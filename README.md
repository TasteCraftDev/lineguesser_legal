# lineguesser_legal

Public legal & support pages for the LineGuesser iOS app, published via GitHub Pages at https://akarumeidesu.github.io/lineguesser_legal/

| Page | URL |
|---|---|
| Landing / support | `/` |
| Terms of Use | `/terms/` |
| Privacy Policy | `/privacy/` |
| Data Sources & Attribution | `/data-sources/` |

These URLs are referenced from the app (`LineGuesser/LegalLinks.swift` in the private `akarumeidesu/LineGuesser` repo) and from the App Store listing — don't rename pages without updating the app.

## Editing

Pages are plain Markdown rendered by GitHub Pages (Jekyll, Primer theme, configured in `_config.yml`). Edit the `.md` files and push to `main`; Pages redeploys automatically in a minute or two. When you make a material change to Terms or Privacy, update the "Effective date" line at the top of the page.

The dataset tables in `data-sources.md` list every chart that appears in the game: the `scripts/challenge_catalog.py` entries (with their sections) whose names occur in the main repo's `DataSources/*.json`. Regenerate them whenever the challenge data is rebuilt.
