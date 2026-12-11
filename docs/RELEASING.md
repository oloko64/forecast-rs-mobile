# Releasing

Releases are built by the [Android APK workflow](../.github/workflows/android.yml) when a version tag is pushed. Pushes to `main` do not publish anything.

## Make a release

1. Update your local `main`:

   ```bash
   git checkout main && git pull
   ```

2. Tag it with the new version. The tag must be `vX.Y.Z`; the number becomes the app version:

   ```bash
   git tag v0.9.0
   ```

3. Push the tag:

   ```bash
   git push origin v0.9.0
   ```

The workflow then runs the Rust tests, Clippy and the Svelte check, builds and signs the arm64 APK, and creates the `v0.9.0` release with:

- `forecast-0.9.0-arm64.apk`
- `forecast-0.9.0-arm64.apk.sha256`

The release notes also list the SHA-256. Follow the run in the repository's Actions tab.

## Things to know

- **Version numbers must go up.** The Android version code is derived from the version. A tag lower than an earlier release gives an APK that won't install over the newer app.
- **Repo files keep their version.** CI writes the tag's version into `src-tauri/tauri.conf.json`, `package.json` and `src-tauri/Cargo.toml` only for the build. The committed files are not changed, so local builds show whatever version is committed.
- **Tag the right commit.** GitHub runs the workflow file from the tagged commit. A tag on an older commit runs that commit's version of the workflow.
- **Manual runs need a tag.** The workflow can be started by hand from the Actions tab, but only with a tag picked in "Use workflow from". On a branch it fails right away.

## Fix a failed release

Fix the problem on `main`, then move the tag to the new commit and push it again:

```bash
git tag -f v0.9.0 && git push -f origin v0.9.0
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
