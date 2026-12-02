# Contributing

## Requirements

- [Bun](https://bun.sh) 1.4.3 — pinned via `packageManager` in
  `package.json` and `oven-sh/setup-bun` in CI. Bun 1.4 switched
  `bun.lock` to a new `lockfileVersion: 2` format that Dependabot's and
  Renovate's bundled Bun (1.3.x as of this writing) can't parse and
  silently corrupts back to v1 -- staying below 1.4 here keeps the
  dependency bot actually working.
- [lefthook](https://github.com/evilmartians/lefthook). `bun install` then
  `lefthook install` once, after cloning.
- [Docker](https://www.docker.com/), for gitleaks: the hooks run it from the image
  pinned in `.github/workflows/gitleaks.yml` through `scripts/hook-tool.sh`, so
  nothing else is installed and the hook fails if Docker is missing. It scans
  for committed secrets in the `pre-commit` and `pre-push` hooks and in CI
  (`.github/workflows/gitleaks.yml`), over the whole history each time.

Bun is the runtime here, not just the package manager -- there's no Docker
wrapper the way this account's Go repos use one. A `go`/bun toolchain is
already on any machine doing that language's work, so hooks and CI run it
natively.

## Building and testing

```sh
bun run typecheck
bun test
bun x @biomejs/biome check .
bun run build
```

`lefthook run pre-push` runs the same set (plus `sort-package-json --check`),
so that's the one command to run before opening a pull request.

Two jobs share the dependency audit, both through
[advisory-scan](https://github.com/alrayyes/advisory-scan). The `audit` job
runs on a pull request that changes `package.json` or `bun.lock`, audits the head and the base,
and fails only on advisories the pull request adds. So an advisory published
overnight doesn't turn unrelated pull requests red. `advisory-scan.yml`
audits `main` daily, on every push that changes those files, and on demand,
and keeps one open issue titled "Dependency advisories". It closes that issue
when the audit is clean. There's no ignore list: an advisory with no fix
stays in that issue until one ships.

## Regenerating the types

`src/generated/schema.ts` is generated from `openapi/openapi.yaml` by
[openapi-typescript](https://openapi-ts.dev/) -- never hand-edit it. The spec
itself is pinned to a commit of
[alrayyes/pipeline-analytics](https://github.com/alrayyes/pipeline-analytics)
recorded in `openapi/SPEC_COMMIT`; `.github/workflows/regenerate.yml` bumps
that pin weekly and opens a pull request when pipeline-analytics' spec has
moved. To do it by hand:

```sh
./hack/fetch-spec.sh
bun run generate
```

Diff `openapi/openapi.yaml` (not the generated types) to decide whether a
change needs a major, minor or patch bump. The version follows the API
contract, not the commit history: a breaking change to the spec is a major
bump, a new endpoint or field is a minor one, and anything else is a patch.

## Why openapi-typescript + openapi-fetch

`openapi-generator`'s generic TypeScript templates were considered and
rejected: its per-language templates are inconsistent in idiom quality, and
the generated TypeScript reads like every other language's client with the
syntax swapped rather than like hand-written TS. `openapi-typescript`
(types only, no runtime) plus `openapi-fetch` (a ~6&nbsp;KB typed wrapper
around the platform `fetch`) produces a client that's genuinely idiomatic
and has almost no dependency weight of its own. The tradeoff is the same
for every generated SDK here: generate what the spec already says, so the
types can't drift from it, and hand-write what it can't express.

`src/generated/schema.ts` is the generated boundary -- types only. Every
other file under `src/` (the client wrapper, auth, retry, pagination, error
typing) is hand-written on top of it and is what the test suite actually
covers; testing the generated type mapping again would just be testing
openapi-typescript, not this SDK.

## Commits and releases

Commit messages follow [Conventional
Commits](https://www.conventionalcommits.org/), linted by commitlint on
`commit-msg`. Merging to `main` is what
[release-please](https://github.com/googleapis/release-please) reads to keep
an open release pull request with the next version and changelog; merging
that pull request tags the release and publishes the package to npm.

## Dependabot merges

Dependabot pull requests arm auto-merge themselves, under `RELEASE_TOKEN`. A
merge made with the default `GITHUB_TOKEN` starts no workflows, so `main` would
get no CI run and a `fix:` bump no release. A run that Dependabot triggers can't
read Actions secrets, so the repository holds `RELEASE_TOKEN` twice: under
Settings → Secrets and variables → Actions, and again under Dependabot. Rotate
both together.

`.github/scripts/auto-merge-token.test.sh` runs in the `changes` job. It fails
when a `*auto-merge.yml` workflow has no `gh pr merge` or `gh api …/merge` step
it recognises, or when such a step doesn't set `GH_TOKEN` to `RELEASE_TOKEN`. It
reads text, not YAML, so it guards against the usual slip and proves nothing
more.

## Branching

Every change lands through a pull request; nothing is pushed straight to
`main`.
