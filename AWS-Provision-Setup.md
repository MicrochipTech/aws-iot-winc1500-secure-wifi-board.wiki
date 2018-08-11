The board need to be register to AWS IoT. To do this, AWS Provisioning steps need to be perform. Device certificate and private key are generated and stored in the ECC608 on the board. CA certification is registered to AWS IoT

Steps

A) Run Python script "_CreateCertsAndRegister2AWS.py"

IMPORTANT: Make sure you provide your account profile fro "AWS CLI" to configure your AWS IoT account

1)  You create a certCA (rootCA.crt) with its private key (root-ca.key,  if this one already exist,  it will reuse it)

2)  You then create a signing certificate (signer-ca.csr)and its private key (signer-ca.key, if this one already exist,  it will reuse it)

3)  The root-ca  will then sign the signer-ca.csr and create signer-ca.crt

4)  This signer-ca.crt is then uploaded to your AWS IoT account
B) Program the ECC.bin code

C) Python script "_Commission_WiFi_ECC_2AWS.py"

1)  Script commission the ECC508 with SSID and PASSWORD for the WiFi connection.

2)  Script request the ECC508 to generate a signing certificate (with its private key remaining private in the ECC)

3)  The script receives the CSR and signs it with the signer-ca private key signer-ca.key

4)  Script sends it back to the ECC508 that stores it.
D) Program the JITR.bin project

E) If commissionong OTHER Sensor Board, just run B,C,D again. No need to creaet a new CERT