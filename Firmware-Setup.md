Application firmware and boot-loader is loaded to the board by default.
Boot-loader allow user to upgrade the MCU firmware through USB port. Boot-loader mode is triggered by press and hold SW1 during power on. SAM-BA V2.18 PC GUI is used to load a firmware to the board through USB port If USB firmware upgrade is not needed, user can use Atmel-ICE Debugger to load firmware to the board directly without using SAM-BA V2.18

Folder mcu-firmware/ contain the source code of the MCU appication firmware. There are 2 project solution files:

**saml21g18b_sensor_board_demo_ECC.atsln ** - This is the project used to perform ECC608 configurion for AWS provision
**saml21g18b_sensor_board_demo_JITR.atsln **- This is the project for the demo application. Board running this firmware connect to AWS IoT, publish and subscribe AWS Shadow Topics

To make the firmware working with the bootloader, starting address is set as 0x2000 in current project. If user use Atmel ICE to program the firmware to the board wihtout using bootloader, starting address is need to set back to 0

**Steps to set the starting address to 0**

Open the solution project in Atmel Studio -> Right click the solution file and select "Properties" -> Select Toolchain -> Select "ARM/GNU Linker" -> Select Miscellaneous --> Remove "-Wl,--section-start=.text=0x2000," in the Linker Flags
