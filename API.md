# 1-1. Search Item
GET /api/search
<details> 

### Query
	•q (optional): Keyword（for MeiliSearch）
	•category (optional): Category ID (category.category_id)
	•minPrice / maxPrice (optional)
	•page (default: 1)
	•pageSize (default: 20)

### Response
```
{
  "items": [
    {
      "productId": "p-123",
      "productName": "Toy Car",
      "sellerName": "Alice Shop",
      "price": 1200,
      "currency": "JPY", # No need Will remove
      "categoryId": "001",
      "categoryName": "Toy",
      "productCondition": "new",
      "inStock": true,
      "stocks": 5,
      "thumbnailUrl": "https://cdn.example.com/p-123.jpg" # No need Will remove
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 123
}
```

</details> 

# 2-1. Get Item Detail
GET /api/item/detail/{productId}
<details> 

### Response
```
{
  "productId": "p-123",
  "productName": "Toy Car",
  "sellerName": "Alice Shop",
  "price": 1200,
  "currency": "JPY", # No need Will remove
  "categoryId": "001", # maybe no need. will you need to jump from item pages to category?
  "categoryName": "Toy",
  "productCondition": "new",
  "inStock": true,
  "stocks": 5,
  "thumbnailUrl": "https://cdn.example.com/p-123.jpg", # No need Will remove
  "summary": "Small red toy car",
  "geo": {
    "geoId": "g-001",
    "countryCode": "JP",
    "postalCode": "1500001",
    "prefecture": "Tokyo",
    "city": "Shibuya",
    "town": "Jingumae",
    "buildingName": "Some Bldg",
    "roomNumber": "101",
    "latitude": 35.1234567,
    "longitude": 139.1234567
  },
  "registDay": "2025-06-24T10:00:00Z",
  "lastUpdate": "2025-06-25T12:34:56Z"
}
```

</details> 

# 2-2. Get Category

# 2-3. Get review
GET /api/v1/{product_id}/review
<details> 

### Response
```
{"productId": "",
"avg_review": 4.8,
[
  {
    "rating": 4,
    "comment": "This is so good!",
    "registDay": "2025-06-24T10:00:00Z",
    "lastUpdate": "2025-06-25T12:34:56Z"
  }
]
```

</details> 

# 2-4. Write review
POST /api/v1/{product_id}/review
<details> 

### Response
```
{
  "productId": "p-123",
  "review": 4,
  "comment": "hogehoge"
  "registDay": "2025-06-24T10:00:00Z",
  "lastUpdate": "2025-06-25T12:34:56Z"
}
```
</details> 

# 2-1. Get My Cart List
GET /api/v1/cart
<details> 

### Response 200
```
{
  "updatedAt": "2025-06-24T22:00:00Z",
  "items": [
    {
      "productId": "p-123",
      "quantity": 2,
      "addedAt": "2025-06-24T21:30:00Z",
      "product": {
        "productId": "p-123",
        "productName": "Toy Car",
        "sellerName": "Alice Shop",
        "price": 1200,
        "currency": "JPY", # No need Will remove
        "categoryId": "001",
        "categoryName": "Toy",
        "productCondition": "new",
        "inStock": true,
        "stocks": 5,
        "thumbnailUrl": "https://cdn.example.com/p-123.jpg" # No need Will remove
      }
    }
  ],
  "subtotalAmount": 2400,
  "shippingAmount": 800,
  "totalAmount": 3200,
  "currency": "JPY" # No need Will remove
}
``` 

</details> 

# 2-2. Add to Cart
POST /api/v1/cart/items
<details> 

### Request
```
{
  "productId": "p-123",
  "quantity": 1
}
```

### Response
200

</details> 


# 2-3. Change Quantity
PATCH /api/v1/cart/items/{productId}
<details> 

### Request
```
{
  "quantity": 3
}
```

### Response
204

</details> 

# 2-4. Delete cart
DELETE /api/v1/cart/items/{productId}
<details> 

### Request
None

### Response
204

</details> 


# 3-1. Get my favorite
GET /api/v1/wishlist
<details> 

### Request 
none

### Response
```
{
  "items": [
    {
      "productId": "p-123",
      "product": {
        "productId": "p-123",
        "productName": "Toy Car",
        "sellerName": "Alice Shop",
        "price": 1200,
        "currency": "JPY", # No need Will remove
        "categoryId": "001",
        "categoryName": "Toy",
        "productCondition": "new",
        "inStock": true,
        "stocks": 5,
        "thumbnailUrl": "https://cdn.example.com/p-123.jpg" # No need Will remove
      }
    }
  ]
}
```

</details> 

# 3-2. Add favorite
POST /api/v1/wishlist
<details> 

### Request
```
{
  "productId": "p-123"
}
```

### Response
```
{
  "productId": "p-123",
  "favorited": true
}
```

</details> 

# 3-3. Delete fav
DELETE /api/v1/wishlist/{productId}
<details> 

### Response
204

</details> 

# 4-1. Create order
POST /api/v1/orders
<details> 

### Request
```
{
  "shippingAddress": {
    "countryCode": "JP",
    "postalCode": "1500001",
    "prefecture": "Tokyo",
    "city": "Shibuya",
    "town": "Jingumae",
    "buildingName": "Some Bldg",
    "roomNumber": "101"
  },
  "paymentMethodId": "pm-123"
}
```

### Response
```
{
  "orderId": "ord-001",
  "status": "created",
  "subtotalAmount": 2400,
  "shippingAmount": 800,
  "totalAmount": 3200,
  "currency": "JPY", # No need Will remove
  "quantity": 2,
  "createdAt": "2025-06-24T22:10:00Z"
}
```

</details> 

# 4-2. Get order list
GET /api/v1/orders → OrderSummary[]

# 4-3. Get order detail
GET /api/v1/orders/{orderId} → OrderDetail


# 5-1. Get Ranking
GET /api/v1/ranking
<details> 

### Request
	•	month: "YYYY-MM" e.g: 2025-06
	•	category (optional): Redis.ranking.category

### Response
```
{
  "rankingMonth": "2025-06",
  "category": 1,
  "items": [
    {
      "rank": 1,
      "score": 1234,
      "product": {
        "productId": "p-123",
        "productName": "Toy Car",
        "sellerName": "Alice Shop",
        "price": 1200,
        "currency": "JPY", # No need Will remove
        "categoryId": "001",
        "categoryName": "Toy",
        "productCondition": "new",
        "inStock": true,
        "stocks": 5,
        "thumbnailUrl": "https://cdn.example.com/p-123.jpg" # No need Will remove
      } 
    }
  ]
}
```

</details> 

# 5-2. View history
GET /api/v1/history
<details> 

### Request
none

### Response
```
{
  "updatedAt": "2025-06-24T22:50:00Z",
  "items": [
    {
      "productId": "p-123",
      "lastViewedAt": "2025-06-24T22:50:00Z",
      "product": {
        "productId": "p-123",
        "productName": "Toy Car",
        "sellerName": "Alice Shop",
        "price": 1200,
        "currency": "JPY", # No need Will remove
        "categoryId": "001",
        "categoryName": "Toy",
        "productCondition": "new",
        "inStock": true,
        "stocks": 5,
        "thumbnailUrl": "https://cdn.example.com/p-123.jpg" # No need Will remove
      }
    }
  ]
}
```

</details> 




# 6-1. Shipping fee calculate
POST /api/shipping/
<details> 

### Request
```
{
  "productIds": ["p-123", "p-456"],
  "destination": {
    "countryCode": "JP",
    "postalCode": "1500001"
  },
  "shippingType": "standard"
}
```

### Response
```
{
  "shippingAmount": 800,
  "currency": "JPY" # No need Will remove
}
```

</details> 