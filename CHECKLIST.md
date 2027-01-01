# Project setup checklist

Use this when creating a frontend app or package, or when asked to bring an existing repo up to the project baseline. Keep the checklist itself unchanged; report results in the task or the repo's own setup docs.

## Agent workflow

1. Read the target repo's AGENTS.md, README, package manifests, lockfiles, CI workflows, and relevant architecture or deployment docs.
2. Classify it as an app, library/package, monorepo, or another kind of project. Use every matching profile below.
3. Record each applicable item as pass, gap, not applicable, or exception. Cite the file or command behind each result.
4. Fix gaps that fit the requested setup. Do not silently migrate a working package manager, framework, test runner, or release system to match this baseline.
5. If an alternative is intentional, record the reason and verification command in the repo's AGENTS.md or README.
6. Run the repo's verify command, or the narrowest relevant checks when the full gate is unavailable or unrelated. Report what was skipped.

If this is an audit-only request, do not edit files. Never commit secrets or real environment files. Do not run deployment, release, data-reset, or other destructive commands as setup checks.

## Tiers

- **Required** — every applicable repo should have this before setup is considered complete.
- **Recommended** — default for new work; existing alternatives are fine when the repo records why.
- **Optional** — add only when the product or package needs it.

| Area | Tier | Applies to | Default and completion check |
| --- | --- | --- | --- |
| Runtime and package manager | Required | All executable repos | Pin the runtime and package manager used by local development and CI. Keep one authoritative lockfile per workspace. For Bun, declare the version in package.json's packageManager field. Pin Node with .node-version or the repo's existing equivalent when Node is part of the runtime. |
| Workspace runner | Recommended | Monorepos | Use Bun workspaces; add Turborepo only when task ordering, caching, or parallel workspace commands justify it. Nx or Bun filters are valid alternatives. Verify root scripts reach the intended workspaces. |
| README | Required | All repos | Explain what the project is, prerequisites, install and setup, common commands, environment variables, and links to maintained docs. A new contributor can reach the first useful check without guessing. |
| Agent instructions | Required | All repos with coding agents | Add a repo-specific AGENTS.md: project map, constraints, source-of-truth docs, exact commands, generated files, and safety boundaries. Keep it short and link detailed docs instead of duplicating them. |
| Claude instructions | Recommended | Repos using Claude Code | Add a short CLAUDE.md that points to AGENTS.md so there is one maintained instruction source. |
| Editor settings | Required | All code repos | Add .editorconfig with encoding, LF, final newline, and indentation. Add minimal editor settings where they make project formatting predictable. |
| Ignore rules | Required | All repos | Ignore dependencies, generated output, caches, coverage, local secrets, and editor state. Keep an example env file trackable. Check that important source files are not ignored. |
| Git attributes | Recommended | All repos | Normalize text files to LF. Add generated-file annotations only when hiding those diffs will not make reviews harder. |
| Standard scripts | Required | JS/TS repos | Provide format, format:check, lint, typecheck, test, an unused-code check, and verify where those checks apply. Each script must call the actual project tool; verify must compose the local definition of done. |
| CI | Required | Hosted repos | Run the same verify gate on pull requests and the default-branch push. Use least-privilege permissions, cancel superseded runs, set `timeout-minutes`, pin actions to full SHAs with a version comment (Dependabot keeps them current), set `persist-credentials: false`, and read runtime versions from package.json and .node-version. Start from [templates/.github/workflows/ci.yml](templates/.github/workflows/ci.yml). Add a separate e2e job only when the app has an e2e suite. |
| CI speed | Optional | Repos where CI is slow | Measure first, change one thing at a time, and keep a change only if repeated runs are faster with the same test counts, results and coverage. For Vitest, fix the slowest phase (`vitest doctor` suggests settings), shard across runners, or run `vitest run --changed <base>` on pull requests. `--changed` is an exception to the CI row: keep the full suite on the default branch and on a schedule, fetch enough history for the base, and list runtime-read inputs in `test.forceRerunTriggers`. |
| TypeScript | Required | TypeScript repos | Use strict mode and a real typecheck in verify. Prefer noUncheckedIndexedAccess, noImplicitOverride, verbatimModuleSyntax, erasableSyntaxOnly, and Bundler module resolution where compatible with the runtime. If a flag is relaxed, state why beside the config. |
| Formatter | Required | JS/TS repos | Prefer Oxfmt. Add format and format:check scripts; editor formatting and CI should agree. Keep an established formatter if a required file type or framework plugin is unsupported, and record why. |
| Linter | Required | JS/TS repos | Prefer Oxlint. Fail CI on warnings for new or cleanly migrated code; use a ratchet when adopting it in a legacy repo. Enable correctness and suspicious checks. Keep ESLint when required plugins or project history justify it. Do not disable a rule just to pass a gate. |
| Type-aware lint | Recommended | TypeScript repos | Add type-aware lint only when it catches issues beyond tsc (floating promises, for example) and its added cost is justified. For Oxlint the backend is oxlint-tsgolint or tsrs; prefer oxlint-tsgolint while tsrs is new (first stable release December 2026). Keep type-aware configuration at the root when nested Oxlint configs replace parent config. Keep `tsc --noEmit` in verify: Oxlint's `--type-check` skips files that lint ignores. |
| React and accessibility lint | Required | React repos | Enable the React hooks and JSX accessibility rules supported by the chosen linter. Enable framework rules only for the framework in use. |
| Unused code and dependencies | Required | JS/TS apps and packages | Use Knip or an established equivalent. Confirm entries, scripts, generated files, and workspace packages are modeled so the check is useful rather than noisy. |
| Import cycles | Recommended | JS/TS repos | Enable Oxlint import/no-cycle or an existing cycle check. Keep layering rules documented and review imports at package or feature boundaries. Enforce a written import rule with Oxlint `no-restricted-imports` in `overrides`, with a message naming what to import instead. |
| Dependencies | Required | All repos | Every runtime dependency needs a concrete use. Prefer platform APIs and existing packages; avoid duplicate utilities and dev dependencies in runtime output. Review license, maintenance, and security before adding a package. |
| Install quarantine | Recommended | Bun repos | Consider Bun minimumReleaseAge of 2 days, aligned with the dependency-update cooldown. Use minimumReleaseAgeExcludes for narrow, vetted package/version exceptions, including urgent security fixes. |
| Tests | Required | Repos with executable behavior | Test important behavior at module or user-visible boundaries. Vitest is the default for Vite and DOM projects; Bun test is a good fit for small Bun-native or non-DOM code. Keep an existing Jest/Expo setup when it matches the app ecosystem. A new project starts with at least one real passing test, not a placeholder assertion or `--passWithNoTests`. Break the code once to confirm the test fails, then restore it. |
| UI tests | Required | User-facing UI | For React, use Testing Library and user-event for behavior. Use the repo's DOM environment. Avoid tests that only mirror implementation details. |
| Coverage | Recommended | Apps and packages with meaningful tests | Measure coverage in CI and set thresholds from the current baseline and risk. Raise thresholds deliberately; do not lower them to make a change pass. |
| Network/API mocks | Recommended | Apps and packages that call services | Mock at the network boundary with MSW or the existing contract-aware mock. Keep generated or shared contract types as the source of request/response shapes. |
| Browser e2e | Recommended | Web apps | Use Playwright for critical flows against a production-like build. Keep test data and external services isolated. For native apps, use the existing native e2e tool such as Maestro when needed. |
| Random UI exploration | Optional | Web apps and full-screen terminal UIs with a lot of changing state | Use Bombadil to click through the UI at random and check written rules after every step. Skip it for libraries, APIs, plain CLIs and mostly static sites. It adds to Playwright, which still covers flows with an exact outcome. Follow [Random UI exploration](#random-ui-exploration). |
| Automated accessibility | Recommended | User-facing apps | Check representative pages and states with axe in browser tests, plus keyboard and focus behavior. Include light and dark themes when both ship. Automated checks do not replace manual review. |
| Git hooks | Recommended | Repos with frequent commits | Use simple-git-hooks (`"prepare": "simple-git-hooks"`; one dev dependency, config in package.json) if a local hook prevents a useful class of mistakes. Keep an established Husky or lefthook setup. Keep hooks quick; CI remains authoritative. |
| Staged-file checks | Recommended | Repos with hooks | Use lint-staged for targeted formatting and lint autofix. Avoid running the full test suite on every commit. |
| Commit convention | Recommended | Team repos and released packages | Use Conventional Commits when it supports changelogs or release automation; provide and configure a .gitmessage (`git config --local commit.template .gitmessage`) and enforce the chosen convention consistently. Squash-merge repos check the PR title in CI ([pr-title.yml](templates/.github/workflows/pr-title.yml)); a commit-msg hook never sees the squashed message. |
| Versioning | Recommended | Hosted repos with Conventional Commits | Every green push to the default branch gets a semantic version tag and a GitHub release, computed from its commit messages. Follow [Automatic versioning](#automatic-versioning). Repos already on semantic-release, release-please or Changesets keep that. |
| Dependency updates | Recommended | Hosted repos | Configure weekly Dependabot or Renovate updates, group minor and patch updates, and use a short cooldown when supported. Keep major upgrades separate. |
| Vulnerability audit | Recommended | Repos with external dependencies | Add the package manager's audit as a scheduled workflow ([audit.yml](templates/.github/workflows/audit.yml)), outside the verify gate so a transient advisory cannot obscure it. Never make the audit step unable to fail; ignore an advisory only with a recorded reason and expiry. |
| PR template and ownership | Recommended | Team repos | Add a PR template when it improves change description and verification. Add CODEOWNERS only when real ownership boundaries are known. |
| Glossary | Recommended | Domain-heavy repos | Maintain CONTEXT.md for terms that have a precise project meaning. Link the docs that define them; do not duplicate an architecture guide. |
| Decision records | Recommended | Repos with durable architecture choices | Record decisions that would otherwise be repeatedly debated in docs/adr/. Keep records short and link affected code or docs. Start from [templates/docs/adr/0000-template.md](templates/docs/adr/0000-template.md). |
| Docs drift | Recommended | Repos whose AGENTS.md or docs list commands, paths, or skills | Add a small test that asserts the listed items exist, so docs fail loudly when code moves. |
| Security policy | Optional | Public repos | Add SECURITY.md pointing to private vulnerability reporting (enable it in repo settings). See [templates/SECURITY.md](templates/SECURITY.md). |

## Frontend app profile

| Area | Tier | Default and completion check |
| --- | --- | --- |
| Framework and bundler | Required | Use the framework and bundler that fit the app and deployment target. Vite is a good default for a new client-side app; do not replace a working Next.js, TanStack Start, Svelte, or Expo setup as part of routine setup. |
| Environment | Required | Validate required environment at startup or build time. Commit an .env.example listing every variable without real values. Fail clearly when required configuration is missing. Bun repos that load config explicitly can set `env = false` in bunfig.toml to stop implicit `.env` loading. |
| API contract | Required when an API exists | Generate or share types from the API contract where possible. Avoid duplicating request/response interfaces by hand across client and server. |
| Theme and styles | Required when UI has a design system | Use existing design tokens and semantic theme values. Avoid raw color literals and framework palette values when the repo already has tokens. Check contrast for text and focus states. |
| Error states | Required | Cover loading, empty, failure, and retry states for asynchronous screens. Keep server state in the existing query/data layer and local UI state close to the view. |
| i18n | Required when multiple locales ship | Keep locale catalogs in parity, format dates and numbers with Intl, and avoid user-facing literals outside the translation system. |
| Analytics and error reporting | Optional | Add a provider only for a concrete production need. Minimize collected data and keep secrets and private data out of client events. |
| Bundle and runtime performance | Recommended | Inspect build output and add a size or performance budget for meaningful user journeys. Lazy-load expensive routes and measure before adding optimization machinery. |
| Deploy smoke check | Recommended | Build with production-shaped configuration and probe the built app or health endpoint without publishing it. |

## Package or library profile

| Area | Tier | Default and completion check |
| --- | --- | --- |
| Public API | Required | Define supported entry points and exports. Test import paths consumers are meant to use. Avoid wildcard exports that accidentally expose internals. |
| Build output | Required when publishing | Emit the formats and declarations required by the actual consumer runtimes. tsc is enough for simple ESM packages; use a bundler only when bundling or multiple outputs require it, tsdown for new packages. Keep a working tsup setup, though its README now points to tsdown. |
| Package validation | Required when publishing to npm | Run publint and Are the Types Wrong against the packed artifact. Confirm package.json exports, types, files, peers, and side effects match the emitted files. |
| Consumer test | Recommended | Use a small fixture or example to install/import the built or packed package as a consumer would. Cover a second runtime only if it is part of the support promise. |
| Release and versioning | Required when publishing | Use the smallest release flow that fits the package: Changesets for coordinated workspace releases, [Automatic versioning](#automatic-versioning) with a publish step for a conventional single package, release-please when releases should wait for a reviewed release PR, or a documented manual process. Release only a commit CI verified (for example `workflow_run` on success, checking out its `head_sha`), install with `--ignore-scripts`, and never publish during verification. |
| Runtime dependency budget | Recommended | Keep libraries lightweight. Prefer peer dependencies for host-provided frameworks and optional peers for opt-in integrations. Test missing optional peers clearly. |
| Docs site | Optional | Add a docs site when the API or package family needs navigable long-form documentation. Keep README setup and the public API entry links current either way. |

## Monorepo profile

- Keep one root lockfile and declare workspace ownership explicitly.
- Root scripts should make it clear which workspace they target; use the runner only when it provides useful caching, ordering, or parallelism.
- Keep package boundaries explicit. A package should not import another package's private source paths.
- Run typecheck, lint, tests, and unused-code checks across every intended workspace in CI.
- Keep generated outputs and per-package environment requirements documented.

## Automatic versioning

Each green push to the default branch becomes a version. Tags and GitHub releases are the record. Nothing is committed back to the branch, so CI needs no bypass token and never races a merge.

- **Bump.** Read every commit message since the last `v*` tag:
  - any `type!:` subject or `BREAKING CHANGE:` footer is a major bump (a minor bump while the version is `0.y.z`);
  - otherwise any `feat:` is a minor bump;
  - anything else, an unparsable subject included, is a patch bump.

  One push is one version, at the highest bump among its commits. With no tag yet, start from `v0.0.0` and read the whole history. Cut `v1.0.0` by hand when the project leaves alpha.
- **Workflow.** Add `.github/workflows/release.yml`:
  - Trigger: `on: workflow_run: { workflows: [ci], types: [completed], branches: [main] }`.
  - Job condition: `if: github.event.workflow_run.conclusion == 'success' && github.event.workflow_run.event == 'push'`.
  - Job settings: `permissions: contents: write`, `concurrency: { group: release, cancel-in-progress: false }`, `timeout-minutes`, and SHA-pinned actions as in the CI row.
  - Check out `github.event.workflow_run.head_sha` with `fetch-depth: 0` (history and tags) and `persist-credentials: false`.
  - With `SHA` set to that commit:
    1. If `git tag --contains "$SHA" --list 'v*'` prints anything, stop: a newer version already holds this commit. This covers CI runs that finish out of order.
    2. Find the last tag with `git describe --tags --abbrev=0 --match 'v[0-9]*' "$SHA"`. A non-zero exit means no tag yet.
    3. Read the messages with `git log --format=%B%x00 "$LAST..$SHA"`, or `"$SHA"` alone with no tag. Apply the bump.
    4. Create the release with `gh release create "v$NEXT" --repo "$GITHUB_REPOSITORY" --target "$SHA" --generate-notes`, with `GH_TOKEN: ${{ github.token }}`. This creates the tag, and the notes list the merged PR titles.
  - Keep the bump logic in a small script with a test, or inline shell under about 30 lines. Don't add semantic-release for this alone.
- **Repository settings** (the owner runs these once; they change the repo):
  - Allow squash merges only, titled by the PR, so the PR title that `pr-title.yml` checks is exactly the subject on the default branch, and a `BREAKING CHANGE:` in the PR body lands in the message: `gh api -X PATCH repos/<owner>/<repo> -F allow_merge_commit=false -F allow_rebase_merge=false -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY`. With the default `COMMIT_OR_PR_TITLE`, a one-commit PR lands under its commit's message, not the checked title.
  - Protect the default branch and require `ci` and `pr-title`. Without that, a direct push with a bad subject still gets a version, as a patch.
- **Published packages.** A release made with `GITHUB_TOKEN` triggers no other workflow, so publish in the same job, after the release: set the manifest from the tag without committing it (`npm version "$NEXT" --no-git-tag-version`), then publish as the package row says.
- **Checks.** Before the first push, run the bump logic against a scratch clone of the default branch and confirm the version it prints. Then tag the clone and run it again: it prints nothing. The workflow runs only from the default branch, so confirm the first real run with `gh run list -w release` and `gh release view`.
- **Docs.** Say in the repo's AGENTS.md that the PR title becomes the commit subject and sets the version.

## Random UI exploration

[Bombadil](https://github.com/antithesishq/bombadil) finds bugs in combinations of actions nobody scripted, such as deleting an item and then pressing Back. Its built-in rules catch uncaught errors, `console.error` and pages that load with a 4xx or 5xx status; your own rules find the rest, failed API calls included.

- **Add it when** the app has several features that change the same state (lists with edit and delete, multi-step forms, modals, drafts, undo, notifications) and you can name at least three rules that must always hold. Cover state logic that runs without a browser with a fast-check model-based test first. It can wait until those features exist.
- **Install.** One dev dependency, `@antithesishq/bombadil`, pinned to an exact version. It is about 50 MB, needs Chrome or Chromium for web apps, and runs on Linux and Apple Silicon macOS only.
- **Target.** Only a local or disposable instance with seeded data and external services faked. It presses delete, submit and pay.
- **Files.** Put rules in `bombadil/specification.ts`; Vitest, Bun test and Playwright would pick up a `*.spec.ts` name. Include the file in typecheck and list it as a Knip entry. Write traces to the gitignored `.bombadil/`; they can hold secrets.
- **Rules.** Keep the built-in ones and add 3 to 5 from the product's contract. Pair each limit with a rule that the feature still works. Plant a bug for each rule to confirm it fails, since a rule that never triggers passes silently.
- **Script.** Add `test:explore`, outside `verify`: `mkdir -p .bombadil && bombadil browser fuzz --headless --time-limit-fuzz 5m --output-path ".bombadil/$(date +%s).bin" http://localhost:3000 bombadil/specification.ts`, with the app already running. It exits with 2 when a rule fails. For a terminal UI use `bombadil terminal fuzz --specification bombadil/specification.ts <same limits and output> -- <command>`.
- **CI.** A scheduled workflow, never a required pull-request check: runs are random, so one can fail a change that did not cause the bug.
- **Learn more.** `bombadil skill show writing-specifications` (also `fuzzing` and `investigating-failures`) prints guides for the installed version; don't run `skill setup`, which writes to the home directory. Known traps, such as rules with a deadline, are in the [testing skill's Bombadil reference](https://github.com/nejcm/agents/blob/main/skills/testing-best-practices/references/bombadil.md).

## Completion report

Report the repo profile, changes made, checks run, and any not-applicable items or exceptions. For every exception, include the reason and the file or command that proves it is intentional.
