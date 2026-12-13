# TastingSets

Overview of the contents of various tasting sets (e.g. advent calendars): which bottle number contains which spirit, and statistics over all sets. The site is generated as static HTML and published with GitHub Pages. The data model is prepared for a later dynamic web app with MongoDB.

The full design is described in [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md).

## Quick start

Requires [uv](https://docs.astral.sh/uv/).

```sh
uv sync                       # install dependencies
uv run pytest                 # run the tests
uv run pytest --cov=tastingsets --cov-report=term-missing  # tests with coverage
uv run tastingsets validate   # check the data in data/
uv run tastingsets build      # generate the site into dist/
python -m http.server -d dist # local preview, see http://localhost:8000/de/
```

Commands:

| Command | Purpose |
| --- | --- |
| `tastingsets validate [--data DIR] [--strict]` | Validates all data files. Exit code 1 on errors (with `--strict` also on warnings). Inside GitHub Actions, findings are also printed as annotations. |
| `tastingsets build [--data DIR] [--out DIR] [--base-url /TastingSets/] [--languages LANG ...] [--require-imprint]` | Validates and generates the static site. By default, builds every language with a JSON file in `src/tastingsets/locales/`; `--languages` selects a subset. Aborts on errors. The legal notice is read from environment variables, see [Legal notice](#legal-notice-impressum); `--require-imprint` aborts if they are missing. |
| `tastingsets schema [--out DIR]` | Writes the JSON schemas to `schemas/` (optional, editor support only, see [Editor support](#editor-support-optional)). |

## Data model

Each folder under `data/` is one collection (= later one MongoDB collection). Inside a folder, all `*.json` files are loaded in alphabetical order, so a collection may be split over many files (`a-m.json`, `n-z.json`, ...). A file contains one object or a list of objects. Every document has an `_id` that is a lowercase slug (`ardbeg`, `ardbeg-10`).

| Folder | Document | Fields |
| --- | --- | --- |
| `data/categories/` | kind of spirit | `_id`, `names` (language → name, default language required) |
| `data/distilleries/` | distillery | `_id`, `name`, `display_name`?, `country` (ISO 3166-1 alpha-2 such as `DE`, or ISO 3166-2 such as `GB-SCT`), `region`? (free text for non-ISO regions such as `Islay` or `Speyside`, not translated, used for the region statistics, compared case-insensitively) |
| `data/spirits/` | spirit | `_id`, `name`, `display_name`?, `category_id`, `abv` (0–100), `distillery_id`?, `distillery_name`?, `url`? |
| `data/tasting_sets/` | tasting set | `_id`, `names` (language → name, default language required), `year`?, and **either** `members` **or** `groups` |

A *set member* is embedded in its tasting set: `member_id` (string), `spirit_id`.

- `member_id` is unique inside a set (also across groups). Across sets, a member is identified by its fully qualified name `<set_id>/<member_id>`, e.g. `advent-2026/24`.
- **Names:** distillery and spirit names are proper nouns and are not translated (`name`, optional `display_name`). Tasting set names and group names/descriptions are localized (`names`, `description`), because they are descriptive text.
- **Groups (optional):** a set can be divided into display-only sub-groups, e.g. 4 groups of 3 bottles. Instead of `members`, the set then has `groups`, each with `group_id`, `names` (language → name, default language required), `description`? (same format) and its own `members`. So either all bottles of a set are in a group or none. Groups are shown on the set page (header row per group plus a sentence like "2 groups of 3 bottles each") and as a count on the overview page. They have no influence on statistics. Order is preserved: groups as defined, members as in the file.

```json
{
  "_id": "advent-2026",
  "names": { "de": "Adventskalender 2026", "en": "Advent Calendar 2026" },
  "groups": [
    {
      "group_id": "wine-finish",
      "names": { "de": "Weinfinish", "en": "Wine finish" },
      "description": { "de": "Gereift in Weinfässern" },
      "members": [
        { "member_id": "1", "spirit_id": "ardbeg-10" },
        { "member_id": "2", "spirit_id": "ardbeg-uigeadail" }
      ]
    }
  ]
}
```
- A spirit needs `distillery_id` **or** `distillery_name`. If the distillery has no entry in `data/distilleries/`, only give `distillery_name`; this is allowed but produces the warning `MISSING_DISTILLERY_ENTRY`. A `distillery_id` that does not exist is an error (probably a typo).
- Unknown fields are rejected, so typos in field names are found.

### Languages

The default language is defined once in `src/tastingsets/languages.py` (currently `de`). It is required in every localized field (`names`, `description`), it is the fallback for localized content and UI strings, it must always be built, and `/index.html` redirects to it. To use another default language (e.g. Spanish), change `DEFAULT_LANGUAGE`, add `src/tastingsets/locales/es.json` with the same keys as the other locale files, and add the language to all localized fields in `data/` (`uv run tastingsets validate` lists every affected document).

### Validation

| Severity | Code | Meaning |
| --- | --- | --- |
| error | `INVALID_JSON` | file is not valid JSON |
| error | `SCHEMA` | a document violates the data model |
| error | `DUPLICATE_ID` | `_id` used twice in a collection (also across files) |
| error | `DUPLICATE_MEMBER_ID` | `member_id` used twice in one set (also across groups) |
| error | `DUPLICATE_GROUP_ID` | `group_id` used twice in one set |
| error | `UNKNOWN_CATEGORY` / `UNKNOWN_DISTILLERY` / `UNKNOWN_SPIRIT` | reference to a non-existing document |
| warning | `MISSING_DISTILLERY_ENTRY` | spirit names a distillery that has no entry |
| warning | `DISTILLERY_NAME_MATCHES_ENTRY` | `distillery_name` equals an existing distillery; use `distillery_id` |
| warning | `UNUSED_SPIRIT` | spirit is not part of any set |

## Adding data

- **New spirit:** add an object to a file in `data/spirits/` (or create a new file there). Use `distillery_id` if the distillery exists in `data/distilleries/`, otherwise `distillery_name`.
- **New tasting set:** create `data/tasting_sets/<set-id>.json` with `names` and the members in the order they should be displayed. Use `groups` instead of `members` if the set consists of sub-groups.
- Run `uv run tastingsets validate` before pushing. This is the actual data check: it uses the Pydantic models, so it also finds problems that JSON schemas cannot express (references between files, duplicate ids, country codes, ...).

### Editor support (optional)

VS Code can validate and auto-complete the data files while you type. For that, generate the JSON schemas once:

```sh
uv run tastingsets schema
```

`.vscode/settings.json` maps each folder in `data/` to its schema in `schemas/`. The `schemas/` folder is generated from the Pydantic models, ignored by git and not needed for `validate`, `build`, tests or CI. Run the command again after changing `src/tastingsets/models.py`. Without the schemas, VS Code simply shows no hints.

## Versioning and releases

The package version is not stored in `pyproject.toml`. It is derived from Git tags of the form `vX.Y.Z` by [hatch-vcs](https://github.com/ofek/hatch-vcs) (`[tool.hatch.version] source = "vcs"`):

| Git state | `__version__` |
| --- | --- |
| commit is tagged `v0.2.0` | `0.2.0` |
| 3 commits after `v0.2.0` | `0.2.1.dev3+g1a2b3c4` |
| uncommitted changes | additionally `+d<date>` |

- **Release:** create a tag and push it (`git tag v0.2.0 && git push origin v0.2.0`), or create a release with the tag `v0.2.0` in the GitHub UI. No file has to be changed, and `uv.lock` stays valid: for a dynamic version, uv does not store the project's own version in the lock file.
- **CI:** `actions/checkout` uses `fetch-depth: 0`, otherwise the tags are missing and the version is wrong.
- **Local:** the `cache-keys` in `[tool.uv]` make `uv sync` rebuild the editable install after a new commit or tag. Otherwise run `uv sync --reinstall-package tastingsets`.
- **Site:** the footer shows `TastingSets vX.Y.Z` with a link to the repository (`[project.urls]` in `pyproject.toml`). Without an installed package the version is `unknown` and is omitted. The site is static and only knows the version from its build, so a new tag has no effect until the site is rebuilt: pushing a tag (also via a GitHub release) starts `pages.yml`, see [Publishing](#publishing-github-pages). Between two releases the footer shows a dev version.

## Legal notice (Impressum)

Every page links to a localized legal notice (`/<lang>/imprint/`) in the footer. The provider data is not part of the code or the data; `tastingsets build` reads it from environment variables:

| Variable | Required | Content |
| --- | --- | --- |
| `TASTINGSETS_IMPRINT_NAME` | yes | Name of the responsible person |
| `TASTINGSETS_IMPRINT_ADDRESS` | yes | Postal address; line breaks as real line breaks or the literal `\n` |
| `TASTINGSETS_IMPRINT_EMAIL` | yes | Contact email address |
| `TASTINGSETS_IMPRINT_PHONE` | no | Phone number |

- **GitHub Pages:** `pages.yml` maps the repository variables `IMPRINT_NAME`, `IMPRINT_ADDRESS`, `IMPRINT_EMAIL` and `IMPRINT_PHONE` to these variables and builds with `--require-imprint`, so a deployment without the required values fails. Set them under *Settings → Secrets and variables → Actions → Variables* (plain variables, not secrets: the values are published anyway).
- **Later image build:** pass the same `TASTINGSETS_IMPRINT_*` variables to the build or the container; no code change is needed.
- Without the variables (local builds, `ci.yml`), the page says that the provider information is not configured and the build prints a warning.

The footer also links to a localized privacy policy (`/<lang>/privacy/`). It names the same person as controller (from the variables above) and describes the hosting on GitHub Pages, the absence of cookies, tracking and external content, email contact and the GDPR rights. Its text lives in the `privacy.*` keys in `src/tastingsets/locales/`; if the site starts embedding external content (fonts, scripts, analytics), update it accordingly.

## Publishing (GitHub Pages)

- `.github/workflows/ci.yml` has separate `code-test` and `data-test` jobs. `code-test` does lint, format check and tests; `data-test` validates the data (warnings appear as annotations, the job stays green) and performs a smoke build. The test step measures coverage of the `tastingsets` package, writes a Markdown summary to the job summary (tab "Summary"), and posts it as a comment on same-repository pull requests. No coverage minimum is enforced. It runs when a pull request is opened, when commits are pushed to a branch with an open pull request, and when a pull request is reopened. It is also a reusable workflow (`workflow_call`).
- `.github/workflows/pages.yml` runs on every push to `main`, on every pushed tag `v*` (a release) and manually. It first calls `ci.yml`; only if both `code-test` and `data-test` are green, it builds the site and deploys it to GitHub Pages. A push to `main` or a tag is therefore checked exactly once, and a failing check never gets published.
- **Same-commit caveat:** `actions/deploy-pages@v4` uses `GITHUB_SHA` as `pages_build_version`, which GitHub requires to be unique. If `main` has already deployed that commit, a later tag deployment reuses the same build version and does not replace the published artifact. For a release, let the tag run deploy before the `main` run, or use a unique build version.
- Footer version: a run for `main` shows a dev version (`0.1.dev6+g86d1970`), a run for a release tag shows the clean version (`0.1.0`). A later push to `main` replaces the release build with a dev version again.
- A push to a feature branch **without** a pull request runs nothing; open a pull request to get the check.
- Recommended: in *Settings → Branches* (or *Rulesets*), require the status checks `code-test` and `data-test` for `main`, so a pull request with a failing code or data check cannot be merged.
- **One-time setup:** in the repository, go to *Settings → Pages* and set *Source* to **GitHub Actions**.
- **One-time setup for tags:** the `github-pages` environment only allows deployments from `main` by default. Under *Settings → Environments → github-pages → Deployment branches and tags*, add a tag rule `v*`. Without it, the `deploy` job of a tag run is rejected.

The site is then available at `https://<user>.github.io/TastingSets/`.

## Architecture and outlook

```
models → repository (JSON files) → catalog → validation / stats / site builder (Jinja2, i18n)
```

The JSON files have the same structure as the MongoDB documents (`model_dump()` produces `_id`). For the dynamic app only a `MongoRepository` implementing the `Repository` protocol (`src/tastingsets/repository/base.py`) and a web layer (e.g. FastAPI) that reuses `Catalog`, `stats` and the templates are needed. A `seed-mongo` command could import the JSON files into the database. Since MongoDB does not check references, `validate` should then also be run against the database.

**Package releases (required with a database).** As long as the data lives in this repository, every push to `main` is a complete release: code and data are published together by `pages.yml`. Once the data moves to a database, the repository only contains code, and the app (and the generated site) is deployed from a released package version instead of the current state of `main`. Releases are then a requirement, not an option:

- *Release workflow (planned, not implemented yet):* a workflow `.github/workflows/release.yml` triggered by `push` of tags `v*`. It checks out with `fetch-depth: 0`, runs `uv build` and creates a GitHub release with wheel and sdist attached. Publishing to PyPI via trusted publishing can be added to the same workflow if the package is meant to be used by others.
- *Deployment:* installs the released version (a fixed tag) rather than building from `main`, so code and database schema stay in step.
- *`pages.yml` becomes obsolete:* it builds a static site from the data in the repository. With the data in a database there is nothing to build from, and the app serves the pages dynamically. Its tag trigger is taken over by `release.yml`; `ci.yml` stays as the check for pull requests. Remove `pages.yml`, the Pages setting and the tag rule in the `github-pages` environment together with the switch to the database.
- *Versioning:* the tag defines the version, see [Versioning and releases](#versioning-and-releases). A change to the data contract (models) should result in a new release.

A tasting set document contains either `members` or `groups[].members`. Queries over all bottles (statistics) must therefore not read `members` directly, but go through `Catalog` / `TastingSet.all_members`, or the `MongoRepository` stores a flat member list in addition when writing; decide this when the `MongoRepository` is implemented. The group is deliberately not part of the fully qualified member name (`<set_id>/<member_id>`): the number is already unique in the set, and links stay stable if groups are rearranged.

**Region statistics.** Besides the statistics per country (`count_by_country`, counted by the exact `country` code, so `GB` and `GB-SCT` are separate entries), bottles are also counted per `region` of the distillery (e.g. `Islay`, `Speyside`):

- *Code:* `count_by_region(catalog, set_ids, country=None, lang)` in `src/tastingsets/stats.py` counts bottles by the free-text `region`, case-insensitively (the label is the first spelling found). A region always belongs to its country, so `GB-SCT`/`Highland` and `US`/`Highland` are separate entries.
  - With `country` (exact code, `GB-SCT` is not `GB`) only bottles of that country are counted; bottles without a distillery entry are left out. The label is just the region; if the distillery has no region, the entry is `unknown`.
  - With `None` the count runs across countries. The label is `<localized country name>, <region>`, e.g. `Scotland, Islay`. If the region is missing, the label is `<country name>, –`; bottles without a distillery entry count as `unknown`.
- *Report:* `StatsReport.by_region` is a list of `RegionStats(country, entries)`, one per entry of `REGION_STATS_COUNTRIES` (currently `(SCOTLAND,)` with `SCOTLAND = "GB-SCT"`; `None` stands for the cross-country table). The constant is read when `build_report` is called, or can be passed as `region_countries`.
- *Site:* after "Bottles per country", every non-empty `RegionStats` gets a table on the set pages and on the statistics page. The title comes from the single locale key `stats.by_region`, extended with ` (<localized country name>)`, e.g. "Bottles per region (Scotland)"; the cross-country table has no suffix. A table only appears if the selection contains at least one bottle from that country.
- *More countries:* add the code to `REGION_STATS_COUNTRIES`; locale files and templates stay unchanged. The cross-country table is supported and tested but not enabled.
- *Limits:* `region` is free text. Only upper/lower case is normalized, so whitespace or typos (`"Islay "`, `"Isaly"`) still result in separate entries, and validation does not warn about spelling variants. The format "<title> (<country>)" is assumed to fit all languages; a language that needs a different word order would need a second locale key with a `{country}` placeholder.

**Configurable default language (not implemented yet).** Today the default language is a constant in `src/tastingsets/languages.py`; changing it means changing code. If the project is used as a package by others, it could become a setting instead:

- *Where:* the setting belongs to the data contract, not to the build, because changing it invalidates existing data. Candidates are a file next to the collections, e.g. `data/settings.json` (not loaded as a collection), or `[tool.tastingsets] default_language` in `pyproject.toml`. With MongoDB, it would be a settings document.
- *Validation:* Pydantic receives the language via the validation context (`model_validate(..., context={"default_language": ...})`, read in the validator via `ValidationInfo.context`) instead of the module constant. `JsonRepository` and later `MongoRepository` pass it through.
- *Other layers:* `i18n`, `stats` and the site builder receive the language as a parameter instead of importing the constant. Because the constant is used in one place only, this is a contained change.
- *Switching:* existing data must be migrated; `validate` shows every document that lacks the new default language.

Implement this only when there is a concrete need.
