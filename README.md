<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.group/logo-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.group/logo-dark.png"><img src="https://global.media.stux.group/logo-dark.png" height="100" alt="Stux.Group Logo"></picture>
</p>

# Date Versioning (DateVer)

### *Version numbers that are release dates.*

**Date Versioning** is a versioning standard in which a version number is the date it was released:
`YY.MM.DD`, with `-1`, `-2` and so on for further releases made on the same day. It is created and
maintained by [Stux.Group](https://stux.group), and its home is **[datevers.ing](https://datevers.ing)**.

## Summary

Given a release, its version is:

1. `YY.MM.DD`, the UTC date of the release, with every part two digits (`26.10.01`), or
2. `YY.MM.DD-N` when it is not the first release on that date, where `N` counts the extra releases
   that day, starting at 1 (`26.10.01-1`, `26.10.01-2`, ...).

Later versions always have greater precedence: dates compare in order, and on the same date
`26.10.01` < `26.10.01-1` < `26.10.01-2`. Date Versions are **not** SemVer; the specification
explains the differences and gives a SemVer form for registries that need one.

Read the full specification in [SPEC.md](SPEC.md), at [datevers.ing](https://datevers.ing), or as
plain text at <https://datevers.ing/spec/latest.md> (or <https://datevers.ing/spec.md>) (also [/llms.txt](https://datevers.ing/llms.txt) and
[/datever.json](https://datevers.ing/datever.json) for AI tools and programs).

Using it? Add a badge to your README:

```markdown
[![DateVer](https://img.shields.io/badge/DateVer-YY.MM.DD-0f9f8f)](https://datevers.ing)
```

## This repository

| Path | What it is |
|---|---|
| `SPEC.md` | The specification. The single source of truth; it is never copied into HTML by hand |
| `scripts/build.py` | Renders `SPEC.md` into the templates and writes the whole site to `_site/` |
| `templates/`, `pages/`, `assets/` | Page templates, the legal pages' text, and CSS/JS/icons |
| `CHANGELOG.md`, `VERSION.md` | Release notes and the current version, in Date Versioning itself |

This repository versions itself with Date Versioning: `VERSION.md` holds `26.10.01`, tags are `v26.10.01`.

## How the site is built

`scripts/build.py` (Python 3, with the pinned [`markdown`](https://pypi.org/project/Markdown/) package
in `requirements.txt`) renders `SPEC.md` with the `toc`, `tables`, `fenced_code` and `attr_list`
extensions, so headings get the same anchor ids as on GitHub. It writes `_site/` with:

- `/`, the home page: the specification with a "Next version" and a "Validate" tool
- `/spec.md`, a byte-for-byte copy of `SPEC.md`, and `/spec/<version>/` plus `/spec/<version>.md`, a
  permanent page and file for each version (the version comes from `SPEC.md`'s first heading;
  earlier versions are kept in `spec-archive/`)
- `/spec/latest/` and `/spec/latest.md`, always the current specification (rendered, not a redirect)
- every specification in every format: change the extension of `/spec`, `/spec/latest` or
  `/spec/<version>` to `.md`, `.txt` (plain text), `.json` or `.xml` (structured: metadata, the
  numbered rules and every section) or `.html` (built by `scripts/spec_formats.py`)
- `/llms.txt` and `/datever.json`
- `/changelogs/` (with `/changelog/` redirecting), `/legal/` ("Boring Legal Stuff") and its six pages,
  `/sitemap/`, `sitemap.xml`, `robots.txt` and `404.html`

`.github/workflows/pages.yml` runs the build and deploys `_site/` to GitHub Pages.

## Local development

```
pip install -r requirements.txt
./dev-server.sh                      # builds, then serves _site/ at http://127.0.0.1:8080, DEV_MODE forced on
./dev-server.sh 3000 --no-dev-mode   # another port, and behave like production
./dev-server.sh --lan               # also open it from a phone on your network (prints the addresses)
```

On Windows use `dev-server.bat`. Changes need a rebuild: stop the server and run it again. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Versioning

This repository is versioned with Date Versioning itself: `YY.MM.DD`, the UTC release date, with `-1`, `-2`
and so on for later releases the same day. Releases are committed and tagged on the `test` branch and go live through pull requests from `test` into `staging`, then from `staging` into `main`; see [Branches and going live](CONTRIBUTING.md#branches-and-going-live).

## Releasing

1. Update `CHANGELOG.md` (sections in the order Added, Changed, Fixed, Removed, Security, Deprecated)
2. Bump `VERSION.md` to today's UTC date as a Date Version (`YY.MM.DD`, or `YY.MM.DD-N` if there was already a release today)
3. If the specification changed, update the version in `SPEC.md`'s first heading to match
4. Update this README if relevant
5. Run `./commit.sh` (or `commit.bat`): it reads `VERSION.md`, commits, and tags `vYY.MM.DD`
6. `git push origin test --tags`; the release workflow then publishes a GitHub Release from the
   matching `CHANGELOG.md` section
7. Open a pull request from `test` into `staging` (`gh pr create --base staging --head test`); once it's merged and checked, open one from `staging` into `main` (`gh pr create --base main --head staging`). The site deploys when that one is merged

Work happens on `test` (or a branch off it), never on `main`. Changes reach `main` only through a pull request from `staging`, and `staging` only through one from `test`; the release commit and tag are made on `test` and go live when the pull request is merged.

## License

The specification (`SPEC.md` and the specification pages) is &copy; Stux.Group and licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The website's code and design are
&copy; Stux.Group, all rights reserved. See [LICENSE.md](LICENSE.md).

---

*Date Versioning is a versioning standard created and maintained by [Stux.Group](https://stux.group)
<picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.group/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.group/icon-dark.png"><img src="https://global.media.stux.group/icon-dark.png" height="14" alt="Stux.Group" valign="middle"></picture>.*

"Stux.Group" is the trading name of **Stux Group Ltd**, a company registered in England and Wales (company no. [13160574](https://find-and-update.company-information.service.gov.uk/company/13160574)), registered office 124 City Road, London, EC1V 2NX, England, United Kingdom.
