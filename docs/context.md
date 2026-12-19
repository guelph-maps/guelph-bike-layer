# Project Context

## Scope and Sources

This repository builds Guelph municipal bike-facility reference overlays and an
OSM gap work list. Other map projects are outside this repository's scope.

- [README](../README.md): setup, matching rules, usage, and required attribution.
- [CLAUDE.md](../CLAUDE.md): change scope and verification guidelines.
- [run.py](../run.py): command dispatch, pipeline order, and exit behavior.

These notes are a navigation aid, not a substitute for reading the owning code.

## Code Navigation

| Concern | Starting point |
| --- | --- |
| Configuration and output paths | `src/config.py` |
| City download and cache | `src/download.py` |
| Slim facility records | `src/slim.py` |
| OSM fetching and spatial matching | `src/compare.py` |
| MVT tiles | `src/vector.py` |
| PNG tiles and tile coordinates | `src/raster.py`, `src/tilemath.py` |
| Page rendering and history | `src/site.py`, `src/history.py`, `assets/` |
| GitHub Pages publishing | `src/publish.py` |
| Regression tests | `tests/test_*.py` |

## Commands and Boundaries

- Create the environment with `uv venv --python python3 .venv`; install layerkit
  from its Git source before installing `requirements.txt` as shown in README.
- Run commands with `.venv/bin/python`, not a system `python` alias. Install the
  test runner with `uv pip install --python .venv/bin/python pytest`, then run
  `.venv/bin/python -m pytest` (or the corresponding test file).
- `addressvault` is installed from the pinned public Git source in
  `requirements.txt`, not PyPI or an unspecified local checkout.
- Shared Overpass, history, publishing and tile helpers come from `layerkit`.
- Vector generation requires tippecanoe 2.49+; Windows uses WSL.
- `.venv/bin/python run.py build` runs download, slim, compare, vector, raster,
  and site. It does not publish.
- `compare` refreshes OSM; `lcn=yes` counts as coverage, with migration
  candidates listed separately on the gap page, outside its gap counts.
- Live Overpass replies must be no more than three days old; cached fallback
  remains explicitly marked stale.
- Overpass mirrors are tried in order: overpass-api.de, private.coffee, then
  maps.mail.ru.
- Lane matching prefers an aligned, same-named non-link road over a nearby
  motorway ramp; without one, the ramp remains a candidate.
- `site` renders saved data without fetching. Preview with
  `.venv/bin/python -m http.server 8000 --bind 127.0.0.1 --directory build/site`.
- Build output is `build/site/`; data and generated output are ignored by Git.
- `.venv/bin/python run.py publish` creates a deployment commit and force-pushes
  the generated site to `origin`'s `gh-pages`. Check remotes first.
  Do not run publishing, scheduled updates, or remote Git writes as validation.
- `.venv/bin/python run.py update` builds and publishes. Exit 70 means stale OSM data;
  exit 75 means the link is unavailable. Preserve these scheduler contracts.
- Preserve visible City licence attribution and the vector metadata attribution.
- VS Code now runs as an apt-installed host application. Use `gh` and `git`
  directly, without `flatpak-spawn --host`; remove old wrapper aliases if present.
  Recreate virtual environments after interpreter/sandbox changes rather than
  relying on packages installed for a previous Python version.

## Durable Decisions

- 2026-11-03: Use Spec Kit with GitHub Copilot in this repository.
- 2026-12-19: Pin Spec Kit 1.5.1 from the upstream tagged Git repository for
  refreshes. Use `specify init --here --force --non-interactive --integration
  copilot --integration-options="--skills" --script sh` to apply updates.
- 2026-11-03: Use version-controlled project notes for persistent context; no
  external context engine or API key is required for project context.
- 2026-11-04: Configure the optional OSM tagging-schema MCP server in `.mcp.json`.
  It provides schema-based tag tools only, does not query or edit OSM, and is not
  authoritative where schema coverage is incomplete.
- 2026-12-05: Pin `@gander-mcp/osm-tagging-schema-mcp@3.12.0` (the package moved
  from the `@gander-tools` scope) and run it via nvm Node 26, since 3.12.0
  requires Node 24 or 26.
- 2026-11-04: Use native host tooling after migrating VS Code from Flatpak to apt.
  The MCP nvm launcher selects its Node version explicitly.

## Maintaining Context

Read this file at the start of repository work, then read only the relevant
implementation and tests. After a meaningful change, update any affected facts
or add a short durable decision with its reason. Keep feature-specific intent,
plans, and task progress in Spec Kit artifacts rather than duplicating them here.
Keep unverified observations explicitly marked as unverified. Do not store
credentials, downloaded datasets, machine-specific paths, or chat transcripts.