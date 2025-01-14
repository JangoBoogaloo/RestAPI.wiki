# Method
## GET - Retrieve
* `/api/items/1`
* `/api/items`
* `/api/items?catagory=A`
* `/api/items?perpage=3&page=2`

## POST - Create
* `/api/items`

```Json
{

  "title":"Beef Steak",

  "price": 5.50,

  "category":"main",

}
```

## PUT - Create or Update - `Idempotence`
* `/api/items/1`
```Json
{

  "title":"Beef Steak",

  "price": 5.50,

  "category":"main",

}
```

## PATCH - Partially Update
* `/api/items/1`
```Json
{
  "price": 5.50
}
```

## DELETE
* `/api/items/1`

# Request
* Version Type
* URL
* Method
* Request Headers
* Body (optional)

## Request Headers
* Cookies
* User-agents
* Referrers

# Response
* Requested Resource
* Content Length
* Content Type
* Headers

<br/>

* Etags
* Time Last Modified
* HTTP Status Code

## Status Code
![image](https://github.com/user-attachments/assets/c0e9dec5-472b-4c3e-84cc-dd47187501b0)
