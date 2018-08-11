The hardware platform of this project is the WINC1500 Secure Wi-Fi Board. User can get this board in Master Conference 2018 or from Microchip FAE. Application firmware and boot-loader is already loaded to the board by default.

**Top Side**

![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/blob/master/doc/wiki-images/001-board-top-side.png)

**Bottom Side**

![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/blob/master/doc/wiki-images/002-board-bottom-side.png)

The bootloader allow user to upgrade the MCU firmware through USB port. Boot-loader mode is triggered by press and hold SW1 during power on. SAM-BA V2.18 PC GUI is used to load a firmware to the board through USB port
If USB firmware upgrade is not needed, user can use Atmel-ICE Debugger to load firmware to the board directly without using SAM-BA V2.18