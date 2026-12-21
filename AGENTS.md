# Podcast Wearable Application

Smart watch podcast player reference with built-in mock data: splash, landing menu, genres, episode list, search, downloads, favorites, settings and a player with a progress ring and a transcript on the flipped side. It demonstrates a multi-module project with shared audio, navigation and data services. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation`; view models and services with `@ObservedV2` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Media Kit (`AVPlayer`), Audio Kit, ArkUI (`ArcList`), ArkTS (`util`), Basic Services Kit |
| Modules | `entry` HAP, nine feature HARs, `commons` and `generalutils` HARs |
| Permissions | None |
| OHPM packages | `@ohos/lottie` ^2.0.8 in `generalutils` (declared, not imported) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/NavigationRouter.ets` | Entry page: `Navigation` and the `routeMap` builder for most routes |
| `entry/src/main/resources/rawfile/` | Audio files |
| `features/<name>/` | `splash`, `landing`, `genres`, `mainlist`, `search`, `player`, `downloads`, `favorites`, `settings`; each exports its page from `Index.ets` |
| `features/genres/src/main/resources/rawfile/endpoints/genres_podcast.json` | Genre data |
| `utils/commons/src/main/ets/services/AppService.ets` | `mockSongs`, current song, search, transcript text |
| `utils/commons/src/main/ets/services/AudioService.ets` | `AVPlayer` wrapper with status and progress |
| `utils/commons/src/main/ets/services/NavigationService.ets` | The shared `NavPathStack` |
| `utils/commons/src/main/ets/components/CommonModule.ets` | Singleton access to services, colors, media and strings |
| `utils/generalutils/` | `LazyDataSource`, `fetch` (reads JSON from `rawfile`), `Logger` |

## How it fits together

- Services are singletons. Navigate through `CommonModule.getInstance().navigationService.pageInfos`, never a new `NavPathStack`.
- Routes come from two places: `NavigationRouter.routeMap`, and the `router_map.json` files of `genres`, `mainlist` and `splash`. The landing menu opens `GenresPage`, which only the `genres` route map defines.
- `MainListPage` needs a `TmpClass` param (`podcasts`, `listName`); without it `onReady` fails.
- Favorites, downloads and search history are flags and arrays in memory. "Download" only toggles a flag, and settings entries have empty handlers.
- Every genre opens the same list (`getAllSongs`, the items with `isInList`).
- Only `podcast_huaweiwatch.mp3` of the names in `mockSongs` is bundled. The `ep001_...` to `ep008_...` files are missing, so those episodes cannot play until you add them to `entry/src/main/resources/rawfile/`.
- The transcript is one fixed text that scrolls on a 300 ms timer; it is not synchronized with the audio.
- There is no background task or audio session setup, so playback is foreground only.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Feature modules depend on `commons`, not on each other; only `entry` imports the features.
- A new feature HAR needs entries in `build-profile.json5`, `entry/oh-package.json5` and the router.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
