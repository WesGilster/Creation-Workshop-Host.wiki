Photonic3D controls the printing process via G-code templates for the firmware commands, and JavaScript calculators for computing the movement and exposure parameters based on a variety of available input values.

More documentation about this is available in [the Area515 GitHub wiki](https://web.archive.org/web/20210508213148/https://github.com/area515/Creation-Workshop-Host/wiki/Setting-Up-Templates-and-Calculators).

All calculators can use these variables:

* `now` = The current time and date as a java.util.Date.
* `$shutterOpen` = The state of whether the shutter should be open at the time this gcode executes.
* `$bulbHours` = The number of hours that your projector's bulb has been turned on. (Your projector must support this feature)
* `$CURSLICE` = Zero based index of the current slice being shown on your light source.
* `$LayerThickness` = The height in MM of the each slice.
* `$ZDir` = The direction that printer prints 1=Bottom_Up -1=Top_Down
* `$ZLiftRate` = The speed that the printer moves in mm per second.(This can be dynamic based on calculators)
* `$ZLiftDist` = The distance that the printer will move when performing a pear sequence.(This can be dynamic based on calculators)
* `$buildAreaMM` = The surface area of the platform that is covered by lighted pixels measured in MM square.
* `$LayerTime` = The amount of time to spend on exposing a layer with the light source measured in MM.(This can be dynamic based on calculators)
* `$FirstLayerTime` = The amount of time to spend exposing the “first” layers with the light source measured in MM.
* `$NumFirstLayers` = The number of “first” layers to be exposed with the “FirstLayerTime” variable above.
* `$SlideTiltVal` = A variable that means nothing to Photonic3D. (yet)
* `$buildPlatformXPixels` = The count of pixels from left to right.
* `$buildPlatformYPixels` = The count of pixels from top to bottom.
* `pixelsPerMMX` = The number of pixels(from left to right) that are in a single MM as defined and calibrated with your light source on the printer controls page.
* `pixelsPerMMY` = The number of pixels(from top to bottom) that are in a single MM as defined and calibrated with your light source on the printer controls page.
* `hostProperties` = A variable that contains all of the settings that Photonic3D has been setup with from it's config.properties file.
* `job` = A variable(org.area515.resinprinter.job.PrintJob) that contains all information related to the print job that this gcode is being executed.
* `printer` = A variable(org.area515.resinprinter.printer.Printer) that contains all the information related to the printer and it's related configuration that this gcode is being executed.

When run from an imaging context(Base Platform Calculator, Image Manipulation Calculator and AffineTransform Calculator) you have further variables that you can use:
* `buildPlatformImage` = A variable that allows the user to make modifications directly to the build platform image with java.awt.image.BufferedImage.
* `buildPlatformGraphics` = A variable that allows the user to make modifications directly to the build platform graphics context using a java.awt.Graphics2D.
* `buildPlatformRaster` = A variable that allows the user to set individual pixels on the build platform using a java.awt.image.WritableRaster.
* `printImage` = A variable that allows the user to make modifications directly to the printable image itself with java.awt.image.BufferedImage.
* `printGraphics` = A variable that allows the user to make modifications directly to the printable graphics context using a java.awt.Graphics2D.
* `printRaster` = A variable that allows the user to set individual pixels using a java.awt.image.WritableRaster.
* `centerX` = $buildPlatformXPixels / 2
* `centerY` = $buildPlatformYPixels / 2

When run from an Image Manipulation Calculator, you have one extra variable to use:
* `affineTransform` = This transform is built based upon the return value of the Image Transformation Calculator. This means that it can only be available in the Image Manipulation Calculator

When a 2 dimensional file is printed, the Base Platform Calculator can use this variable:
* `totalPlatformSlices` = The total number of slices to use for the base platform.