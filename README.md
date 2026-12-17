# Spicetify + Pablobaro Morphe patches (merged)

An unofficial merged bundle of two Spotify patch sets for use with
[Morphe](https://morphe.software/):

- [spicetify/morphe-patches](https://github.com/spicetify/morphe-patches) v1.4.0 (base, 8 patches)
- [pablobaro/pablobaro-morphe-patches](https://github.com/pablobaro/pablobaro-morphe-patches) v1.2.0 (14 patches, forward-ported)

This repository publishes patch source and bundles, not Spotify APKs. It is not
affiliated with or supported by either upstream project; do not report problems
with this merge to them.

[**➕ Add this source to Morphe**](https://morphe.software/add-source?github=mangothecat07/morphe-merged-patches)

Release downloads are on the
[releases page](https://github.com/mangothecat07/morphe-merged-patches/releases).

> **Target:** Spotify **9.2.4.2644** (ARM64 build `148916300`). Other Spotify
> versions are not supported.

## Build

The project uses the Spicetify build base (`app.morphe.patches` plugin 1.3.4 /
morphe-patcher 1.14.1) and builds both extensions and all 22 patches:

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 \
GITHUB_ACTOR=<github-user> GITHUB_TOKEN=<token-with-read:packages> \
./gradlew buildAndroid
```

The bundle is written to `patches/build/libs/patches-*.mpp` and contains:

- `extensions/spotify.mpe` (Spicetify extension)
- `extensions/pablobaro.mpe` (Pablobaro extension)
- `extensions/settings.dex` (Spicetify settings bridge)
- `classes.dex` (all bytecode patches)

Apply the `.mpp` with Morphe Desktop/Manager to the stock Spotify 9.2.4.2644 APK.

## Patches

### From Spicetify (8)

- Clean sharing links
- Hide Home and Browse ads
- Hide Premium tab
- Hide player ad cards
- Local files from a server
- Pin shortcuts on Home
- Spicetify extensions
- Theme colors

### From Pablobaro (14, ported from patcher 2.x to 1.x)

- Block popup ads
- Change package name
- Custom theme
- Diagnose Spotify client
- Disable ad breaks
- Fix third party launchers widgets
- Hide Premium tab
- Hide ad sections
- Hide ad views
- Hide context menu upsells
- Hide playlist ads
- Hide video ads
- Mute audio ads
- Sanitize sharing links

## Merge changes

- Pablobaro sources were copied into `app.pablobaro.*` alongside the
  Spicetify sources, with compatibility shims in
  `patches/src/main/kotlin/app/pablobaro/patches/shared/Compat.kt`.
- Pablobaro patches run in the `finalize` phase so Spicetify's pinned class
  digest checks see untouched Spotify classes first.
- Pablobaro patches were retargeted to Spotify 9.2.4.2644:
  - Obfuscated fingerprints and helper imports were updated for patcher 1.x.
  - *Diagnose Spotify client* anchors were updated for 9.2.4 class names
    (`Lp/pa2;`, `Lp/y961;`, `Event$FailedToLoadHomeStructure` constructor).
  - *Hide context menu upsells* detects the 9.2.4 context menu item/signal
    classes instead of assuming the older item class cast.
- Three overlapping Pablobaro patches are available but **disabled by default**
  because Spicetify has an equivalent enabled by default and configurable in
  Spicetify settings:
  - Pablobaro *Hide Premium tab* (Spicetify *Hide Premium tab* is on)
  - Pablobaro *Hide ad sections* (Spicetify *Hide Home and Browse ads* is on)
  - Pablobaro *Sanitize sharing links* (Spicetify *Clean sharing links* is on)
- Pablobaro's extension is built with its proguard rules; the same rules keep
  all Spicetify extension classes, so the rebuilt `spotify.mpe` only contains
  the Java extension classes (the unused Kotlin standard library is stripped).

## Verification

The merged bundle was tested on the stock 9.2.4.2644 APK with Morphe Desktop:

- Default patch set and all-22-patches-enabled runs both apply successfully.
- Spicetify's `scripts/verify-artifact.py` passes for the Spicetify patch set
  against the rebuilt bundle (sharing, Home pins, Premium tab, brand ads,
  player ad cards, theme hooks, settings dex, and all 14 extension hooks).
- The only warnings are from Pablobaro's optional *Fix third party launchers
  widgets*, whose historical fingerprint does not match 9.2.4's inlined
  `MediaProvider.openFile` permission check; the patch skips itself without
  failing the run.

## Upstream notes

- Pablobaro's upstream README notes that Spotify may refuse playback/login on
  re-signed builds due to Play Integrity checks; that limitation is in
  Spotify itself and is not fixed by this merge.
- Both upstream projects are licensed under the GNU General Public License
  v3.0; see `LICENSE`. Pablobaro patches are derived from 2eno's patches.
