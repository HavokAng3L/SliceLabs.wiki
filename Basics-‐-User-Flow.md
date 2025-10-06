# What is a User Flow?
A User Flow is a representation of the steps the user will take on our app to reach the app's goal.
* Kinda like giving a cook a recipe. The recipe contains ingredients & steps to create the food. The cook would need to follow the ingredient measurements & cooking steps to create the food.

**User flows are important**
* Helps plan out the app before development
* Identify User eXperience issues early
* Check where state management is needed
* Good for communicating with a team of developers & stakeholders.

# Basic Ingredients for a Basic User Flow
* Starting Point - **Where the user begins**
* User Actions - **What the user can do**
* Decisions - **What choices the user has**
* Screens/State - **What the user sees & what the app knows currently**
* End Point/Goal - **Where the user achieves our goal**

## 1. Define a goal
For the car rental app, we want the user to submit a request for a car rental at a rate from any registered rental car companies on the app.

## 2. Identify screens
The car rental app can have a selection of either rental companies with their rates or vehicles with the rental companies tied to them.
This would be the **Selection Screen** of our app.

There can be a **Submission Screen** that lets the user know what car they are requesting before submitting to the rental company

Next a **Confirmation Screen** that lets the user know the request was submitted.

**Note**: This would just be on the client side, we can still create a user flow for the receiver side, or the rental companies receiving the requests.

## 3. Define actions & decisions
At the Selection Screen... the user can select the car and how many days it will be rented for.
A decision can be made to either have the vehicle delivered or picked up at the rental company office.
Decisions to revise the requested length of rental time and method.

## 4. Edge Cases & Errors
Sometimes, a user can do something unexpected, like closing the app before doing something, doing things in another order & entering wrong information.
These situations are called Edge Cases because they happen outside of the user flow. Users can be unpredictable.

Caring for edge cases can make the user experience very enjoyable & increase user retention.
