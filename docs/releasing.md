# Releasing github-workflows

Apps call this repository at a **major tag**: `…/android-play-release.yml@v1`. Each release is a `vX.Y.Z` tag, and the `vX` tag moves to it. Merging and tagging here updates every app on its next run, with no change in the apps.

## Versions

- **Major (`v2`):** anything an app has to change for, or would be surprised by:
  - an input, secret or output removed or renamed
  - a default that behaves differently
  - a new permission the caller must grant
  - a different tag format
- **Minor:** a new optional input, a new workflow, or new behavior behind an input that is off by default.
- **Patch:** fixes, dependency bumps (Dependabot), docs.

Write each release in [`CHANGELOG.md`](../CHANGELOG.md).

## Cutting a release

1. Merge to `main`. The PR has to pass [Lint](../.github/workflows/_lint.yml): actionlint, zizmor and the `@v<major>` reference check.
2. Tag the merge commit and push the tag:

   ```bash
   git tag -a v1.1.0 -m "v1.1.0"
   ```

   ```bash
   git push origin v1.1.0
   ```
3. [Release](../.github/workflows/_release.yml) checks the commit is on `main`, moves `v1` to it and publishes a GitHub release with generated notes.

If you protect tags with a ruleset, target **`v*.*.*`** (release tags): it must not match `v1`, or `_release` can't move it. If `_release` can't move the major tag, the step fails after the checks. Move it by hand instead.

To move a major tag by hand (also to roll `v1` back to, say, `v1.0.0`):

```bash
git tag -f v1 'v1.0.0^{}'
```

```bash
git push -f origin v1
```

**For a new major,** first change this repository's own references (`…/actions/setup-fastlane@v1` in the workflows, and `examples/`) to `@v2`. The lint check requires every reference to use the same major. The old `v1` stays where it is, so apps move to `@v2` when they're ready.

## Testing a change from an app, before releasing

1. Push a branch here, e.g. `fix-notes`.
2. In the app, on a branch, point the caller at it: `…/android-play-release.yml@fix-notes`.
3. If the change touches `actions/setup-fastlane`, also change `…/actions/setup-fastlane@v1` to `@fix-notes` in the workflow on that branch here. A reusable workflow can't know its own ref, so its references to this repository's actions are written out.
4. Run it:
   - **APK:** **Run workflow** on the app's branch.
   - **Play:** push an `-internal` tag on the app's branch commit. This uses up a version code.
5. Put the refs back to `@v1` on both sides. Lint fails this repository's PR while any reference here isn't `@v<major>`, so a branch ref can't be merged.
6. Merge and release as above.

### Next: `$/` instead of `@v1` for this repository's actions

GitHub now has a self-repository reference, `uses: $/actions/setup-fastlane`. GitHub documents it as "the same repository as the workflow … currently running", at the running commit, with no checkout. Inside the Play workflows, that would be this repository at exactly the commit the app called, so step 3 above and the hardcoded `@v1` would go away.

It isn't used yet, for two reasons:
- actionlint 1.7.12 rejects it ("ref is missing").
- Its behavior inside a workflow called from another repository isn't spelled out.

To adopt it:
1. Test it from an app branch, as above.
2. Add `-ignore 'specifying action "\$/'` to actionlint in `_lint.yml` until actionlint supports it.
3. Release it as a patch.

## Rules this repository follows

- **Reusable workflows** sit directly in `.github/workflows/`, because GitHub doesn't support subfolders there. Callable ones start with the platform (`android-`). This repository's own workflows start with `_`.
- **Composite actions** sit in `actions/<name>/`, along with any files they need. They use `${{ github.action_path }}` to reach those files, as `setup-fastlane` does with its Gemfile.
- **Third-party actions** are pinned by full commit SHA with a version comment. Dependabot bumps them weekly, after a 7-day cooldown, along with fastlane's `Gemfile.lock`.
- **Permissions** are `{}` at the workflow level, plus the least each job needs. A called workflow can only lower what the caller grants.
- **Inputs, secrets and `github.*` values reach scripts through `env:`,** never as `${{ }}` inside `run:`.
- **No `git` credentials are kept** (`persist-credentials: false`). Anything that writes to GitHub goes through `gh` with the job's token.
- **App-specific values are inputs** with defaults that fit both apps. A caller's workflow-level `env:` doesn't reach a called workflow.
- **This repository must stay public:** public repositories can only call reusable workflows that are themselves public.
