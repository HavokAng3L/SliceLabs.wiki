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