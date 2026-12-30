# PICO HD Essentials

[Português (Brasil)](README.md)

PICO HD Essentials is a modular foundation for high-definition rendering and display control in RPG Maker MZ by **DadoCWB**.

| Plugin | Documented version | Purpose |
|---|---|---|
| HD Render Core | 0.5.0 experimental | Rendering density, adaptive quality, diagnostics and neutral-filter optimization |
| HD Display Manager | 0.4.0 experimental | Window and fullscreen settings, world camera, UI scaling, picture and HUD anchors |

The Core can run on its own. Display Manager requires the Core API 1, but neither requires the optional HD character, tile or extended walking animation modules.

## Quick start

1. Back up your project. Use RPG Maker MZ 1.10.0 for the full Essentials pair.
2. Obtain the plugin files from an authorized distribution; this folder contains documentation only.
3. Copy HDRenderCore.js and HDDisplayManager.js to your project's js/plugins folder.
4. Enable Core before Display Manager. If used, official OptionEx and HDLayout plugins must precede Display Manager. Optional PICO HD extensions go between Core and Display Manager.
5. Start with the official HD layout (1280 × 720 logical resolution), 48 × 48 tiles, automatic quality and 100% UI scale.
6. Run a playtest and open Options > Video.

Display Manager can adjust presentation without changing the logical map layout. A 1280 × 720 composition at 2x has a 2560 × 1440 internal framebuffer; a Full HD display can present that composition at 1920 × 1080. Fractional internal rendering density is not available in Core 0.5.0.

## Examples

Map note for world camera zoom:

```text
<PICOHDZoom:1.5>
```

Playtest console:

```js
HDRenderCore.status();
HDDisplayManager.status();
HDDisplayManager.setWorldZoom(1.5, 30);
HDDisplayManager.setUiScale(1.25);
```

For dialogue portraits, use the native Show Picture command, then the Display Manager's SetPictureAnchor command. Select dialogueFree as the reference area and contain as the fit mode to keep the portrait out of the message area. Use ClearPictureAnchor to restore native positioning.

## Validation and limitations

476 checks passed for Display Manager 0.4.0 including Core integration, camera, UI, presentation, anchors and HUDs. The reference environment is Windows, MZ 1.10.0 and NW.js 0.48.4. Physical Full HD presentation, physical gamepad input, browser exports and third-party plugin compatibility still require testing.

[Installation (PT-BR)](INSTALACAO.md) | [Core manual](HDRenderCore.md) | [Display Manager manual](HDDisplayManager.md) | [Validation report](COMPATIBILIDADE.md)

Author: DadoCWB. The license terms included in the plugin files govern use and redistribution. This documentation is not an open-source license.

Official website: https://picopicocs.itch.io/
