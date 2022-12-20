Ink Detection:
Photonic 3D comes with two ink Detection mechanisms:
> [visual](https://web.archive.org/web/20210917221542/https://wiki.photonic3d.com/doku.php?id=visual)
To determine if the Visual ink detector is a viable solution for you, you'll need to setup a command line controlled camera that can send pictures to sysout. Here are the specific steps:

* Setup the imagingCommand in your configuration file: config.properties. (If you are using a Raspberry Pi camera, this step is already complete.)
Draw a perfect circle on the side of your transparent ink vat. The circle should be placed in such a way that both the high and low ink levels intersect your circle as horizontal secant lines.
* Fill your vat with water at a variety of levels and perform several tests with the test button on the printer setup page:
The algorithm has been calibrated to have the accuracy of about +-7% of the actual ink level. To learn more about how this percentage was calculated take a look at our test suite [https://github.com/area515/Creation-Workshop-Host/blob/ab87098dc3bc675400e3f51e8d08a6a663a26c8b/host/src/test/java/org/area515/resinprinter/inkdetection/visual/TestVisualPrintMaterialDetector.java](https://web.archive.org/web/20210917221738/https://github.com/area515/Creation-Workshop-Host/blob/ab87098dc3bc675400e3f51e8d08a6a663a26c8b/host/src/test/java/org/area515/resinprinter/inkdetection/visual/TestVisualPrintMaterialDetector.java)

> [Linux GPIO](https://web.archive.org/web/20210917221542/https://wiki.photonic3d.com/doku.php?id=gpio)
This ink detector watches the configured Raspberry Pi GPIO (default is pin 0) to determine if it falls to the desired state(default is pin LOW). When the digital GPIO pin goes to the desired state, the print job is paused with the low ink level warning.

It is possible to setup a different Pin to watch by doing this:

"InkConfig":[{
   ...
   "PrintMaterialDetector":"org.area515.resinprinter.inkdetection.gpio.GpioDigitalPinInkDetector",
   "PrintMaterialDetectorSettings":{"Pin":13, "PinLowIsLowInk":true}     
}]
`PinLowIsLowInk:true` → When the pin is low the low ink level is triggered. `PinLowIsLowInk:false` → When the pin is high the low ink level is triggered.

You'll find this InkConfig in the slicing configuration of your choice. Slicing configurations are found here: [https://wiki.photonic3d.com/doku.php?id=default_file_locations](https://web.archive.org/web/20210917214840/https://wiki.photonic3d.com/doku.php?id=default_file_locations)

