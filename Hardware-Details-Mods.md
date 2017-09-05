# Modifications to blue-pill board

On the Blue-pill board, remove the existing USB pull-up, and replace it with a resistor between A15 and D+:

[[images/usb-pu_mod.jpg]]

Also, cut the 5V track between the USB connector and the tee that goes to Vreg and the 5Vpin, so that the USB Vbus is isolated, and add a wire between B12 and VBUS (used to detect if the USB port is connected):

[[images/us-vbus.jpg]]

For the I<sup>2</sup>C display, replace the pull-ups (likely 10kΩ) with between 1.5kΩ and 2.5kΩ:

# Display Modifications
[[images/oled_mod.jpg]]