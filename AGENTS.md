# How to Build a Micro Poster Renderer

HarmonyOS smart watch codelab that draws an animated 230 x 230 "micro poster" with ArkGraphics2D through a custom `RenderNode`, without the ArkUI `Canvas` component. One draw pass uses `RoundRect` (frame), `ShaderEffect` (linear gradient), `ShadowLayer`, `MaskFilter` (blurred badge), `ImageFilter` (blurred promo strip), `Path` (star), `PathIterator` (tick dots on the star vertices), `PathEffect` (dash composed with corner, animated phase), `Matrix` (rotating header text), `RectUtils`, `Region` (clip) and `Lattice` (nine-patch footer from a generated 60 x 60 pixel map). `displaySync` drives the animation at about 30 fps, and a `uiEffect` blur filter is applied to the host `Stack`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with one `NavDestination` |
| SDK | Compatible HarmonyOS 6.0.0(20); no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | ArkGraphics 2D (`drawing`, `common2D`, `displaySync`, `uiEffect`), ArkUI (`RenderNode`, `NodeController`, `FrameNode`, `NodeContainer`), Image Kit (`createPixelMapSync`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Module metadata | `RequiredKits: ArkGraphics2D,ArkUI,ImageKit` in `entry/src/main/module.json5` |
| Bundle | `com.hmosdemos.wearable.how_to_build_micro_poster_renderer` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `@Entry` `Navigation`; `PosterDestination` creates the `DisplaySync`, hosts the `NodeContainer`, applies the blur filter |
| `entry/src/main/ets/poster/PosterRenderer.ets` | `PosterRenderNode.draw()` with every drawing module, star path and lattice pixel map helpers, `PosterNodeController` (`makeNode`, `tick`) |

## How the render loop works

- Each `displaySync` frame advances `dashPhase` and `rotationDeg`, then `controller.tick()` stores the state on the render node and calls `invalidate()`; all drawing happens in `draw(context)`.
- Brushes, pens, shaders, filters and paths are rebuilt on every frame; only the lattice pixel map is cached (`latticePix`) and never released.
- `frameCounter` is `@State`, so the label above the poster re-renders every frame as well.
- The sync object is stopped in `aboutToDisappear`; keep that, or the loop keeps running.
- Every `attachBrush`/`attachPen` must be paired with `detachBrush`/`detachPen`, and `save()` with `restore()` (one for the region clip, one for the rotation).

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK API 20); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
