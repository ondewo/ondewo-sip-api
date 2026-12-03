# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working Principles

Behavioral guidelines to reduce common mistakes. They bias toward caution over speed; for trivial tasks, use judgment.

### Think before coding

Don't assume. Don't hide confusion. Surface tradeoffs.

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### Simplicity first

Minimum code that solves the problem. Nothing speculative.

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### Surgical changes

Touch only what you must. Clean up only your own mess.

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.

When your changes create orphans:

- Remove imports/variables/functions that _your_ changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: every changed line should trace directly to the user's request.

### Goal-driven execution

Define success criteria. Loop until verified.

Transform tasks into verifiable goals:

- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```text
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

These guidelines are working if: fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and
clarifying questions come before implementation rather than after mistakes.

## Logging

```python
from loguru import logger as log
```

- **Levels:** `log.trace()`, `log.debug()`, `log.info()`, `log.warning()`, `log.error()`, `log.exception()`. Choose by
  hotness/verbosity — `trace` for per-token / hot-path detail, `debug` for routine method entry/exit, `info` for notable
  lifecycle events, `warning` / `error` / `exception` for problems.
- **Interpolate with f-strings, not loguru's `{}` positional args.** Consistent with the Code Style rule, use
  `f"…{value}"`; only add the `f` prefix when the string actually interpolates (`"START: …"` with no params stays a
  plain string).
- **`START:` / `DONE:` bracketing.** Wrap a method (or other notable operation) with a `START:` line at entry and a
  `DONE:` line at exit, both naming `ClassName: method_name` (append `: param={value}` context where useful):

  ```python
  log.debug("START: IntentBertClassifier: predict")
  ...
  log.debug(f"DONE: IntentBertClassifier: predict. Elapsed time: {perf_counter() - start_time:.5f}")
  ```

- **Timing uses `perf_counter()`, rendered `:.5f`.** Measure elapsed time with `time.perf_counter()` captured as a start
  value and subtracted at the `DONE:` line; always format the elapsed value with the `:.5f` spec:

  ```python
  from time import perf_counter

  start_time: float = perf_counter()
  ...
  log.info(f"DONE: SESSION SERVICER: DetectIntent. Elapsed time: {perf_counter() - start_time:.5f}")
  ```

  Never measure a duration with `time.time()` — reserve `time.time()` for wall-clock timestamps (epoch seconds persisted
  to a DB / proto, unique-id or filename stamps). `perf_counter()` has an undefined epoch and must not be stored or
  compared across processes.

## Docstrings

Google-style, triple double-quotes:

```python
"""
Short imperative summary line.

Args:
    param_name (type):
        Description of the parameter.

Returns:
    type:
        Description of the return value.

Raises:
    ExceptionType:
        When this exception is raised.
"""
```

## Git Commits

- **Never include Claude as author or co-author** in commit messages, PR descriptions, or any other text. Do not add
  `Co-Authored-By: Claude…` trailers, "Generated with Claude Code" footers, or any similar attribution.
- The user's own git author identity (already configured in git) is the only identity that should appear on commits.
- This rule overrides the default Claude Code commit-template guidance.
- **Never prepend the JIRA ticket ID** (e.g. `[OND211-2386]`) to the commit subject yourself. The `giticket` pre-commit
  hook reads the ticket from the branch name (`(feature|bugfix|support|hotfix)/<TICKET>-…`) and prepends `[<ticket>]`
  (with a trailing space) automatically. Writing the prefix manually produces a duplicate like
  `[OND211-2386] [OND211-2386] feat: …`. Write the subject as plain Conventional Commits (`feat: …`, `fix(scope): …`,
  `docs(types): …`) and let the hook add the prefix on commit.

## General Principles

- Follow existing patterns before introducing new abstractions.
- Keep changes minimal and consistent with surrounding code.
- Validate inputs early with descriptive, context-rich error messages.
- Use context managers for files, sockets, and thread pools.
- Prefer region comments for grouping methods in files that already use them.
- End edited Markdown and YAML files with a trailing newline.

## Client-release orchestration (`release_all_clients`)

The flow is described in README "Automatic Release Process - Clients"; the logic lives in
`scripts/release_client.sh` and `scripts/with_devops_accounts.sh`, and `scripts/test_release_driver.py`
runs it against fake client repositories. Invariants, each of which a past run violated:

- **All eleven SDKs are in `CLIENTS`.** Only five (python nodejs typescript angular js) used to be, so
  cpp, csharp, go, java, php and rust were never released from here. Their RELEASE.md headings spell the
  language as the capitalised name except `C++` and `PHP` (`CLIENT_DISPLAY_NAME_<x>`).
- **SKIP means "tag on origin AND `release_verify` passes".** It used to be "some branch name contains the
  version" (`branch -a | grep`, unanchored), so a client that failed after pushing `release/<version>` was
  reported as done on the re-run, and `release/15.5.0` made 5.5.0 a SKIP. A branch without a tag, or a tag
  whose `release_verify` fails, is FAILED. The marker file still separates SKIP from RELEASED (make flattens
  exit codes to 2); a marker only counts when the client exited 0.
- **`preflight_all_clients` is a prerequisite** of the parallel release (`.NOTPARALLEL:` keeps the order
  under `-j`): one failing preflight stops the run before anything is released.
- **Bounded parallelism:** `release_all_clients_after_preflight` feeds `CLIENTS` to `xargs -P $(RELEASE_JOBS) -I{} $(MAKE) release_client_job RELEASE_JOB_CLIENT={}` (`RELEASE_JOBS?=2`; `release_all_clients` checks it is a positive integer before the devops-accounts clone, and the release target checks again: `xargs -P 0` would mean unbounded; `RELEASE_JOBS=1` is sequential in `CLIENTS` order). `release_client_job` runs one `release_client` into `release_run_<client>.log`, writes `.client_status-<client>` and prints `START:`/`DONE:` lines; it **always exits 0**, because an exit code of 255 makes xargs stop starting the remaining clients. `scripts/release_client.sh` starts the client make without `MAKEFLAGS` and without every command-line variable, and no `ondewo-sip-client-*` Makefile uses `RELEASE_JOBS` or `RELEASE_JOB_CLIENT` (checked: none of the 11). `TestBoundedParallelism` in `scripts/test_release_driver.py` measures the maximum concurrency with a stub per client release: 1/2/11 at `RELEASE_JOBS=1/2/11`.
- **A client without `release_preflight` / `release_verify` FAILS** with "client <x> lacks …"; never skip it.
- **One devops-accounts clone per run**, in `mktemp -d`, never in a checkout, removed by an EXIT trap; each
  client gets a private copy as an ABSOLUTE path (clients run as `make -C <client>`, where a relative
  `./ondewo-devops-accounts` resolves to nothing and the client silently clones its own; a client deleting
  "its" clone cannot break a parallel one). The wrapper lines call `make`, not `$(MAKE)`: make executes
  `$(MAKE)` lines under `-n`, so a dry run cloned the credentials.
- **Cleanup on every exit path, no sudo**: the client clone and the private temp dir go in the script's
  EXIT trap; root-owned files go through a digest-pinned busybox container.
- **No bare `export`**, and the client make starts without `MAKEFLAGS` and without every variable named in
  it: make exports command-line variables (`CLIENT=…`) to children, and a client's `?=` would take them.
- **Version rewrites are anchored** on the assignment at the start of a line (`^ONDEWO_SIP_VERSION\s*=`,
  `^(ONDEWO_)?SIP_API_GIT_BRANCH\s*=`). Unanchored, they also rewrote lines that merely mention the
  variable (the go client's go.mod check echoes `ONDEWO_SIP_VERSION=${ONDEWO_SIP_VERSION}`, a csharp
  comment shows `make build ONDEWO_SIP_VERSION=1.2.3`).
- **The proto compiler is pinned** (`ONDEWO_PROTO_COMPILER_VERSION`, 5.17.0 since 5.7.0; was 5.15.7), not "the first tag the API
  returns". 5.15.7 was the newest tag before 5.17.0 and a superset of 5.15.5, which nine SDKs were on; angular needs it
  (it omits the client-streaming and bidi RPCs angular cannot generate, which `SipStreamCallAudio` is) and
  the typescript client gets the transitive google-dependency fix. Python was on 5.15.3; nothing for
  python changed after it.
- The client make's output is piped through `tee` under `set -o pipefail`; a plain pipe returns tee's 0.
- **The client clone and the client make run under umask 022**, not the driver's private 077. A client builds
  docker images from its checkout and runs them with `--user $(id -u)`; COPY keeps file modes, so a 0600
  checkout left the php proto-compiler entrypoint unreadable (`compile-proto-2-php.sh: Permission denied`,
  first 5.5.2 run). Only the notes, the devops copy and the logs stay 077.

## Pre-commit upgraded (language-agnostic hook set)

Pre-commit here uses only the language-agnostic hooks — **markdownlint-cli2, pre-commit-hooks hygiene, giticket, conventional-pre-commit** — no ruff/mypy/uv (there is no Python). Generated docs (`docs/`) and any generated code are excluded via the top-level `exclude:`.

- **markdownlint MD053 is disabled** (its auto-fix deletes `[comment]: <>` reference-definition markers).
- **markdownlint RELEASE.md reformatting is content-safe**: it only strips trailing whitespace and adds blank lines around headings — the `## Release … <VERSION>` headings and `*****` separators that `ondewo_release` greps for remain intact. (Confirmed: the 6.5.0 release notes sliced correctly after the reformat.)

## GitHub Actions — `Generate API Documentation` is a required gate

`.github/workflows/generate-doc-and-deploy.yaml` is the repository's **only** workflow and it is a blocking check,
not advisory: it runs on every push to `master`, on every pull request whose **base** is `master`, and on
`workflow_dispatch`. One job, `generate-doc-and-deploy`, with three declared steps — none of them a `run:` script,
all three `uses:` — plus the implicit image build GitHub inserts for the docker action:

1. `actions/checkout@v5` with `submodules: true`.
2. `ondewo/ondewo-protoc-gen-doc-action@master` — a **docker** action. GitHub first builds its `Dockerfile`
   (`FROM pseudomuto/protoc-gen-doc`) as its own step, then runs `entrypoint.sh` with the action's default inputs
   `formats=html,md` and `filename=index`. The entrypoint copies `resources/html/style.css` into `docs/` and runs
   `protoc -I. -Igoogleapis --doc_opt=/resources/templates/<fmt>.tmpl,index.<fmt> --doc_out=docs` over
   `$(find ondewo -name '*.proto' | sort)`, once per format.
3. `JamesIves/github-pages-deploy-action@v4`, which commits the regenerated `docs/` back to `master`'s `docs/`
   folder. It is skipped under `act` (`if: ${{ !env.ACT }}`) and **cannot be reproduced locally** — it needs the
   runner's `GITHUB_TOKEN` and push rights. Do not try; the other two steps are the whole gate.

**Reproduce steps 1–2 locally with the repository's own target.** It clones the same action at the same ref and
builds the same image, so it is the CI command rather than an approximation — do not hand-roll a `protoc` invocation
against a locally installed compiler, which would use a different protoc version and different templates:

```bash
make build_docs          # clone ondewo-protoc-gen-doc-action@master, docker build, docker run "html,md" "index"
make clean_docs_builder  # ALWAYS finish with this; see the untracked-clone note below
```

**A file, service, message or enum description is one paragraph per source line.** protoc-gen-doc renders them
with `{{p .Description}}`, which starts a new paragraph at every newline, so a description wrapped at 120
characters is published broken mid-sentence (field, enum-value and method comments are inserted raw and wrap
freely). `make doc_rendering_check` enforces it (a step of this workflow, before the docs are generated, and a
prerequisite of `make release`), `make doc_rendering_fix` reflows; rules and the `&#10;` convention inside `<pre>`:
`doc_rendering/README.md`.

What is sharp about it, all of it observed while running the above:

- **The gate is "protoc succeeds", NOT "`docs/` is up to date".** `entrypoint.sh` only writes files; nothing
  compares the generated output against what is committed. A proto edit whose `docs/` was never regenerated passes
  the workflow, and step 3 then regenerates and commits it on `master`. So a green run is **not** evidence that the
  committed `docs/` matches the protos — regenerate and diff if you need to know that.
- **What does turn the step red is an unresolvable import.** `-Igoogleapis` names a directory this repo does not
  contain, so every run prints `googleapis: warning: directory does not exist.` once per format. That is harmless
  only because `ondewo/sip/sip.proto` imports nothing beyond `google/protobuf/empty.proto` and
  `google/protobuf/timestamp.proto`, which protoc resolves from its own bundled include. Verified by adding a
  scratch proto that imports `google/api/annotations.proto`: the same container exits **1** with
  `google/api/annotations.proto: File not found.`. If a proto ever needs googleapis, the workflow has to vendor or
  check it out — the existing warning is not a spare tyre.
- **The action is pinned to `@master`, a moving ref**, and it publishes no tag to pin to instead. A green run is
  evidence about the action as it was that day, not a standing guarantee. `make build_docs` clones `--depth 1`
  master as well, which is exactly what makes it a faithful reproduction.
- **`make build_docs` leaves `.tmp-protoc-gen-doc-action/` behind and that path is NOT in `.gitignore`** — one
  careless `git add .` vendors a whole clone of the action into this repo. `make clean_docs_builder` removes it
  together with the local image.
- **`submodules: true` is a no-op** — there is no `.gitmodules`. Do not add a proto dependency expecting checkout to
  fetch it for you.
- **There is no uv / ruff / mypy / pytest / coverage step to reproduce.** This repository tracks zero `.py` files;
  the `flake8` and `mypy` Makefile targets download their configs from `ondewo-sip-client-python` and would lint
  nothing here, and no workflow calls them. Hunting for a `--cov-fail-under` or a `[tool.coverage.run] source` list
  in this repo is a dead end — the protos and the generated docs are the whole surface.
- The single deliberate divergence in `make build_docs` is `--user $(id -u):$(id -g)`, so the regenerated files
  belong to you rather than to root. Container, arguments and generated bytes are otherwise identical to CI.

**Read the real verdict instead of guessing** (there is no `gh` CLI on these machines):

```bash
SHA=$(git rev-parse HEAD)
curl -s "https://api.github.com/repos/ondewo/ondewo-sip-api/actions/runs?head_sha=$SHA" \
  | python3 -c 'import json,sys
for r in json.load(sys.stdin)["workflow_runs"]:
    print(r["path"], r["status"], r["conclusion"])'
```

A commit on a feature branch with no open PR into `master` has **no run at all** — an empty `workflow_runs` list
means "never triggered", which is not the same as a failure.

## Jenkins — never trigger a multibranch scan or branch indexing

**NEVER trigger a Jenkins multibranch scan or branch indexing.** Do not call a multibranch/folder job's
`build`, `scan`, or reindex endpoints, click "Scan Repository Now" / "Build Now" on a folder, run
`p4 scan`, or use any API/CLI that reindexes branches or scans the repository. A scan/reindex runs across
**every** branch, consumes CI resources, and can kick off unintended builds and deploys.

If a branch is not building — it was not discovered, or its job is marked `buildable: false` / orphaned —
**report it and stop**. Let the user or a Jenkins admin adjust branch-discovery/config or rename the branch
to the convention. Never force a build by scanning or reindexing.

## Releasing: preflight and the traps that have actually bitten

Written after a release program across every ONDEWO client in one session. Each item below
cost real time or a broken artefact; every statement is derived from THIS repo's Makefile.

### Before you touch the version, check the released tag is in `master`

Releases here are cut from a `release/<version>` branch and are **not always merged back**, so
`master` can be missing work that is already published — and because a later version number
sorts above the unmerged one, a consumer upgrading silently loses it. The ondewo-nlu-client-python
7.1.0 release was exactly this: it shipped from a `master` that had never seen 7.0.5's
offline-token hand-off, so PyPI's newest release was a regression against its predecessor.

```bash
latest=$(git tag --sort=-v:refname | head -1)
git merge-base --is-ancestor "$latest" master && echo "in master" || echo "NOT in master -- merge first"
```

A fast-forward (`git merge --ff-only <tag>`) is the common case. A true merge needs care: resolve
metadata toward `master` and keep BOTH release-note sections, newest first — a reader upgrading
from the older line still needs the older entry.

### The release notes are sliced by an EXACTLY-CASED heading

`CURRENT_RELEASE_NOTES` slices `RELEASE.md` with a perl range. In THIS repo the opening
pattern is, verbatim (anchored, the version quoted so `5.5.1` does not open on `5.5.10`):

```text
^#+ Release ONDEWO SIP API \Q${ONDEWO_SIP_API_VERSION}\E$
```

So the heading of a new entry must read exactly `## Release ONDEWO SIP API <version>`. **This wording is
not consistent across the ONDEWO repos** — some say `... <Name> Client`, some `... Client
<Name>` with the words reversed, the API repos say `... API` with no `Client` at all, and the
casing varies (`Js`, `Nodejs`, `Typescript`, `Survey`). Do not carry a heading over from a
sibling repo. Copy the PREVIOUS entry in this file and change only the version, or read the
pattern above out of the Makefile.

A heading that does not match yields an **empty slice**, and the GitHub release is then
created with empty notes or fails outright. Verify before releasing:

```bash
grep -c '^## Release ONDEWO SIP API ' RELEASE.md     # must be >= 1 for your new version
```

### Where the release notes live

This repo does NOT regenerate the root `RELEASE.md` from `src/`, so the root file is the one
the release reads. Keep `src/RELEASE.md` in step by hand if it exists.

### Publish order decides how a partial failure is recovered

`make release` in this repo runs `create_release_branch`, `create_release_tag`, then
`build_and_release_to_github_via_docker`. A failure after the branch was pushed leaves the branch (and
maybe the tag) on origin, and `spc` will then refuse a re-run. Recover by running only the remaining
step, not the whole target.

### Verify against the registry, with the REAL package name

This package publishes as **`<see package.json name>`**, which is not always the repository name — the JS client
publishes as `@ondewo/ondewo-nlu-client-js` (doubled `ondewo`), so a lookup by repo name returns
a 404 that reads like a failed release. Check the name in the manifest first, then:

```bash
npm view <see package.json name> versions --json
```

**An npm publish can be STAGED but not yet served.** Immediately after a publish the registry may
answer 404 for the new version while refusing a re-publish with
`409 Cannot publish over previously staged version`. That is not a failure and the version is
not burned — wait and re-check before bumping to a new number.

### The release keeps credentials off argv and out of the checkout

`make ondewo_release` no longer clones `ondewo-devops-accounts` into the checkout or passes the token
on a command line: `scripts/with_devops_accounts.sh --github-token` clones it into a private
`mktemp -d`, loads `GITHUB_GH_TOKEN` into the release sub-make's environment and deletes the clone
before the release runs. `scripts/check_release_credentials_hygiene.py` fails on a token that reaches a
recipe's command line. A client release may still print its own registry credentials until that client
follows the release contract, so keep capturing release logs with `umask 077` and read them before you
delete them.

### Run the release from `master`, and check with `git branch --show-current`

A release ends by checking out `release/<version>`, and **nothing checks you out back**. Start the
next release from that leftover checkout and `git commit` + `git push` land on the OLD release
branch: the new `release/<version>` is cut from it, the tag points into it, and `master` never sees
the release at all. Measured on ondewo-csi-client-typescript 5.5.1 -- npm had it, the tag had it,
and `origin/master` was still at 5.5.0. Recovery was a fast-forward (`git merge --ff-only
release/5.5.1`), which worked only because nothing else had moved; a diverged `master` needs a real
merge.

```bash
git branch --show-current            # must print master BEFORE `make ondewo_release`
```

### The release `git add` list is an ALLOW-LIST, so anything outside it ships but is never committed

`make build` writes files the release target then stages from a fixed list of paths. Anything the
build touches that is not on that list reaches the registry and is **absent from the tag of that
same version** -- two different things under one name, with nothing anywhere reporting it.

Both directions have bitten: a hand-written directory the build copies into the package, and a
tracked file the build regenerates. Whatever `make build` writes, either stage it or prove the
release does not need it.

The general check costs nothing:

```bash
git status --porcelain    # MUST be empty after a release; anything left is published-but-uncommitted
```

### Write the RELEASE.md section BEFORE releasing, or the release stops

`CURRENT_RELEASE_NOTES` slices RELEASE.md between the heading naming this exact version and the next
`*****` separator. No heading means an EMPTY slice, and `gh release create -n ""` succeeds with no notes
and no error anywhere; ondewo-nlu-client-js and -typescript 7.1.1 shipped that way and had to be
repaired after the fact. Here `spc` (Test 3) refuses a section without content before any branch is cut,
and `build_gh_release` refuses empty notes again.

```bash
cat RELEASE.md | perl -ne 'print if /<the exact heading> <version>/../^\*{5}/' | wc -l   # must be > 0
```

### Verify the three artefacts separately -- they fail independently

GitHub's release API returned 500 twice in one session, leaving the registry and the tag correct and
**no release object at all** (nlu-client-js and -angular 7.1.1); `gh release create` after the fact
repairs it without touching the artefact.

```bash
git tag --list <version> ; gh release view <version> --json body --jq '.body|length'
```
