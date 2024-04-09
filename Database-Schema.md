<img width='800' src='https://github.com/ummjhall/Astro/assets/131756569/3111d2ec-b7e6-4b50-a687-47f93393d480' />

Table users {  
  id int [pk]  
  first_name varchar  
  last_name varchar  
  username varchar [not null, unique]  
  email varchar [not null, unique]  
  password varchar [not null]  
}  

Table carts {  
  id int [pk]  
  user_id int [not null, unique]  
}  

Table wishlists {  
  id int [pk]  
  user_id int [not null]  
  name varchar [not null]  
}  

Table products {  
  id int [pk]  
  seller_id int [not null]  
  upc int  
  name varchar [not null]  
  category varchar [not null]  
  subcategory varchar [not null]  
  price int [not null]  
  condition varchar [not null]  
  description varchar [not null]  
  details text  
  stock int [not null]  
}  

Table product_images {  
  id int [pk]  
  product_id int [not null]  
  url varchar [not null]  
  thumbnail boolean [not null]  
}  

Table product_reviews {  
  id int [pk]  
  user_id int [not null]  
  product_upc int [not null]  
  rating int [not null]  
  review_text text [not null]  
}  

Table carts_items {  
  id int [pk]  
  cart_id int [not null]  
  product_id int [not null]  
  quantity int [not null]  
}  

Table wishlists_items {  
  id int [pk]  
  wishlist_id int [not null]  
  product_id int [not null]  
}  

Table seller_feedback {  
  id int [pk]  
  seller_id int [not null]  
  buyer_id int [not null]  
  product_id int [not null]  
  rating int [not null]  
  feedback_text text [not null]  
}  

Table order_histories {  
  id int [pk]  
  user_id int [not null, unique]  
  order_date date [not null]  
}  

Table order_histories_products {  
  id int [pk]  
  order_history_id int [not null]  
  product_id int [not null]  
  quantity int [not null]  
}  

Ref: "users"."id" - "carts"."user_id"  
Ref: "users"."id" - "wishlists"."user_id"  
Ref: "users"."id" - "order_histories"."user_id"  
Ref: "users"."id" < "seller_feedback"."seller_id"  
Ref: "users"."id" < "seller_feedback"."buyer_id"  
Ref: "users"."id" < "product_reviews"."user_id"  

Ref: "products"."id" < "product_images"."product_id"  
Ref: "products"."upc" < "product_reviews"."product_upc"  

Ref: "carts"."id" < "carts_items"."cart_id"  
Ref: "products"."id" < "carts_items"."product_id"  

Ref: "wishlists"."id" < "wishlists_items"."wishlist_id"  
Ref: "products"."id" < "wishlists_items"."product_id"  

Ref: "order_histories"."id" < "order_histories_products"."order_history_id"  
Ref: "products"."id" < "order_histories_products"."product_id"  