## [Overview Flow]
![image](https://github.com/user-attachments/assets/76298268-79d7-48b8-b6fd-f7c173669315)
## [Account Flow]
![CleanShot 2025-06-24 at 22 11 59@2x](https://github.com/user-attachments/assets/4fb4857a-e4a7-4291-9153-f86a6ec3a5ba)
## [Showing Product Detail flow]
![CleanShot 2025-06-30 at 21 22 03@2x](https://github.com/user-attachments/assets/b5b74c9c-463a-4f20-89af-a774f54e9abf)


# MeiliSearch
## Product
    {
      "product_id": "string",
      "product_name": "string",
      "seller_name": "string",
      "price": Int,
      "category_name": "string"
    }
# MySQL
## Product
    {
      "product_id": VARCHAR(36),
      "product_name": VARCHAR(255),
      "seller_id": VARCHAR(64),
      "price": Int, 
      "category_id": VARCHAR(36),
      "summary": TEXT,
      "product_condition": ENUM('new', 'used') ,
      "geo_id": "VARCHAR(36)",
      "regist_day": DATETIME,
      "last_update": DATETIME
    }
## Seller
    {
      "seller_id": VARCHAR(64),
      "seller_name": VARCHAR(255),
      "description":VARCHAR(255),
    }
Seller is deleted as we can query same information from keycloak
![CleanShot 2025-06-24 at 17 36 07@2x](https://github.com/user-attachments/assets/c56406d2-1a5b-411f-89ff-48e3be582b25)


## Category
    {
      "category_id": VARCHAR(3),
      "category_name": VARCHAR(255),
    }
## Stock
    {
      "product_id": VARCHAR(36),
      "stocks": int,
    }

## Transaction
    {
      "transaction_id": VARCHAR(36),
      "product_id": VARCHAR(36),
      "user_id": VARCHAR(255),
      "status": VARCHAR(64),
    }
## Wishlist
    {
      "user_id": VARCHAR(36),
      "product_ids": JSON NOT NULL,
      "updated": DATETIME,
    }

## ShippingRate
    {
      "country_code": CHAR(2),
      "shipping_type": ENUM('standard', 'express') NOT NULL,
      "rate_per_10km": FLOAT,
    }

## DomesicAirCost
    {
      "origin": VARCHAR(100),
      "destination": VARCHAR(100),
      "cost_usd": DECIMAL(10,2),
    }

## AirCost
    {
      "origin_airport_code": VARCHAR(10),
      "destination_airport_code": VARCHAR(10),
      "cost_usd": DECIMAL(10,2),
    }

## SeaCost
    {
      "origin_country_code": VARCHAR(10),
      "destination_country_code": VARCHAR(10),
      "cost_usd": DECIMAL(10,2),
    }
## Geo
    {
      "user_id": "VARCHAR(36)",
      "country_code": "VARCHAR(2)",
      "postal_code": "VARCHAR(36)",
      "prefecture": "VARCHAR(50)",
      "city": "VARCHAR(100)",
      "town": "VARCHAR(100)",
      "building_name": "VARCHAR(100)",
      "room_number": "VARCHAR(20)",
      "latitude": "DECIMAL(10,7)",
      "longitude": "DECIMAL(10,7)"
    }
# Redis
We make Redis persistent with AOF + PVC
## Ranking ( Key name: ranking )
    {
      "ranking_month": "YYYY-DD",
      "category": int,
      "ranking": [
        {
          "product_id": "string",
          "score": int
        },
        {
          "product_id": "string",
          "score": int
        },
        ...
      ]
    }

## Shopping cart ( Key name: cart:{user_id} )
    {
      "updated_at": "2024-05-01T12:00:00Z",
      "cart": [
        {
          "product_id": "abc123",
          "quantity": 2,
          "added_at": "2024-04-15T09:00:00Z"
        }
      ]
    }

## Browsing history ( Key name: history:{user_id} )
    {
      "updated_at": "2024-05-01T12:00:00Z",
      "history": [
        {
          "abc123": { "last_viewed_at": "2025-06-24T22:50:00Z" }
        }
      ]
    }

FYI: removed main_url and image_path as we can derive their path from product_id
![image](https://github.com/user-attachments/assets/a82acf5b-6f0a-463b-8575-b551c4432cfc)
