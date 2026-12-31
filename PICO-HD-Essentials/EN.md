# PICO HD Essentials

[Português (Brasil)](README.md)

PICO HD Essentials is a modular foundation for high-definition rendering and display control in RPG Maker MZ by **DadoCWB**.

| Plugin | Documented version | Purpose |
|---|---|---|
| HD Render Core | 0.5.0 experimental | Rendering density, adaptive quality, diagnostics and neutral-filter optimization |
| HD Display Manager | 0.6.4 experimental | Presentation, world camera, adaptive UI layouts, HD text, quick video profiles, picture and HUD anchors |

The Core can run on its own. Display Manager requires the Core API 1, but neither requires the optional HD character, tile or extended walking animation modules.

## Quick start

1. Back up your project. Use RPG Maker MZ 1.10.0 for the full Essentials pair.
2. Obtain the plugin files from an authorized distribution; this folder contains documentation only.
3. Copy HDRenderCore.js and HDDisplayManager.js to your project's js/plugins folder.
4. Enable Core before Display Manager. If used, official OptionEx and HDLayout plugins must precede Display Manager. Optional PICO HD extensions go between Core and Display Manager.
5. Start with the official HD layout (1280 × 720 logical resolution), 48 × 48 tiles, automatic quality and 100% UI scale.
6. Configure optional dialogue/map, menu and title/battle scale profiles. Set text density to 1x, 2x or 4x and choose which adjustments players can access.
7. To use an HD windowskin, select a 384 × 384 (2x) or 768 × 768 (4x) PNG from img/system. Preserve the logical 192 × 192 layout. The native skin is used if the HD asset is missing or invalid.
8. Run a playtest and open Options > Video, if video adjustments are enabled for the player.

Display Manager can adjust presentation without changing the logical map layout. A 1280 × 720 composition at 2x has a 2560 × 1440 internal framebuffer; a Full HD display can present that composition at 1920 × 1080. Fractional internal rendering density is not available in Core 0.5.0.

## Display controls

Choose a layout independently from rendering quality: Original preserves native window composition, HD provides an adaptive arrangement, and Custom uses developer-defined proportions for messages, menus, battle and title. The side-view battle formation uses the floor reference and available space above the command windows instead of only positioning actors relative to the top of the battlefield.

Quick profiles are available at the top of the video menu:

| Profile | Rendering | Text density | Requested UI scale |
|---|---|---|---|
| Performance | 1x | 1x | 100% |
| Balanced (recommended) | Automatic | 2x | 100% |
| High Definition | 2x | 2x | 100% |
| Comfortable Reading | Automatic | 2x | 125% |
| Custom | Individual settings | Individual settings | Individual settings |

The selected profile is saved. Manual changes to quality, text density or UI scale select Custom. Effective UI scale is subject to the space and scene limits shown in the contextual video panel. Quick profiles only apply settings unlocked by the developer; window size, fullscreen mode and layout remain independent.

Set `AllowPlayerVideoSettings = false` to hide video options, ignore old player video preferences, and block the Essentials presentation shortcuts. The standard game options and explicit developer script/event commands remain available. `DefaultFullscreen` sets the initial desktop fullscreen mode. If adjustments are allowed, individual permissions and `AllowPlayerQuickPresets` control which settings appear. Unconfirmed window changes automatically revert after 12 seconds even if the game loses focus.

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
HDDisplayManager.setLayoutPreset("hd");
HDDisplayManager.setQuickPreset("balanced"); // When quick profiles are permitted.
HDDisplayManager.isPlayerVideoSettingsAllowed();
```

For dialogue portraits, use the native Show Picture command, then the Display Manager's SetPictureAnchor command. Select dialogueFree as the reference area and contain as the fit mode to keep the portrait out of the message area. Use PortraitSizing (default, adaptive or fixed) to choose whether the portrait adapts to free space or retains its authored size. Use ClearPictureAnchor to restore native positioning.

## Validation and limitations

Targeted validation covers the versions below. Results are not a single full regression suite for the current version.

| Version / stage | Checks passed |
|---|---:|
| 0.4.0 integration | 476 |
| 0.4.1 portrait sizing | 37 |
| 0.5.0 UI, HD text and skins | 53 |
| 0.5.0 interactive lab | 35 distinct |
| 0.6.0 adaptive layouts | 178 |
| 0.6.0 release audit | 554/557 |
| 0.6.1 side-view formation | 83 |
| 0.6.2 contextual video panel and load tests | 51 |
| 0.6.3 quick profiles and persistence | 100 |
| 0.6.4 developer lock, unlocked mode and initial fullscreen | 51 |

The three 0.6.0 audit deviations reproduce a native MZ six-pixel window overflow in the Original layout. A separate side-view formation issue was addressed in 0.6.1. Version 0.6.2 load tests with 120 events measured approximately 60 FPS at logical 1280 × 720, density 2x, and 27 FPS at logical 1920 × 1080, density 2x on the reference machine. These short measurements are not performance guarantees.

The reference environment is Windows, MZ 1.10.0, NW.js 0.48.4 and a physical 1366 × 768 monitor. Physical Full HD/QHD/4K presentation, physical gamepad input, browser exports, other operating systems and third-party plugin combinations still require testing. This documentation describes experimental versions, not a final release.

[Installation (PT-BR)](INSTALACAO.md) | [Core manual](HDRenderCore.md) | [Display Manager manual](HDDisplayManager.md) | [Validation report](COMPATIBILIDADE.md)

Author: DadoCWB. The license terms included in the plugin files govern use and redistribution. This documentation is not an open-source license.

Official website: https://picopicocs.itch.io/
