![Astro Schema 24 04 07](https://github.com/ummjhall/Astro/assets/131756569/8bcedfb5-e720-4d2f-928e-a1c1f8861d1b)

Table users {  
  id int [pk]  
  first_name varchar  
  last_name varchar  
  username varchar [not null, unique]  
  email varchar [not null, unique]  
  password varchar [not null]  
  rating int  
  num_ratings int [not null]  
  items_sold int [not null]  
}  

Table seller_feedback {  
  id int [pk]  
  seller_id int [not null]  
  buyer_id int [not null]  
  product_id int [not null]  
  rating int [not null]  
  feedback_text text [not null]  
}  

Table carts {  
  id int [pk]  
  user_id int [not null]  
  product_id int [not null]  
}  

Table wishlists {  
  id int [pk]  
  user_id int [not null]  
  product_id int [not null]  
}  

Table products {  
  id int [pk]  
  product_name varchar [not null]  
  price int [not null]  
  description text [not null]  
  quantity int [not null]  
  condition varchar [not null]  
  details text  
}  

Table product_images {  
  id int [pk]  
  product_id int [not null]  
  url varchar [not null]  
  main boolean [not null]  
}  

Table product_reviews {  
  id int [pk]  
  user_id int [not null]  
  product_id int [not null]  
  rating int [not null]  
  review_text text [not null]  
}  

Ref: "users"."id" < "seller_feedback"."seller_id"  
Ref: "users"."id" < "seller_feedback"."buyer_id"  
Ref: "carts"."user_id" < "users"."id"  
Ref: "carts"."product_id" < "products"."id"  
Ref: "wishlists"."user_id" < "users"."id"  
Ref: "wishlists"."product_id" < "products"."id"  
Ref: "products"."id" < "product_images"."product_id"  
Ref: "products"."id" < "product_reviews"."product_id"  
Ref: "users"."id" < "product_reviews"."user_id"  