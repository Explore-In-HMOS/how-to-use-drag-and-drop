# How To Use Drag And Drop

HarmonyOS smart watch codelab for programmatic drag and drop on a single round-screen page. Pressing the **Drag** button starts a drag with `DragController.executeDrag`, carrying a `unifiedDataChannel.PlainText` record and a custom preview (a blue card with a box emoji and "Hello from drag!"). The drop box reacts to `onDragEnter` (scales up, green border, animates the preview foreground through `getDragPreview().animate`), resets on `onDragLeave` and shows the dropped text on `onDrop`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Compatible HarmonyOS 5.1.0(18); no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | ArkUI (`dragController`, `curves`), ArkData (`unifiedDataChannel`), Basic Services Kit (`BusinessError`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.drag_and_drop_codelab` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | The whole demo: `DragPreviewBuilder`, `startDrag()`, drop zone handlers |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |
| `entry/src/main/ets/entrybackupability/EntryBackupAbility.ets` | Template backup extension |
| `entry/src/main/module.json5` | Module config, device type |

## How the drag works

- The drag starts from `onTouch` on `TouchType.Down` (pointer id `0`), not from `onClick`; `onClick` only resets the label.
- The payload is a `UnifiedData` holding one `PlainText`; `onDrop` reads `getData().getRecords()[0]` as `PlainText`.
- `executeDrag` reports the result in its callback (`DragResult.DRAG_SUCCESSFUL`), logged with `hilog` tag `drag`.
- `isDragging` is cleared in the callback and on any thrown error; keep that when changing the flow.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
