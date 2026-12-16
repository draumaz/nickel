---
name: nickel-release
description: Build the signed R8 release APK for Nickel, publish a GitHub Release with notes comparing changes since the previous version, and install and verify the release on the developer's Pixel phone. Use when cutting/publishing a new version, building release APKs, or installing R8 builds on the Pixel.
---

# Nickel Release

Build the R8-minified phone release, publish a GitHub Release with notes comparing changes since the previous release, and install the release on the developer's Pixel phone.

### Preconditions

- Clean `main` synced with `origin` (`git status --short --branch`), on JDK 17. Nickel has `:app` plus the `:baselineprofile` helper module — build only `:app`; there is no Wear OS companion.
- `app/build.gradle.kts` has the next `versionCode` (+1) and matching `versionName`.
- Release signing: `app/build.gradle.kts` reads the gitignored `keystore.properties` at the repo root and falls back to the debug key if it is missing. `AGENTS.md` notes releases have shipped debug-signed so they install straight from Android Studio — keep the signing key consistent with the previously published APK (otherwise sideload upgrades hit a signature mismatch), verify the certificate with `apksigner`, and never commit `keystore.properties` or its passwords.
- `gh` is authenticated for the repo (`gh auth status`) and `adb` sees the phone (`adb devices -l`).

### 1. Build the release APK

```bash
./gradlew :app:assembleRelease
```

This runs `minifyReleaseWithR8`, resource shrinking and `lintVitalRelease`.

Output: `app/build/outputs/apk/release/app-release.apk`

### 2. Verify the APK signature

```bash
APKSIGNER=$(ls -d ~/Android/Sdk/build-tools/*/apksigner | sort -V | tail -1)
"$APKSIGNER" verify --print-certs app/build/outputs/apk/release/app-release.apk | grep -E "certificate SHA-256|DN"
```

### 3. Stage the release asset

Match the existing naming (`nickel-<version>-release.apk`):

```bash
VERSION=1.0.3    # versionName from app/build.gradle.kts
mkdir -p dist
cp app/build/outputs/apk/release/app-release.apk "dist/nickel-${VERSION}-release.apk"
```

### 4. Tag and publish the GitHub Release

Inspect what changed since the previous release tag so the notes summarise the delta honestly:

```bash
PREV=1.0.2      # previous release tag (`git tag --sort=-creatordate | head -1` or `gh release list -L 3`)
git log --oneline "${PREV}..HEAD"
```

Write the release notes to a temp file (e.g. `/tmp/opencode/release-notes-${VERSION}.md`). Nickel notes start with `## Nickel <version>` and short sections (New, Fixes, etc.) describing user-visible changes, plus a `### Downloads` section listing `nickel-${VERSION}-release.apk`.

Recent releases use bare tags (`1.0.0`…`1.0.3`), so publish the same way:

```bash
git tag "$VERSION"
git push origin "$VERSION"
gh release create "$VERSION" \
  "dist/nickel-${VERSION}-release.apk" \
  --title "$VERSION" \
  --notes-file "/tmp/opencode/release-notes-${VERSION}.md" \
  --latest
```

Verify the release and its asset (`isLatest` is not a valid `--json` field):

```bash
gh release view "$VERSION" --json tagName,name,isPrerelease,isDraft,publishedAt,url,assets
gh release list -L 3
```

### 5. Install the R8 release on the Pixel phone

Discover the serial from `adb devices -l` by model (`Pixel_9`) — serials change between sessions. The release package id is `xyz.draumaz.nickel` and the launcher activity is `io.github.draumaz.nickel.MainActivity`:

```bash
PIXEL=adb-52220DLAQ001KK-Yiyw5t._adb-tls-connect._tcp

adb -s "$PIXEL" install -r "dist/nickel-${VERSION}-release.apk"
adb -s "$PIXEL" shell am start -n xyz.draumaz.nickel/io.github.draumaz.nickel.MainActivity
adb -s "$PIXEL" shell dumpsys package xyz.draumaz.nickel | grep -m2 -E "versionCode|versionName"
```

Confirm on the device:

- Install prints `Success`.
- `dumpsys package` shows the new `versionCode` and `versionName` (no `-debug` suffix).
- The app launches (`pidof xyz.draumaz.nickel` non-empty) and R8 output renders correctly before announcing success.

### 6. Commit follow-up docs

If this skill or other docs were edited after tagging, commit and push them on `main` without moving the release tag. Keep `dist/` untracked/uncommitted (build artifact).

### Gotchas

- Release builds are minified + shrunk; verify R8 output on device (launch and check logcat) before announcing success — Nickel relies on WorkManager/Glance keep rules (see `AGENTS.md`), so a broken release can crash at startup if they regress.
- `app` debug builds use package id `xyz.draumaz.nickel.debug`; release uses `xyz.draumaz.nickel`. Installing release with `-r` replaces the user's release copy, not the debug copy.
- Never commit `keystore.properties` or any signing keystore/passwords.
