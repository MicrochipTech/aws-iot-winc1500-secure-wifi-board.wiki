As this project can support Alexa, user need to create Alexa custom skill in https://developer.amazon.com\
We have a class (22081 IoT3) in Masters Conference 2018 which talk about the way to create Alexa custom skill step by step. User can get the information of that class to have more idea on how to create the Alexa custom skill.

1. To create Alexa Skill, you need to go to Amazon developer website https://developer.amazon.com/home.html\
Custom Skill need to be create.\
Input the Skill Invocation Name.

1. Folder alexa-skill/ contain the customer skill json file for this project.\
Copy and paste the code in this json file to JSON Editor, Click "Save Model"
![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/blob/master/doc/wiki-images/007-alexa-skill-conf-1.png)

1. Select Endpoint. Fill in AWS Lambda ARN to EndPoint Default Region. The Lambda ARN can be found from the AWS Lambda function setting page\
![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/blob/master/doc/wiki-images/008-alexa-skill-conf-2.png)


1. Select "Account Linking", enable the account linking like below:
![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/blob/master/doc/wiki-images/010-alexa-skill-conf-4.png)
The skill need to be linked to the Cognito user pool app client "WiFISecureBoardForAlexa" [[Reference]](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/wiki/Amazon-Cognito) \
Below is the account linking information of the skill setting:\
**Authorization URI:** https://<Domain_Name_Of_Cognito_User_Pool>/login\
**Access Token URI:** https://<Domain_Name_Of_Cognito_User_Pool>/token\
**Client ID:** <User_Pool_App_Client_ID>\
**Client Secret:** <User_Pool_App_Client_Secret>\
**Client Authentication Scheme:**  HTTP Basic\
**Scope:** profile

1. Redirect URLs are showed in the "Account Linking" page. These URLs are need to be filled in to the "Callback URLs" of the Cognito user pool app client "WiFISecureBoardForAlexa"
![](https://github.com/MicrochipTech/aws-iot-winc1500-secure-wifi-board/blob/master/doc/wiki-images/009-alexa-skill-conf-3.png)
