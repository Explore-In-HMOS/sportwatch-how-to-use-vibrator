# How to use Vibrator?

SportWatch codelab that triggers the vibration motor with `@system.vibrator`. One page with two buttons, "Long Vibration" and "Short Vibration". Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | Compatible 5.0.0(12); no target set (`build-profile.json5`) |
| System modules | `@system.vibrator`: `vibrate` |
| Permissions | None declared (see "Before it runs") |
| Supported devices (README) | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | App and module config: bundle name, device type, ability, page list, permissions |
| `entry/src/main/js/MainAbility/pages/index/index.js` | `vibrateLong()` and `vibrateShort()` |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | Title and two buttons |
| `entry/src/main/js/MainAbility/i18n/` | `en-US.json`, `zh-CN.json`: template `hello`/`world` strings, not used by the page |

## Before it runs

- `@system.vibrator` needs `ohos.permission.VIBRATE`, which `config.json` does not declare. Add it to `module.reqPermissions` if vibration fails.

## How vibration works

- `Vibrator.vibrate({ mode })` takes `long` or `short`.
- `vibrateShort()` currently passes `mode: 'long'`, so both buttons do the same thing.
- No `success` or `fail` callback is set, so errors are silent. Add `fail` when debugging.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later (`modelVersion` 5.1.0 in `hvigor/hvigor-config.json5`) and let it sync.
2. UI work: open `pages/index/index.hml` and use the Previewer.
3. Vibration can only be felt on a physical SportWatch.
4. `signingConfigs` is empty in `build-profile.json5`; set up signing locally before installing on a watch. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
5. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. There are no tests in the repo.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` imports, no ArkUI components.
- Keep `reqPermissions` in `config.json` in line with the system modules the code uses.
- A new page needs its `.hml`, `.css` and `.js` files plus an entry in `module.js[0].pages` of `config.json`.
- Write "SportWatch" in this repo, not the older platform name. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and no space.
- The first line of `README.md` is the catalog index note; keep it first. Title-case "How To ..." in every word.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
