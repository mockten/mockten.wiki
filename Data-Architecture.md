## [Account Flow]
![CleanShot 2025-06-24 at 22 11 59@2x](https://github.com/user-attachments/assets/4f92690c-004f-49d6-8ddc-6fe58ee892f9)

## [Overview Flow(Search Item ~ Checkout)]
![image](https://github.com/user-attachments/assets/d761eeae-9c3d-40f7-9730-25d02f32b3b0)

## [Showing Product Detail flow]
![CleanShot 2025-06-30 at 21 22 03@2x](https://github.com/user-attachments/assets/425e07ab-7f07-46f6-8432-ede2ae5a23f3)
Checkout process may need similar data flow ( or pass data from products detail pages)


## [Overview Flow(Pay&Ranking)]
![CleanShot 2025-06-30 at 21 22 03@2x](https://github.com/user-attachments/assets/116365af-9ba2-4c36-b4bf-062f56df899a)


# MeiliSearch
## Product
    {
      "product_id":        "string",
      "product_name":      "string",
      "seller_name":       "string",
      "price":             "INT",
      "category_name":     "string",
      "avg_review":        "FLOAT",
      "review_count":      "INT",
      "sale_flag":         "INT",
      "sale_id":           "string"     
    }
# MySQL
## Product
    {
      "product_id":        "VARCHAR(36) PRIMARY KEY",
      "product_name":      VARCHAR(255),
      "seller_id":         VARCHAR(64),
      "price":             INT,
      "category_id":       VARCHAR(36),
      "summary":           TEXT,
      "product_condition": ENUM('new', 'used'),
      "geo_id":            VARCHAR(36),
      "avg_review":        DECIMAL(3,1) DEFAULT 0.0,
      "review_count":      INT DEFAULT 0,
      "regist_day":        DATETIME,
      "last_update":       DATETIME,
      "sale_flag":         TINYINT(1) DEFAULT 0,
      "sale_id":           VARCHAR(36) NULL     
    }
## Review
    {
      "review_id":      VARCHAR(36) PRIMARY KEY,
      "product_id":     VARCHAR(36) NOT NULL,
      "user_id":        VARCHAR(255) NOT NULL,
      "rating":         TINYINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
      "comment":        TEXT,
      "status":         ENUM('active','deleted','hidden'),
      "created_at":     DATETIME,
      "updated_at":     DATETIME,
      UNIQUE (product_id, user_id)
    }
## TimeSale
    {
      "id":            VARCHAR(36) PRIMARY KEY,
      "name":          VARCHAR(255) NOT NULL,
      "start_date":    DATETIME NOT NULL,
      "end_date":      DATETIME NOT NULL,
      "discount_rate": DECIMAL(3,2) NOT NULL   -- e.g. 0.10 = 10% off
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
      "category_image": VARCHAR(36)
    }
## Stock
    {
      "product_id": VARCHAR(36),
      "stocks": int,
    }

## Order
    {
      "order_id": VARCHAR(36),
      "user_id": VARCHAR(255),
      "currency": CHAR(3),
      "subtotal_amount": DECIMAL(12,2),
      "shipping_amount": DECIMAL(12,2),
      "total_amount": DECIMAL(12,2),
      "quantity": INT,
      "status": ENUM('created','paid','picking','shipped','delivered','canceled','refunded'),
      "transactions_json":JSON,  
      "created_at":DATETIME,  
      "updated_at":DATETIME,  
    }

## Transaction
    {
      "transaction_id": VARCHAR(36),
      "product_id": VARCHAR(36),
      "geo_id": VARCHAR(255),
      "status":  ENUM('quoted','booked','picked_up','in_transit','delayed','delivered','canceled','failed'),
      leg_type       ENUM('road','air','sea'),
      "scheduled_start": DATETIME,
      "created_at":DATETIME,  
      "updated_at":DATETIME,  
    }

## PaymentProfile
    {
      "user_id": VARCHAR(255),
      "stripe_customer_id": VARCHAR(64),
      "created_at":DATETIME,  
      "updated_at":DATETIME,  
    }

## PaymentMethod
    {
      "payment_method_id": VARCHAR(36),
      "user_id": VARCHAR(255),
      "stripe_customer_id":VARCHAR(64),
      "stripe_payment_method_id":VARCHAR(64),
      "brand":VARCHAR(20),
      "last4": CHAR(4),
      "exp_month": TINYINT,
      "exp_year": TINYINT,
      "is_default": TINYINT(1),
      "status": ENUM('active','inactive'),
      "created_at":DATETIME,  
      "updated_at":DATETIME,  
    }

## Payment
    {
      "payment_id": VARCHAR(36),
      "order_id_list": JSON,
      "payment_method_id": VARCHAR(36),
      "amount":DECIMAL(12,2),
      "currency": CHAR(3),
      "status":ENUM('authorized','captured','failed','canceled','refunded') ,
      "idempotency_key":VARCHAR(64),
      "created_at":DATETIME,  
      "updated_at":DATETIME,  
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
      "origin": VARCHAR(10),
      "destination": VARCHAR(10),
      "cost_usd": DECIMAL(10,2),
    }

## AirCost
    {
      "origin": VARCHAR(10),
      "origin": VARCHAR(10),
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
      "geo_id": "VARCHAR(36)",
      "user_id": "VARCHAR(36)",
      "is_primary": "INT"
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
