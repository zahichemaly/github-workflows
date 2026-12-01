# android-github-release

Builds a release APK and publishes it as a GitHub release on the app's repository: a quick way to hand out a build without Google Play. By default it builds `developmentRelease`, which the app signs with its own config (e.g. a committed `debug.keystore`). No secrets are needed.

Workflow: [`.github/workflows/android-github-release.yml`](../.github/workflows/android-github-release.yml). Caller to copy: [`examples/build-release-apk.yml`](../examples/build-release-apk.yml).

## Use it

```yaml
name: Build & Release APK
on:
  workflow_dispatch:
    inputs:
      release_notes: { description: "Release notes (markdown)", type: string, default: "" }
      prerelease: { description: "Mark the release as a pre-release", type: boolean, default: true }

permissions:
  contents: read

jobs:
  release:
    permissions:
      contents: write # the called workflow can't raise its permissions
    uses: zahichemaly/github-workflows/.github/workflows/android-github-release.yml@v1
    with:
      release-notes: ${{ inputs.release_notes }}
      prerelease: ${{ inputs.prerelease }}
```

- The calling job **must** grant `contents: write`, which creating the tag and the release needs.
- **Keep the caller's filename** once it has run. The APK's versionCode is the run number, which is counted per workflow file and restarts at 1 when the file is renamed. A lower versionCode can't be installed over the previous build.

## Inputs

| Input | Default | |
|---|---|---|
| `module` | `app` | the APK is looked up under `<module>/build/outputs/apk` |
| `task` | `assembleDevelopmentRelease` | Gradle task that assembles the APK |
| `java-version` | `25` | match `gradle/gradle-daemon-jvm.properties` |
| `version-code-from-run-number` | `true` | passes `-PversionCode=<run number>` |
| `release-notes` | `''` | markdown; empty for GitHub's generated notes |
| `prerelease` | `true` | |
| `tag-prefix` | `dev-release` | tag and title: `<prefix>-<run number>-<yyyymmdd>-<short sha>` |

## Outputs

`tag`, `release-url`.

## What runs

1. Checkout, JDK, Gradle (the cache is written from any branch).
2. `./gradlew <task>`, plus `-PversionCode=<run number>` when `version-code-from-run-number` is on.
3. Find the APK. It must be exactly one: a fresh runner builds only this variant. ABI splits would need a change here.
4. `gh release create <tag> <apk> --target <sha>`, with the notes or `--generate-notes`, and `--prerelease`. This creates the tag too.

## The app's side

- The variant the task builds is signed by the app's own build config.
- With `version-code-from-run-number`, `versionCode` reads `providers.gradleProperty("versionCode")`, as for [android-play](android-play.md#the-apps-side).
