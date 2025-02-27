## lower case and [-](https://www.google.com/search?client=firefox-b-d&q=hyphens)

## camelCase: variable
* `/orders/{orderId}/menu-items`
* `/customers/{customerId}/orders`

## `/`: hierarchical relationship
<img width="801" alt="Screenshot 2025-02-20 at 5 11 46 PM" src="https://github.com/user-attachments/assets/30092b6b-6e3d-4ceb-8227-68f600cfb415" />

* items ordered by a customer: `/customers/{customerId}/orders/{orderId}/order-items/`


## Bad Practice
* ❌ never use verb: `/get-users` ✅ Always user nouns `/users/{userId}`
* ❌ Never use resource file extension as API: `order/{orderId}.json` ✅ `order/{orderId}?format=json`

* ❌ Trailing slash: `/orders/{orderId}/` ✅ `/orders/{orderId}`
* ❌ Avoid File Extension: `/users/{userId}.json` ✅ `/users/{userId}?format=json`

## Query String Parameter `?` For Data Type

`/menu-items/?catagory=main`

## Use `,` for data separation