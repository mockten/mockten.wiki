# Data Architecture

## Overview

- **MySQL (`mocktendb`)** is the source of truth for the storefront domain: catalog, inventory, sellers, orders, payments, shipping, geo, and the admin audit log.
- **Meilisearch (`products` index)** is a search projection of the catalog, kept in step by the `sync` job (incremental) and `meilisearch/load_mysql.sh` (initial load). It is **not** authoritative.
- **Redis** holds shopping carts and the real-time best-seller ranking sorted sets (not shown as tables).
- **MinIO** stores product images and ML model artifacts (object storage, not tables).

## Account Flow
![CleanShot 2025-06-24 at 22 11 59@2x](https://github.com/user-attachments/assets/4f92690c-004f-49d6-8ddc-6fe58ee892f9)

## Overview Flow(Search Item ~ Checkout)
![image](https://github.com/user-attachments/assets/d761eeae-9c3d-40f7-9730-25d02f32b3b0)

## Showing Product Detail flow
![CleanShot 2025-06-30 at 21 22 03@2x](https://github.com/user-attachments/assets/425e07ab-7f07-46f6-8432-ede2ae5a23f3)
Checkout process may need similar data flow ( or pass data from products detail pages)


## Overview Flow(Pay&Ranking)
![CleanShot 2025-06-30 at 21 22 03@2x](https://github.com/user-attachments/assets/116365af-9ba2-4c36-b4bf-062f56df899a)


# Meilisearch — `products` index

A denormalized projection of `Product` joined with `Seller`, `Category` and `Stock`, refreshed by the `sync` job. Configured attributes (live):

| Role | Attributes |
|------|------------|
| **Searchable** | `product_name`, `seller_name`, `category_name` |
| **Filterable** | `seller_name`, `category_name`, `condition`, `stocks`, `price`, `avg_review`, `review_count`, `sale_flag`, `sale_id` |
| **Sortable** | (none configured) |

Deactivated products are removed from the index by `sync` so they stop appearing in storefront search while remaining in MySQL.

# MySQL application tables

### `Category`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `category_id` | varchar(3) | no | PK |
| `category_name` | varchar(255) | yes |  |
| `category_image` | varchar(255) | yes |  |
| `last_update` | datetime | yes |  |

### `Product`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `product_id` | varchar(36) | no | PK |
| `product_name` | varchar(255) | yes |  |
| `seller_id` | varchar(64) | yes |  |
| `price` | int | yes |  |
| `category_id` | varchar(3) | yes | FK/idx |
| `summary` | text | yes |  |
| `product_condition` | enum('new','used') | no |  |
| `geo_id` | varchar(64) | yes | FK/idx |
| `avg_review` | decimal(3,1) | no |  |
| `review_count` | int | no |  |
| `regist_day` | datetime | yes |  |
| `last_update` | datetime | yes | FK/idx |
| `sale_flag` | tinyint(1) | no |  |
| `sale_id` | varchar(36) | yes |  |
| `is_active` | tinyint(1) | no |  |

### `Stock`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `product_id` | varchar(36) | no | PK |
| `stocks` | int | yes |  |
| `last_update` | datetime | yes | FK/idx |

### `Seller`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `seller_id` | varchar(64) | no | PK |
| `seller_name` | varchar(255) | yes |  |
| `description` | text | yes |  |
| `last_update` | datetime | yes |  |

### `TimeSale`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `id` | varchar(36) | no | PK |
| `name` | varchar(255) | no |  |
| `start_date` | datetime | no |  |
| `end_date` | datetime | no |  |
| `discount_rate` | decimal(3,2) | no |  |

### `Review`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `review_id` | varchar(36) | no | PK |
| `product_id` | varchar(36) | no | FK/idx |
| `user_id` | varchar(255) | no |  |
| `rating` | tinyint | no |  |
| `comment` | text | yes |  |
| `status` | enum('active','deleted','hidden') | no |  |
| `created_at` | datetime | yes |  |
| `updated_at` | datetime | yes |  |

### `Wishlist`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `user_id` | varchar(36) | no | PK |
| `product_ids` | json | no |  |
| `updated` | datetime | yes |  |

### `BrowsingHistory`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `id` | bigint | no | PK |
| `user_id` | varchar(255) | no | FK/idx |
| `product_id` | varchar(36) | no | FK/idx |
| `viewed_at` | datetime | yes |  |

FYI: removed main_url and image_path as we can derive their path from product_id
![image](https://github.com/user-attachments/assets/a82acf5b-6f0a-463b-8575-b551c4432cfc)

### `Geo`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `geo_id` | varchar(36) | no | PK |
| `user_id` | varchar(255) | no | FK/idx |
| `country_code` | varchar(2) | yes |  |
| `postal_code` | varchar(36) | yes |  |
| `prefecture` | varchar(50) | yes |  |
| `city` | varchar(100) | yes |  |
| `town` | varchar(100) | yes |  |
| `building_name` | varchar(100) | yes |  |
| `room_number` | varchar(20) | yes |  |
| `latitude` | decimal(10,7) | yes |  |
| `longitude` | decimal(10,7) | yes |  |
| `is_primary` | tinyint(1) | no |  |

### `ShippingRate`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `country_code` | char(2) | no | PK |
| `shipping_type` | enum('standard','express') | no | PK |
| `rate_per_10km` | float | no |  |

### `AirCost`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `origin` | varchar(10) | no | PK |
| `destination` | varchar(10) | no | PK |
| `cost_usd` | decimal(10,2) | yes |  |

### `DomesticAirCost`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `origin` | varchar(10) | no | PK |
| `destination` | varchar(10) | no | PK |
| `cost_usd` | decimal(10,2) | yes |  |

### `SeaCost`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `origin_country_code` | varchar(10) | no | PK |
| `destination_country_code` | varchar(10) | no | PK |
| `cost_usd` | decimal(10,2) | yes |  |

### `Order`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `order_id` | varchar(36) | no | PK |
| `user_id` | varchar(255) | no |  |
| `currency` | char(3) | no |  |
| `subtotal_amount` | decimal(12,2) | no |  |
| `shipping_amount` | decimal(12,2) | no |  |
| `total_amount` | decimal(12,2) | no |  |
| `quantity` | int | yes |  |
| `status` | enum('created','paid','picking','shipped','delivered','canceled','refunded') | no | FK/idx |
| `transactions_json` | json | no |  |
| `created_at` | datetime | yes |  |
| `updated_at` | datetime | yes |  |

### `Transaction`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `transaction_id` | varchar(36) | no | PK |
| `product_id` | varchar(36) | no | FK/idx |
| `geo_id` | varchar(36) | no | FK/idx |
| `status` | enum('quoted','booked','picked_up','in_transit','delayed','delivered','canceled','failed') | no |  |
| `leg_type` | enum('road','air','sea') | no | FK/idx |
| `scheduled_start` | datetime | yes |  |
| `quantity` | int | no |  |
| `created_at` | datetime | yes | FK/idx |
| `updated_at` | datetime | yes |  |

### `Payment`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `payment_id` | varchar(36) | no | PK |
| `order_id_list` | json | no |  |
| `payment_method_id` | varchar(36) | yes |  |
| `amount` | decimal(12,2) | no |  |
| `currency` | char(3) | no |  |
| `status` | enum('authorized','captured','failed','canceled','refunded') | no |  |
| `idempotency_key` | varchar(64) | yes | unique |
| `stripe_payment_intent_id` | varchar(64) | yes |  |
| `created_at` | datetime | yes |  |
| `updated_at` | datetime | yes |  |

### `PaymentMethod`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `payment_method_id` | varchar(36) | no | PK |
| `user_id` | varchar(255) | no | FK/idx |
| `stripe_customer_id` | varchar(64) | no |  |
| `stripe_payment_method_id` | varchar(64) | no |  |
| `brand` | varchar(20) | no |  |
| `last4` | char(4) | no |  |
| `exp_month` | tinyint | no |  |
| `exp_year` | smallint | no |  |
| `is_default` | tinyint(1) | no |  |
| `status` | enum('active','inactive') | no |  |
| `created_at` | datetime | yes |  |
| `updated_at` | datetime | yes |  |

### `PaymentProfile`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `user_id` | varchar(255) | no | PK |
| `stripe_customer_id` | varchar(64) | no |  |
| `created_at` | datetime | yes |  |
| `updated_at` | datetime | yes |  |

### `AuditLog`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `id` | bigint | no | PK |
| `action` | varchar(128) | no |  |
| `actor` | varchar(255) | no |  |
| `actor_type` | varchar(16) | no | FK/idx |
| `target` | varchar(255) | yes |  |
| `status` | enum('success','failed','warning') | no |  |
| `created_at` | datetime | yes | FK/idx |

### `DashboardMetrics`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `id` | int | no | PK |
| `ts` | varchar(8) | no |  |
| `cpu` | decimal(6,2) | no |  |
| `mem` | decimal(6,2) | no |  |
| `mem_mb` | decimal(8,1) | no |  |
| `mysql_conn` | int | no |  |
| `redis_conn` | int | no |  |
| `kong_total` | bigint | no |  |
| `created_at` | datetime | yes | FK/idx |

### `ApiSLA`

| Column | Type | Null | Key |
|--------|------|------|-----|
| `method` | varchar(10) | no | PK |
| `path` | varchar(255) | no | PK |
| `sla_ms` | int | no |  |
| `description` | varchar(255) | yes |  |


## Redis

Persistent (AOF + a PVC). Redis backs exactly two features. **Note the actual key
types** — the ranking is not a JSON document, and browsing history is not in Redis
at all.

### Ranking — Sorted Sets (ZSET), one per month × category

There is **no single `ranking` key holding a JSON blob**. Each month/category is
its own sorted set:

| Key | Contents |
|-----|----------|
| `ranking:{YYYY-MM}:{category_id}` | per-category board for the month |
| `ranking:{YYYY-MM}:all` | cross-category board for the month |

- **Type:** sorted set (ZSET). **Member** = `product_id`, **score** = cumulative purchase count.
- `POST /api/ranking/update` (called on each purchase) runs `ZINCRBY` on both the
  category set and the `:all` set by the quantity bought.
- `GET /api/ranking` reads the top 10 with `ZREVRANGE … WITHSCORES` and hydrates
  product metadata from MySQL.
- The month is formatted `YYYY-MM` (Go `2006-01`).

### Shopping cart — one JSON string per user, key `cart:{user_id}`

Stored with `GET`/`SET` (TTL-bounded). Serialized `RedisCart`:

```json
{
  "updated_at": "2026-05-01T12:00:00Z",
  "cart": [
    {
      "product_id": "abc123",
      "id": "abc123:road",
      "quantity": 2,
      "added_at": "2026-04-15T09:00:00Z",
      "shipping_fee": 500,
      "shipping_type": "road",
      "shipping_days": 3
    }
  ]
}
```

`id` is `"{product_id}:{shipping_type}"`, so the same product with a different
shipping leg (`road` / `air` / `sea`) is a distinct cart line.



