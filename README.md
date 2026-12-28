# Hestia Pure

Hestia Pure is a simple Hugo theme built with Pure.css.

[Live demo](https://diwao.github.io/hestia-pure/)

![screenshot](https://raw.githubusercontent.com/diwao/hestia-pure/master/static/image/theme/screenshot.png)

## Requirements

- Hugo 0.161.1 or newer (tested with 0.161.1 and 0.173.2)
- Use the latest security-patched Hugo release for production sites
- No external asset build step is required

## Installation

Clone this repository into your Hugo site's `themes` directory:

```sh
git clone https://github.com/diwao/hestia-pure.git themes/hestia-pure
```

Then set the theme in your site configuration:

```toml
theme = "hestia-pure"
```

## Configuration

The recommended configuration shape is:

```toml
baseURL = "https://example.com/"
locale = "en-US"
title = "Example Site"
theme = "hestia-pure"

[params]
description = "A short description of your site."
keywords = "hugo,theme,blog"
twitter = "example"
github = "example"
facebook = "example"
googleAnalytics = "G-XXXXXXXXXX"
googleCustomSearch = "xxxxxxxxx"

[params.author]
name = "Your Name"
profile = "A short profile shown in the footer."
image = "image/theme/author.png"
```

If upgrading an existing site, replace the removed `languageCode` configuration key with `locale`. For compatibility, the theme still reads the legacy lowercase `googleanalytics` and `googlecustomsearch` parameter names. Author information should use `[params.author]` on current Hugo versions; the legacy top-level `[author]` configuration is no longer supported.

## Development

CSS is maintained directly in `static/css/style.css`.

You can run the bundled example site with:

```sh
hugo server --source exampleSite --themesDir ../.. --theme hestia-pure --logLevel info
```

The Hugo build workflow tests the minimum supported and current verified Hugo releases on PRs and branch pushes. It does not deploy the example site.

The separate **Demo site** workflow builds the example on pull requests and publishes to GitHub Pages only from `master`. Enable GitHub Actions as the Pages publishing source in the repository settings before the first deployment.

## License

MIT License

## Author

Daisuke Iwao
