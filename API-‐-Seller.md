Backend API for Seller

# Register Item
_**POST**_ `v1/seller/regist`
<details><summary> Request JSON </summary>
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



# Add Item
## Request 
_**POST**_ `v1/seller/add`
<details><summary> Request JSON </summary>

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
<details><summary> Response JSON </summary>

```
{items: 
  [{product_id: <string>,
    product_name: <string>,
    status: <number>,
  }]
}
```

</details>



# Create Seller Account

# Edit Seller Account

# Delete Seller Account