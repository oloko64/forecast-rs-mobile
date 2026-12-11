# Releasing

Releases are built by the [Android APK workflow](../.github/workflows/android.yml) when a version tag is pushed. Pushes to `main` do not publish anything.

## Make a release with Claude Code

Run `/release` in Claude Code on `main`. The skill (`.claude/skills/release/SKILL.md`) checks the version bump, writes the changelog since the last release, shows it to you, and pushes the tag once you confirm.

## Make a release by hand

1. Update your local `main`:

   ```bash
   git checkout main && git pull
   ```

2. Write the changelog since the last release to a file, for example `changelog.md`, with `## Features`, `## Fixes` and `## Other` sections.

3. Tag `main` with the new version. The tag must be `vX.Y.Z`; the number becomes the app version:

   ```bash
   git tag -a v0.9.0 --cleanup=verbatim -F changelog.md
   ```

   `--cleanup=verbatim` keeps the `#` heading lines, which git would otherwise delete.

4. Push the tag:

   ```bash
   git push origin v0.9.0
   ```

The workflow then runs the Rust tests, Clippy and the Svelte check, builds and signs the arm64 APK, and creates the `v0.9.0` release with:

- `forecast-0.9.0-arm64.apk`
- `forecast-0.9.0-arm64.apk.sha256`

The release notes start with the tag's message, the changelog, and list the SHA-256 below it. With a lightweight tag (plain `git tag v0.9.0`), the workflow uses GitHub's generated notes instead: a list of merged pull requests since the previous `v*` tag. Follow the run in the repository's Actions tab.

## Things to know

- **Version numbers must go up.** The Android version code is derived from the version. A tag lower than an earlier release gives an APK that won't install over the newer app.
- **Repo files keep their version.** CI writes the tag's version into `src-tauri/tauri.conf.json`, `package.json` and `src-tauri/Cargo.toml` only for the build. The committed files are not changed, so local builds show whatever version is committed.
- **Tag the right commit.** GitHub runs the workflow file from the tagged commit. A tag on an older commit runs that commit's version of the workflow.
- **Manual runs on a tag release.** Started by hand from the Actions tab with a tag picked in "Use workflow from", the workflow does the same as a tag push.

## Test build from a branch

To check that a branch still builds the APK before merging it, run the workflow on that branch:

```bash
gh workflow run android.yml --ref <branch>
```

Or pick the branch in "Use workflow from" in the Actions tab. The run does the checks, the build and the signing, but keeps the committed version and publishes no release. The signed APK and its `.sha256` file are attached to the run as an artifact, `forecast-<version>-<commit>-arm64`, for 30 days.

It is signed with the release key, so it installs over a release build, and a release installs over it, as long as the version being installed isn't lower.

## Fix a failed release

Fix the problem on `main`, then move the tag to the new commit, keeping its changelog, and push it again:

```bash
git tag -l --format='%(contents)' v0.9.0 > changelog.md
git tag -a -f v0.9.0 --cleanup=verbatim -F changelog.md && git push -f origin v0.9.0
```

If the release already exists for that tag, the new run replaces its files and notes.

## Check a downloaded APK

With the APK and its `.sha256` file in the same folder:

```bash
sha256sum -c forecast-0.9.0-arm64.apk.sha256
```

## Signing secrets

The workflow needs four repository secrets (Settings → Secrets and variables → Actions). It stops early if any is missing.

| Secret | Value |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | base64 of the release keystore (`.jks`) |
| `ANDROID_KEYSTORE_PASSWORD` | keystore password |
| `ANDROID_KEY_ALIAS` | key alias inside the keystore |
| `ANDROID_KEY_PASSWORD` | key password (same as the keystore one for PKCS12) |

Every release must be signed with the same keystore. An APK signed with another key won't install over earlier releases.
