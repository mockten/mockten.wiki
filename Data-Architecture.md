
![image](https://github.com/user-attachments/assets/76298268-79d7-48b8-b6fd-f7c173669315)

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
