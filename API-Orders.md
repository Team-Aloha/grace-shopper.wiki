# Routes

* GET
  * /api/orders - get all orders for user

* PUT
  * /api/orders/:orderId - update a status order **Admins Only**

* POST
  * /api/orders/test  - add an order with no data validation. **For Unit Tests Only**
  * /api/orders/ - add an order with data validation. 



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

