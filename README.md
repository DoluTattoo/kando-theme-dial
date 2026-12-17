# Dial — a menu theme for Kando

A tactile rotary dial for [Kando](https://github.com/kando-menu/kando).
The knob in the middle turns with your pointer, an accent arc snaps to the item under it like a detent,
the hovered sector lights up and nearby items lean towards the pointer.
Everything moves on damped springs.

<p align="center">
  <img src="screenshots/porcelain.jpg" width="32%" alt="Dial, Porcelain preset" />
  <img src="screenshots/carbon.jpg" width="32%" alt="Dial, Carbon preset" />
  <img src="screenshots/ink.jpg" width="32%" alt="Dial, Ink preset" />
</p>

## Features

- **Analog knob:** a needle on the knob follows the pointer continuously.
- **Detent arc:** an accent arc on the rail snaps to the hovered item with a spring.
- **Magnetic items:** items are pulled slightly towards the pointer as it gets close (uses Kando's `--angle-diff`).
- **Lit sector:** the wedge of the hovered item lights up.
- **Spring entrances:** the rail draws itself, then the items pop in clockwise.
- **Adaptive size:** the dial grows with the number of items, so small menus stay compact.
- **Back tab:** in submenus, a tab slides out of the rim towards the parent menu, and it fills with the accent color when you aim at it.
- **Sharp at any DPI:** no bitmaps and no hard-edged masks, so it stays crisp on 4K screens.

<p align="center">
  <img src="screenshots/submenu.jpg" width="40%" alt="Submenu with the back tab highlighted" />
</p>

## Installation

1. Download `dial.zip` from the [latest release](../../releases/latest), or copy the [`dial`](./dial) folder.
2. Unzip it into Kando's `menu-themes` directory:
   - Windows: `%appdata%\kando\menu-themes\`
   - macOS: `~/Library/Application Support/kando/menu-themes/`
   - Linux: `~/.config/kando/menu-themes/`
3. Restart Kando, then pick **Dial** in the menu theme settings.

## Color presets

The theme ships three presets, which you can select or tweak in Kando's theme settings:

| Preset        | Look                                   |
| ------------- | -------------------------------------- |
| **Porcelain** | Warm off-white with an orange accent (default) |
| **Carbon**    | Dark graphite with a lime accent       |
| **Ink**       | Cool blue-grey with a cobalt accent    |

All colors are exposed as theme colors, so you can make your own variant from the settings.

## Tips

- The motion follows Kando's own **Menu animations** setting. It does not follow the operating system's "reduce motion" preference.
- Turn on **quick select keys** in Kando to show the small key caps next to each item.
- Kando's pointer-reactive effects drive the magnetic pull. They are on by default.

## Compatibility

Dial uses Kando's menu theme engine version 1. It was made and tested with **Kando 3.0.1**.
It relies on modern CSS (`@property`, `linear()` easing, trigonometric functions and `:has()`), all of which recent Kando builds support.

## License

All files are released under [CC0-1.0](LICENSES/CC0-1.0.txt): you can use, modify and redistribute them freely.
The repository follows the [REUSE](https://reuse.software/) specification, like the official [Kando menu-themes](https://github.com/kando-menu/menu-themes) collection.
