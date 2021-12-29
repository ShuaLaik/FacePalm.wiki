# Schema

## `users` Table

| Column Name  | Data_Type  | Details  |   
|---|---|---|
|`id`| Integer  | Not Null, Unique, Primary Key|  
|`email`|String|Not Null, Unique, Indexed|   
|`password_digest`|String|Not Null|   
|`first Name`|String|Not Null, Indexed|   
|`last Name`|String|Not Null, Indexed|   
|`birthday`|Date|Not Null|   
|`profile_img_id`|Integer|Not Null|
|`session_Token`|String|Not Null, Unique, Indexed|   

- `id` is indexed, validates `uniqueness: true, presence: true`
- `email` is indexed, validates `uniqueness: true, presence true`
- `password_digest` validates `presence: true`
- `first Name` is indexed, validates `presence: true`
- `last Name` is indexed, validates `presence: true`
- `birthday` validates `presence: true`
- `profile_img_id` validates `presence: true`, is foreign key for `Images` table
- `session_token` is indexed, validates `presence: true, uniqueness: true`
- Has many `acquaintances` and `posts`

## `posts` Table

| Column Name  | Data_Type  | Details  
|---|---|---|
|`id`|Integer|Not Null, Unique, Primary Key| 
|`user_id`|Integer|Not Null, Indexed| 
|`body`|Text|Not Null|
|`timeStamps`|Time|Not Null|
- `id` is indexed, validates `uniqueness: true, presence: true`
- `user_id` is Indexed, validates `presence: true`, is foreign key for `Users` table
- `body` validates `presence: true`

## `images` Table
| Column Name  | Data_Type  | Details |
|---|---|---|
|`id`|Integer|Not Null, Unique, Primary Key|   
|`link`|String|Indexed, Not Null|
- `id` is indexed, validates `uniqueness: true, presence: true`
- `link` is indexed, validates `uniqueness: true, presence: true`

## `notifications` Table 
| Column Name | Data_Type | Details |
|---|---|---|
|`id`|Integer|Not Null, Unique|
|`type`|String|Not Null|
|`user_id`|Integer|Not Null|
|`link`|String|Not Null|
- `id` is indexed, validates `uniqueness: true, presence: true`
- `type` validates `presence: true`
- `user_id` validates `presence: true`
- `link` validates `presence: true`, 
- Belongs to one `user` through `user_id`



## `acquaintances` Table
| Column Name | Data_Type | Details |
|---|---|---|
|`id`|Integer|Not Null, Unique, Primary Key|
|`user_id`|Integer|Not Null|
|`aq_id`|Integer| Not Null|
- `id` is indexed, validates `uniqueness: true, presence: true`
- `user_id` validates `presence: true`, foreign key for primary `user`
- `aq_id` validates `presence: true`, foreign key for acquainted `user`


