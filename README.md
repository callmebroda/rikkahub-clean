<div align="center">
  <img src="docs/icon.png" alt="App Icon" width="100" />
  <h1>rikkahub-clean</h1>
  <p><b>A personal build repository for clean, tracker-free builds of RikkaHub.</b></p>
</div>

> [!IMPORTANT]
> **This is not the official RikkaHub app and not a supported distribution.**
>
> This repository exists for one purpose: to produce an APK of
> [RikkaHub](https://github.com/rikkahub/rikkahub) with **Google Firebase (Analytics and
> Crashlytics) removed** and the first-party update ping disabled. There are no added features,
> no upstream pull requests and no support. Issues with this build belong here — never in the
> upstream project.
>
> **APK:** [Releases → `notrackers`](https://github.com/callmebroda/rikkahub-clean/releases/tag/notrackers)
>
> **Builds are manual.** Nothing here builds on a schedule or on a push. Upstream code is synced
> automatically, but an APK is only produced when the build workflow is started by hand.

## What this repository is

- A **personal build repo**, not a maintained fork or a competing distribution. It is upstream
  RikkaHub plus two small patches, built by GitHub Actions on demand.
- The source tree is otherwise **byte-for-byte upstream**. The tracker removal is not committed
  to the code; it is applied from [`patches/`](patches/) at build time, so upstream updates can
  never silently undo it.
- No feature work happens here. If you want new features, they come from upstream.
- **Builds are tied to upstream releases, not to commits.** A versioned upstream release
  triggers one build here automatically; nothing builds on a normal commit, on a schedule of its
  own, or from the daily code sync.
- `README_ZH_CN.md` and `README_ZH_TW.md` are untouched upstream files and still describe the
  official app. This English README is the accurate description of this build.

## Differences from upstream RikkaHub

Tracks upstream `master` automatically: the daily sync merges it, so the app behaviour here is
whatever upstream currently ships (RikkaHub 3.3.1, versionCode 198 at the time of writing). The
exact upstream base of any build is visible in
[the commit history](https://github.com/callmebroda/rikkahub-clean/commits/master).

| | Upstream `rikkahub/rikkahub` | This build |
|---|---|---|
| Analytics | `firebase-analytics` sends 5 event names: `ai_send_message`, `ai_edit_message`, `ai_regenerate_at_message`, `ai_tool_approval`, `ai_tool_answer` | **Removed.** No analytics SDK, no events |
| Crash reporting | `firebase-crashlytics`, enabled by default with no in-app opt-out | **Removed** |
| Build requirement | `app/google-services.json` must exist (upstream CI writes it from a secret) | **Not needed** — a plain clone builds |
| Version check | `GET https://updates.rikka-ai.com/` on first launch, sending `RikkaHub <version> #<versionCode>` in the User-Agent | **Disabled** — the app never contacts that host |
| Signing | Upstream release key | One committed public debug key (`keystore/rikkahub-clean.p12`) for every build, so updates install in place. Override with your own via secrets. See [Signing the APK](#signing-the-apk) |

### Files the patches touch

| Patch | Files | Change |
|---|---|---|
| `patches/0001-remove-firebase.patch` | `gradle/libs.versions.toml`, `build.gradle.kts`, `app/build.gradle.kts`, `di/AppModule.kt`, `di/ViewModelModule.kt`, `ui/pages/chat/ChatVM.kt` | Drops the `google-services` and `firebase-crashlytics` Gradle plugins, the three Firebase library aliases and dependencies, the two Koin singletons, the `analytics = get()` injection, the `FirebaseAnalytics` constructor parameter and the 5 `logEvent` calls. The version strings under `[versions]` are deliberately left in place — they are inert, and keeping them means an upstream version bump does not break the patch |
| `patches/0002-disable-update-ping.patch` | `utils/UpdateChecker.kt` | `checkUpdate()` returns immediately instead of calling `updates.rikka-ai.com` |

### What is deliberately left alone

- Everything else is upstream code, unmodified: features, UI, providers, tools, permissions.
- The package id is still `me.rerere.rikkahub`, so this build **conflicts with an installed
  official RikkaHub** — uninstall one before installing the other.
- The app still talks to the AI providers you configure, and to `sponsors.rikka-ai.com` for the
  sponsor list on the About page. Those are the only first-party endpoints left.
- No other tracker SDK was ever present upstream: no AdMob, AppsFlyer, Adjust, Umeng, Bugly,
  Sentry, PostHog, Amplitude or Mixpanel.

## How the changes survive upstream updates

Three mechanisms, in order of importance:

1. **The patches are not in the source tree.** They live in `patches/` and are applied by the
   build workflow at run time. Merging upstream can therefore never conflict with them or drop
   them, because the tracked source never contains those edits.
2. **Upstream is synced automatically.** [`sync-upstream.yml`](.github/workflows/sync-upstream.yml)
   runs daily at 03:00 UTC (08:30 IST) and on manual dispatch: it merges
   `rikkahub/rikkahub@master` into this repo's `master`, pushes, and then **dry-runs the patches
   to see whether they still apply**. It never builds an APK.
   `README.md` is resolved in favour of this fork (it is this fork's own document); any other
   conflict stops the sync with an error rather than guessing.
3. **A broken patch is caught before it reaches a build.** The sync dry-runs every patch and
   goes red, naming the file, if one no longer fits the synced code — so you find out from the
   daily run, not from a failed build you paid attention-minutes for. The build repeats the same
   check, then greps the tree for `com.google.firebase` / `com.google.gms` and for the
   `google-services` plugin in any build script; if anything survives, the run fails and no APK is
   published.

The intended rhythm is: the sync merges upstream and reports whether the patches still fit → if a
patch went stale you update it → then you start the build yourself, once.

### If a patch stops applying

Upstream edited the same lines the patch touches. You will see it as a red **Sync upstream
RikkaHub** run naming the patch (and, if you build anyway, as a failed build). To fix it:

```sh
git clone https://github.com/callmebroda/rikkahub-clean.git
cd rikkahub-clean
git remote add upstream https://github.com/rikkahub/rikkahub.git
git fetch upstream master && git merge upstream/master

git apply --3way patches/0001-remove-firebase.patch   # or 0002-…
# resolve the conflicts by hand, keeping the intent: no Firebase, no update ping
git diff > patches/0001-remove-firebase.patch         # overwrite that one patch only
git add -A && git commit -m "patches: update for upstream <commit>" && git push
```

The two patches touch disjoint files, so regenerating one at a time with a clean tree keeps the
other intact. Then re-run the build workflow.

## When upstream publishes a release

[`watch-upstream-release.yml`](.github/workflows/watch-upstream-release.yml) runs every 6 hours
and looks for the newest **versioned** release in `rikkahub/rikkahub` (3.3.1, 3.4.0, … — the
moving `nightly` tag and drafts are ignored). If this repository has no release tagged
`clean-<version>` yet, it dispatches a build for that exact upstream tag, and the resulting
release appears here as `Tracker-free RikkaHub <version>` with the APKs and checksums.

So each upstream release produces one matching clean release here, built from the released code
rather than from whatever `master` happens to be at that moment. If the patches do not fit that
tag, the build fails at the patch step and nothing is published.

Running it by hand (**Actions → Publish on upstream release → Run workflow**) is safe: it does
nothing if the newest release is already published.

## How a build is produced

[`build-notrackers.yml`](.github/workflows/build-notrackers.yml). Four ways a build starts:

| Trigger | Builds | Publishes to |
|---|---|---|
| An upstream versioned release (automatic, see below) | the upstream release tag | release `clean-<version>` |
| Push a tag `clean-<version>` | that upstream release tag | release `clean-<version>` |
| Push a tag `build-*` | current `master` | the rolling `notrackers` release |
| **Run workflow**, with an optional version input | that tag, or `master` | `clean-<version>` or `notrackers` |

A normal commit never starts a build, and neither does the upstream *commit* sync — only a
versioned upstream release does.

1. Resolve the target, and for a release build check out the upstream tag (this fork's `patches/`
   and `keystore/` are stashed and restored around the checkout, since the upstream tree has
   neither).
2. Apply `patches/*.patch`, then verify no Firebase reference remains — before any toolchain
   setup, so a stale patch costs a minute, not a build.
3. JDK 21, Node 22, pnpm 11, `pnpm install` in `web-ui/` (the `:web` module builds a React SPA
   during `preBuild`).
4. Prepare the signing key: the keystore in `KEYSTORE_B64` if that secret exists, otherwise the
   committed `keystore/rikkahub-clean.p12`, otherwise a throwaway key. The key is checked with
   `keytool` before the build so a bad keystore fails in seconds, not after 20 minutes.
5. `./gradlew assembleGithubRelease` — arm64-v8a, x86_64 and a universal APK.
6. Generate `SHA256SUMS.txt`, upload the APKs as a workflow artifact, and publish them to the
   matching release automatically.

No repository secrets are required — they only replace the committed public key with a private one
you control. One build uses roughly 20-30 runner-minutes. (For the record,
GitHub does not meter Actions minutes on public repositories — the monthly allowance applies to
private ones — but keeping builds manual is still the right default here: an APK only appears
when it is actually wanted.)

### Installing and updating

The release is published automatically by every successful build. Versioned builds go to
`clean-<version>` releases (for example `clean-3.3.1`), each with its APKs and a
`SHA256SUMS.txt`; builds of `master` go to the rolling `notrackers` release, whose assets are
replaced each run. There is nothing to do by hand.

Every build is signed with the same committed key (below), so a newer APK installs straight over
the previous one — no uninstall, no data loss. The one exception is the first install after
switching signing identity: builds made before 2026-11-30 used a throwaway key, so uninstall that
copy once.

## Signing the APK

Every APK here is signed with **one committed public key**, `keystore/rikkahub-clean.p12` — a
debug-style key that lives in this repository on purpose. That gives you in-place updates without
having to supply or protect anything.

The trade-off is deliberate and worth being blunt about: **the private key is public, so the
signature proves nothing about who built the APK.** Anyone can sign a file with it. What you can
actually rely on is where you got the file:

1. Install only from this repository's Releases — never a mirror, a repost or a "faster download"
   site.
2. Check the download against the attached checksums: `sha256sum -c SHA256SUMS.txt`.
3. Optionally confirm the installed app's signer is `CN=RikkaHub clean (debug key)`.

Signing with a debug key does not make the app debuggable; these are release builds, minified and
not debuggable.

Key details (alias, password, fingerprint, expiry) are in [`keystore/README.md`](keystore/README.md).

### If you want a signature that means something

Two options, both optional:

**Re-sign the download with your own key.** You need `apksigner` (Android SDK build-tools) or the
open-source `uber-apk-signer`, and a computer — re-signing on a phone is not practical.

```sh
# create a key once, and keep it safe: it becomes the key that can update your install
keytool -genkeypair -v -keystore my-release.jks -alias mine \
  -keyalg RSA -keysize 4096 -validity 10000

# re-sign a downloaded APK (this replaces the committed signature)
apksigner sign --ks my-release.jks --out rikkahub-signed.apk app-github-universal-release.apk
apksigner verify --print-certs rikkahub-signed.apk
```

Install `rikkahub-signed.apk`, uninstalling the old copy once because the signature changed. From
then on, re-sign each release with the same `my-release.jks` and it installs straight over.

**Or make CI sign with your key.** Add three repository secrets under
**Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `KEYSTORE_B64` | your keystore, base64-encoded: `base64 -w0 my-release.jks` |
| `KEYSTORE_PASS` | the keystore password |
| `KEYSTORE_ALIAS` | the key alias inside it |

When `KEYSTORE_B64` is present the build uses it and ignores the committed key; when it is absent
the committed key is used. Nothing breaks either way. Keep that keystore and its password backed
up — lose them and you can only uninstall and start again.

### Verify what you downloaded

Each release attaches `SHA256SUMS.txt`:

```sh
sha256sum -c SHA256SUMS.txt
```

## Licence and modification notice (AGPL-3.0)

Upstream RikkaHub is licensed under the GNU Affero General Public License v3.0. This is a
modified version of that work, produced and published under the same licence, with the complete
corresponding source in this repository — the modifications are the two patches in `patches/`,
applied on 2026-11-24. No upstream code was relicensed and no authorship of unchanged code is
claimed.

## Upstream project

- Repository: [rikkahub/rikkahub](https://github.com/rikkahub/rikkahub)
- Upstream README: [README](https://github.com/rikkahub/rikkahub/blob/master/README.md)
- Official downloads: [rikka-ai.com/download](https://rikka-ai.com/download),
  [Google Play](https://play.google.com/store/apps/details?id=me.rerere.rikkahub) — those builds
  still contain Firebase Analytics and Crashlytics.
