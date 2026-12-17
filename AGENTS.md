# CanKing Agent Skills

This repo contains agent skills for working with Kvaser CanKing GUI extensions. It ships no code — every
file here is instructions read by a coding agent at runtime.

## Layout

```text
skills/
  create-canking-gui-extension/     new extension: scaffold + first working WorkspaceView
    SKILL.md
    references/implementation-conventions.md
    references/testing.md
  develop-canking-gui-extension/    existing extension: change, test, validate, run, package
    SKILL.md
    references/implementation-conventions.md
    references/testing.md
    references/post-analysis-mode.md  develop only — not shared, not checked by the sync script
tools/sync-references.sh            keeps the shared references identical (see below)
.github/workflows/checks.yml        CI: runs the sync check on push to main and on every PR
```

## Branches and releases

`main` is what users get: `npx skills` installs from the default branch, so anything merged there is published
at once. Keep `main` in step with **released** CanKing and `@kvaser/canking-api`.

- Fixes and additions that apply to released versions go to `main` directly (via a PR).
- Docs for features in an unreleased CanKing go to `next`. Merge `main` into `next` regularly — the shared
  references change in almost every edit and conflict quickly.
- When CanKing releases, merge `next` into `main` and tag the merge `canking-<version>`, e.g. `canking-7.7`.

Version gating is still required on `main`: users stay on older SDKs long after a release, so describe each
feature with the SDK version it needs ("From SDK 7.7 ...") and what to do before it.

## Keep the two reference copies in sync

`references/implementation-conventions.md` and `references/testing.md` are **duplicated verbatim** in both
skill folders. Each skill carries its own copy so either can be installed on its own — the manual install in
the README copies one skill folder at a time, and a `../shared/` path would break for anyone who installs just one skill.

**After editing either copy, propagate it and verify with `tools/sync-references.sh`:**

```bash
bash tools/sync-references.sh                  # check; exits 1 and prints the diff on drift
bash tools/sync-references.sh --from create    # copy create/ -> develop/
bash tools/sync-references.sh --from develop   # copy develop/ -> create/
```

There is no default source — the direction must be stated, because copying the wrong way silently
discards an edit. Never commit with the copies out of sync; the `checks` workflow
(`.github/workflows/checks.yml`) runs the same script on every push and pull request and fails if they
have drifted.

To add another shared file, drop a copy in both skill folders and add its skill-relative path to
`SHARED_FILES` in the script.

## The create / develop boundary

The split is *whether the project exists yet*, and both skills' `description` fields depend on it staying
sharp — skill selection is driven by those descriptions, so a blurred boundary means the wrong skill gets
picked.

- **create** — the target folder has no `package.json` depending on `@kvaser/canking-api`. Ends at the
  first working build, then hands off.
- **develop** — everything after that: features, dialogs, build breaks, SDK upgrades, running in CanKing,
  packaging.

Anything that applies to both belongs in the shared references, not in one SKILL.md: coding conventions and
the validation loop in `references/implementation-conventions.md`, how to test an extension in
`references/testing.md`.

## Writing and changing skills

**Verify SDK claims against the real SDK.** This repo has no `node_modules`, so facts about
`@kvaser/canking-api` cannot be checked from here. Check them in an actual extension project — for example
`../canking-ext-signalplot` — against `node_modules/@kvaser/canking-api/doc_md/` and `CHANGELOG.md`. An API
that does not exist is worse than an omission: the agent will confidently write code against it.

**Testing guidance comes from practice.** `references/testing.md` records what actually worked, and what
failed, when testing a real extension (`../canking-ext-signalplot` has unit, component, browser and
real-CanKing tests). When changing it, check the claim in such a project rather than reasoning about it: most
entries there are pitfalls that looked fine on paper. The fake host is `@kvaser/canking-api/testing`, from SDK
7.7; the create script's test setup and `--with-e2e` flag come with a create script release, which can lag
behind the SDK.

**Bump the SDK version reference when CanKing releases.** The docs and conventions here track a specific
`@kvaser/canking-api` version. When a release changes an API these skills describe, update both the
conventions file and any SKILL.md that names the API.

**Do not add GUI-launching commands to an agent's happy path.** `npm run start` and `npm run startpreview`
open CanKing itself and never exit. Skills must tell the agent to leave those to the user, or run them in
the background.

**Distinguish GUI extensions from service extensions.** GUI extensions are React apps built on
`@kvaser/canking-api`, packed from a `.tgz`. Service extensions are WASM data processors and targets, packed
from a `.wasm` — a different SDK, which these skills do not cover. Both go through the same packaging and
installation path: `ck extension pack` writes a `.ckext` bundle for either, and `ck extension install`
installs it.

**The CanKing MCP extension tools are the CLI.** `pack_extension`, `install_extension`, and
`uninstall_extension` build `ck extension pack`, `ck extension install`, and `ck extension uninstall` arguments
and run them in-process through the CLI service (see `CanKingMcpServer/Tools/ExtensionTools.cs` in
canking-service), so they apply to GUI extensions and the develop skill
prefers them when the MCP server is connected. An MCP build older than CanKing 7.6 describes them as
service-extension-only; that wording is stale, not a real limitation. Two real gaps to preserve if these
docs are rewritten: `pack_extension` exposes none of the `--readme` / `--changelog` / `--license` /
`--userguide` options, and paths are resolved against the MCP server's working directory, so they must be
absolute.

## When adding a skill

Update the skill list, the install commands, and the usage examples in `README.md` at the same time.
