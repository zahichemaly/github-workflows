# github-workflows — plan

Shared, reusable GitHub Actions workflows for Zahi's Android apps (MyVNDB, BakaMitai, and later apps). Each app keeps a thin caller file (its trigger, permissions, concurrency and app-specific inputs), and the logic lives here, versioned in one place.

**Status (2026-12-01):** Phase 1 is done and released as `v1.0.0` (`v1`), with the recommended answer to every decision in §6. It differs from this plan in these ways (see `CHANGELOG.md`):
- concurrency is built into the shared jobs, so callers need none
- release notes are read through the GitHub API (the whole tag message; git's `%(contents:subject)` joined the first paragraph's lines)
- the GitHub release goes out through `gh release create` instead of `softprops/action-gh-release`
- the Play workflow is split in two, as you asked: `android-play-release.yml` (testing tracks) and `android-play-promote.yml` (production), with `examples/play.yml` and `examples/promote.yml`. This replaces decision 3 and §4.1's single workflow.
- this plan moved to `docs/plan.md`

Phases 0, 2 and 3 remain.

---

## 1. Starting point

Both apps run the same three workflows. Diffing them shows only these differences:

| Workflow | Trigger | BakaMitai vs MyVNDB |
|---|---|---|
| `build-release-apk.yml` | manual | MyVNDB passes `-PversionCode=$GITHUB_RUN_NUMBER`; BakaMitai doesn't |
| `play-release.yml` | tag `v<x.y.z>-<code>-<internal\|alpha\|beta>` | `APP_ID` and a doc link |
| `play-promote.yml` | tag `v<x.y.z>-<code>-production` | `APP_ID` and a doc link |

`Gemfile` / `Gemfile.lock` (fastlane 2.242.0) are identical in both. Every app-specific value already sits in each file's top `env:` block, so the move is mostly turning those values into `workflow_call` inputs.

Repo facts that affect the design:
- `bakamitai-app` and `myvndb-app` are **public**. Both allow all actions, and both have a `google-play` environment holding the Play and upload-key secrets.
- Default `GITHUB_TOKEN` permissions are `write` on bakamitai-app and `read` on myvndb-app. The callers below set permissions explicitly, so this doesn't matter, but `read` is the better default for both.
- `build-release-apk.yml` uses JDK 17 and unpinned `@v4` actions. The Play workflows use JDK 25 and SHA-pinned actions.

## 2. GitHub rules that shape the design

| Rule | Consequence here |
|---|---|
| A public repo can only call reusable workflows that are themselves in a **public** repo | `github-workflows` **must be public**. This is required, not a preference. (Nothing secret lives in it: the same YAML is already public in both apps.) |
| Reusable workflows must sit directly in `.github/workflows/`; subdirectories aren't supported | Flat folder with a naming prefix: `android-*` for callable workflows, `_*` for this repo's own CI. Composite actions *can* live in subfolders (`actions/<name>/`). |
| Max 10 nesting levels, max 50 unique reusable workflows per caller file | Not a constraint. The Play path stays at one hop anyway (see environment secrets). |
| The `github` context in a called workflow is the **caller's** (`ref_name`, `sha`, `run_number`), and `actions/checkout` checks out the **caller's** repo | Tag parsing and release notes from the tag work unchanged. |
| The caller's workflow-level `env:` is **not** passed to the called workflow | Today's `env:` blocks become `with:` inputs. |
| The caller job can't set `environment:`; the **called job** sets it, and the caller still passes the secrets (by name or `secrets: inherit`). An unpassed secret is an empty string, not an error | The called jobs set `environment: google-play`, and the existing "secret is not empty" checks stay. |
| `secrets: inherit` is documented for "the same organization or enterprise" only | Personal-account behavior is unconfirmed, so callers pass secrets **by name**. `inherit` is the fallback to test. |
| Secrets reach only the directly called workflow, not further down a chain | Another reason to keep the Play path to one hop. |
| A called workflow can only **lower** `GITHUB_TOKEN` permissions | Each caller job grants what the workflow needs, e.g. `contents: write` for the GitHub release. |
| Allowed keys on a caller job: `name`, `uses`, `with`, `secrets`, `strategy`, `needs`, `if`, `concurrency`, `permissions` | `concurrency` (the `google-play` group) stays in the caller. Groups are per repo, so the two apps never block each other. |
| A reusable workflow has **no context for its own ref/SHA** | It can't check out its own repo "at the same version" without OIDC or API tricks. This drives the fastlane decision (§5). |
| `uses: ./…` (a local action) resolves against the **caller's** workspace | Shared composite actions must be referenced as `zahichemaly/github-workflows/actions/<name>@<ref>`, with a hardcoded ref. |
| `run_number` is per workflow **file** | Renaming a caller file restarts it at 1. MyVNDB's dev APK `versionCode` comes from it, so **keep the filename `build-release-apk.yml`**. |
| "Re-run failed jobs" reuses the reusable workflow's SHA from the first attempt; "Re-run all jobs" re-resolves `@v1` | After fixing a shared workflow mid-release, re-run *all* jobs, or delete and re-push the tag. |
| Personal accounts have no org-level secrets or variables | Each app keeps its own `google-play` environment and five secrets. The service-account JSON is duplicated per repo. |

## 3. Structure

```
github-workflows/                       public, default branch main
├── .github/
│   ├── workflows/
│   │   ├── android-play.yml            callable: tag → upload to a testing track, or promote to production
│   │   ├── android-github-release.yml  callable: build a release APK → GitHub release
│   │   ├── _lint.yml                   this repo: actionlint + zizmor + internal-ref check, on PRs
│   │   └── _release.yml                this repo: on a vX.Y.Z tag, move the vX tag
│   └── dependabot.yml                  github-actions (/, /actions/*) and bundler (/actions/setup-fastlane)
├── actions/
│   └── setup-fastlane/
│       ├── action.yml                  Ruby + bundler cache, exports BUNDLE_GEMFILE
│       ├── Gemfile                     moved from the apps
│       └── Gemfile.lock                platforms arm64-darwin, ruby, x86_64-linux
├── examples/                           caller files to copy into an app
│   ├── play.yml
│   └── build-release-apk.yml
├── docs/
│   ├── android-play.md                 inputs, secrets, one-time setup, failure table (from BakaMitai docs/8 §4–5)
│   ├── android-github-release.md
│   └── releasing.md                    versioning rules, testing a branch from an app
├── CHANGELOG.md
└── README.md                           catalog: each workflow, current major, usage snippet
```

Later phases (§8) add `android-ci.yml` and, if it earns its place, `actions/setup-android/`.

## 4. Workflows

All third-party actions stay SHA-pinned with a version comment, as in today's Play workflows, and Dependabot bumps them here, once. Inputs reach `run:` steps through `env:`, never as inline `${{ }}`, to avoid script injection (zizmor checks this). Each job declares minimal `permissions:` and a `timeout-minutes`.

### 4.1 `android-play.yml`

One workflow for every `v<x.y.z>-<code>-<track>` tag. It replaces both `play-release.yml` and `play-promote.yml`, so each app needs one caller and one trigger.

Jobs:
- **`parse`** reads the tag into track, versionName and versionCode, with today's regex, error messages and the 2100000000 limit. It runs without an environment and without secrets.
- **`upload`** runs when the track is `internal`, `alpha` or `beta`, in the environment named by `inputs.environment`. Steps are today's `publish` job: release notes from the annotated tag, JDK, Gradle, keystore decode, test and bundle with injected signing, signed-bundle check, artifact upload, `setup-fastlane`, then `fastlane supply`.
- **`promote`** runs when the track is `production`, in the same environment. It gets only `PLAY_SERVICE_ACCOUNT_JSON`, never the upload-key secrets (as today). It no longer checks out the app at all: `setup-fastlane` brings its own Gemfile.

| Input | Default | Today |
|---|---|---|
| `app-id` | required | `APP_ID` |
| `module` | `app` | `MODULE` |
| `variant` | `productionRelease` | `VARIANT` |
| `test-task` | `testDevelopmentDebugUnitTest` (`''` skips) | `TEST_TASK` |
| `java-version` | `25` | hardcoded |
| `promote-from` | `alpha` | `PROMOTE_FROM` |
| `environment` | `google-play` | hardcoded |
| `release-notes-locale` | `en-US` | hardcoded |

Secrets: `PLAY_SERVICE_ACCOUNT_JSON`, `UPLOAD_KEYSTORE_BASE64`, `UPLOAD_KEYSTORE_PASSWORD`, `UPLOAD_KEY_ALIAS`, `UPLOAD_KEY_PASSWORD`. Declare them `required: false` at first and keep the runtime non-empty checks. Switch to `required: true` only after seeing how that validation treats environment-only secrets (§7, phase 2).

Outputs: `track`, `version-name`, `version-code`.

### 4.2 `android-github-release.yml`

Today's `build-release-apk.yml`.

| Input | Default | Notes |
|---|---|---|
| `module` | `app` | |
| `task` | `assembleDevelopmentRelease` | |
| `java-version` | `25` | was 17, see §6 |
| `version-code-from-run-number` | `true` | MyVNDB behavior, see §6 |
| `release-notes` | `''` | empty → GitHub-generated notes |
| `prerelease` | `true` | |
| `tag-prefix` | `dev-release` | tag = `<prefix>-<run>-<date>-<sha7>` |

The APK lookup becomes `find "$MODULE/build/outputs/apk" -name '*.apk'`, failing unless it finds exactly one. A fresh runner builds one variant, so the flavor and build-type path filters aren't needed. The caller job must grant `contents: write`. Outputs: `tag`, `release-url`.

### 4.3 `actions/setup-fastlane`

```yaml
name: Set up fastlane
description: Ruby and fastlane at the versions in this action's Gemfile.lock
inputs:
  ruby-version: { default: "3.4" }
runs:
  using: composite
  steps:
    - uses: ruby/setup-ruby@<sha> # v1.x
      with:
        ruby-version: ${{ inputs.ruby-version }}
        bundler-cache: true
        working-directory: ${{ github.action_path }}
    - shell: bash
      run: echo "BUNDLE_GEMFILE=$GITHUB_ACTION_PATH/Gemfile" >> "$GITHUB_ENV"
```

After it runs, `bundle exec fastlane …` works from any directory. **Verify:** `bundler-cache` with a `working-directory` inside the action's own folder caches and restores correctly.

## 5. Versioning, and where fastlane lives

**Callers use `@v1`.** This repo is tagged `v1.0.0`, `v1.1.0`, …, and `_release.yml` moves the `v1` tag to each new release. Merging and tagging here updates every app on its next run, which is the "manage it in one place" goal. Pinning callers to SHAs (with Dependabot bumping them) is stricter, but every change would then need a PR in every app.

**Major bump (`v2`)** for: removing or renaming an input, secret or output; changing a default's behavior; needing a new permission from callers; changing the tag format. Anything else is a minor or patch release. Write it in `CHANGELOG.md`.

**Where fastlane's Gemfile lives.** A reusable workflow can't find its own ref (§2), so it can't load files from this repo "at the same version" without extra machinery.

| Option | One place | Lockfile | Catch |
|---|---|---|---|
| **A. Composite action `actions/setup-fastlane` holding Gemfile + lock (recommended)** | yes | yes, bumped by Dependabot | The workflow references it with a hardcoded `@v1`. A branch of this repo runs the branch's workflows but `v1`'s action until that ref is retargeted (see testing below). |
| B. Keep Gemfile + lock in each app (today) | no | yes | fastlane is bumped per app, which defeats the goal |
| C. Exact pin inline (`gem install fastlane -v 2.242.0`) | yes | no | transitive gems float, Dependabot can't bump it, slower install |
| D. Read `job_workflow_sha` from an OIDC token, then check out this repo at that SHA | yes | yes | every caller must grant `id-token: write`, plus more moving parts |

Option A's skew only matters while testing a change to `actions/` itself, which is rare: fastlane bumps, Ruby version.

**Testing a change before release** (`docs/releasing.md`):
1. Push a branch here.
2. In an app, on a branch, point the caller at it: `…/android-play.yml@<branch>`.
3. If the change touches `actions/setup-fastlane`, also point the workflow's internal `actions/setup-fastlane@v1` at `@<branch>` on that branch.
4. Run it. For the APK, use **Run workflow** on the app branch. For Play, push an `-internal` tag on that commit; it uses up a versionCode.
5. Revert both refs to `@v1`. `_lint.yml` fails any PR here whose internal `zahichemaly/github-workflows/…@` ref isn't `@v<major>`, so a branch ref can't be merged.
6. Merge, tag `vX.Y.Z`, and let `_release.yml` move `vX`.

**This repo's own CI** (`_lint.yml`, on PRs): actionlint, zizmor (Actions security lint) and the internal-ref check. Rulesets: `main` requires a PR and `_lint`. A tag ruleset restricting updates and deletions targets **`v*.*.*` only**: `_release.yml` must still be able to move the `v1` tag.

## 6. Decisions (recommendations marked)

1. **JDK for the APK build:** 17 → **25** (recommended). It matches `gradle-daemon-jvm.properties` in both apps, so Gradle doesn't download a JVM.
2. **Dev APK versionCode from `run_number`:** today MyVNDB does it and BakaMitai doesn't. **On for both** (recommended): dev builds keep increasing and update in place. BakaMitai's next dev build may get a lower code than its last one (default 5), so it has to be reinstalled once.
3. **Play caller files:** **one `play.yml`** (recommended) vs keeping two files that both call `android-play.yml`.
4. **Fastlane location:** **option A** (recommended), see §5.
5. **Secrets:** **by name** (recommended, documented to work for environment secrets) vs `secrets: inherit` (one line, unconfirmed for personal accounts).
6. **Caller refs:** **`@v1`** (recommended) vs SHA pins.
7. *(Optional, later)* A free GitHub organization for these repos would give org-level secrets (one service-account JSON) and documented `secrets: inherit`. Not needed for this plan.

## 7. Migration

**Phase 0 — you:**
1. Create `zahichemaly/github-workflows` as **public**, default branch `main`, and `git init` this folder with that remote.
2. Add the rulesets from §5.
3. *(Hygiene)* Set bakamitai-app's default workflow permissions to read.

**Phase 1 — build v1 here:** `actions/setup-fastlane` (Gemfile and lock copied from an app), `android-play.yml`, `android-github-release.yml`, `_lint.yml`, `_release.yml`, `dependabot.yml`, `examples/`, `docs/`, README and CHANGELOG. Check locally with `actionlint` and `zizmor`. Tag `v1.0.0` and `v1`.

**Phase 2 — MyVNDB first** (the pipeline was designed and first released there).
- Replace `play-release.yml` and `play-promote.yml` with `play.yml`.
- Make `build-release-apk.yml` a caller, keeping that filename for `run_number`.
- Delete `Gemfile` and `Gemfile.lock`. The `.gitignore` bundler lines can stay.
- Update `docs/plans/18-play-release-pipeline.md` and any CLAUDE.md lines that name the old files.
- Verify:
  1. **Run workflow** on the APK caller.
  2. Push an `-internal` tag with a new versionCode. This is the real test of environment secrets passed by name.
  3. Promote on the next real release.
- If the secrets come through empty, switch the caller to `secrets: inherit` and re-test.

**Phase 3 — BakaMitai:** the same steps. Then update `docs/8-play-release.md` §3 and §6, and the CLAUDE.md lines about the Play workflows and `Gemfile.lock`.

**Tags during the move:** a tag push runs the workflow files *at the tagged commit*. Tags on commits from before the migration still run the old inline workflows, which still have their Gemfiles. The first tag after migration must be on a commit that has the new `play.yml`.

### Caller examples

`play.yml` (BakaMitai; MyVNDB differs only in `app-id: com.zc.vndb`):

```yaml
name: Play
# v<x.y.z>-<versionCode>-<internal|alpha|beta|production>, e.g. v2.0.1-6-alpha.
# Testing tracks build and upload; production promotes Alpha's build. See github-workflows/docs/android-play.md.
on:
  push:
    tags: ["v[0-9]+.[0-9]+.[0-9]+-[0-9]+-*"]

permissions:
  contents: read

concurrency:
  group: google-play
  cancel-in-progress: false

jobs:
  play:
    uses: zahichemaly/github-workflows/.github/workflows/android-play.yml@v1
    with:
      app-id: com.zc.bakamitai
    secrets:
      PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
      UPLOAD_KEYSTORE_BASE64: ${{ secrets.UPLOAD_KEYSTORE_BASE64 }}
      UPLOAD_KEYSTORE_PASSWORD: ${{ secrets.UPLOAD_KEYSTORE_PASSWORD }}
      UPLOAD_KEY_ALIAS: ${{ secrets.UPLOAD_KEY_ALIAS }}
      UPLOAD_KEY_PASSWORD: ${{ secrets.UPLOAD_KEY_PASSWORD }}
```

`build-release-apk.yml`:

```yaml
name: Build & Release APK
on:
  workflow_dispatch:
    inputs:
      release_notes: { description: "Release notes (markdown)", type: string, default: "" }
      prerelease: { description: "Mark the release as a pre-release", type: boolean, default: true }

permissions:
  contents: read

concurrency:
  group: build-release-apk-${{ github.ref }}
  cancel-in-progress: false

jobs:
  release:
    permissions:
      contents: write # create the tag and release; the called workflow can't raise this
    uses: zahichemaly/github-workflows/.github/workflows/android-github-release.yml@v1
    with:
      release-notes: ${{ inputs.release_notes }}
      prerelease: ${{ inputs.prerelease }}
```

## 8. Later

- **`android-ci.yml`** for PRs: `detekt`, unit tests and `assembleDevelopmentDebug` (inputs: `tasks`, `java-version`), uploading test reports on failure. Neither app has PR checks today, and both require zero Detekt findings.
- **`actions/setup-android`** (JDK + Gradle) once three or more workflows repeat those steps. It has the same hardcoded-ref trade-off as §5.
- **Override inputs on `android-play.yml`** (`track`, `version-name`, `version-code`) for non-tag triggers, e.g. uploading to `internal` on every merge.
- **Store-listing upload** (MyVNDB has `docs/store-listing/`), behind an input that is off by default.

## Sources

- [Reusable workflows reference](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations): limits, access, secrets, environments, permissions, allowed caller keys
- [Reuse workflows how-to](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [Community discussion #18602](https://github.com/orgs/community/discussions/18602): no context for a called workflow's own repo or ref
- [nextstrain `workflow-context` action](https://github.com/nextstrain/.github/blob/master/actions/workflow-context/action.yaml): the OIDC `job_workflow_sha` workaround (option D)
