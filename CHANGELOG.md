# Changelog

This file records notable changes to the ICHU website.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Changes are collected under Unreleased until a release is tagged.

## Unreleased

## [1.1.0] - 2026-12-04

### Changed

- Embed the About the Team video from YouTube on the Web & Media page.

## [1.0.0] - 2026-12-02

### Changed

- The About the Product video is embedded from YouTube on the Web & Media page.

## [0.1.3] - 2026-11-15

### Changed

- The home hero call to action now links directly to the ICHU web app.

## [0.1.2] - 2026-11-15

### Added

- SharePoint playback links for the About the Team and About the Product videos, with English and Spanish labels.

## [0.1.1] - 2026-11-14

### Fixed

- GitHub Pages publishes shared fragments with underscore-prefixed filenames, restoring the header, footer, logos, and icon initialization.
- The recovery page resolves styles, scripts, images, and navigation under the GitHub Pages project path, including nested missing URLs.

## [0.1.0] - 2026-11-07

### Added

- English and Spanish translations with a saved language preference.
- A localized 404 page with recovery navigation and theme controls.
- Contributor guidance and a proprietary license.
- Commit message hook and Git Flow pull request checks to enforce branch and Conventional Commits conventions.
- Git mailmap to unify contributor identities.

### Changed

- The 404 page reuses the shared navigation, footer, controls, and stylesheet.
- Page interactions use feature initializers and shared animation, overlay, and chat helpers.
- Shared fragment links resolve from the site root on nested recovery routes.
- English is the default language, with Spanish available through the language selector.
- Translation resources use nested semantic keys in the root `locales/` directory.
- Displayed times and numbers follow the selected locale.
- Contribution guide aligned with the team's Git Flow, Conventional Commits and Semantic Versioning conventions.

### Removed

- Spanish copies of the repository guides and the `readme/` directory.
- The custom locale validation script and its GitHub Actions workflow.

### Fixed

- Shared header and footer fragments resolve from the page deployment path.
- Page content remains visible when shared fragments, translations, or scripts fail to initialize.
- The mobile contact action closes the menu and restores page scrolling.
- Chat suggestions receive replies for their selected topic, including IoT sensors.
- Phone validation rejects values without enough digits while accepting common separators.
- Narrow screens no longer show horizontal overflow in the audience sections.
- The walkthrough and media pages have main headings with their existing appearance.
- Translations load correctly on standalone pages and nested recovery URLs.
- Every page includes a keywords meta tag for search engines.
