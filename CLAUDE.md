# Document-Scanner

> Repo-specific guide. System-wide context: `../CLAUDE.md`.

## Purpose

Standalone **document scanning** app that reads passport/ID documents (NFC chip + MRZ) using
the Proofme SDK reader module. A focused, embeddable capture experience rather than a full
wallet.

## Tech stack

Angular + **Ionic** + **Capacitor**. Depends primarily on **`@proofme-id/sdk`** (reader
module). Minimal extra deps: `ngx-device-detector`, `angular-svg-icon`,
`capacitor-plugin-safe-area`. No NGXS/i18n stack (smaller than the other apps).

## Structure

Angular/Ionic `src/` plus native `android/` and `ios/` shells. The app is thin — most logic
lives in `@proofme-id/sdk`.

## External dependencies

- `@proofme-id/sdk` — passport/ID reading (NFC/MRZ), the core dependency.
- Requires an **organisation JWT license** (test or production) for the SDK.

## Development commands

Install requires `packages.didux.network` registry access (see README `~/.npmrc` setup).

- Web build: `npm run build` (`-c=development`) / `npm run build:prod`.
- Android: `npm run build:android` (+ `:prod`) → `build && cap sync android`.
- iOS: `npm run build:ios` (+ `:prod`) → `build && cap sync ios && cap open ios`.

Tooling prerequisites (from README): Java 17, Node 18, Xcode 14.3, Android Studio Flamingo.

## Configuration

The SDK **license key** goes in `src/environments/environment.ts` (`license: "…"`). Do not
commit a real license.

## Coding conventions

Keep the app thin; prefer extending behaviour in the `sdk` repo over duplicating reader logic
here.

## Common change patterns

New document capability: usually implement it in `sdk` (reader), bump the SDK, then surface it
in this app's page/service.

## Important constraints / pitfalls

- Native NFC/camera permissions are configured in the native projects.
- Behaviour is tightly coupled to the installed `@proofme-id/sdk` version — mismatches surface
  as reader failures.

## Instructions for Claude

Reader logic belongs in `sdk`, not here. When changing scanning behaviour, check whether the
fix should live in the SDK so the other mobile apps benefit too.

## SDK 1.9.0-rc0 / OpenSSL 3 / iOS 15 (2026-12-09)

`@proofme-id/sdk` 1.7.1-rc7 → **1.9.0-rc0**: the SDK's iOS reader is built against **OpenSSL 3**
(1.1.1 is end-of-life) and its podspec requires `OpenSSL-Universal ~> 3.3` and iOS 15, so the
app's minimum went **13 → 15** (Xcode project + Podfile, incl. the post_install pod target);
Podfile.lock now resolves OpenSSL-Universal 3.6.2 and BlueRSA 1.0.203 (the fixed release —
1.0.200 broke the SDK license check on Xcode 26 builds). After changing the SDK version, run
`pod update OpenSSL-Universal ProofmeIdSdk` (a plain `cap sync` fails on the old lock).
Verified: builds, installs and launches on an iPhone, SDK license accepted (all scopes). NFC
reading of a real passport / ID card still to be tested.

**"Verified" label (2026-12-09):** the photo badge read "Verified" as soon as the chip was read
(`SdkProvider.verified`), but nothing checks authenticity here — the SDK loads no CSCA master list
(iOS `PassportReader()` without `masterListURL`, Android an empty `MRTDTrustStore`) and doesn't
pass SOD/hash results to the app. Renamed to **"Succesvol uitgelezen"** / "Nog niet uitgelezen".
Passive authentication (CSCA → DSC → SOD → DG hashes) is done by the Issueservice.

**SDK as source (1.9.0-rc0, 2026-12-09):** the SDK's native plugins are compiled from source
(iOS pod module `ProofmeReader`, Android module `node_modules/@proofme-id/sdk/modules/reader/android-src`);
`android/settings.gradle` includes only `:jp2` from `.../modules/reader/android-src/jp2` (no `:sdk`).
