# Agent instructions

[Describe the project, runtime, and main packages in one short paragraph.]

## Start here

- Read README.md and, if present, CONTEXT.md before changing domain behavior.
- [Link the architecture, API, design, and deployment docs that are authoritative, each with "Read before touching <paths>".]
- [Name generated files and the source files that produce them.]

## Constraints

- [State security, data, compatibility, or architecture invariants that are not obvious from code.]
- Keep runtime dependencies small; justify new dependencies against an existing or platform option.
- Follow the existing package manager, formatter, linter, and test runner. Do not migrate them as incidental cleanup.
- Never commit secrets, local environment files, generated credentials, or real user data. Never read or print `.env`; `.env.example` lists the names.
- Never bypass hooks or checks (`--no-verify`, skip flags); fix the cause.
- Unless the request names the change, ask before editing CI workflows, adding, removing, or upgrading dependencies (and their lockfile changes), or editing [list shared config files, e.g. tsconfig base, lint/format config]. A request that names the change is the go-ahead for that change only.
- Always ask before anything irreversible or outward-facing: data deletion, force-push, publish, release.
- `.plans/` is local scratch: never commit it or paste it into PRs.

## Commands

| Purpose | Command |
| --- | --- |
| Install | [exact command] |
| Build (optional) | [exact command, or delete row] |
| Format | [exact command] |
| Format check | [exact command] |
| Lint | [exact command] |
| Typecheck | [exact command] |
| Test | [exact command] |
| Random UI exploration (optional) | [exact command, or delete row] |
| Unused code | [exact command] |
| Verify | [exact command] |

## Change workflow

- Trace the relevant code path and callers before editing shared behavior.
- Add or update tests for behavior changes and keep docs accurate.
- Run the narrowest relevant checks while working, then Verify before reporting done; if Verify is unavailable or unrelated, say which checks ran and which were skipped.
- Do not weaken checks to make a change pass; explain intentional exceptions beside the config and here.
- Do not run deployment, release, data reset, or destructive commands as a test.
