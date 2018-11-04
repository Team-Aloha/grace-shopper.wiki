# Routes
* GET
  * /api/cart - get user's cart
* PUT
  * /api/cart/add - add item to cart
  * /api/cart/remove - remove item from cart
  * /api/cart/quantity - change item quantity in cart

* POST
  * /api/cart/test - add cart to order **for unit tests only**
  * /api/cart - validate a user's cart, create an order, and update product quantities




## GET

### /api/cart/
#### Usage
* Used to retrieve the current cart
#### Access
* Only admin users
#### Expected Input
* No additional input required
#### Expected Output
* Return's an object with structure:
```javascript 
    id: #,
    products: [{
        id: #,
        quantity: #
    }],
    userId: # 
```
#### Data Sanitation / Validation
Checks if there is a user is logged in. If not, send backs status 400


## PUT


## POST
