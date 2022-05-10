# Version 1
![image](https://user-images.githubusercontent.com/89019689/167616325-6bea70a2-8647-41b3-a3a5-667904d1587a.png)
## User table
* UserID - auto generated unique ID for all users
* email - Email user used to sign up with
* Password - Encrypted Password stored in DB
* PasswordSalt - Salt used to encrypt Password

## Organisation table
* UserID - ID used to link Organisation info to User info
* OrgName - Name of the Organisation
* NGONum - NGO number for certified NGO's
* Description - Description of Organisation

## Rating table
* OrgID - UserID of Org that is receiving a rating
* ClientID - UserID of Client giving the rating
* Rating - Numeric rating
* Comment - Comment left by Client about Organisation in review