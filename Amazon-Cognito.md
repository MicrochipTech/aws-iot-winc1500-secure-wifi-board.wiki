Amazon Cogito is used to provide user identity feature. User can use a java pc gui to sign-up, sign-in the account and control their boards.

Below is the Step to set up Amazon Cognito:
1) Go to Amazon Cognito Console in AWS cloud
	https://console.aws.amazon.com/cognito/ 
2) Click on "Manage your User Pools" to open Your User Pools browser.
3) Create User Pool
4) Create App Client "WiFISecureBoardForJavaApp" in the User Pool just created
5) Ensure un-tick Generate client secret when create App Client
6) In App Client setting of "WiFISecureBoardForJavaApp", tick Cognito User Pool, Input "http://microchip.com" in Callback URL. Also tick Authorization code grant, phone, email, openid
7) Create Another App Client "WiFISecureBoardForAlexa" in the User Pool just created
8) Ensure tick Generate client secret when create App Client
9) In App Client setting of "WiFISecureBoardForAlexa", tick Cognito User Pool. Also tick Authorization code grant, phone, email, openid, aws.cognito.signin.user.admin, profile
10) Fill in Callback URL with the Re-direct URL that find in the Alexa Skill setting.
11)Create Identity Pool
12) In Authentication providers of the Identity pool setting, select Cognito, and fill in the user pool ID and the App client ID (WiFISecureBoardForJavaApp)
12) When you creat the identity pool, Cognito will setup two roles in Identity and Access Management (IAM). These will be named something similar to: Cognito_<<PoolName>>Auth_Role and Cognito_<<PoolName>>Unauth_Role. You can view them by pressing the View Details button on the console. Now press the Allow button to create the roles.

we will attach a policy to the unauthenticated role to setup permissions to access the required AWS IoT APIs. This is done by first creating the IAM Policy shown below in the IAM Console and then attaching it to the unauthenticated role. In the IAM console, Search for the pool name that you created and click on the link for the unauth role. Click on the "Add inline policy" button and add the following policy using the JSON tab. Click on "Review Policy", give the policy a descriptive name and then click on "Create Policy". This policy allows the sample app to create a new certificate (including private key) and attach a policy to the certificate.

	```
   	{
  		"Version": "2012-10-17",
  		"Statement": [
    		{
      			"Effect": "Allow",
      			"Action": [
        			"iot:AttachPrincipalPolicy",
        			"iot:CreateKeysAndCertificate"
      			],
      			"Resource": [
        			"*"
      			]
    		}
  		]
	}
        ```