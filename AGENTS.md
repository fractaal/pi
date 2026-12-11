# Development Rules

## Conversational Style

- Keep answers short and concise
- No emojis in commits, issues, PR comments, or code
- No fluff or cheerful filler text (e.g., "Thanks @user" not "Thanks so much @user!")
- Technical prose only, be direct
- Use concise, clear, simple language. Define unavoidable jargon before using it.
- Explain non-trivial designs and problems as: problem, concrete example or short trace, then solution. State why the solution is necessary and distinguish it from optional complexity.
- Prefer concrete behavior and small illustrations over abstract summaries, dense terminology, or unexplained lists of changes.
- When the user asks a question, answer it first before making edits or running implementation commands.
- When responding to user feedback or an analysis, explicitly say whether you agree or disagree before saying what you changed.

## Local Work and Release Authority

Work autonomously within the agreed task. Local builds, tests, checks, unpublished package smoke builds, and task-scoped commits are routine engineering work; do not ask Ben for a separate go-ahead.

**Production deployments still require Ben's explicit authorization.** For this fork, a task instruction such as "fix this and publish" authorizes the agent to commit, push, open and merge the protected-main PR once the local release checks pass, push the release tag, publish the fork packages through the existing trusted-publishing workflow, and update the local Pi installation. Do not publish changes from unrelated tasks or from unrequested background work. Keep protected main and the npm environment boundary intact.

## Code Quality

- Read files in full before wide-ranging changes, before editing files you have not fully inspected, and when asked to investigate or audit. Do not rely on search snippets for broad changes.
- Before recommending a fix design, check how sibling implementations (other adapters, providers, commands) handle the same concern, and follow that pattern. If you deviate, say why.
- No `any` unless absolutely necessary.
- Never tell the members of a typed union apart with `in` (`"report" in entry`): make it a tagged union (a `kind` field) and switch on the tag. `in` is only for values of unknown type at a trust boundary (wire input, files, Node errors), for feature detection, and for stored or frozen wire formats that a version bump would have to change (say so in a comment).
- No runtime checks of values whose types TypeScript already guarantees (no `typeof`/`instanceof`/`Array.isArray`/shape guards on typed parameters, typed callback results or typed declarations). Validate only at decided trust boundaries (wire input, schema-checked arguments and params).
- Never compare values by serializing them (`JSON.stringify`, canonical JSON, a joined text key): it allocates on every comparison, also when nothing changed. Compare by identity where the value is shared, else field by field (a set of names: same size and each name in the other). Where a text key is unavoidable (a `Map` key), build it once and keep it.
- Inline single-line helpers that have only one call site.
- Check node_modules for external API types; don't guess.
- **No inline imports** (`await import()`, `import("pkg").Type`, dynamic type imports). Top-level imports only.
- In `packages/coding-agent`, resolve package assets through helpers in `src/config.ts`. Do not use `__dirname` directly; the helpers account for source checkouts, npm installations, and standalone binaries.
- Never remove or downgrade code to fix type errors from outdated deps; upgrade the dep instead.
- Use only erasable TypeScript syntax (Node strip-only mode) in code checked by the root config (`packages/*/src`, `packages/*/test`, `packages/coding-agent/examples`): no parameter properties, `enum`, `namespace`/`module`, `import =`, `export =`, or other constructs needing JS emit. Use explicit fields with constructor assignments.
- Ask before removing intentional functionality. In routine upstream syncs, take upstream's retirement of an inherited app as-is if the fork does not ship it, no known consumer uses it, and no documented fork guarantee requires it. Run the normal verification; do not add a compatibility shim.
- Do not preserve backward compatibility unless the user asks for it.
- Never hardcode key checks (e.g. `matchesKey(keyData, "ctrl+x")`). Add defaults to `TUI_KEYBINDINGS` (`packages/tui`) or `APP_KEYBINDINGS` (`packages/coding-agent`) so they stay configurable.
- Never modify generated model files directly; update the catalog definitions in `packages/ai/catalog/` instead (see its README), then regenerate. Unlike upstream, this fork commits the generated snapshot in `packages/ai/src/providers/data/`, including its manifest, so offline builds and releases use reviewed data rather than live provider APIs. Review and commit that snapshot with model-definition changes; including generated wrappers and ordinary upstream model metadata changes is OK.

## Chord v2 Code Style

Binding for Chord v2 (`packages/chord/src/`) and its tests, when writing and when reviewing. The model is pi-durable's source.

- Files: one concept per file, named after it; no one-helper files, no grab-bag files. First line: a comment saying what the file is for. Order: imports, exported types, then the public entry point first and its helpers below it in the order they are used; constants right above their first user. A blank line between top-level declarations. Split files by concept, never by size: one concept may take a long file (up to about 1,000 lines is fine); a second concept in a file is the reason to split.
- Functions: every export has a one-line doc comment saying what it does or guarantees. Inline comments explain a non-obvious why (cost, race, decided rule), never what the next line does. Short functions with one job (about 40 lines needs a reason; one `switch` over a tagged union is fine). No boolean flag parameters that switch behaviour: two functions or a tagged value. Never write the same lines twice. Context last: required args, then `context`/`ctx` (always required, as in Durable; optional only on error-reporting paths), then optional args.
- Types and checks: tagged unions for every state and result. Casts only where TypeScript cannot express a decided invariant, each with a short why. Every remaining runtime check names the trust boundary it serves (wire input, schema-checked params and arguments, declaration policy the types cannot express). Same-host values are plain data, immutable by convention: never copied, frozen or walked to enforce it; freeze only Chord-owned metadata when a decision says so. No defensive code against broken adapters, callers or our own modules.
- Cost and memory: no hot-path work a decision did not ask for (walks, copies, compilations, per-call allocations). The function doing counted work counts it through its context; call sites never count for others. Caches are `WeakMap`s keyed by their owner, each with a GC test; no module-level strong caches.
- Names and API: the design's vocabulary (`params`, `binding`, `principal key`), no invented synonyms; decided `ChordError` codes and reasons. Export only what a later layer or app needs. No dev or test modes, no unrequested options.
- Tests: one test file per source file, one `describe` per mechanism, the layer spec's test list case by case; cost guards through the in-memory telemetry adapter; GC tests for every cache and binding. Every slice also adds one or more runnable examples in `packages/chord/test/examples/NN-topic.ts`, one topic each, numbered across slices, written as references for Chord's users (Durable's `test/examples/` format: header with what it shows and how to run it, commented steps, printed results).
- Slices: Chord v2 is built in vertical slices (`packages/chord/docs/slices.md`). Implementers and reviewers read the slice spec, the feature map in `slices.md` and the whole of `packages/chord/docs/design.md` in full, and check the work against all three; slice specs cite design sections for orientation, not as a reading limit.
- Deferred work: anything left to a later slice goes into the section "Carry-over" of `packages/chord/docs/slices.md` under that slice, in the same change; a slice's spec and build include every entry of its section.
- Before reporting: re-read every changed file top to bottom as a stranger would; each file must be understandable without jumping around. Then `npm run check` and the layer's tests.

## Reviews

- When reviewers (subagents or other sessions) report while others are still reviewing, do not summarize or relay their findings piecemeal. Wait until every report is in, then give one report that covers all of them.

## Commands

- After code changes (not docs): `npm run check` (full output, no tail). Fix all errors, warnings, and infos before marking work ready. WIP commits may record unfinished or failing work, but must say so; a checkpoint is not a claim of verification. This command does not run tests.
- `apps/p2` is outside the root check and the root tests. After p2 changes also run `cd apps/p2 && npm run check`; p2's suite is `cd apps/p2 && npm test` (TUI tests need Node 26, browser tests need `CHROMIUM_BIN`).
- A source checkout has no pi-env daemon binary: build it with `npm --prefix packages/env run build:daemon` (Cargo) before running p2 or its file completion tests, and again after changes to `packages/env/daemon`. Without it local sessions have no `@` file completion.
- Run local builds and tests as needed to verify the task. Run `npm run build` when tests or benchmarks need built `dist/` output; never substitute it for the preferred typecheck and lint command, `npm run check`. The full Chord and Durable suites need built output because some tests start Node processes, bundle with esbuild, or import package subpaths without source exports. Prefer focused checks and use the offline/non-e2e test paths below; authorization for local work is not a reason to run unrelated or live-provider suites.
- Never run the full vitest suite directly: it includes e2e tests that activate when endpoint/auth env vars are present. For the full inherited monorepo suite, run `./test.sh` from the repo root. The fork's release surface (the local release script and the tag publish workflow) uses `npm run test:published`, which covers scripts and the eight packages published under `@fractaal`. Otherwise run specific tests from the package root:
  - Vitest: `node "$(git rev-parse --show-toplevel)/node_modules/vitest/dist/cli.js" --run test/specific.test.ts`
  - `packages/tui` (`node:test`): `node --test test/specific.test.ts`.
- If you create or modify a test file, run it and iterate on test or implementation until it passes.
- For `packages/coding-agent/test/suite/`, use `test/suite/harness.ts` + the faux provider. No real provider APIs, keys, or paid tokens.
- When regressions tests for fixing a github issue, add a comment with the github issue number next to the test.
- For ad-hoc scripts, `write` them to a temp file (e.g. `/tmp`), run, edit if needed, remove when done. Don't embed multi-line scripts in `bash` commands.
- Make frequent task-scoped local commits, including honest WIP checkpoints. Do not wait for a separate commit request.

## Dependency and Install Security

- Treat npm dep and lockfile changes as reviewed code. Direct registry deps, including internal workspace deps, stay pinned to exact versions.
- When updating `undici`, you MUST read its changelog/release notes for the target version and evaluate whether any changes may affect functionality before applying the update.
- Hydrate/update locally with `npm install --ignore-scripts`; clean/CI-style with `npm ci --ignore-scripts`. Keep dependency lifecycle scripts disabled by default. Run reviewed setup/build scripts needed for the task without a separate approval; do not enable unreviewed dependency scripts.
- If dep metadata changes, refresh `package-lock.json` with `npm install --package-lock-only --ignore-scripts`.
- If `packages/coding-agent/install-lock/` needs regen, run `node scripts/generate-coding-agent-install-lock.mjs` (verify with `--check` or `npm run check`). New deps with lifecycle scripts require review and an explicit allowlist entry in that script; never add one silently.
- Pre-commit blocks lockfile commits unless `PI_ALLOW_LOCKFILE_CHANGE=1`. Set it only for task-required, reviewed lockfile or install-lock changes; do not use it to hide unrelated dependency churn.

## Git

Multiple pi sessions may be running in this cwd at the same time, each modifying different files. Git operations that touch unstaged, staged, or untracked files outside your own changes will stomp on other sessions' work. Follow these rules:

Committing:

- Only commit files YOU changed in THIS session.
- Stage explicit paths (`git add <path1> <path2>`); never `git add -A` / `git add .`.
- Before committing, run `git status` and verify you are only staging your files.
- `packages/ai/src/models.generated.ts` may always be included alongside your files.
- Message format: `{feat,fix,docs}[(ai,tui,agent,coding-agent)]: <commit message> (optionally multiple lines)`. Message is informative and concise.

Never run (destroys other agents' work or bypasses checks):

- `git reset --hard`, `git checkout .`, `git clean -fd`, `git stash`, `git add -A`, `git add .`, `git commit --no-verify`.

If rebase conflicts occur:

- Resolve conflicts only in files you modified.
- If a conflict is in a file you did not modify, abort and ask the user.
- Never force push.

## Issues and PRs

This fork does not operate upstream's contributor approval, issue auto-close, triage, or issue-analysis program. Do not reintroduce those workflows without a new scope decision. See `CONTRIBUTING.md` for the fork's maintainer and protected-main policy.

When reviewing PRs:

- Do not run `gh pr checkout`, `git switch`, or otherwise move the worktree to the PR branch unless the user explicitly asks.
- Use `gh pr view`, `gh pr diff`, `gh api`, and local `git show`/`git diff` against fetched refs to inspect PR metadata, commits, and patches without changing branches.
- If you need PR file contents, fetch/read them into temporary files or use `git show <ref>:<path>` without switching branches.

When posting issue/PR comments:

- Write the comment to a temp file and post with `gh issue/pr comment --body-file` (never multi-line markdown via `--body`).
- Keep comments concise, technical, in the user's tone.
- End every AI-posted comment with the AI-generated disclaimer line specified by the originating prompt (e.g. `This comment is AI-generated by `/wr``).

When closing issues via commit:

- Include `fixes #<number>` or `closes #<number>` in the message so merging auto-closes the issue. For multiple issues, repeat the keyword per issue (`closes #1, closes #2`); a shared keyword (`closes #1, #2`) only closes the first.

## Writing p2 plugin code

Before writing or reviewing plugin code in `apps/p2` (server and worker facets, contracts, stores), read [apps/p2/docs/plugin-practices.md](apps/p2/docs/plugin-practices.md) in full and follow it.

## Working on p4

Work on p4 (`apps/p4`: its base, its plugins, its docs) starts by reading [apps/p4/docs/README.md](apps/p4/docs/README.md), then the reading path it gives for your role, in order, in full. Follow them.

## Building p2's web UI

For building or changing p2's web UI (`apps/p2`), load and follow [.pi/skills/p2-ui.md](.pi/skills/p2-ui.md).

## Testing pi Interactive Mode with tmux

For testing pi's interactive mode, load and follow [.pi/skills/interactive-testing.md](.pi/skills/interactive-testing.md).

## Changelog

Location: `packages/*/CHANGELOG.md` (one per package).

Sections under `## [Unreleased]`: `### Breaking Changes` (API changes requiring migration), `### Added`, `### Changed`, `### Fixed`, `### Removed`.

Rules:

- All new entries go under `## [Unreleased]`. Read the full section first and append to existing subsections; never duplicate them.
- Released version sections (e.g. `## [0.12.2]`) are immutable; never modify them.
- Do not create changelog entries when the work targets a branch other than `main`

Attribution:

- Internal (from issues): `Fixed foo bar ([#123](https://github.com/earendil-works/pi/issues/123))`
- External contributions: `Added feature X ([#456](https://github.com/earendil-works/pi/pull/456) by [@username](https://github.com/username))`

## Releasing

**Lockstep versioning**: all workspace packages keep the upstream lockstep version so regular upstream merges remain mechanical. The fork publishes only the eight packages with current consumers: @fractaal/pi-schema, @fractaal/pi-telemetry, @fractaal/pi-codemode, @fractaal/pi-mcp, @fractaal/pi-ai, @fractaal/pi-agent-core, @fractaal/pi-tui, and @fractaal/pi-coding-agent. Unused inherited packages remain source and test content but are not fork-published until a real consumer needs them.

The source tree keeps upstream's @earendil-works/* names so upstream merges stay mechanical. scripts/fractal-identity.mjs applies the @fractaal/* identity only to the artifacts being published, pins their internal versions, and is the single packaging-boundary transformation. Release tags are fractaal-vX.Y.Z and npm uses the ordinary latest tag.

Standalone binaries, Nix releases, GitHub Release assets, upstream model-catalog publication, and contributor-management workflows are not current fork products. GitHub Actions runs only the tag publish workflow: pull-request CI, the pi-env daemon build matrix, and the scheduled npm audit were removed. Do not reintroduce them from upstream without a new scope decision.

### Normal autonomous release path

When Ben explicitly asks to fix and publish:

1. Make the requested change in a task branch and run the relevant behavior-first checks.
2. Run npm run release:patch or npm run release:minor as appropriate. This updates the lockstep workspace version, changelogs, committed model data checks, the full local checks, tests, and the packed npm consumer check.
3. Push the task branch and open the pull request into protected main.
4. Merge the pull request with the normal repository merge policy and fetch main. Pull requests get no CI run: step 2's local checks and the tag workflow's checks are the gates.
5. Run npm run release:tag -- fractaal-v<version>. This verifies the release commit is reachable from current origin/main and pushes the immutable tag.
6. The tag workflow checks the tag, builds and tests the npm package family, applies the fork identity, verifies the live tag immediately before publication, and publishes through npm trusted publishing/OIDC.
7. Verify the new npm version and restart or update local Pi when the task requires it.

This is one user-authorized operation even though protected-main and npm's deployment environment still enforce their boundaries. There is no manual Ben handoff between these steps.

### Local release smoke

The local rehearsal is intentionally limited to the product we ship:

npm run release:local -- --out /tmp/pi-local-release --force

It must build and pack the eight publishable packages, install them into a clean directory outside the repository, start the npm-installed CLI, report the expected version, and run the intended offline/provider smoke checks. It does not build standalone binaries or Bun package installs.

### Publication safety

The release workflow must:

- verify that the tag names a release commit reachable from main;
- verify that every fork-published package carries the tag version;
- run checks, tests, and the packed npm consumer smoke before publication;
- apply the fork identity only after those checks;
- verify the live remote tag immediately before the first publication side effect;
- publish with npm trusted publishing/provenance rather than a stored npm token;
- remain idempotent when a package version was already published.

A failed publication is retried from the same immutable tag after the cause is fixed. Do not create a second version merely because a workflow failed after some packages were already published.

main remains protected: changes land through a pull request, merge commits only, with force pushes and deletion blocked. It has no required status check, because GitHub Actions runs only the tag publish workflow, which runs the checks and tests before publishing. Do not weaken the remaining protection or the npm deployment environment.

## Intentional Divergences from Upstream


Upstream merges must preserve these behaviors. When an upstream test asserts the opposite, adapt that test to the fork contract instead of dropping the behavior. Revisit a divergence only when its reason no longer holds.

- **`Agent.continue()` runs queued work on an empty or system-only transcript** (`packages/agent`). The fork's OpenAI-native compaction keeps context in a provider-owned checkpoint, so afterwards the generic transcript can be empty while real context exists. Upstream throws `No messages to continue from` there. The fork runs queued steering, then queued follow-ups, and throws only when nothing is queued. Without this, a message queued during native compaction never runs and its session stalls (Symphony Desktop incident, 2026-08-06; `459d08460`).
- **A length-stopped response is continued, not replayed** (`packages/coding-agent`). When threshold compaction follows `stopReason: "length"`, the fork replays only if no visible text was emitted. With partial visible text it keeps that text and has the model continue from the cutoff. Upstream omits the truncated response from context and regenerates the answer. Hosts with append-only transcripts, such as Symphony chats mirrored to Discord or Slack, cannot retract text already delivered, so a replay shows the fragment followed by a full repeated answer. Contract accepted by Ben on 2026-08-10 (Symphony session `1536221732854308915`; `3006d0dff`).
- **A call to a tool that became available during the turn resolves instead of failing as not found** (`packages/agent`, `packages/coding-agent`). `prepareToolCall` upstream resolves a call only against the turn's tool snapshot. pi-claude-bridge exposes MCP tools through Claude Code's native ToolSearch: Claude loads a deferred tool and calls it in the same round, and the bridge calls `pi.setActiveTools` when the call arrives, so the call used to fail with `Tool X not found`. The fork adds an optional `resolveTool(name)` loop hook that is consulted only when the name is not in the snapshot. `AgentSession` resolves a tool that is active now, or a registered `deferred` or `codemode` tool, which it also activates like a `tool_search` load so the next request declares it. `hidden` tools, inactive `direct` tools and unknown names still return not found. The resolved call goes through the same argument validation, `beforeToolCall`, `tool_call` hooks and permission gates. The call precedes its `toolsAdded` message in the transcript; replay for Anthropic, OpenAI Responses and Codex handles that order. A candidate to propose upstream.

## Policy Changes

When Ben explicitly changes this fork's workflow policy, that instruction is the authorization; do not ask him to repeat it. Reconcile the owning guidance instead of leaving conflicting rules behind. Ask when the intended scope or release consequences are genuinely unclear.
