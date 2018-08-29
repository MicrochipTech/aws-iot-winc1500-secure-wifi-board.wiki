The hardware platform of this project is the WINC1500 Secure Wi-Fi Board. User can get this board in Master Conference 2018 or from Microchip FAE.

The WINC1500 Secure Wi-Fi Board is controlled by an SAML21G18B host MCU. It is equipped with a WINC15x0 IEEE 802.11 b/g/n network controller, an ATECC608A CryptoAuthentication™ device, an MCP73833 Li-Ion/Li-Po charge management controller, a MIC5317 High PSRR LDO, BME280 environment sensor, VEML6030 light sensor and BHI160 motion sensor.

**Top Side**

![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board-included-source-files/blob/master/doc/wiki-images/001-board-top-side.png)

**Bottom Side**

![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board-included-source-files/blob/master/doc/wiki-images/002-board-bottom-side.png)

* 	Host MCU: ATSAML21G18B (ultra low power microcontroller, 40KB RAM, 256KB program memory) 
* 	WiFi network controller: ATWINC1510 module 
* 	Power: Rechargeable 2000mAh Lithium Battery 
* 	Crypto IC: ECC608 
* 	User Interface: 3 Buttons, 1 RGB LED 
* 	Program/ Debug Interface: SWD or USB port
* 	Sensor 
* 	Motion Sensor (BHI160) 
    * 	Accelerometer 
    * 	Gyro 
* 	Light Sensor (VEML6030) 
* 	Environment Sensor(BME280) 
    * 	Temperature 
    * 	Humidity 
    * 	Pressure 

**Power supply** \
The board can be powered up by USB power or TR14500 lithium (3.7V) battery.\
Jumper J6 is used to select the power source.\

Short the jumper in red circle below for USB power\
![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board-included-source-files/blob/master/doc/wiki-images/037-power-supply-pic-1.png)

Short the jumper in blue circle below for lithium battery source. Lithium battery can be charged up by USB power. LD1 show the charging status.\
![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board-included-source-files/blob/master/doc/wiki-images/038-power-supply-pic-2.png)  ![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board-included-source-files/blob/master/doc/wiki-images/039-charging-led-color-table.png) 

**CAUTION: Overcharging is not recommended as the package does not include the rechargeable battery and the board does not undergo the overcharging test.**