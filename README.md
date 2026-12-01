# github-workflows

Shared GitHub Actions workflows for my Android apps. Each app keeps a short caller file: its trigger, the permissions it grants, and its own values such as the package name. The pipeline itself lives here and is versioned once.

## Workflows

| Workflow | What it does | Caller to copy | Docs |
|---|---|---|---|
| [`android-play-release.yml`](.github/workflows/android-play-release.yml) | Tag `v<name>-<code>-<internal\|alpha\|beta>`: build, sign and upload the bundle to that track | [`examples/play.yml`](examples/play.yml) | [android-play](docs/android-play.md) |
| [`android-play-promote.yml`](.github/workflows/android-play-promote.yml) | Tag `v<name>-<code>-production`: promote Alpha's build with that code to production | [`examples/promote.yml`](examples/promote.yml) | [android-play](docs/android-play.md) |
| [`android-github-release.yml`](.github/workflows/android-github-release.yml) | Build a release APK and publish it as a GitHub release | [`examples/build-release-apk.yml`](examples/build-release-apk.yml) | [android-github-release](docs/android-github-release.md) |

| Action | What it does |
|---|---|
| [`actions/setup-fastlane`](actions/setup-fastlane/action.yml) | Ruby and fastlane from this action's own `Gemfile.lock`, so apps need no Gemfile |

## Using a workflow

```yaml
jobs:
  release:
    uses: zahichemaly/github-workflows/.github/workflows/android-play-release.yml@v1
    with:
      app-id: com.example.app
    secrets:
      PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
      # …
```

- **Call `@v1`.** It moves to each `v1.x.y` release; breaking changes come as `@v2`. See [releasing](docs/releasing.md).
- **Secrets stay in the app's repository**, on its environment, and are passed by name. The run belongs to the app, so this repository holds no secrets.
- **The caller grants permissions.** A called workflow can only lower them, so a job that needs `contents: write` gets it from the calling job.

## Layout

```
.github/workflows/android-*.yml   reusable workflows (GitHub allows no subfolders here)
.github/workflows/_*.yml          this repository's own CI: lint, release
actions/<name>/                   composite actions, with the files they need
examples/                         caller files to copy into an app
docs/                             one page per workflow, plus releasing.md and plan.md
```
