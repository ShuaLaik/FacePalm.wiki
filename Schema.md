# Schema

## `Users` Table

| Column Name  | Data_Type  | Details  |   
|---|---|---|
|`id`| Integer  | Not Null, Unique, Primary Key|  
|`email`|String|Not Null, Unique, Indexed|   
|`password_digest`|String|Not Null|   
|`First Name`|String|Not Null, Indexed|   
|`Last Name`|String|Not Null, Indexed|   
|`Birthday`|Date|Not Null|   
|`Profile_img_id`|String|Not Null|
|`Session_Token`|String|Not Null, Unique, Indexed|   

- `Id` is indexed, validates `uniqueness: true, presence: true`
- `Email` is indexed, validates `uniqueness: true, presence true`
- `Password_digest` validates `presence: true`
- `First Name` is indexed, validates `presence: true`
- `Last Name` is indexed, validates `presence: true`
- `Birthday` validates `presence: true`
- `Profile_img_id` validates `presence: true`, is foreign key for `Images` table
- `Session_token` is indexed, validates `presence: true, uniqueness: true`
- Has many `Acquaintances` and `Posts`

## `Posts` Table

| Column Name  | Data_Type  | Details  
|---|---|---|
|`Id`|Integer|Not Null, Unique, Primary Key| 
|`User_id`|Integer|Not Null, Indexed| 
|`Body`|Text|Not Null|
|`TimeStamps`|Time|Not Null|
- `Id` is indexed, validates `uniqueness: true, presence: true`
- `User_id` is Indexed, validates `presence: true`, is foreign key for `Users` table
- `Body` validates `presence: true`

## `Images` Table
| Column Name  | Data_Type  | Details |
|---|---|---|
|`Id`|Integer|Not Null, Unique, Primary Key|   
|`Link`|String|Indexed, Not Null|
- `Id` is indexed, validates `uniqueness: true, presence: true`
- `Link` is indexed, validates `uniqueness: true, presence: true`

## `Notifications` Table 
| Column Name | Data_Type | Details |
|---|---|---|
|`Id`|Integer|Not Null, Unique|
|`Type`|String|Not Null|
|`User_id`|Integer|Not Null|
|`Link`|String|Not Null|
- `Id` is indexed, validates `uniqueness: true, presence: true`
- `Type` validates `presence: true`
- `User_id` validates `presence: true`
- `Link` validates `presence: true`, 
- Belongs to one `User` through `User_id`



## `Acquaintances` Table
| Column Name | Data_Type | Details |
|---|---|---|
|`Id`|Integer|Not Null, Unique, Primary Key|
|`User_id`|Integer|Not Null|
|`Aq_id`|Integer| Not Null|
- `Id` is indexed, validates `uniqueness: true, presence: true`
- `User_id` validates `presence: true`, foreign key for primary `User`
- `Aq_id` validates `presence: true`, foreign key for Acquaintanced `User`


