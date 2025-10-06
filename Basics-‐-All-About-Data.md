# What is Data anyways?
Data is any kind of information.
For example, data is what we use to identify and define a car.
Typically, what we know about a car is the **make, model and year**.
However, we can go further and identify the **engine, trim level, gas mileage,** and so fourth, depending on intent.

With data, we can create Data Models for our application to accept, process and send out data.

# What is a Data Model
A Data Model is a blueprint for how we can structure this data.
It is used to define entities (objects), their properties and their interactions with each other.

# How can we design a Data Model for our apps?
One approach to this is to list out all the entities for your app.
For example, a car rental app could have the following entities:
* User
* Vehicle
* Rental Company

Let's take the User entity. It can have the following properties:
* Name
* Insurance Company
* Contact Information

Now the Vehicle entity can contain:
* Year
* Make 
* Model
* Rental Company
* (Gas mileage, trim, etc depending on how much info you want to share with the User entity.)

The User interacts with the Vehicle entity by selecting it and sending a submission to the Rental Company entity the Vehicle entity belongs to.

