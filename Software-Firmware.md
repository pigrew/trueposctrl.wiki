# Required installs

* [System workbench for stm32](http://www.openstm32.org/Downloading+the+System+Workbench+for+STM32+installer)
* [STM32CubeMX](http://www.st.com/en/development-tools/stm32cubemx.html)
* [ST-Link V2 firmware updater](http://www.st.com/en/development-tools/stsw-link007.html)

# Rough guide

1. Install the above software.
2. Update your ST-link's firmware
3. Connect your ST-link to the stm32 board. Don't connect multiple power supplies to the board. I usually connect the reset pin, too.
4. Open system workbench, compile the software.
5. Run it in debug mode to flash the MCU.
   * You have to set BOOT0 and BOOT1 to 0/LOW on the board for it to run properly.
   * If you have weird firmware on your board that disables JTAG, you may have to set BOOT0 to 1/HIGH, to get it to flash. But, then you'll have to let it back to low.
   * You may need to change the debug configuration to reset using software.