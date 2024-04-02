# Interfaces

## SEARCH
### ENDPOINT 
**GET** `v1/search?q=<query>&p=<page>&token=<token>`
- query: the text from user typed to search box.
- page: page number that currently user open 
- token: Auth token 

### RESPONSE
<details><summary> JSON </summary>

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


