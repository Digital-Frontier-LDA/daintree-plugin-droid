# digitalfrontier.droid — Daintree plugin for Factory Droid

**Ownership: Digital Frontier.** This repository, its manifest (`digitalfrontier.droid`), and the packaged artifact (`digitalfrontier.droid-0.1.0.dntr`) are Digital Frontier work. The agent registered here is the **Factory Droid** CLI — Factory's product — registered for use in Daintree; product attribution stays Factory's.

Standalone **user-scope** plugin: one declarative `agent:register` contribution, an original icon, no worker code, no MCP, no provider config, no bypass flags. It makes the Factory Droid CLI appear as a named, launchable agent in Daintree.

## Files

- `plugin.json` — the manifest (the only package surface besides `icons/droid.svg`)
- `icons/droid.svg` — original monochrome glyph
- `EVIDENCE.md` — pinned evidence, held items, fixture index, gaps (authoring file; excluded from the archive by `.dntrignore`)
- `fixtures/` — offline data-only acceptance fixtures, v1 (authoring material; excluded from the archive)
- `.dntrignore` — keeps the authoring files out of the `.dntr`

## Packaging (documented; not run in the authoring lane)

Pinned toolchain: Daintree source revision `65dbea3a71e9cf6dc4f312cea5387f400000689e` (release 0.54.0), whose published packages are `@daintreehq/plugin-sdk` **0.2.0** and `daintree-plugin` **0.2.0**. The CLI is a pre-provisioned, digest-verified copy of that 0.2.0 `daintree-plugin`, referenced as `$VERIFIED_SDK_CLI` — no `npx`, no install, no download at pack time. Run from the package cwd, with no path argument:

```
"$VERIFIED_SDK_CLI" package --skip-build --dry-run --verbose
```

`package` validates the manifest against the same schema the host loads with, then (with `--dry-run`) previews the file list without writing an archive; `--skip-build`/`--dry-run` skip the Vite build (there is none — no `main`, no views). Manifest validation is part of this `package` step (there is no separate `validate` command): today it is exercised against a disposable copy of the package directory, and in the future SDK phase the dry-run validation runs as part of the package. Expected dry-run list: `plugin.json`, `icons/droid.svg`; `README.md`, `EVIDENCE.md`, `fixtures/` and `.dntrignore` pruned by `.dntrignore`; dotfiles and `*.dntr` never ship.

**Activation is a held gate.** The produced `digitalfrontier.droid-0.1.0.dntr` is installed only by the owner, via the Daintree plugin manager (or the user plugins root); it is never installed, launched, or activated in this lane. No support before proof — see `EVIDENCE.md` for the offline acceptance matrix and held items.
