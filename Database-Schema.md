# Database Schema
## Users
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| firstName | string | Not Null, 30 chars or less |
| lastName | string | Not Null, 30 chars or less |
| email | string | Not Null, Unique, 50 chars or less |
| hashedPassword | string.binary | Not Null |
| city | string | Not Null, 30 chars or less |
| chef_id | integer | Foreign Key |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |
### Model Associations:
* Unique index on `[email]`
* Users `one-to-many` `Reservations` association.
* Users `one-to-many` `Favorites` association.
* Users `one-to-many` `Reviews` association.
* Users `one-to-one` `Chefs` association.

***
## Chefs
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| food_type_id | integer | Foreign Key, Not Null |
| price | integer | Not Null |
| bio | text | Nullable |
| profile_image | String |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |
### Model Associations:
* Chefs `many-to-one` `Food_Types` association.
* Chefs `one-to-one` `Users` association.
***
## Food_Types
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| name | string | Not Null |
| image | string | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |
### Model Associations:
* Food_Types `one-to-many` Chefs association.
***

## Reservations
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| postId | integer | Foreign Key, Nullable |
| commentId | integer | Foreign Key, Nullable |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |
### Model Associations:
* `userId` references `Users` table.
* `postId` references `Posts` table.
* `commentId` references `Comments` table.
* Migration `belongsTo` `Users` association.
* Migration `belongsTo` `Posts` association. 
* Migration `belongsTo` `Comments` association.  
***

## Favorites
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| postId | integer | Foreign Key, Nullable |
| commentId | integer | Foreign Key, Nullable |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |
### Model Associations:
* `userId` references `Users` table.
* `postId` references `Posts` table.
* `commentId` references `Comments` table.
* Migration `belongsTo` `Users` association.
* Migration `belongsTo` `Posts` association. 
* Migration `belongsTo` `Comments` association.  
***

## Reviews
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| postId | integer | Foreign Key, Nullable |
| commentId | integer | Foreign Key, Nullable |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |
### Model Associations:
* `userId` references `Users` table.
* `postId` references `Posts` table.
* `commentId` references `Comments` table.
* Migration `belongsTo` `Users` association.
* Migration `belongsTo` `Posts` association. 
* Migration `belongsTo` `Comments` association.  
***

## Diagram Visual
![Schema](https://i.postimg.cc/76Sm24VX/Screen-Shot-2021-03-19-at-9-49-50-AM.png)


### Relationships
* Key: > many-to-one; < one-to-many; - one-to-one
 
"users"."id" < "reviews"."user_id"
"users"."id" < "reviews"."chef_id"
"users"."id" < "reservations"."user_id"
"users"."id" < "reservations"."chef_id"
"users"."chef_id" - "chefs"."id"
"users"."id" < "favorites"."user_id"
"food_types"."id" < "chefs"."food_type_id"
"users"."id" < "favorites"."chef_id"