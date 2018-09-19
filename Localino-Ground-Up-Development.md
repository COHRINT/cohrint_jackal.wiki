# Localino Ground Up Development
Localino upbringing is rather tedious, but the overview is the following:
1) Connect the IRQ pin
2) Flash the USB bootloader
3) Set up the DW1000 arduino driver
4) Flash the localino with our firmware

## Connecting the IRQ Pin
If we reference the following images. We see that PIN 22 is only connected to GND. This is problematic b/c we would like to utilize its signal to indicate that a transmission has been sent or received in our firmware.
[[/images/LocalinoGND.png]]
See the following image for the connection we need to make. Solder an external connection as such. This connects our IRQ pin to a pin on the STM32 that our firmware looks for.
[[/images/LocalinoConnectIRQ.png]]

## Flash the USB Bootloader
We cannot by default use the microUSB port on the localino board to flash firmware for the STM32F103C. We are looking for the DFU bootloader. Follow this [guide](https://coytbarringer.com/programming-stm32f103-blue-pill-using-usb-bootloader-platformio/). Specifically Step 3 with OPTION 2. Use generic_boot20_pb0.bin in roger's library. You'll need to solder
Talk about flashing the localinos with localino/localino.ino