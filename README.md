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

<!-- PATCHES_START EXPANDED -->
> **[v1.4.0](https://github.com/mangothecat07/morphe-merged-patches/releases/tag/v1.4.0)**&nbsp;&nbsp;•&nbsp;&nbsp;`main`&nbsp;&nbsp;•&nbsp;&nbsp;22 patches total
<details open>
<summary>📦 Spotify&nbsp;&nbsp;•&nbsp;&nbsp;22 patches</summary>
<br>

**🎯 Supported versions:**

| 9.2.4.2644 |
| :---: |

| 💊&nbsp;Patch | 📜&nbsp;Description | ⚙️&nbsp;Options |
|----------|----------------|-----------|
| [Block popup ads](#block-popup-ads) | Blocks fullscreen promotions ("Pendragon" messages) shown when opening the app. |  |
| [Change package name](#change-package-name) | Changes the package name and app name so the patched app can be installed alongside the original Spotify app. | • Package name<br>• App name |
| [Clean sharing links](#clean-sharing-links) | Removes sharing identifiers and marketing parameters from open.spotify.com links. Keeps playback timestamps, context, and other parameters. |  |
| [Custom theme](#custom-theme) | Applies a custom theme. Defaults to an AMOLED theme with a pure black background. | • Background color<br>• Secondary background color<br>• Accent color<br>• Pressed accent color<br>• Dark player |
| [Diagnose Spotify client](#diagnose-spotify-client) | Logs signing-certificate queries and integrity-request outcomes without changing them. Does not log authentication tokens or account data. Experimental diagnostic, not a playback fix. |  |
| [Disable ad breaks](#disable-ad-breaks) | Disables the ad slots that play ads between songs. Experimental. |  |
| [Fix third party launchers widgets](#fix-third-party-launchers-widgets) | Allows the Spotify widgets to be added to third party launchers. |  |
| [Hide Home and Browse ads](#hide-home-and-browse-ads) | Hides image and video brand-ad sections on Home and Browse. Does not suppress audio ads, player ads, or upgrade prompts. Experimental. |  |
| [Hide Premium tab](#hide-premium-tab) | Hides the Premium navigation tab. Change this in Spicetify settings, then restart Spotify. Does not change your subscription or remove other ads. |  |
| [Hide Premium tab (Pablobaro)](#hide-premium-tab-pablobaro) | Removes the "Premium" tab from the bottom navigation bar. Duplicate of the Spicetify patch, disabled by default. |  |
| [Hide ad sections](#hide-ad-sections) | Removes brand ad sections from the home and search page. |  |
| [Hide ad views](#hide-ad-views) | Hides ad banners, ad labels, ad overlay controls, the ad player and the audio and embedded ad layouts of the now playing view. |  |
| [Hide context menu upsells](#hide-context-menu-upsells) | Removes "Premium" entries from the context menus of songs, albums and playlists. |  |
| [Hide player ad cards](#hide-player-ad-cards) | Hides image brand-ad cards and embedded ad pages in Now Playing. Does not suppress audio ads or other player overlays. Experimental. |  |
| [Hide playlist ads](#hide-playlist-ads) | Removes ads embedded into playlists. |  |
| [Hide video ads](#hide-video-ads) | Disables the video ad plugin of the now playing view. |  |
| [Local files from a server](#local-files-from-a-server) | Streams audio from an HTTPS WebDAV folder or Jellyfin music library into Local Files and Your Library. Configure the server in Spicetify settings; playback needs Spotify's Local audio files setting. Experimental; requires byte-range support. Not available for root mount installs. |  |
| [Mute audio ads](#mute-audio-ads) | Mutes the music stream while an audio ad plays and restores the volume afterwards. Enabling "Device broadcast status" in the Spotify settings improves the ad detection. |  |
| [Pin shortcuts on Home](#pin-shortcuts-on-home) | Pick playlists, albums or Liked Songs to pin first on Home, or turn on Show only my pins to hide Spotify's other shortcuts. Pins are saved on this device; restart Spotify after changing them. |  |
| [Sanitize sharing links](#sanitize-sharing-links) | Removes the tracking parameters (si, utm_source) from shared and copied links. |  |
| [Spicetify extensions](#spicetify-extensions) | Adds Android versions of Spicetify extensions to the Spicetify Marketplace's Extensions tab, in Spicetify settings, each off until you turn it on. Trash Bin skips the songs and artists you throw away, Play a random song adds a Random pill on Home, Shuffle+ plays in a truly random order from a long press on Now Playing's shuffle button or a playlist's menu, and Hide podcasts hides podcasts and episodes, and audiobooks unless you turn that off. Also: WikiFy, What It Means, YT Video, Extended copy, Image opener, Display full Album date, What's That Genre?, WhoAdded, Find Duplicates, Auto Skip, Skip by duration, Skip after timestamp, AI Band Blocker, Basify, SkipStats, Session Stats, Star Ratings, Writeify, Playlists with this song, Playlist intersection, Find duplicate tracks, All of Artist, Play without Context, Context Switcher, LuckyLP, Autoplay, Weighted Playlists, Bookmark, Loopy Loop, Skip song part, Play Next and Queue Time. |  |
| [Theme colors](#theme-colors) | Choose a theme, such as OLED, or your own colors in Spicetify settings. Requires Android 11 or later. Some screens and hardcoded colors keep Spotify's colors. |  |

</details>

<!-- PATCHES_END -->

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
  - Pablobaro *Hide Premium tab (Pablobaro)* (Spicetify *Hide Premium tab* is on)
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
