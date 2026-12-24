# Kinetic F1 Asset Library

A centralized collection of visual assets for the Kinetic F1 project. This repository provides reusable images and icons for race calendars, timing displays, circuit layouts, flags, and tire compounds.

## Contents

- `images/KinAnalysis.png` - KinAnalysis brand asset
- `images/f1.png` - F1 logo or compact brand asset
- `images/layout.png` - Circuit or application layout graphic
- `images/calendar/` - Circuit artwork for Formula 1 race locations
- `images/flags/` - SVG race-control and status flags
- `images/tires/` - SVG tire compound icons

## Asset Types

| Asset group | Format | Example |
| --- | --- | --- |
| Calendar | AVIF | `images/calendar/monaco.avif` |
| Flags | SVG | `images/flags/chequered-flag.svg` |
| Tire compounds | SVG | `images/tires/soft.svg` |
| Brand and layout | PNG | `images/KinAnalysis.png` |

## Using an Asset

Reference an asset with its repository-relative path. For example:

```html
<img src="images/tires/soft.svg" alt="Soft tire">
```

For use in another repository or hosted project, link directly to the raw file URL:

```text
https://raw.githubusercontent.com/denuwanbogoda33/Kinetic-f1-test/main/images/tires/soft.svg
```

Replace `images/tires/soft.svg` with the path of the asset you need.

## Repository Structure

```text
images/
├── calendar/
│   ├── australia.avif
│   ├── austria.avif
│   └── ...
├── flags/
│   ├── chequered-flag.svg
│   ├── red-flag.svg
│   └── ...
└── tires/
    ├── hard.svg
    ├── soft.svg
    └── ...
```

## Contributing

When adding assets:

1. Place files in the most appropriate subdirectory under `images/`.
2. Use a lowercase, descriptive filename with the race or asset name.
3. Prefer SVG for icons and other scalable graphics.
4. Optimize raster and AVIF assets before committing.

## License

No license has been specified for this repository. Copyright and usage terms for the assets have not yet been documented. Obtain permission before reuse outside the Kinetic F1 project.
