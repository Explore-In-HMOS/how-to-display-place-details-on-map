# How to Display a Predefined Place on a Map (HarmonyOS)

HarmonyOS smart watch codelab that opens a Map Kit map centered on a fixed place (Venice, 45.4046653, 12.2221828, zoom 17) and adds a clickable marker with a custom icon and the title from the `marker_title_venice` string. No search, location or live data. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `mapCommon`, `site` type in the model) |
| Permissions | `ohos.permission.INTERNET` |
| Bundle name | `com.hmosdemos.wearable.how_to_display_place_details_on_map` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Builds `MapOptions` and `MarkerOptions` in `aboutToAppear`, adds the marker in `mapCallback` |
| `entry/src/main/ets/common/Place.ets` | `Place` model built from a `site.Site` (not used by the page yet) |
| `entry/src/main/resources/base/media/vector.*` | Marker icon |
| `entry/src/main/resources/base/element/string.json` | `marker_title_venice`, `loading_map_text` |

## Before it runs

- Map Kit needs the app registered in AppGallery Connect with Map Kit enabled, a matching bundle name, and a manual signing profile whose certificate fingerprint is added in AGC. Without it the map stays blank.
- The watch needs internet access to load map tiles.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Map Kit needs a manual signing profile tied to your AGC app.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
