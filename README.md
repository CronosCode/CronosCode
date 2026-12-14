# CronosCode

Daniel Branysh’s personal site, built with Jekyll. The homepage is a custom, responsive portfolio covering engineering, data science, writing, and contact information.

## Edit the homepage

- `_pages/about.md`: homepage content and links.
- `_layouts/studio.liquid`: document metadata, navigation, and footer.
- `assets/css/studio.css`: colors, typography, responsive layouts, and CSS illustrations.
- `assets/img/cronoscode.svg`: old site icon (studio layout).
- `assets/img/cronoscode-logo.svg`: site logo and tab icon. `og-card.png` is the 1200x630 share image.

The homepage uses system fonts and local assets, with no JavaScript or external font dependencies. It includes keyboard focus styles, a skip link, and reduced-motion support. Existing secondary pages retain the al-folio layouts.

## Preview and build

With Ruby 3.3.5 and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000/CronosCode/` (the configured base path). For a production build:

```sh
JEKYLL_ENV=production bundle exec jekyll build
```

The existing GitHub Actions workflow builds the site and publishes `_site` when changes are pushed to `main` or `master`. For another self-hosted destination, serve the generated `_site` directory and set `url` and `baseurl` in `_config.yml` to match that destination. Do not serve the source repository directly.

## Design refresh validation

The homepage was previewed in Chrome at 1440, 768, 390, and 320 pixel widths. All four passed checks for horizontal overflow, loaded styles, and navigation anchors; desktop and phone screenshots were also reviewed. Local asset paths and unique heading/anchor IDs were checked. Ruby/Jekyll was unavailable in the editing environment, so the full Jekyll build still needs to pass in CI or a Ruby environment before deployment.

The legacy theme is [al-folio](https://github.com/alshedivat/al-folio); its license remains in `LICENSE`.
