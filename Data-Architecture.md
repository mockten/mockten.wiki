
![image](https://github.com/user-attachments/assets/587c3fe2-7fd3-48a1-b600-533e5547fa71)

# MeiliSearch
## Product
    {
      "product_id": "string",
      "product_name": "string",
      "seller_name": "string",
      "price": Int
    }
# MySQL
## Product
    {
      "product_id": VARCHAR(255),
      "product_name": VARCHAR(255),
      "seller_id": VARCHAR(255),
      "price": Int, 
      "category": Int,
      "summary": TEXT,
      "regist_day": DATETIME,
      "last_update": DATETIME
    }
## Seller
    {
      "seller_id": VARCHAR(255),
      "seller_name": VARCHAR(255),
    }
## Stock
    {
      "product_id": VARCHAR(255),
      "stocks": int,
    }

## Transaction
    {
      "transaction_id": VARCHAR(255),
      "product_id": VARCHAR(255),
      "user_id": VARCHAR(255),
      "status": VARCHAR(255),
    }
# Redis
## Ranking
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

FYI: removed main_url and image_path as we can derive their path from product_id
![image](https://github.com/user-attachments/assets/a82acf5b-6f0a-463b-8575-b551c4432cfc)
