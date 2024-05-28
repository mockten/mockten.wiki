# DB Name: product_info
## Collection: products

```
{"product_id": "string",
  "product_name": "string",
  "seller_name": "string",
  "stocks": int,
  "category": [int, int, ],
  "rank": int,
  "main_image": "string",
  "image_path": ["string", "string", ... ],
  "summary": "string",
  "price": int,
  "regist_day": timestamp,
  "last_update": timestamp}
}
```
## Collection: products_detail
```
{"product_id": "string",
  "detail": "string",
  "reputation": [{
    "star": int, // maximum five.
    "comment": "string"
  }]
}
```
## Collection: cart_list
```
{"user_id": "string",
 "items": [{
   "product_id": "string",
   "product_name": "string",
   "seller_name": "string",
   "stocks": int,
   "main_image": "string",
   "summary": "string",
   "price": int,
  }]
}

```
## Collection: favorite_list
```
{"user_id": "string",
 "items": [{
   "product_id": "string",
   "product_name": "string",
   "seller_name": "string",
   "stocks": int,
   "main_image": "string",
   "summary": "string",
   "price": int,
  }]
}

```

