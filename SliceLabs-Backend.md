# SliceLabs Backend
This page is for planning how the API for this app will be designed.

## The Data Model
This app will have:
> The User Model

> The Order Model

> The Pizza Model

In essence: 
The User can create an Order, which contains a Pizza.
The User can cancel/delete an order
The User cannot update an order that is complete/submitted

The Order contains items such as date, name, address, contact info, pizza ingredients, quantities and a unique order ID.

The Pizza can contain ingredients and amounts.

**User Model**:
> User Name

> User Address

> User Contact Info

> User Orders

**Order Model**:
> Order Date

> User Name

> User Address

> User Contact Info

> Pizza & Quantity

> Price

**Pizza Model**:
> Pizza Crust

> Pizza Sauce

> Pizza Toppings & Quantities

## RESTful API Design

User Endpoints:
* **/users** - return all users registered on the app
* **/users/[userID]** return a specific user registered on the app
* **/users/[userID]/[name/location/contact]** - return the name, location or contact of the user (written like this to make the page compact.
* **/users/[userID]/orders** - returns all orders that were from a specific user
* **/users/[userID]/orders/[orderID]** - returns a specific order from a specific user

Order Endpoints:
* **/orders** - returns all orders made on the app
* **/orders/[orderID]** - returns a specific order

Pizza Endpoints:
* **/pizza/crust** - returns all crust in stock
* **/pizza/sauce** - returns all sauce in stock
* **/pizza/toppings** - returns all toppings in stock