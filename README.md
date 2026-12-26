# Ender Pen Studio

[Open Ender Pen Studio](https://kacperbizon.github.io/ender_plotter/) to turn images or text into pen plots for an Ender 3 or Ender 3 Pro. To work offline, download `index.html` and open it in your browser.

## Your first plot

1. Mount the [pen holder](https://www.thingiverse.com/thing:3365530) on the left side of the hotend fan housing. Leave the pen out.
2. Home the cold printer, raise Z and tape the paper flat. Fit the pen.
3. In the app, select **Calibration square**. Choose **Relative** and set extra downward travel to zero.
4. Save the raised check and the plot G-code. Copy both files to the printer’s SD card.
5. Position the tip at the centre of the planned square. Lower it until it just touches the paper. Leave **50 mm of upward clearance** for the return lift.
6. Run the raised check. Watch for clips or obstructions and confirm the pen returns to the starting point at paper height.
7. If the path is clear and the tip still touches the paper, run the plot G-code.

![Pen drawings made with an Ender 3 Pro](./prints.jpeg)
