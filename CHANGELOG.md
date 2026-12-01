# Changelog

Apps call `@v<major>`. See [docs/releasing.md](docs/releasing.md) for what counts as major, minor and patch.

## 1.0.0 — 2026-12-01

First version, taken from the workflows MyVNDB and BakaMitai each carried.

- `android-play-release.yml` and `android-play-promote.yml` replace each app's `play-release.yml` and `play-promote.yml`. The example callers are `examples/play.yml` and `examples/promote.yml`.
  - **Inputs instead of env:** each file's `env:` values are now inputs: `app-id`, `module`, `variant`, `test-task` (release) and `app-id`, `promote-from` (promote). New inputs: `java-version`, `release-notes-locale` (release) and `environment` (both).
  - **Concurrency moves in:** both workflows' Play jobs share the `android-play-<app-id>` group, so callers need no `concurrency`.
  - **Misrouted production tags fail clearly:** a production tag that reaches the release workflow fails with an error that points at the promote workflow.
  - **Release notes are the whole tag message, through the API.** They're read through the GitHub API. Before, `%(contents:subject)` joined the lines of the message's first paragraph. They also work on private repositories without keeping git credentials.
  - **Clearer secret errors:** a missing secret names the environment it should be on.
  - **Promotion skips the checkout:** it no longer checks out the app.
- `android-github-release.yml` replaces each app's `build-release-apk.yml`.
  - **JDK 25 instead of 17.**
  - **versionCode from the run number:** on by default (`version-code-from-run-number`), as MyVNDB did.
  - **APK lookup:** the APK must be the only one under `<module>/build/outputs/apk`.
  - **Publishing:** the release goes out through `gh release create` instead of `softprops/action-gh-release`.
- `actions/setup-fastlane` carries the fastlane `Gemfile` and `Gemfile.lock` (fastlane 2.242.0) that each app used to keep.
