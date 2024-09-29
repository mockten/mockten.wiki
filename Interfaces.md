This is Backend API that frontend call.

# Search
## Search Item
### Request 
_**GET**_ `v1/search?q=<query>&p=<page>&token=<token>`
- query: the text from user typed to search box.
- page: page number that currently user open 
- token: Auth token 

### Response
<details><summary> Request JSON </summary>

```
{items: 
  [{product_id: <string>,
   product_name: <string>,
   seller_name: <string>,
   category: <number>,
   price: <number>,
   ranking: <number>,
   stocks: <number>,
   main_url: <string>,
  }],
  page: <number>
}
```

</details>

***

## Get Item Detail
### Request 
_**GET**_ `v1/item/detail?id=<query>`
- id: item id of item in mongodb. 

### Response
<details><summary> JSON </summary>

``` 
{product_id: <string>,
 product_name: <string>,
 seller_name: <string>,
 category: <number>,
 price: <number>,
 ranking: <number>,
 stocks: <number>,
 main_url: <string>,
}
```

</details>

*** 

## POST FAVORITE
### Request 
_**POST**_ `v1/item/fav`
<details><summary> Request JSON </summary>

``` 

{user_id: <string>,
 product_id: <string>
}
```

</details>

### Response
<details><summary> Response JSON </summary>

``` 
{status: <string>,
 message: <string>
}
```

</details>

***

## ADD CART
### Request 
_**POST**_ `v1/item/cart/add`
<details><summary> Request JSON </summary>

``` 

{user_id: <string>,
 product_id: <string>
}
```

</details>

### Response
<details><summary> Response JSON </summary>

``` 
{status: <string>,
 message: <string>
}
```

</details>

***

## Get Ranking of item by specific category
### Request 
_**GET**_ `v1/rank?category=<string>&p=<page>&token=<token>`
- category: a category that a merchandise has.
- page: page number that currently user open 
- token: Auth token 

### Response
<details><summary> Response JSON </summary>

```
{items: 
  [{product_id: <string>,
   product_name: <string>,
   seller_name: <string>,
   category: <number>,
   price: <number>,
   ranking: <number>,
   stocks: <number>,
   main_url: <string>,
  }],
  page: <number>
}
```

</details>

***

# Seller API
## ADD Items
### Request 
_**POST**_ `v1/seller/add`
<details><summary> JSON </summary>

```
{items: 
  [{
   product_name: <string>,
   seller_name: <string>,
   category: <number>,
   price: <number>,
   stocks: <number>,
   main_url: <string>,
   image_urls: [
     <string>,
     <string>
  ]
  }],
  token: <string>
}
```

</details>


### Response
<details><summary> JSON </summary>

```
{items: 
  [{product_id: <string>,
    product_name: <string>,
    status: <number>,
  }]
}
```

</details>


***

## PURCHASE ITEM
### Request 
_**POST**_ `v1/pay/purchace`

<details><summary> JSON </summary>

```
{items: 
  [{product_id: <string>,
   deal_stocks: <number>
  }],
  address: <string>,
  card_name: <string>,
  card_num: <string>,
  exp_month: <string>,
  exp_year: <string>,
  cvc: <string>, 
  user_id: <string>, // for bank API
  password: <string>, // for bank API
  payment_type: <number> // bank API or Stripe
}
```

</details>


### Response
<details><summary> JSON </summary>

```
[{product_id: <string>,
  product_name: <string>,
  status: <number>
}]
```

</details>

***

### Request 
_**POST**_ `v1/pay/purchace`
<details><summary> JSON </summary>

```
{items: 
  [{product_id: <string>,
   deal_stocks: <number>
  }],
  address: <string>,
  card_name: <string>,
  card_num: <string>,
  exp_month: <string>,
  exp_year: <string>,
  cvc: <string>, 
  user_id: <string>, // for bank API
  password: <string>, // for bank API
  payment_type: <number> // bank API or Stripe
}
```

</details>

### Response
<details><summary> JSON </summary>

```

[{product_id: <string>,
  product_name: <string>,
  status: <number>
}]
```

</details>

---
# Get My Cart List
The data in MongoDB.
### `GET`
` v1/cart/list`

<details><summary> Request Json </summary>

```

{
user_id: <string>
}
```

</details>


### RETURN

<details><summary> Response Json </summary>

```

{items: 
  [{product_id: <string>,
   product_name: <string>,
   seller_name: <string>,
   category: <number>,
   price: <number>,
   ranking: <number>,
   stocks: <number>,
   main_url: <string>,
  }],
  page: <number>
}

```

</details>

---
## Get My Cart Amount
The data in MongoDB.
### _*GET*_  ` v1/cart/amount`

<details><summary> Request Json </summary>

```

{
user_id: <string>
}
```

</details>


### RETURN

<details><summary> Response Json </summary>

```

{amount: <number>}

```

</details>

