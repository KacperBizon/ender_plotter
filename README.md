# Ender Pen Studio

Turn a Creality Ender 3 or Ender 3 Pro into a pen plotter. Open the HTML file in your browser to convert images into G-code offline. No slicer or installation is required.

## Recommended pen holder

Use [this snap-on pen holder](https://www.thingiverse.com/thing:3365530) on the **left side of the hotend fan housing**. Measure the offset from the nozzle to the pen tip. A tip 45 mm to the left gives ΔX = −45 mm. The preview reserves 50 mm on the right, including 5 mm of clearance.

## What you can do

- Load PNG, JPEG or WebP images, arrange them in a grid and preview the layout on a 220 × 220 mm plate.
- Draw solid scan lines, shade with waves or hatching, or set four pencil pressure levels.
- Adjust scale, line spacing, drawing speed and Z hop. Export a raised check and the final G-code.

## First plot

1. Home the printer cold without the pen. Raise Z, fit the pen and tape the paper flat.
2. Select the calibration square and choose its centre or bottom-left corner as the anchor.
3. In **Relative** mode, move the pen to your chosen anchor. In **Absolute** mode, enter the measured X/Y offsets and place the drawing in the preview.
4. Lower the tip until it just touches the paper. Use zero extra downward travel for rigid mounts.
5. Run the raised check first. If the path clears the clips and the tip returns to paper contact, run the plot.

The plot finishes with the pen raised. Both files leave the printer in relative mode (`G91`).
