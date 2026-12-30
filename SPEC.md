# Shidur · שידור — Specification

> **A free, open-source, ad-free Android app for listening live to Israeli radio, with a Material 3 Expressive design in Hebrew and English.**

| | |
|---|---|
| **Status** | Draft v0.1 — ready for review |
| **Date** | 2026-10-26 |
| **License (planned)** | App: GPL-3.0 · Catalog data: CC0-1.0 · Logos: trademarks of their owners |
| **Distribution (planned)** | GitHub Releases (APK, Obtainium) → Google Play later |

---

## Documents

| # | Document | Contents |
|---|---|---|
| 01 | [Product requirements](SPEC-01-product.md) | Vision, goals, personas, **20 features with requirements and acceptance criteria**, NFRs, backlog |
| 02 | [UX & design](SPEC-02-design.md) | M3 Expressive design system (color, type, shape, motion), IA, **wireframes for every screen**, system surfaces (notification, Auto, widget, Wear, Cast), RTL, accessibility |
| 03 | [Technical architecture](SPEC-03-architecture.md) | Stack and versions, modules, playback service, data layer, Android Auto, Cast, Bluetooth auto-resume, widget, Wear OS, deep links, platform requirements |
| 04 | [Station catalog & data pipeline](SPEC-04-catalog.md) | Source evaluation, schema, **$0 GitHub Actions pipeline** (health checks, drift detection, schedules), now-playing data, **seed station list**, legal |
| 05 | [Quality, release & operations](SPEC-05-quality-release.md) | Testing, static analysis, CI/CD, signing, GitHub/Play distribution, ACRA, privacy, licensing |
| 06 | [Roadmap, risks & open questions](SPEC-06-roadmap-risks.md) | Milestones M0–M5 (~18 weeks part-time), technical spikes, risk register, **open questions for you** |

## At a glance

- **What:** one app for every Israeli radio station: Kan, Galei Tzahal/Galgalatz, all regional licensees, and notable digital channels. About 45–50 stations at 1.0.
- **Experience:**
  - one tap to audio;
  - Home · Browse · Favorites, with search on top;
  - mini-player and full player tinted from the station logo;
  - dynamic color, AMOLED black, adaptive phone/tablet/foldable layouts;
  - full Hebrew RTL.
- **Integrations:** media notification, lock screen, Bluetooth/steering-wheel controls, Android Auto, home-screen widget, Google Cast, Wear OS (system media controls), auto-resume on car/headphones, share links.
- **Data that stays fresh for free:**
  - a curated station catalog in the GitHub repo, health-checked every 6 h by GitHub Actions;
  - cross-checked against Radio Browser;
  - published to GitHub Pages and the jsDelivr CDN, with a snapshot bundled in the APK;
  - broken streams open GitHub issues automatically, and fixes reach users without an app update.
- **Privacy:** no accounts, ads, analytics, or trackers. Crash reports are sent only when the user chooses to (ACRA via email).

## Decision log

| # | Topic | Decision | Source / rationale |
|---|---|---|---|
| D-01 | Content | **Israeli stations only.** Any other stream can be added as a custom station | Maintainer |
| D-02 | Station data | **Curated catalog in the repo** + automated health checks + Radio Browser cross-check + bundled snapshot. mivzaklive is used only for leads | Research: Radio Browser has ~17% broken IL entries and many duplicates; mivzaklive has no license and includes filler ([04 §2](SPEC-04-catalog.md#2-source-evaluation)) |
| D-03 | Languages | **Hebrew (RTL) + English** UI | Maintainer |
| D-04 | Accounts | **None.** Everything stays on the device | Maintainer |
| D-05 | Distribution | **GitHub Releases** (signed APK, Obtainium) first; **Google Play** later, sharing the same signing key | Maintainer; [05 §5](SPEC-05-quality-release.md#5-signing--key-management) |
| D-06 | Licensing | **GPL-3.0** + §7 permission for Google Play services (Cast); catalog **CC0**; logos used for identification under a takedown policy | Maintainer; [05 §9](SPEC-05-quality-release.md#9-licensing) |
| D-07 | Name | **Shidur · שידור** ("broadcast") | Maintainer |
| D-08 | Visual design | **M3 Expressive**; **dynamic color** with seed `#6750A4` fallback and a toggle; **pure-black** option; **station-tinted player** | Maintainer; [02 §2](SPEC-02-design.md#2-design-system) |
| D-09 | Navigation | **Home · Browse · Favorites** + search bar; adaptive bar / rail / supporting-pane player | Maintainer; [02 §4](SPEC-02-design.md#4-navigation--adaptive-layout) |
| D-10 | Platform | **minSdk 31** (Android 12); **compile/targetSdk 36** (Android 16; meets Play's 2026-11-01 rule) | Maintainer; [03 §2](SPEC-03-architecture.md#2-technology-stack) |
| D-11 | Stack | Kotlin 2.4, AGP 9.3, Compose 1.12 + **Material 3 1.5 (Expressive, experimental APIs wrapped)**, **Navigation Compose 2.10** (Nav3 after 1.0), Media3 1.11, Hilt, Room 2.8, DataStore, OkHttp + kotlinx.serialization, Coil 3, Glance 1.2, WorkManager | Versions checked 2026-10-26; [03 §2](SPEC-03-architecture.md#2-technology-stack) |
| D-12 | Structure | **Modest modularization:** `app` + `core:{model,data,playback,designsystem,testing}` + `widget` + `baselineprofile` + `catalog-tools` | Maintainer; [03 §3](SPEC-03-architecture.md#3-modules) |
| D-13 | Telemetry | **No analytics.** Opt-in **ACRA** crash reports via email or share sheet | Maintainer |
| D-14 | Quality | Unit, Compose UI, **Roborazzi** screenshot tests, CI, Detekt + ktlint/Spotless, baseline profiles | Maintainer; [05 §1](SPEC-05-quality-release.md#1-test-strategy) |
| D-15 | v1 scope | 16 user-facing features + 4 supporting ones. **Now playing (F-06) and schedules (F-12) are best effort per station** | Maintainer; [01 §5](SPEC-01-product.md#5-release-scope-v10) |
| D-16 | Wear OS (v1) | Use the **system media controls** driven by the phone's media session; a standalone Wear app is backlog | [01 F-16](SPEC-01-product.md#f-16-wear-os-controls) |
| D-17 | Hosting | **GitHub Pages + jsDelivr**: catalog, schedules, logos, share landing pages, status page, privacy policy. **$0** | [04 §3](SPEC-04-catalog.md#3-pipeline-overview) |
| D-18 | Now-playing & schedules | Real-time now playing in the app (ICY/ID3 + declarative HTTP adapters); schedules scraped once a day in the pipeline | [04 §7](SPEC-04-catalog.md#7-now-playing--schedule-data) |
| D-19 | Playback ethics | **Link only:** never proxy, re-stream, or record audio on a server | Kan Terms of Use; Play IP policy ([04 §12](SPEC-04-catalog.md#12-legal--policy-summary)) |
| D-20 | Bluetooth auto-start | Uses the **Companion Device Manager**: the user links devices in a system dialog, and presence events start playback. Plain Bluetooth broadcasts can't start a foreground service from the background on Android 12+ | Verified against Android's FGS restriction list; [03 §9](SPEC-03-architecture.md#9-auto-resume-bluetooth--headphones) |
| D-21 | Developer verification | Register the package and signing key in Google's Android Developer Console (Full distribution, one-time US $25 + ID) **before 1.0**; Google enforces this globally for sideloaded apps from 2027 | [03 §14.1](SPEC-03-architecture.md#141-android-developer-verification-applies-to-github-distributed-apks) |
| D-22 | Hebrew song titles | Decode ICY metadata from raw bytes with a per-station charset (Media3's decoder can't handle Windows-1255) | [03 §5.3](SPEC-03-architecture.md#53-now-playing-pipeline-f-06) |

## Next steps

1. **Review** these documents and answer the [open questions](SPEC-06-roadmap-risks.md#4-open-questions-for-the-maintainer), especially Q-01 (GitHub owner → package name), Q-08 (cut line), and Q-11 (developer verification fee).
2. **M0:** scaffold the project, set up CI, the theme, and catalog tooling, and run the six technical spikes ([06 §2](SPEC-06-roadmap-risks.md#2-technical-spikes-m0-time-boxed)).
3. Verify the seed station URLs from [04 §11](SPEC-04-catalog.md#11-seed-list-for-10) against each broadcaster's own player while writing the first `catalog/stations/*.yaml` files.

**Budget:** $0 running costs. One-time fees: US $25 for Android developer verification (before 1.0) and US $25 for Google Play (later).

## Implementation notes — first build (v0.1, 2026-10-26)

The first installable build intentionally simplifies parts of the plan. It was written without being able to compile locally and is verified by the CI build instead.

| Spec says | v0.1 does | Why / next step |
|---|---|---|
| Modest modularization ([03 §3](SPEC-03-architecture.md#3-modules)) | Single `:app` module whose packages mirror the planned modules (`model`, `data`, `playback`, `ui`, `widget`) | Fewer build files to get right blind; split into modules once the code stabilizes |
| Hilt + Room + DataStore | Manual `AppContainer`; `SharedPreferences` (favorites, recents, custom stations, settings) exposed as Flows | No annotation processing (KSP) in the first build. DataStore 1.1.5's preferences helpers didn't resolve with AGP 9's built-in Kotlin in the first CI build; revisit DataStore/Room when schedules arrive |
| M3 Expressive components | Stable Material 3 components (with a few expressive touches: animated play-button shape, station-tinted player) | Expressive APIs are still experimental; adopt after spike S-4 |
| Toolchain from [03 §2](SPEC-03-architecture.md#2-technology-stack) | AGP 9.2.1, Gradle 9.5.0, Kotlin 2.3.21, compileSdk 37, BOM 2026.09.00, Media3 1.11.1, Glance 1.1.1 | Versions copied from Google's CI-tested compose-samples, so the first build has the best chance of compiling |
| Station logos ([04 §9](SPEC-04-catalog.md#9-logos)) | Generated monogram artwork (short name on station color), served via `ArtworkProvider` | No trademark assets in the repo; real logos come with the catalog pipeline |
| Catalog pipeline on GitHub Pages ([04 §3](SPEC-04-catalog.md#3-pipeline-overview)) | Catalog bundled in the APK; the app also fetches `app/src/main/assets/catalog.json` from the repo (raw URL) when the repo is public | Pipeline (health checks, schedules) is milestone M2 |
| Bluetooth auto-start via CDM ([03 §9](SPEC-03-architecture.md#9-auto-resume-bluetooth--headphones)) | Not yet. Playback resumption (car/headset PLAY) and wired-headphone auto-play while the app is running are implemented | Needs spike S-3 on real devices |
| Distribution | Debug APK built by GitHub Actions and published as a GitHub pre-release per push | Signing key ceremony and release builds come at M5 |

## Implementation notes — second build (v0.2)

Polish inspired by [Echo](https://github.com/brahmkshatriya/echo), plus work on how fast stations start.

| Spec says | v0.2 does | Why / next step |
|---|---|---|
| Full-screen player as its own screen ([02](SPEC-02-design.md)) | One draggable **player sheet**: the mini player above the navigation bar drags (or taps) open into the full player; swipe sideways between stations; predictive back shrinks it closed; the navigation bar slides away as it opens | Fewer jumps between screens; same pattern as Echo |
| Seed colors through Material Color Utilities | Own CIELAB tonal-palette generator (`ui/theme/SeedScheme.kt`) for the accent color picker and the station-colored player, unit-tested for contrast | Avoids adding a library built for a newer Kotlin and Compose Multiplatform |
| Settings as a plain list | Grouped cards (Colors, Interface, Language, Playback, Stations, Performance, About), accent swatches, background gradient and animations switches | Echo-style "Look & feel" |
| Media3's default HTTP stack | OkHttp shared by playback and warm-ups: cached DNS, stations warmed when the app opens and the moment a station is touched, redirectors resolved ahead of time, 0.75 s start buffer, the last working address remembered. **Settings → Performance** shows measured start times | Faster starts, measured on the user's own phone |
| — | **Instant start** (experimental, off by default): on any network, while the app is open and nothing plays, keeps the last station's stream open for up to 2 minutes and hands the open connection to the player | Near-zero start for the most likely station; costs about 1 MB per minute (also on mobile data, which the setting states), so it is opt-in |
| Debug APK per push | Release build (not debuggable, so Compose runs much faster), signed with the same CI key, `versionCode` = CI run number | Installs over earlier builds; minification stays off until keep rules are tested |

## Implementation notes — third build (v0.3)

| Spec says | v0.3 does | Why / next step |
|---|---|---|
| Logos via the catalog pipeline ([04 §9](SPEC-04-catalog.md#9-logos)) | A `logo` address per station in `catalog.json` (26 of 27 stations, mostly Wikimedia). Downloaded once, checked, made square and kept on the device; the text artwork stays as the fallback; a Settings switch turns logos off | No trademark files in the repository |
| ACRA crash reports ([05 §7](SPEC-05-quality-release.md#7-crash-reporting-acra-opt-in-per-report)) | Own crash catcher: the last crash is saved on the device, and the next launch offers to copy it or open a pre-filled GitHub issue | No extra library; nothing is sent automatically |
| — | Wake-up alarm: `setAlarmClock`, alarm volume, gentle fade-in, the phone's alarm sound when the station can't be reached, set again after a restart | User request |
| — | Launcher shortcuts: the top 4 favorites on the app icon, and "Add to home screen" for any station | User request |
| Material Symbols | Own `AppIcons.kt` with the ~30 icons used, instead of `material-icons-extended` | Smaller APK |
| Home with category chips | Echo-style shelves: favorites, recently played and one row per category | User request |
| — | Opening ads skipped: streams marked with `introSeconds` are read through the Instant start ring buffer, and playback starts after the clip the server sends every new listener (102FM: a 2-second jingle). Kan plays first from its own HLS streams, which have no per-listener ads; its Triton fallback gets rotating 11–14 s ads, so it asks for a 60-second opening burst and playback starts 5 seconds before its end. CyberCDN clips (103FM's 14-second ad) go only to browsers, not to the app. A Settings switch, on by default | Issue #2; measured with the app's User-Agent and a phone capture |
| — | Kan's own old hosts were shut down, which had broken Kan Reka and Makan: Kan now plays from its HLS streams on `kancdn.medonecdn.net`, with Triton as the fallback | Found while working on #2 |
| — | Stream addresses checked with `tools/check-streams.ps1`: Kol Rega moved to CyberCDN; four dead backup addresses removed | Station data goes stale on its own |
| — | Network changes no longer crash the app: idle connections are closed off the main thread | Issue #1 |
| Licensing (Q-03) | GPL-3.0-or-later with the §7 permission for Google Play services; `LICENSE` added; README rewritten for publishing | Maintainer chose `-or-later` |

## Implementation notes — first release (v1.0)

| Spec says | v1.0 does | Why / next step |
|---|---|---|
| Logos made square ([04 §9](SPEC-04-catalog.md#9-logos)) | Logos that are a solid tile or badge fill the square with their own color; others are trimmed of empty margins and centered on their own background (or white, dark for white logos); a thin border line is ignored. `LogoLayout` is pure and unit-tested | Galgalatz's tile floated on white; prototyped on all 26 real logos in a browser before porting |
| — | **Expert mode** (Settings → Advanced, off by default) shows start times, the Performance section, stream addresses and the station list version | Technical details confused regular users |
| — | **Instant start on by default** and in the Playback settings; **Data saver off by default**. Turning Data saver on turns Instant start off (its switch shows why) | Maintainer's choice: instant starts for everyone; people with limited data plans turn on Data saver |
| — | Radio Haifa (2.0 s jingle) and 103FM (3.0 s clip that changes each time) skip their openings. A *Measure opening clips* workflow measures from GitHub's servers when a local network blocks a station | Reported by the maintainer; the office proxy blocks Radio Haifa |
| Signing key ceremony ([05 §5](SPEC-05-quality-release.md#5-signing--key-management)) | A one-time workflow creates the release key; the build reads it from repository secrets and falls back to the debug key until then. Tags (`v1.0.0`) publish a full release with the APK and the Play app bundle | No tools on the maintainer's computer; secrets, unlike the cache, aren't readable by fork pull requests |
| Google Play ([05 §6.2](SPEC-05-quality-release.md#62-google-play-later)) | `SCHEDULE_EXACT_ALARM` instead of `USE_EXACT_ALARM`; `AD_ID` removed; privacy policy (`PRIVACY.md`, linked in the app); store listing texts and images in `fastlane/metadata/android`; `PUBLISHING.md` walks through the account, declarations, closed test and production | Play policy, checked against Google's help pages |
| Catalog health checks ([04 §6](SPEC-04-catalog.md#6-automation-github-actions)) | A weekly *Station check* workflow tests every stream and logo address and opens or closes one issue; the build fails when `catalog.json` changes without a higher `catalogVersion`; issue forms for station problems and suggestions | Station data goes stale on its own; fixes are a browser edit |
| Release builds: R8 full mode with resource shrinking ([03](SPEC-03-architecture.md)) | R8 shrinks, optimizes and obfuscates release builds (the APK went from 39 MB to 7.7 MB). Each build's mapping file (`mapping-N.zip`) is attached to its release, and a workflow comments decoded stack traces on crash issues. An emulator smoke test (open, first-launch screens, play from a `shidur://` link, background) runs before anything is published | Google Play flagged 1.0.1's unoptimized code (1% obfuscated; the minimum is 25%) |

## Implementation notes — web version (2026-11-18)

| Spec says | The web version does | Why / next step |
|---|---|---|
| Share landing pages on GitHub Pages ([D-17](#decision-log)) | **A full web version** at <https://www.shimshii.com/shidur/>. Static files in `web/`: JavaScript modules with Preact and htm copied in, no build step. The *Web app* workflow publishes them to this repository's GitHub Pages site, which appears under the maintainer's own domain | The maintainer asked for a serverless web version on his site |
| Design ([02](SPEC-02-design.md)) | The app's design rules (DESIGN-PHILOSOPHY §12): a bottom bar on phones, a rail from 600 px, a player pane from 1000 px, a player sheet that drags closed, and the station-colored player. The seed-color scheme, logo layout and search are ports of the Kotlin code, with unit tests | One design on both platforms |
| Playback ([03 §5](SPEC-03-architecture.md)) | One `<audio>` element. Kan's HLS plays natively where the browser can (Safari, current Chrome) and through hls.js elsewhere. Streams fall back in order, and the one that worked is remembered. The Media Session API drives the lock screen and media keys | Without a server, a browser can't read song titles or skip opening clips, so the web version doesn't; Settings → About says so |
| Share links ([01](SPEC-01-product.md)) | `#/station/<id>` opens that station in the player, ready to play | Works without a server. Next: the Android app could share these links |
| Testing ([05 §1](SPEC-05-quality-release.md#1-test-strategy)) | `node --test` unit tests, and a smoke test that drives a headless Chrome over the DevTools protocol with no packages (Node's built-in WebSocket). Before each publish it plays one station per kind of stream and takes screenshots | No tools on the maintainer's computer; the same script runs there and in CI |
| Catalog | Eco99's `https` address redirects to plain `http`. On the live site Chrome upgrades that redirect back to `https`, but not every browser does, and the local test can't. Its direct `https` address became the second stream (`catalogVersion` 2026111801) | Found by the smoke test; also spares the Android app a cleartext hop |

## Implementation notes — station list expansion (2026-12-30)

| Spec says | The list does | Why / next step |
|---|---|---|
| About 45–50 stations at 1.0 ([04 §11](SPEC-04-catalog.md#11-seed-list-for-10)) | **141 stations** (from 27). Added from RLive's station pages and Hebrew Wikipedia's "ישראל: תחנות רדיו" category: the remaining regional stations (Radios Nostalgie 96.3, 99.5 Ham Esh, HaTahana 101.5, Radio 1 94.7, Radio Darom 101.5, MUZIKA 106.4, Pervoe Radio, Radio A-Nas, Kol Play), Kan 11's and Kan Educational's sound, Channel 14, Sport 5 Radio, Galgalatz's five online channels, local and campus stations (most on the 106FM educational frequencies) and about 70 online stations | The maintainer found stations missing (106.4 FM) and asked for everything RLive and Wikipedia list |
| Collections ([02 §4](SPEC-02-design.md#4-navigation--adaptive-layout)) | Three new collections: *Mizrahi & Greek*, *Local & Community* and *More Languages* (Russian, English, Persian, Georgian, Bukharian; Kan REKA joined it). Radio Darom 101.5 became its own station | Shelves stay a browsable size |
| Data sources ([04 §2](SPEC-04-catalog.md#2-source-evaluation)) | Each station's own public stream, cleaned of distributor and ad-tracking parameters (`dist=rlive`, `provider=rlive`, AdsWizz `aw*`). Every address was played in a headless Chrome, from Israel and from GitHub's servers (the web workflow's *Try every station*), before it was added; colors were taken from the logos | Link only ([D-19](#decision-log)); another app's relays and tags aren't ours to use |
| — | Left out: stations broadcasting abroad, TV channels whose stream carries video (Knesset Channel, i24NEWS, Hidabroot), Kol HaNegev 106.4 and Kol Acher (their only streams are video, 1–4.5 Mbps), Eshel HaNasi (plain http only, which the web can't play), Musayof, Tiamo and Radio Setareh (their streams didn't play), Radio Indie (plays only inside Israel, where the weekly check can't watch it), Radio Fix (its server refuses the app's User-Agent), stations of a cannabis price-list site, and closed stations | Data use, the web's https rule, a check that works, and Play policy. Kol HaNegev and Kol Acher can join once they publish an audio stream |

## Glossary

| Term | Meaning |
|---|---|
| **Kan (כאן)** | Israeli Public Broadcasting Corporation; runs Kan Bet, Gimel, 88, Tarbut, Kol HaMusica, Moreshet, Reka, and Makan |
| **Galei Tzahal / Galgalatz** | IDF radio stations (news/talk and music/traffic) |
| **Second Authority** | Regulator of the licensed commercial and regional radio stations |
| **ICY metadata** | In-stream "now playing" titles (`StreamTitle`) sent by Icecast/Shoutcast servers |
| **HLS / ID3** | HTTP Live Streaming; ID3 tags can carry timed metadata inside HLS |
| **Media3** | AndroidX media library (ExoPlayer, MediaSession, MediaLibraryService) |
| **MediaLibraryService** | Media3 service exposing playback and a browse tree to system UI, Android Auto, Wear OS, and Assistant |
| **DHU** | Desktop Head Unit, the Android Auto emulator for testing |
| **Glance** | Jetpack library for building app widgets with Compose-style code |
| **M3 Expressive** | The 2025+ evolution of Material 3: richer shapes, springy motion, new components |
| **MCU** | Material Color Utilities, the library that generates M3 color schemes from a seed color |
| **Radio Browser** | Open community directory of internet radio stations (api.radio-browser.info) |
| **Obtainium** | Android app that installs and updates apps straight from GitHub Releases |
| **Play App Signing / PEPK** | Google Play's key management; PEPK exports an existing key so Play can keep using it |
| **App Links** | Verified https links that open directly in the app |
