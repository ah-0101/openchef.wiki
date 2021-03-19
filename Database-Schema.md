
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