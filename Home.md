# Introduction

This package contains all the files (firmware code, python scripts, java pc gui) for the WINC1500 Secure Wi-Fi Board

The WINC1500 Secure Wi-Fi Board is controlled by an SAML21G18B host MCU. It is equipped with a WINC15x0 IEEE 802.11 b/g/n network controller, an ATECC608A CryptoAuthentication™ device, an MCP73833 Li-Ion/Li-Po charge management controller, a MIC5317 High PSRR LDO, BME280 environment sensor, VEML6030 light sensor and BHI160 motion sensor.

This firmware of Secure Wi-Fi Board connect to AWS IoT, update the sensor, LED and button status to AWS IoT Shadow. The board is working with Alexa custom skill. User can speak to Echo dot to control the LED, GPIO of board and get the LED, buttons and sensor data.

Application firmware and boot-loader is loaded to the board for Master Conference 2018 by default. The board is provisioned to Microchip AWS IoT account and able to work with "Microchip Sensor Board" Alexa skill.\
If you want to customize the firmware to connect the board to your AWS account, or work with your Alexa skill,  you need to go through below steps.

# Getting Started

1. [Hardware Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Hardware-Setup)
1. [Firmware Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Firmware-Setup)
1. [Software Installation](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Software-Installation)
1. [AWS Provision Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/AWS-Provision-Setup)
1. [AWS Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/AWS-Setup)
   1. [AWS IoT](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/AWS-IoT)
   1. [Amazon Cogito](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Amazon-Cognito)
   1. [Amazon Dynamodb](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Amazon-Dynamodb)
   1. [Amazon Lambda](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Amazon-Lambda)
1. [Alexa Skill Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Alexa-Skill-Setup)