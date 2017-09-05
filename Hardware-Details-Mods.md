# BOM

1. STM32 blue-pill board
2. 0.96" 128x64 OLED, based on the SSD1306 chipset, which uses the chipset's internal DC-DC converter (code changes are required if you see an inductor on it)
3. TruePosition GPSDO
4. 0603-sized resistors: (1) 1.5kΩ resistor, and (2) between 1.5kΩ and 2.5kΩ  (I'm using 2.2kΩ)
5. Power sources
   1. 12Vdc for the TruePosition board (>= 1A, 2A suggested)
   2. 3.3Vdc for the controller

# Modifications to blue-pill board

On the Blue-pill board, remove the existing USB pull-up, and replace it with a resistor between A15 and D+:

[[images/usb-pu_mod.jpg]]

Also, cut the 5V track between the USB connector and the tee that goes to Vreg and the 5Vpin, so that the USB Vbus is isolated, and add a wire between B12 and VBUS (used to detect if the USB port is connected):

[[images/us-vbus.jpg]]

# Display Modifications

For the I<sup>2</sup>C display, replace the pull-ups (likely 10kΩ) with between 1.5kΩ and 2.5kΩ:

[[images/oled_mod.jpg]]

# Connections

The

Power the board with either 3.3V using a V33 pin, or 4V-5.2V using a 5V pin.