# HiCycle

Smart wearable (HarmonyOS watch) cycling workout panel. A start screen with a GO button opens an `ArcSwiper`: the first page shows clock, battery, current speed on a gauge, total distance, average speed, heart rate and elapsed time; the second page has Pause/Continue and Finish. Speed and distance come from continuous location updates, distance between fixes from Map Kit. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `NavPathStack` held in `NavigationService`; `ArcSwiper` for the workout pages |
| SDK | HarmonyOS 5.1.1(19) target, 5.1.0(18) compatible (`build-profile.json5`) |
| Kits | Location Kit (`geoLocationManager.on('locationChange')`, scenario SPORT), Map Kit (`map.calculateDistance` only, no map view), Sensor Service Kit (HEART_RATE), Basic Services Kit (`batteryInfo`), Ability Kit, Core File Kit (backup ability), Performance Analysis Kit |
| Permissions | `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` (requested in `SpeedVM`, falls back to `requestPermissionOnSetting`), `ohos.permission.READ_HEALTH_DATA` (requested in `EntryAbility`), `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Start screen and `routeMap` (`ControlPage`); back is blocked on the workout page |
| `entry/src/main/ets/components/ControlPage.ets` | Workout dashboard and controls; starts and stops the view models |
| `entry/src/main/ets/viewmodel/SpeedVM.ets` | Location subscription, distance, current and average speed (m/s) |
| `entry/src/main/ets/viewmodel/HeartRateVM.ets` | Heart rate state; value 255 is shown as 0 |
| `entry/src/main/ets/viewmodel/TimerVM.ets`, `BatteryVM.ets` | Elapsed time and battery level on `setInterval` |
| `entry/src/main/ets/service/HeartRateService.ets` | Shared heart rate subscription with a callback set |
| `entry/src/main/ets/service/NavigationService.ets` | Singleton holding the `NavPathStack` |

## How speed is computed

- Each location fix is compared with the previous one; a segment counts only if its distance is larger than the average accuracy of the two fixes, which filters GPS jitter while standing.
- Speed is distance over the time between fixes; average speed is total distance over counted time. Paused time is not counted (`pause` clears the last fix).
- Location must be enabled on the watch (`isLocationEnabled`), otherwise a toast is shown and speed stays 0.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Location and heart rate need a physical watch outdoors. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Stop location, heart rate, timer and battery updates on Pause/Finish and in `aboutToDisappear`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
