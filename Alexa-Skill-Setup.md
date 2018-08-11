As this project can support Alexa, user need to create Alexa custom skill in https://developer.amazon.com
We have a class in Master Conference 2018 which talk about the way to creat Alexa custom skill step by step. User can get the information of that class to have more idea on how to create the Alexa custom skill.

Folder alexa-skill/ contain the customer skill json file for this project

Below is the account linking of the skill setting:\
**Authorization URI:** https://<Domain_Name_Of_Cognito_User_Pool>/login\
**Access Token URI:** https://<Domain_Name_Of_Cognito_User_Pool>/token\
**Client ID:** <User_Pool_Client_App_ID>\
**Client Secret:** <User_Pool_Client_App_Secret>\
**Client Authentication Scheme:**  HTTP Basic\
**Scope:** profile