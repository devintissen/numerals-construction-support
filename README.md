# Numerals: Construction Calculator support

Support site and privacy policy for **Numerals: Construction Calculator**, the construction calculator for Mac and Windows on the Mac App Store and the Microsoft Store.

- **Support:** https://devintissen.github.io/numerals-construction-support/
- **Privacy policy:** https://devintissen.github.io/numerals-construction-support/privacy.html
- **Contact:** numeralssupport@gmail.com
- **Security:** see [SECURITY.md](SECURITY.md)

Looking for the free, open-source Numerals? It lives at [devintissen/Numerals](https://github.com/devintissen/Numerals).

## Editing the site

GitHub Pages builds the site from this repository's `main` branch (Settings → Pages → Deploy from a branch → `main`, `/ (root)`).

| File | What it is |
|---|---|
| `index.md` | The support page (App Store Connect **Support URL**) |
| `privacy.md` | The privacy policy (App Store Connect **Privacy Policy URL**; Microsoft Partner Center) |
| `SECURITY.md` | How to report a security problem, and how Numerals protects users |
| `_config.yml` | Site title and the contact email used on every page |
| `_layouts/default.html` | The header and footer around every page |
| `assets/style.css` | The look: dark background, Anton headings, blue accent |

To change the contact email everywhere, edit `email:` in `_config.yml` (and the address in `SECURITY.md`).

Fonts: Inter and Anton, both under the SIL Open Font License (see `assets/fonts/`).

Copyright © 2026 Devin Tissen. All rights reserved.
