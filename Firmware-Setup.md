Application firmware and boot-loader is loaded to the board for Master Conference 2018 by default. The board is provisioned to Microchip AWS IoT and able to work with "Microchip Sensor Board" Alexa skill. 

Boot-loader allow user to upgrade the MCU firmware through USB port. Boot-loader mode is triggered by press and hold SW1 during power on. SAM-BA V2.18 PC GUI is used to load a firmware to the board through USB port If USB firmware upgrade is not needed, user can use Atmel-ICE Debugger to load firmware to the board directly without using SAM-BA V2.18

Folder [mcu-firmware/](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/tree/master/mcu-firmware) contain the source code of the MCU appication firmware. There are 2 project solution files:

**saml21g18b_sensor_board_demo_ECC.atsln** - This is the project used to perform ECC608 configurion for AWS provision
**saml21g18b_sensor_board_demo_JITR.atsln** - This is the project for the demo application. Board running this firmware connect to AWS IoT, publish and subscribe AWS Shadow Topics

If the board did not provision to AWS IoT or you want to provision the board to other AWS IOT account, you need to program  project saml21g18b_sensor_board_demo_ECC.atsln to the board first. Running some python scripts to generate private key and device certificate and store to ECC608 on the board. And then program saml21g18b_sensor_board_demo_JITR.atsln project to run the demo application. You can go to [AWS Provision Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/AWS-Provision-Setup) for more details.


> The starting address of Application firmware is 0x2000 in current project and the boot-loader is 0x0.
If user use Atmel ICE to program the firmware to the board wihtout using boot-loader, starting address is need to be set back to 0

> **Steps to set the starting address to 0:**
Open the solution project in Atmel Studio -> Right click the solution file and select "Properties" -> Select Toolchain -> Select "ARM/GNU Linker" -> Select Miscellaneous --> Remove "-Wl,--section-start=.text=0x2000," in the Linker Flags
