# digitalfrontier.droid — standalone Daintree plugin candidate (review)

## Scope and shape

- **Ownership**: Digital Frontier — manifest name `digitalfrontier.droid`, authors `Digital Frontier / Maintainer`, artifact `digitalfrontier.droid-0.1.0.dntr`, README states ownership explicitly. **Product attribution**: the registered agent is the **Factory Droid** CLI (Factory's product); `id`/`command` stay `droid`, `displayName` stays `Factory Droid`.
- **User-scope (standalone) plugin** at the neutral repo root: `plugin.json` + `icons/droid.svg` are the only package-surface files. No `main`, no `dist/`, no worker code, no panels, no settings, no MCP, no `launchMcp`, no `permissionBypassArgs`, no provider config, no detection patterns, no `resume` block, no cancellation hook, no model/status fields.
- **Exactly one contribution**: `contributes.agents[0]`. `agent:register` is refused under `scope: "project"` (`agents_project_scope_forbidden`) — the one contribution shape a standalone user-root plugin provides for it.
- **Not activated, not packaged.** Review material only. Packaging/activation is the owner's (README documents the pinned commands; no invocation in this lane).

## Files (exact, repo-relative)

```
plugin.json                    manifest — 1 agent contribution, agent:register (872 B; sha256 815f5ba5…)
icons/droid.svg                original monochrome terminal glyph (24×24, stroke currentColor; 307 B)
README.md                      ownership + artifact naming + documented pack commands
EVIDENCE.md                    this document (authoring file)
fixtures/first-prompt-argv-v1.json   data-only fixture, schemaVersion 1, v1
fixtures/cancellation-v1.json        data-only fixture, schemaVersion 1, v1
.dntrignore                    keeps EVIDENCE.md, fixtures/, itself out of the .dntr
```

## Declared fields and pinned evidence

Pinned Daintree source: `daintree-65dbea3a71e9cf6dc4f312cea5387f400000689e` (release **0.54.0**, `CHANGELOG.md:3`), published packages `@daintreehq/plugin-sdk` **0.2.0** (`packages/plugin-sdk/package.json:4`) and `daintree-plugin` **0.2.0** (`packages/daintree-plugin/package.json:3`). Paths relative to that copy.

| Declaration | Evidence |
| --- | --- |
| `name: "digitalfrontier.droid"` | Pattern `^[a-z0-9]+(?:-[a-z0-9]+)*\.[a-z0-9]+(?:-[a-z0-9]+)*$` ≤64, not `daintree.*`: `electron/schemas/pluginIdentifiers.ts:15,33`; `manifestShape.ts:230-232`. |
| `authors: [{ "name": "Digital Frontier", "role": "Maintainer" }]` | `name` 1–100 required, `role` free-form 1–50: `docs/plugins/manifest.md:191`. |
| `capabilities: ["agent:register"]` | `docs/plugins/contribution-points.md` "Agents"; enforcement `electron/schemas/plugin/validation/agents.ts:22` (rejects `contributes.agents` without it). Confirm-triggering capability → surfaced at install: `docs/plugins/agent-brief.md` rule 12. |
| `id: "droid"`, `command: "droid"` | `id` pattern/length/reserved-only-`__proto__/constructor/prototype`: `electron/schemas/plugin/agents.ts:679-686,302`; `droid` is not a built-in: `shared/config/agentIds.ts:5-23`; additive-only registry semantics: `shared/config/pluginAgentRegistry.ts` header. Command: bare PATH name per `isSafePluginAgentCommand`, `agents.ts:312-333`. |
| `packages: { "npm": "droid" }` | Passive off-PATH discovery (file existence only; never installs): `docs/plugins/contribution-points.md` "Finding an install off `PATH`"; schema `agents.ts:588-622`. Package identity: npm registry metadata for `droid` — description "Factory Droid CLI - AI-powered software engineering agent", repository `github.com/Factory-AI/factory` (`apps/cli`), bin `{ droid: "bin/droid" }`, latest `1.33.0`. |
| `initialPromptForm.interactive.args: ["{prompt}"]` | Official docs: ordinary `droid VALUE` (interactive REPL; `droid "query"` starts a prompt) — docs.factory.com quickstart + cli-reference. Form contract "use `["{prompt}"]` for a mode that takes the prompt positionally": `docs/plugins/contribution-points.md` "First prompt"; schema `agents.ts:657-679` (exactly one whole `{prompt}`). |
| `initialPromptForm.headless.args: ["exec", "{prompt}"], caveat: "exits-after-reply"` | Official docs: `droid exec VALUE` is the one-shot form (cli-reference). `caveat` enum: `agents.ts:672` (`"exits-after-reply"` = "it answers and exits") — **source-backed**: exec is the one-shot that ends when the reply is done (droid-exec/overview describes headless exec runs). The subcommand is Daintree's argv, not the prompt's — the prompt VALUE never becomes a subcommand. |
| `iconId: "./icons/droid.svg"` | Custom-SVG agent icon: `docs/plugins/contribution-points.md` "Custom icons"; loader limits `shared/config/pluginCustomIcon.ts:18-64` (≤64-char lowercase `.svg` ref, ≤64 KB; rendered as CSS mask — original glyph, no Factory asset). |
| `color: "#3366ff"` | Placeholder neutral blue (docs' own example value). **Not** a pinned Factory brand hex — none found in the public docs consulted; owner to supply the real one before promotion. |
| No `scope` key | User-root load: `docs/plugins/manifest.md:257-258` (user root refuses `"scope": "project"` — `project_scope_not_allowed`; project root requires it). Scope × contribution cross-check: `electron/schemas/__tests__/projectScopeManifest.test.ts:225-290` — user origin **accepts** `contributes.agents`, project origin rejects `agents_project_scope_forbidden`. |
| No `main` | Optional: `manifestShape.ts` (`main: z.string().optional()`); loader only resolves it `if (manifest.main)`: `electron/services/PluginService.ts:2518`. Agent registration is declarative (lands at plugin load, no `activate()`), hence no runtime dist. Packer: `--dry-run`/`--skip-build` skip the Vite build (`packages/daintree-plugin/src/commands/package.ts:204`); a main-less, view-less manifest has no build plan assets, and the archive check only verifies manifest-referenced files that exist (`package.ts:138-140` area — `icons/droid.svg` is verified to survive). |
| `engines.daintree: ">=0.50.0"` | Floor = release shipping `initialPromptForm`/`permissionBypassArgs`/`nativePaths`/`packages` for plugin agents: `CHANGELOG.md:520-521`, section `0.50.0` (2026-11-10). `contributes.agents`: 0.16.0 (`:3874`); `resume`: 0.46.0 (`:1202`). Range advisory: `agent-brief.md` rule 4. |

## Held decisions (this correction)

| Item | Decision | Why |
| --- | --- | --- |
| **Inline first-prompt promotion** | **Held.** The declared forms stay grounded to the ordinary documented usage (`droid VALUE` REPL / `droid exec VALUE` one-shot); they are **not** presented as generally safe input. | Official static material documents no parser handling of leading-option-like or subcommand-like VALUES at droid 1.33.0. No `--` is invented; no file adapter or control flag is declared; the interactive form is recorded as **flags-only** (plain positional VALUE) with the **separate ready-TUI input path** (input after the interactive REPL is ready) recorded as **future proof**, to be proven on its own. Fixture: `fixtures/first-prompt-argv-v1.json`. |
| **Resume** | Held (unchanged). | No documented printed session id / latest-session flag for a strict `resume` block. Per droid-exec/overview, Droid's `-r` is **not applicable** to a custom plugin agent (it is the exec reasoning-effort alias in exec, and a Daintree-internal mechanism in interactive) — so no `resume.args`/`assignSessionIdArgs` are declared. |
| **Detection (status)** | Held (unchanged). | No documented stable working/waiting/completed patterns. Unknown custom ids only ever fall back to the generic glyph — no detection data is faked. |
| **`permissionBypassArgs`** | Held (unchanged). Normal approvals preserved. `--skip-permissions-unsafe` is documented but explicitly unsafe and still command-blocked; using it would change Droid's approval flow. |
| **Model selection / Qwen effort / worker controls** | Out of scope. No `-m`/`--auto`/`--worker-model`/mission flags are declared or claimed; nothing about reasoning effort is asserted. Droid's documented default exec behavior ("read-only can use tools" — read-only reconnaissance default tier, tools available) is Droid's own, not something the plugin changes. |
| **Cancellation** | Belongs to the **owned PTY**. No cancellation hook, control flag or file adapter in the manifest; runtime cancellation stays **held** (no runtime code). One recorded expectation set in `fixtures/cancellation-v1.json`: a canceled stub (single, no false done/resume), an unrelated survivor (untouched), and the wrong-pane case (refused/no-op, no state change). |

## Official Droid CLI evidence (public, static)

- **npm registry** (read-only `npm view`, 2026-12-12): `droid` latest `1.33.0`, bin `{ droid: "bin/droid" }`, repo `github.com/Factory-AI/factory` (`apps/cli`), maintainer `factory-davidgu`; `@factory/droid`, `@factory/droid-cli`, `@factory-ai/droid(-cli)` are 404.
- **docs.factory.com/docs/droid-cli/quickstart**: `cd /path/to/your/project` then `droid`; `droid "query"`; `droid --resume [sessionId]`; `droid --fork <sessionId>`; sign in via browser; interactive edits wait for approval in the TUI (default tier "Read-only reconnaissance").
- **docs.factory.com/docs/droid-cli/cli-reference**: `droid exec "query"`; `-f, --file`; `-s, --session-id <id>`; `--fork <id>`; `-r, --resume [sessionId]` (interactive only — in `droid exec`, `-r` is `--reasoning-effort`, so it is **not applicable** to a custom plugin agent's argv); `-m, --model`; `--auto low|medium|high`; `--skip-permissions-unsafe`; `-o text|json|stream-json|stream-jsonrpc`; `--cwd`; `--worktree`; `--use-spec`; `--mission`, `--worker-*`, `--validator-*` (mission orchestration — out of scope).
- **docs.factory.com/docs/droid-exec/overview**: headless exec; `-r` semantics as above.

## Linux acceptance fixture matrix (offline)

No interpreter, host, CLI or install was run in this lane.

| # | Fixture | Expected | Status |
| --- | --- | --- | --- |
| 1 | `"$VERIFIED_SDK_CLI" package --skip-build --dry-run --verbose` from the package cwd (no path argument; `$VERIFIED_SDK_CLI` = pre-provisioned, digest-verified `daintree-plugin` 0.2.0 from 65dbea3a). Validates the manifest against the pinned schema (65dbea3a / r6), then previews the file list | Validation passes: name pattern, semver version, agent entry vs `AgentContributionSchema` (strict), `agent:register` present, no scope cross-check (user origin), SVG ref vs `validatePluginCustomIconRef`. Dry-run list = `plugin.json`, `icons/droid.svg`; `README.md`, `EVIDENCE.md`, `fixtures/`, `.dntrignore` pruned; no archive written; no build step (no `main`). Today: exercised against a disposable copy of the package dir; future SDK phase: the dry-run validation is part of the package. | **GAP — not run in lane** |
| 2 | **Inert fixture discovery — user-scope acceptance** (offline inspection; no process, no install) | Under the user root the registration loads and Droid is a named agent; availability reads `missing` until the CLI is discoverable. **Activation/install into the user root (Daintree 0.54.0) is a held gate** — the owner's action, not run here | **GAP (inert fixture; activation held)** |
| 3 | **Inert fixture discovery — project-scope rejection** (offline) | The same manifest placed in a project's `.daintree/plugins/` is **rejected** `agents_project_scope_forbidden` (proves user-scope by construction) | **GAP (inert fixture)** |
| 4 | **Inert fixture discovery — availability + launch argv** (offline; no `npm install`) | Availability flips via the `packages.npm` prefix probe (recorded as a fixture expectation, not an install); no-prompt launch = bare `droid`; interactive prompt lands positionally; headless = `droid exec <prompt>` (single quoted arg). **CLI discovery/provisioning is a held gate** (the owner) | **GAP (inert fixture; provisioning held)** |
| 5 | First-prompt argv cases (fixture `first-prompt-argv-v1.json`): empty / plain / quoted → expected; leading-dash / subcommand-like → **held** until live 1.33.0 proof; wrong caller-flag order → **refused by the offline admission/fixture gate** (our own offline gate), **not** evidence that Daintree 0.54.0 refuses that launch at runtime | as per fixture | **GAP (promotion blocker for any inline-form claim)** |
| 6 | Cancellation cases (fixture `cancellation-v1.json`): canceled stub (one, no false done/resume), unrelated survivor, wrong-pane no-op | owned-PTY behavior; plugin adds nothing | **GAP (design expectation)** |
| 7 | Approval mid-task | Droid's own TUI approval flow untouched (no bypass flags declared) | **GAP (design expectation)** |

## Open gaps / owner decisions before promotion

1. **Live proof** (rows 1, 4–5): the dry-run `package` (validation + file list) on a disposable copy, availability, launch, and first-prompt argv at the exact CLI version — the inline-form hold (Held-decisions table, row 1) lifts only with live 1.33.0 evidence of leading-dash/subcommand-like VALUE handling, plus the separate ready-TUI input proof. Activation/install and CLI provisioning are held gates (owner).
2. **Brand color** — `#3366ff` placeholder; owner to supply the official Factory hex (or keep neutral).
3. **Resume** — hold until Droid documents a printed session id or a restore-usable latest-session flag.
4. **CLI version pin** — docs show an install tab version (`droid@0.174.0`) while the registry latest is `1.33.0`; record which exact version the Linux proof used and align the docs before promotion.
5. **Cancellation runtime proof** — stays held; the owned-PTY expectations are recorded as fixtures only.
