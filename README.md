# Plot Layout Studio

![Plot Layout Studio, 30 x 40 ft plot](docs/example-30x40-ground-floor.jpg)

Plan a residential plot and a multi-floor building in the browser: rooms, setbacks, Vastu zones, structure, a rough estimate and many export formats. It runs offline from a single HTML file.

**Live app:** https://fahim6285.github.io/plot-layout-studio/

## What you can do

- Draw the plot, set the road side and gate, and see the buildable area after setbacks.
- Place and resize rooms, add floors, and see the floor below as a guide.
- Check coverage, FAR and a Vastu score as you edit.
- Get a preliminary structure layout (column grid, footings, beams, slabs) and a quantity and cost estimate with your own rates.
- Export PDF, PNG, SVG, Word, Excel, DXF (zip), CSV, Markdown and HTML.
- Save the layout as a `.json` file with Export, "Layout data", and load it later. Layouts also autosave in your browser.

Units: feet-inches, metres, yards. Areas: sq m, sq ft, sq yd (gaj), cent, ground, guntha, acre.

## Examples

Start from the plot-size buttons (30x40 ft, 30x50 ft, 40x60 ft, 50x80 ft, 60x100 ft, 12x18 m, 20x30 m, a 50x100 ft US lot and more).

| 40 x 60 ft, Vastu zones, two floors | Estimate tab |
|---|---|
| ![Vastu example](docs/example-40x60-vastu-two-floors.jpg) | ![Estimate example](docs/example-estimate.jpg) |

## Standards basis

India: NBC 2016, IS 456, IS 875, IS 1893:2016, IS 13920, Vastu zones. USA: IRC, ACI 318-19, ASCE 7-16.

## Run it yourself

Open `index.html` in a browser, or serve the folder with any static server. No install, no internet needed.

## Important

This is a preliminary planning aid. Values are indicative. Final design needs a licensed engineer and your local bye-laws. See [DISCLAIMER.md](DISCLAIMER.md).

## Licence and credits

The app's own code is MIT licensed ([LICENSE](LICENSE)). Bundled third-party libraries keep their own licences, see [CREDITS.md](CREDITS.md).
