# AMOEBA COSMIC — Ventoy Multiboot Theme

A dark cosmic GRUB2 theme and starter folder layout for Ventoy.

## Features

- Dark navy interface with cyan and violet accents.
- AMOEBA COSMIC title and boot-menu labels.
- Ventoy tree-view navigation for categorized ISO files.
- Example aliases for common Windows, Linux, recovery, and diagnostic images.
- Organized ISO folders and Indonesian installation instructions.

## Repository layout

```text
ventoy-amoeba-cosmic/
├── ventoy/
│   ├── ventoy.json
│   └── theme/
│       └── amoeba/
│           └── theme.txt
├── ISO/
│   ├── Windows/
│   ├── Linux/
│   ├── Recovery/
│   ├── Utilities/
│   ├── Android/
│   └── Other/
└── README.md
```

## Theme preview

See [`docs/amoeba-cosmic-preview.svg`](docs/amoeba-cosmic-preview.svg) for the visual concept. The current boot theme uses a solid dark background and cyan/violet styling; the SVG is a preview image, not a GRUB wallpaper asset.

## Install

1. Install Ventoy on the USB drive using `Ventoy2Disk.exe`. Back up the USB first; installation formats the selected drive.
2. Open the large data partition created by Ventoy (not the small `VTOYEFI` partition).
3. Copy the repository's `ventoy` directory to the root of that partition.
4. Copy the `ISO` directory to the same root.
5. Put your own ISO files into the matching subfolders.
6. Reboot and choose the USB device from the firmware boot menu.

The expected USB layout is:

```text
USB:/
├── ventoy/
│   ├── ventoy.json
│   └── theme/amoeba/theme.txt
└── ISO/
    ├── Windows/
    ├── Linux/
    ├── Recovery/
    ├── Utilities/
    ├── Android/
    └── Other/
```

## Example ISO names

The aliases in `ventoy/ventoy.json` are examples. They only apply when both the path and filename match exactly:

- `ISO/Windows/Windows_7.iso`
- `ISO/Windows/Windows_10.iso`
- `ISO/Windows/Windows_11.iso`
- `ISO/Linux/Ubuntu.iso`
- `ISO/Linux/Debian.iso`
- `ISO/Recovery/Hiren_BootCD_PE.iso`
- `ISO/Recovery/GParted.iso`
- `ISO/Utilities/MemTest86.iso`

Edit or remove alias entries if your ISO filenames differ. ISO files are not included in this repository.

## Compatibility notes

- This theme is a GRUB2 theme for Ventoy's graphical menu. Appearance can vary with firmware, graphics support, and screen resolution.
- The configured graphics mode is 1024x768 for broad compatibility. Remove the `gfxmode` setting if a device has display problems.
- MBR/GPT selection is made when installing Ventoy, not by this theme. For older Legacy BIOS systems such as the ASUS X550DP, MBR is a reasonable compatibility choice.
- Windows 7 may require additional USB 3.0/storage drivers and may need Legacy BIOS boot.
- Ventoy Secure Boot support must be configured separately; this theme does not enroll keys or enable Secure Boot.

## Official documentation

- [Ventoy theme plugin](https://www.ventoy.net/en/plugin_theme.html)
- [Ventoy menu alias plugin](https://www.ventoy.net/en/plugin_entry.html)
- [Ventoy control plugin](https://www.ventoy.net/en/plugin_control.html)

## License

MIT. Ventoy itself is a separate project and retains its own license.
