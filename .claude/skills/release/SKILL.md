---
name: release
description: Publish a new release of forecast-rs-mobile. Checks the version bump on main, writes the changelog since the last release, and pushes an annotated vX.Y.Z tag whose message becomes the GitHub release notes. Use when asked to release, publish, ship or tag a new version of the app.
---

# Release forecast-rs-mobile

A release is an annotated `vX.Y.Z` tag on `main`. Pushing it starts `.github/workflows/android.yml`, which builds and signs the APK and creates the GitHub release with the APK, its `.sha256` file, and the tag's message as the changelog. See `docs/RELEASING.md` for the background.

Pushing a tag publishes a release that anyone can download. Never push the tag before the user has confirmed the version and the changelog.

## 1. Check the starting point

```bash
git fetch origin --tags
git status -sb
```

- The current branch must be `main`, with a clean tree, and level with `origin/main`. If not, stop and tell the user what is off. Do not switch branches, pull or stash on your own.
- The workflow is the one in the tagged commit. Check that `.github/workflows/android.yml` on `main` triggers on `tags: ["v*"]`.

## 2. Work out the versions

New version: read it from all three files. They must agree.

```bash
jq -r .version src-tauri/tauri.conf.json package.json
grep -m1 '^version' src-tauri/Cargo.toml
```

Previous release: the highest `v*` tag.

```bash
git tag -l 'v*' --sort=-v:refname | head -1
```

If there is no `v*` tag yet, use the old rolling `latest` tag as the previous release, when it exists. It marks the last build published before tagged releases.

Stop and tell the user when:

- the three files disagree, or
- the new version is not higher than the previous release (check with `sort -V`), or
- the tag `v<new version>` already exists locally or on `origin`.

A version bump belongs in a pull request, like any other change. Offer to make one (`chore: bump version to X.Y.Z`, changing `package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml` and the `forecast-mobile` entry in `src-tauri/Cargo.lock`), but do not push it to `main`.

## 3. Write the changelog

Collect what changed since the previous release (`PREV` is the previous tag from step 2):

```bash
git log --no-merges --format='%h %s%n%b' PREV..HEAD
gh pr list --state merged --base main --limit 50 --json number,title,body,mergedAt,mergeCommit
```

Keep only the pull requests whose merge commit is in `PREV..HEAD` (`git merge-base --is-ancestor <sha> HEAD` and not an ancestor of `PREV`). With no previous tag at all, cover the whole history, and keep it short.

Write the changelog in Markdown, for people who use the app:

- Sections, in this order, and only the ones that have entries: `## Features`, `## Fixes`, `## Other`.
- One bullet per change, in plain words about what the user sees. Use the PR descriptions and commit bodies for detail, but don't copy implementation notes.
- End a bullet with its PR link when there is one, like `(#3)`. GitHub links it in release notes.
- CI, docs, refactors and dependency bumps go in `## Other`, briefly, or are left out when they don't affect the app. Version bump commits are left out.
- No title line: the release already shows the version.

Save it to a file in the scratchpad, for example `<scratchpad>/changelog-vX.Y.Z.md`.

## 4. Confirm with the user

Show the user the new version, the previous release, the commit the tag will point to (`git log -1 --oneline`), and the full changelog. Ask whether to tag and push. Change the changelog as they ask, and show it again after a change.

## 5. Tag and push

Only after the user says yes:

```bash
git tag -a vX.Y.Z --cleanup=verbatim -F <scratchpad>/changelog-vX.Y.Z.md
git push origin vX.Y.Z
```

`--cleanup=verbatim` is required: the default cleanup deletes lines starting with `#`, which would drop the Markdown headings.

## 6. Report

Find the run that the tag started:

```bash
gh run list --workflow android.yml --limit 1 --json databaseId,url,status,headBranch
```

Give the user the run link and the release link (`https://github.com/<owner>/<repo>/releases/tag/vX.Y.Z`; it shows up when the run finishes, usually after 20 to 30 minutes). Don't poll the run. If the user wants to wait, run `gh run watch <id> --exit-status` in the background and report the result.

If the run fails, see "Fix a failed release" in `docs/RELEASING.md`. Moving a tag that was already pushed rewrites a published ref: ask the user before you do it, and keep the same message with `git tag -a -f vX.Y.Z --cleanup=verbatim -F <file>`.
