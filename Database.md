# Version 1
![image](https://user-images.githubusercontent.com/89019689/167650292-d9c9bc47-46ca-4570-b0b1-a301f358b295.png)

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

# Version 2
![image](https://user-images.githubusercontent.com/89019689/167649195-03f62138-99f5-44a2-b795-63635ba9e2dd.png)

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
* Adress ID - ID of Address stored in Address table

## Rating table
* OrgID - UserID of Org that is receiving a rating
* ClientID - UserID of Client giving the rating
* Rating - Numeric rating
* Comment - Comment left by Client about Organisation in review

## Address table
* AddressID - ID of Address for link to Organisation
* Address - Address Line 1 of Address
* Address2 - Address Line 2 of Address
* City - City of Address
* Province - Province of Address

# Version 3
![image](https://user-images.githubusercontent.com/89019689/169984567-09d91905-7f3b-45dc-9cf1-e2d1cc662151.png)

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
* AdressLink - Link to Address as given by Google Map API

## Rating table
* OrgID - UserID of Org that is receiving a rating
* ClientID - UserID of Client giving the rating
* Rating - Numeric rating
* Comment - Comment left by Client about Organisation in review

## Item table
* ItemID - UniqueID for items
* ItemName - Name of Item
* Description - Short Description of Item

## HasItem table
* OrgID - UserID of Org that is receiving a rating
* ItemID - ID of Item
* Quantity - Amount of Item currently in the Organisation's inventory