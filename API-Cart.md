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
* Used to retrieve the current cart. It creates an empty cart for the user id they do not have one
#### Access
* Only logged in users
#### Expected Input
* No additional input required
#### Expected Output
* Return's an object (ordered by id) with structure:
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
### /api/cart/add
#### Usage
* Used to add an item to a user's cart
#### Access
* Only logged in users
#### Expected Input
requires a req.body of the following format:
```javascript
req.body = {id: #, quantity: #}
```
#### Expected Output
* Return's the updated cart which has the following structure:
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
Checks if the item is already in the user's cart. If so, it just adds to the existing quantity

### /api/cart/remove
#### Usage
* Used to remove an item to a user's cart
#### Access
* Only logged in users
#### Expected Input
requires a req.body of the following format:
```javascript
req.body = {id: #}
```
#### Expected Output
* Return's the updated cart which has the following structure:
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
Checks if the item is not in the user's cart, if not makes no changes and returns cart

### /api/cart/quantity
#### Usage
* Used to update item's quantity in cart to req.body.quantity
#### Access
* Only logged in users
#### Expected Input
requires a req.body of the following format:
```javascript
req.body = {id: #, quantity: #}
```
#### Expected Output
* Return's the updated cart which has the following structure:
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
Checks if the item is not in the user's cart. If it's not in the cart, it adds the quantity


