# Introduction

This package contains all the files (firmware code, python scripts, java pc gui) for the WINC1500 Secure Wi-Fi Board

In this application, WINC1500 Secure Wi-Fi Board connect to AWS IoT, update the sensor, LED and button status to AWS IoT Shadow. The board is working with Alexa custom skill. User can speak to Echo dot to control the LED, GPIO of board and get the LED, buttons and sensor data.

![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/blob/master/doc/wiki-images/014-demo-application-pic.png)

Application firmware and boot-loader is loaded to the board for Master Conference 2018 by default. The board is provisioned to Microchip AWS IoT account and able to work with "Microchip Sensor Board" Alexa skill.\
If you want to customize the firmware to connect the board to your AWS account, or work with your Alexa skill,  you need to go through below steps.

# Getting Started

1. [Hardware Overview](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Hardware-Overview)
1. [Firmware Overview](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Firmware-Overview)
1. [Software Installation](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Software-Installation)
1. [AWS Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/AWS-Setup)
   1. [AWS IoT](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/AWS-IoT)
   1. [Amazon Cogito](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Amazon-Cognito)
   1. [Amazon Dynamodb](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Amazon-Dynamodb)
   1. [Amazon Lambda](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Amazon-Lambda)
1. [Alexa Skill Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Alexa-Skill-Setup)
1. [AWS Provision Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/AWS-Provision-Setup)
1. [Java PC GUI Setup](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Java-PC-GUI-Setup)
1. [Run Demo](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Run-Demo)