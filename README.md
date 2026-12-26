# Ender Pen Studio

![Pen drawings made with an Ender 3 Pro](./prints.jpeg)

[Open Ender Pen Studio](https://kacperbizon.github.io/ender_plotter/)

Turn a Creality Ender 3 or Ender 3 Pro into a pen plotter. Convert images or typed text into G-code in your browser. To work offline, download `index.html` and open it locally. No slicer or installation is required.

## Features

- Drag PNG, JPEG, WebP or SVG images onto the 220 × 220 mm plate. Use **Multi-select** or Ctrl-click to rotate or adjust several images together. Use **Move start** to place the tip marker with one tap.
- Zoom and pan without changing the export. Overlap warnings compare rotated image frames, including transparent areas. You can dismiss the warning and export intentional overlaps.
- Choose solid scan lines, wave shading, density hatching, four pencil pressure levels or portrait hatching.
- Turn typed text into pen strokes with adjustable handwriting variation.
- Preview the drawing, download size in KiB and estimated plot time as you adjust scale, line spacing, speed and Z hop.
- Export a raised check and the final plot. The printer can show elapsed time, progress and estimated time remaining, depending on firmware and display support.

## Recommended pen holder

Mount [this snap-on pen holder](https://www.thingiverse.com/thing:3365530) on the **left side of the hotend fan housing**. Measure from the nozzle to the pen tip. A tip 45 mm to the left gives ΔX = −45 mm. The preview marks a 50 mm strip on the right, including 5 mm of clearance.

## First plot

1. Home the cold printer without the pen. Raise Z, fit the pen and tape the paper flat. Leave at least 50 mm of upward travel above paper contact.
2. Select **Calibration square** and set extra downward travel to zero.
3. Choose **Relative** to position the tip manually at the square’s centre or bottom-left corner. Choose **Absolute** to place the square in the preview and enter the measured pen offsets.
4. Lower the pen until it just touches the paper. Run the **raised check** and watch for clips or carriage obstructions. The check returns to the drawing anchor at paper contact height.
5. If the path is clear and the tip still touches the paper, run the plot.

The finished plot returns to the starting XY anchor **50 mm above the paper**. Both files leave the printer in relative mode (`G91`).

## Raised checks

**Perimeter** follows the outer box at the highest hop. It skips the interior. **Full route** repeats the plot’s XY moves at each image’s hop, uses the higher hop between images and lifts 50 mm for the return. Both checks return to contact at the anchor.
