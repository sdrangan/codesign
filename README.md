# NSF Co-Design Project Website

Source for the project website for the NSF NeTS Medium award *Energy-Efficient and
Reconfigurable Wireless Networks through Hardware-Algorithm Co-Design* (NYU).

Published at <https://sdrangan.github.io/codesign>.

## Structure

| File | Purpose |
| --- | --- |
| `index.md` | Project overview, thrusts, broader impacts, products |
| `people.md` | Investigators and short bios |
| `_config.yml` | Jekyll config (just-the-docs remote theme, NYU color scheme) |
| `_sass/color_schemes/nyu.scss` | NYU violet palette variables |
| `_sass/custom/custom.scss` | Small style overrides (imported last by the theme) |
| `assets/images/new-regime.png` | Figure 1 from the proposal |

## Publishing

1. Push this directory to `github.com/sdrangan/codesign`.
2. In **Settings → Pages**, set the source to *Deploy from a branch* → `main` / `(root)`.

The theme is pulled with `remote_theme`, which GitHub Pages supports natively, so no
`Gemfile` or build step is required.

## Before submitting the annual report

- Add students/postdocs to `people.md` and any publications to the Products section of
  `index.md`.
