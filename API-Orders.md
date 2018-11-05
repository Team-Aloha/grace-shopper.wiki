# Routes

* GET
  * /api/orders - get all orders for user

* PUT
  * /api/orders/:orderId - update a status order **Admins Only**

* POST
  * /api/orders/test  - add an order with no data validation. **For Unit Tests Only**
  * /api/orders/ - add an order with data validation. 
  * /api/orders/nostripe - add an order with data validation but no stripe interactions



## GET

### /api/orders/
#### Usage
* Used to retrieve all the orders for a user
#### Access
* Only logged in users
#### Expected Input
* No additional input required
#### Expected Output
* Return's an array of objects with structure:
```javascript 
[
  {
    id: #,
    status: 'string'
    products: [
      {
        id: #, //references the product id
        price: #, //price at time of purchase
        quantity: #,
      }
    ],
    address: 'string',
    zip: 'string',
    city: 'string',
    state: 'string',
    userId: # //added from model associations
  },
]
```
#### Data Sanitation / Validation
Checks if there is a user is logged in. If not, send backs status 401 (Unauthorized) 


## PUT
### /api/orders/:orderId
#### Usage
* Update order status
#### Access
* Only admin users 
#### Expected Input
*req.params.orderId = order Id being updated

*requires a req.body of the following format:
```javascript
req.body = {status: 'new status string'}
```
#### Expected Output
* Return's the updated order object which has the following structure:
```javascript 
   {
    id: #,
    status: 'string'
    products: [
      {
        id: #, //references the product id
        price: #, //price at time of purchase
        quantity: #,
      }
    ],
    address: 'string',
    zip: 'string',
    city: 'string',
    state: 'string',
    userId: # //added from model associations
  },
```
#### Data Sanitation / Validation
Checks if there is a user is logged in. If not, send backs status 400
Checks if the item is already in the user's cart. If so, it just adds to the existing quantity


## POST
### /api/orders/test
#### Usage
* Used to insert an order directly into the database with no data validation
#### Access
* Can only be used when NODE_Env is 'test' and there is a logged in user
#### Expected Input
* Expects req.body of the following structure:
```javascript
req.body = {
 products: [
      {
        id: #, //references the product id
        price: #, //price at time of purchase
        quantity: #,
      }
    ]
}
```
#### Expected Output
* Return's an object representing the order created
```javascript 

  {
    id: #,
    status: 'string'
    products: [
      {
        id: #, //references the product id
        price: #, //price at time of purchase
        quantity: #,
      }
    ],
    address: 'string',
    zip: 'string',
    city: 'string',
    state: 'string',
    userId: # //added from model associations
  }
```

#### Data Sanitation / Validation
Checks if the environment is 'test'. Does no validation with order quantity

### /api/orders/
#### Usage
* Used to insert an order after verifying that it is a valid order
#### Access
* Can be accessed by anyone (logged in or guest)
#### Expected Input
* Expects req.body of the following structure:
```javascript
req.body = {
 products: [
      {
        id: #, //references the product id
        price: #, //price at time of purchase
        quantity: #,
      }
    ]
}
```

#### Expected Output
* Return's an object of the following structure:
```javascript 
{
  status: "string" //fail or success
  message: [] //array of error messages if fail or an array of products ordered w/ their ID, quantity, and current price
}
```

#### Data Sanitation / Validation
The following steps are taken while creating an order
1. Check if the order contains any products. If there are no products, return
```javascript
{
  status: 'fail',
  message: 'No blank orders'
}
```
2. Find the current price for all products in order and simultaneously check if there are enough quantity of products to order

3. If there are not enough quantity of item, return
```javascript
{
  status: 'fail',
  message: ['There are not enough PRODUCT_TITLE in stock'] //array of all items not in stock
}
```
4. If we got here, it is a valid order. If there is a logged in user, empty their cart and create an order with the user ID set at userId. If they are a guest, create an order with userId=null

5. If there was a failure, send back status 400 with the aforementioned error object

6. If success, create stripe charge and send back status 200 with object
```javascript
{
  status: 'success',
  message: [] //array of items ordered
}
```

### /api/orders/nostripe
#### Usage
* Used to insert an order after verifying that it is a valid order but with no stripe interaction
#### Access
* Can be accessed by anyone (logged in or guest)
#### Expected Input
* Expects req.body of the following structure:
```javascript
req.body = {
 products: [
      {
        id: #, //references the product id
        price: #, //price at time of purchase
        quantity: #,
      }
    ]
}
```

#### Expected Output
* Return's an object of the following structure:
```javascript 
{
  status: "string" //fail or success
  message: [] //array of error messages if fail or an array of products ordered w/ their ID, quantity, and current price
}
```

#### Data Sanitation / Validation
The following steps are taken while creating an order
1. Check if the order contains any products. If there are no products, return
```javascript
{
  status: 'fail',
  message: 'No blank orders'
}
```
2. Find the current price for all products in order and simultaneously check if there are enough quantity of products to order

3. If there are not enough quantity of item, return
```javascript
{
  status: 'fail',
  message: ['There are not enough PRODUCT_TITLE in stock'] //array of all items not in stock
}
```
4. If we got here, it is a valid order. If there is a logged in user, empty their cart and create an order with the user ID set at userId. If they are a guest, create an order with userId=null

5. If there was a failure, send back status 400 with the aforementioned error object

6. If success, create stripe charge and send back status 200 with object
```javascript
{
  status: 'success',
  message: [] //array of items ordered
}
```