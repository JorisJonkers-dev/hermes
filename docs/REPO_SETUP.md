# Bootstrapping a new JorisJonkers-dev repo from this template

1. **Create the repo from the template** (GitHub "Use this template", or
   `gh repo create JorisJonkers-dev/<name> --template JorisJonkers-dev/repo-template
   --private`).
2. **Apply the branch ruleset** so `Pipeline Complete` is required:
   ```bash
   scripts/apply-ruleset.sh JorisJonkers-dev/<name>
   ```
3. **Wire the real CI**: replace the placeholder `Lint`/`Test`/`Coverage`/`Build`
   **steps** in `.github/workflows/ci.yml` with this repo's real checks, or copy
   the nearest caller template from `templates/workflows/`.

   Keep them as steps in the one `Pipeline Complete` job. GitHub bills every job
   rounded up to a full minute, so splitting fast checks across jobs multiplies
   the bill by the job count while the work stays the same — in this estate that
   rounding, not compute, was the large majority of private-repo Actions spend.

   Add a second job only when you must: a reusable workflow (`uses:`) cannot be
   a step. When you do, gate it from the `Pipeline Complete` job with
   `needs:` plus a final step that fails unless its result is `success` — see
   the comment at the top of `ci.yml`. Compare against `success` rather than
   `failure`, so a skipped or cancelled job fails too.
4. **Wire the coverage gate**: every repo must enforce **>=80% line coverage**.
   - Gradle: apply JaCoCo and run `jacocoTestCoverageVerification` with a line
     coverage minimum of `0.80`.
   - Node: run Vitest with c8 coverage enforcement, for example `c8 --lines 80
     vitest run`.
5. **Set the release artifact**: edit `release.yml`'s `publish` job for this
   repo's artifact type (Maven / npm / image), and set `release-type` in
   `release-please-config.json` accordingly. New GitHub Packages publish as
   public on this account, but verify package visibility after the first
   publish.
6. **Set the starting version** in `.release-please-manifest.json`.
7. **Install private-repo hooks** when GitHub branch protection is process-gated:
   ```bash
   scripts/install-git-hooks.sh
   ```
8. **CODEOWNERS / README**: adjust owners and replace this README's body with
   the repo's purpose.
9. **Set the `workspace-<group>` topic** on the repo. Submodule placement in
   the [`workspace`](https://github.com/JorisJonkers-dev/workspace) monorepo is
   derived from this topic, giving `<group>/<repo>`:

   ```sh
   gh repo edit <owner>/<repo> --add-topic workspace-services
   ```

   Valid groups are listed in `workspace/.workspace/groups.txt`:
   `services`, `ui`, `libs`, `platform`, `tooling`, `tests`, `tools`, `data`.

   A repo with no such topic lands in `inbox/` rather than blocking the sync -
   **so forgetting this fails quietly**. Confirm placement by reading the path
   in `workspace/.gitmodules` after the next daily sync, not by checking that
   the topic is set.

10. **Adjust `CLAUDE.md`** for the repo. The template ships a short pointer to
    the estate-wide agent contract in `workspace/CLAUDE.md`; add anything
    specific to this repo below it, and leave the pointer in place.

11. **Choose dependency policy depth**:
   - Keep the root `renovate.json` for the default JorisJonkers-dev policy;
     Renovate alone updates dependencies, so the repo ships no Dependabot file.
   - Copy richer stack-specific variants from `templates/dependency-policy/`
     when the repo needs Dependabot ecosystems, dependency-review, Scorecard, or
     advanced CodeQL setup.
12. **Choose root tooling presets** from `templates/root-tooling/` when the repo
   has frontend linting, local hooks, Stryker mutation testing, ADRs, or docs
   indexes.
13. **Opt into Project or hygiene callers** by copying the
    relevant file from `templates/workflows/` after replacing
    `{{github_workflows_ref}}` with `v1`, the major tag of `github-workflows`,
    which every release of it moves. The reusable workflow must exist there.
    Every third-party action in the caller templates is pinned by full commit
    SHA (`uses: owner/repo@<40-hex> # vX.Y.Z`); Renovate keeps those pins
    current, reading the version comment and bumping SHA and comment together.
    github-workflows itself is called at `@v1`, so leave the repository
    setting "Require actions to be pinned to a full-length commit SHA" off:
    with it on, a tag ref fails at startup, before any job runs.
    `scripts/validate-templates.sh` fails on any other `uses:`.
14. **Review Docker pattern skeletons** in `templates/docker-patterns/` only as
    design references. They are not production Dockerfiles.
15. **Validate template assets**:
    ```bash
    scripts/validate-templates.sh
    ```

## Concurrency: superseded runs, labels and documentation-only changes

Runners are limited, so a pile of runs for three consecutive commits on one
branch is waste. Every workflow here follows one design:

- **A new commit cancels the older run on the same branch.** The group is the
  pull request (or the ref) and `cancel-in-progress` is
  `${{ github.ref != 'refs/heads/main' }}`. The head commit always has a fresh
  run, so a cancelled older run never blocks the merge.
- **Main is never cancelled.** On `main` the group includes the commit SHA, so
  every commit keeps its run to the end: main always has a finished run and its
  caches are saved. (Grouping main by ref would let a third push replace a
  queued run.)
- **A title edit gets its own group** (`hygiene` caller: the `edited` action
  adds `github.run_id` to the group), so it neither cancels nor is cancelled by
  a push.
- **Labels do not trigger runs.** Bots label and edit a pull request right after
  it opens, and with `labeled`/`unlabeled` triggers every label would start
  another full run. The hygiene override label must therefore be on the pull
  request when it is opened. If a label is added or removed later, the result is
  stale: re-run the workflow by hand (Actions, Re-run all jobs).
- **Documentation-only changes may skip the heavy jobs.** In a repository
  with heavy builds, add a `changes` job that diffs the base against the head and
  gate each heavy job on its output. `Pipeline Complete` still runs
  (`if: ${{ !cancelled() }}`) and still fails on any failed or skipped job; the
  only skips it tolerates are the ones that are expected (for example the
  pull-request-only jobs on a push, or the heavy jobs when `changes` reports
  documentation only). Never loosen the gate to "not failed".

Existing repositories keep the old pattern until they copy these blocks.

## What this template provides

| File | Purpose |
| --- | --- |
| `.github/workflows/ci.yml` | One CI pipeline, one job, named `Pipeline Complete` — the only required check. Includes a coverage gate placeholder |
| `.github/workflows/add-to-project.yml` | Event-driven project boarding. **Delete it in a private repo** — the org-wide sweep covers you there and this costs a billable minute per issue and pull request |
| `.github/workflows/release.yml` | release-please tag/release + artifact publish |
| `.github/rulesets/main.json` + `scripts/apply-ruleset.sh` | Org ruleset as code (requires `Pipeline Complete`) |
| `.github/CODEOWNERS`, `renovate.json` | Ownership + dependency automation |
| `templates/dependency-policy/` | Parameterized Dependabot, Renovate, dependency-review, Scorecard, and CodeQL policy templates |
| `templates/release-please/` | Release-please config and manifest archetypes |
| `templates/workflows/` | Reusable workflow caller templates pinned to published `JorisJonkers-dev/github-workflows` tags, one per stack: jvm, node, python, nix, gitops, docker, tofu |
| `scripts/install-git-hooks.sh`, `templates/push-protection/` | Private-repo pre-push and commit-msg hooks |
| `templates/root-tooling/` | Root editor, prettier, ESLint, Stryker, lint-staged, Husky, gitleaks, docs, and ADR presets |
| `templates/docker-patterns/` | Design-only Dockerfile and entrypoint skeleton fixtures |
| `scripts/validate-templates.sh` | Local validation for template syntax, pins, hooks, policy invariants, and source-value leakage |
| `release-please-config.json`, `.release-please-manifest.json` | Versioning state |
| `CONTRIBUTING.md`, `VERSIONING.md`, `SECURITY.md` | Lean repo-local conventions and security references |
| `.editorconfig`, `.gitattributes`, `.gitignore`, `.gitleaks.toml`, `LICENSE` | Baseline hygiene |
