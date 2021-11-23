## `/`
### Splash Page

This page displays the main page (storefront) regardless if a user is authenticated or not

* `GET /`

***

## `/signup`
### Sign-up Page
 
This page displays a Sign-up form
 
* `GET /signup`
* `POST /signup`

***

## `/signin`
### Sign-in Page
 
This page displays a Sign-in form
 
* `GET /signin`
* `POST /signin`

***

## `/:userDashboard`
### User's Info Page

This page displays a user's information.

* `GET /account`

This page displays a form to edit a user's information

* `POST /account/:num`
* `PUT /account/:num`

***

## `/:productPage`
### Product's info page

This page displays a product's information.

* `GET /products/:id`

***

## `/:productsPage`
### All products page

This page displays products.

* `GET /p/:category/:subcategory/:price/:rating`

***

## `/:shoppingCartPage`
### User's Shopping Cart Page

This page displays a user's shopping cart.

* `GET /cart`

This page displays a form to edit a user's shopping cart.

* `POST /cart`
* `PUT /cart`

***

## `/:orderConfirmation`
### Order Confirmation Page

This page displays information to confirm a user's order.

* `GET /confirm`

This page displays a form to finalize the user's order.

* `POST /confirm`

***

## `/:postOrderConfirmation`
### Order Confirmation Page

This page displays information about a user's recently placed order.

* `GET /ordered`

***

## `/:orderHistoryPage`
### Order History Page

This page displays information about a user's order history.

* `GET /orders`

***