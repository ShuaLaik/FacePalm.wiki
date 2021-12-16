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
- `Profile_img_id` validates `presence: true`
- `Session_token` is indexed, validates `presence: true, uniqueness: true`

## `Posts` Table

| Column Name  | Data_Type  | Details  
|---|---|---|
|`Id`|Integer|Not Null, Unique, Primary Key| 
|`User_id`|Integer|Not Null, Indexed| 
|`Body`|Text|Not Null|
|`TimeStamps`|Time|Not Null|
- `Id` is indexed, validates `uniqueness: true, presence: true`
- `User_id` is Indexed, validates `presence: true`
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
- `User_id` validates `presence: true`, belongs to one `User`
- `Link` validates `presence: true`, belongs to a uswe 



## `Acquaintances` Table

