# android-play-release and android-play-promote

Publish an Android app to Google Play from git tags `v<versionName>-<versionCode>-<track>`. There are two workflows, one per kind of tag, and the app calls each from its own caller file.

| Tag | Workflow | What it does | Caller to copy |
|---|---|---|---|
| `-internal`, `-alpha`, `-beta` | [`android-play-release.yml`](../.github/workflows/android-play-release.yml) | Builds the release bundle with that version, signs it with the upload key and uploads it to that track. The annotated tag's message becomes the release notes. | [`examples/play.yml`](../examples/play.yml) |
| `-production` | [`android-play-promote.yml`](../.github/workflows/android-play-promote.yml) | Promotes the build Alpha (`promote-from`) has with that version code, notes included. Nothing is built, and the app isn't checked out. | [`examples/promote.yml`](../examples/promote.yml) |

Both run their Play jobs in the concurrency group `android-play-<app-id>`, so Play edits on one app never overlap and the callers need no `concurrency`.

## Release (testing tracks)

```yaml
name: Play release
on:
  push:
    tags:
      - "v[0-9]+.[0-9]+.[0-9]+-[0-9]+-*"
      - "!v[0-9]+.[0-9]+.[0-9]+-[0-9]+-production"

permissions:
  contents: read

jobs:
  release:
    uses: zahichemaly/github-workflows/.github/workflows/android-play-release.yml@v1
    with:
      app-id: com.example.app
    secrets:
      PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
      UPLOAD_KEYSTORE_BASE64: ${{ secrets.UPLOAD_KEYSTORE_BASE64 }}
      UPLOAD_KEYSTORE_PASSWORD: ${{ secrets.UPLOAD_KEYSTORE_PASSWORD }}
      UPLOAD_KEY_ALIAS: ${{ secrets.UPLOAD_KEY_ALIAS }}
      UPLOAD_KEY_PASSWORD: ${{ secrets.UPLOAD_KEY_PASSWORD }}
```

The trigger covers every `v<x.y.z>-<code>-<track>` tag except production. A mistyped track (`v1.0.1-3-alhpa`) then fails in `parse` with a clear error instead of running nothing. A production tag that reaches this workflow fails too, and the error points at the promote workflow.

| Input | Default | |
|---|---|---|
| `app-id` | **required** | Play package name |
| `module` | `app` | Gradle module that builds the app |
| `variant` | `productionRelease` | builds `:<module>:bundle<Variant>` |
| `test-task` | `testDevelopmentDebugUnitTest` | Gradle task(s) run first, space-separated; `''` skips |
| `java-version` | `25` | match `gradle/gradle-daemon-jvm.properties`, so Gradle doesn't download a JVM |
| `environment` | `google-play` | environment that holds the secrets |
| `release-notes-locale` | `en-US` | the Play listing's default language |

**Secrets:** `PLAY_SERVICE_ACCOUNT_JSON`, `UPLOAD_KEYSTORE_BASE64`, `UPLOAD_KEYSTORE_PASSWORD`, `UPLOAD_KEY_ALIAS` and `UPLOAD_KEY_PASSWORD`.

**Outputs:** `track`, `version-name`, `version-code`. A later job in the caller reads them as `needs.release.outputs.track`.

What runs:
1. **`parse`** (no environment, no secrets) reads the tag.
2. **`upload`**, in the environment:
   1. checkout
   2. release notes from the tag, through the GitHub API, into `$RUNNER_TEMP/metadata/<locale>/changelogs/<versionCode>.txt`
   3. JDK and Gradle
   4. decode the upload keystore
   5. `<test-task>` and `:<module>:bundle<Variant>`, with `-PversionCode`, `-PversionName` and AGP's `android.injected.signing.*` properties
   6. fail if the bundle is unsigned
   7. keep the bundle and mapping as a run artifact for 30 days
   8. fastlane (`actions/setup-fastlane`)
   9. `fastlane supply --track <track> --aab … --mapping … --release_status completed`, skipping the listing text, images and screenshots

## Promote (production)

```yaml
name: Play promote
on:
  push:
    tags:
      - "v[0-9]+.[0-9]+.[0-9]+-[0-9]+-production"

permissions:
  contents: read

jobs:
  promote:
    uses: zahichemaly/github-workflows/.github/workflows/android-play-promote.yml@v1
    with:
      app-id: com.example.app
    secrets:
      PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
```

| Input | Default | |
|---|---|---|
| `app-id` | **required** | Play package name |
| `promote-from` | `alpha` | the track whose build is promoted |
| `environment` | `google-play` | environment that holds the Play key |

**Secrets:** `PLAY_SERVICE_ACCOUNT_JSON` only. Promotion never sees the upload-key secrets.

**Outputs:** `version-name`, `version-code`.

What runs: one **`promote`** job, in the environment:
1. read the tag
2. fastlane
3. `fastlane supply --track <promote-from> --track_promote_to production --version_code <code>`, skipping every metadata upload

## Both

- The secrets live on the app's environment (`google-play` by default) and are passed **by name**. A secret that isn't passed reaches the workflow as an empty string, and the step that needs it fails with a message naming it.
- If the app's secrets have other names, map them: `PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.MY_PLAY_KEY }}`.
- Both workflows must use the same `environment`, and its deployment rule must allow both kinds of tag (D.1).

## Tags

| Tag | Track | Workflow |
|---|---|---|
| `v2.0.1-6-internal` | Internal testing | release |
| `v2.0.1-6-alpha` | Closed testing – Alpha | release |
| `v2.0.1-6-beta` | Open testing | release |
| `v2.0.1-6-production` | Production | promote |

- Format: `^v([0-9]+\.[0-9]+\.[0-9]+)-([1-9][0-9]{0,9})-(internal|alpha|beta|production)$`. The version code has no leading zero and is at most 2100000000.
- Play takes each version code once, across all tracks: every build needs a higher code than any uploaded so far.
- **Release notes:** the annotated tag's whole message, at most 500 characters, line breaks included. A lightweight tag gets "Bug fixes and improvements." A production release keeps its Alpha notes.

  ```bash
  git tag -a v2.0.1-6-alpha -F - <<'EOF'
  What's new in this release.

  • A line per change
  EOF
  ```
- A production tag promotes only the build Alpha currently has with that code. If Alpha doesn't have it, the run fails and nothing changes on Play.

## The app's side

- `<module>/build.gradle.kts` reads the version from Gradle properties:

  ```kotlin
  versionCode = providers.gradleProperty("versionCode").map(String::toInt).getOrElse(1)
  versionName = providers.gradleProperty("versionName").getOrElse("1.0.0")
  ```
- The variant has **no signing config**. The release workflow signs it through AGP's `android.injected.signing.store.file`, `…store.password`, `…key.alias` and `…key.password`, the properties Android Studio's Generate Signed App Bundle uses. Never put them in `~/.gradle/gradle.properties`: every project and build type on that machine would be signed with the upload key.
- The app needs no `Gemfile`: fastlane comes from this repository.

## One-time setup, per app

### A. Play Console

1. **Highest version code so far:** **App bundle explorer** lists every bundle on every track. The first tag needs a higher code.
2. **Alpha testers:** add an email list or Google Group under **Closed testing – Alpha → Testers**, so someone receives the builds. Uploading works without them.
3. **Listing language:** if the app's default listing language isn't `en-US`, pass `release-notes-locale`.

### B. The upload key

Use the keystore that signed the app's earlier uploads. Play rejects bundles signed with any other key. Check it:

```bash
keytool -list -v -keystore <path-to-keystore> -alias <alias>
```

Its SHA-256 must match Play Console → **App integrity → App signing → Upload key certificate**. If it's lost, request an upload key reset there.

### C. Service account

Reuse the existing Play publisher service account and its JSON key. In Play Console → **Users and permissions** → that account → **App permissions → Add app**, add the app and tick:

- View app information and download bulk reports (read-only)
- Release apps to testing tracks
- Release to production, exclude devices, and use Play App Signing

Permissions can take a few hours to apply. Until then uploads fail with "The caller does not have permission".

### D. GitHub (the app's repository)

1. **Settings → Environments → New environment** `google-play` (or the name you pass as `environment`). Then **Deployment branches and tags → Selected branches and tags → Add rule → Tag** `v*.*.*-*-*`, so only release and production tags reach the secrets.
2. Set the secrets **on the environment** (not the repository), from the files themselves:
   ```bash
   gh secret set PLAY_SERVICE_ACCOUNT_JSON --env google-play -R <owner>/<repo> < <path-to-service-account-key>.json
   ```
   ```bash
   base64 -i <path-to-keystore> | gh secret set UPLOAD_KEYSTORE_BASE64 --env google-play -R <owner>/<repo>
   ```
   ```bash
   gh secret set UPLOAD_KEYSTORE_PASSWORD --env google-play -R <owner>/<repo>
   ```
   ```bash
   gh secret set UPLOAD_KEY_ALIAS --env google-play -R <owner>/<repo>
   ```
   ```bash
   gh secret set UPLOAD_KEY_PASSWORD --env google-play -R <owner>/<repo>
   ```
3. Optional: a tag ruleset on `v*` (only you create, move or delete release tags), and **Required reviewers** on the environment.

### E. First release

Tag a commit that has both caller workflows, with a version code above A.1:

```bash
git tag -a v1.0.1-6-alpha -m "What's new in this release."
```

```bash
git push origin v1.0.1-6-alpha
```

Once it's tested on Alpha:

```bash
git tag v1.0.1-6-production
```

```bash
git push origin v1.0.1-6-production
```

A tag runs the workflow files **at the tagged commit**. Tags on older commits run whatever workflows those commits had.

## When it fails

| Error | Cause | Fix |
|---|---|---|
| `… is empty: set it on the '<env>' environment and pass it from the calling workflow` | The secret isn't on that environment, or the caller's `secrets:` doesn't pass it | Set it (D.2), or add it to the caller's `secrets:` |
| `Play releases run on tag pushes` / `Play promotions run on tag pushes` | The caller runs on something other than a tag | Trigger the caller on tag pushes only |
| `'…' is a production tag: those are promoted by android-play-promote.yml` | The release caller's trigger doesn't exclude `-production` | Add the `!…-production` pattern from the example |
| `'…' is not v<x.y.z>-<versionCode>-<…>` | Mistyped track, or a zero-padded code | Delete the tag, push the right one |
| `… doesn't seem to be a JSON file` | `PLAY_SERVICE_ACCOUNT_JSON` isn't the key file's exact content | Set it again from the file: `gh secret set … < key.json` |
| The caller does not have permission | The app isn't in the service account's app permissions, or they're still propagating | C, then wait a few hours |
| Version code N has already been used | That code is already on Play | New tag with a higher code |
| Track 'alpha' doesn't have any releases (production tag) | Alpha doesn't have that version code | Check Alpha → Releases; tag the code it has |
| The Android App Bundle was signed with the wrong key | `UPLOAD_KEYSTORE_BASE64` isn't the keystore that signed earlier uploads | B |
| Keystore was tampered with, or password was incorrect | Wrong `UPLOAD_KEYSTORE_PASSWORD`, `UPLOAD_KEY_ALIAS` or `UPLOAD_KEY_PASSWORD` | Fix the secret, re-run the failed job |
| Fails before the upload or promotion | Tests, build or a missing secret | Fix, then re-run (below) or delete and re-push the tag |

**Re-running:** **Re-run failed jobs** reuses the github-workflows commit from the first attempt. After a fix here, use **Re-run all jobs**, which resolves `@v1` again, or delete and re-push the tag. Secrets are read at run time either way.
