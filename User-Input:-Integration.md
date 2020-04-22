# States:
## 1. currentStep
* Used to switch between steps and to indicate what step you are on.

## 2. totalPeople
* This is used for both EZSplit and Detailed Split.
* Keeps count of the total amount of people you are trying to split with.

## 3. EZtotal
* This is used for EZSplit.
* Used to store the total cost of the bill.

## 4. EZcost
* This is used for EZSplit.
* Used to store individual costs.
* Calculated by EZtotal/totalPeople.

## 5. EZcost
* This is used for EZSplit.
* Used to store individual costs.
* Calculated by EZtotal/totalPeople.

## 6. totalOrders
* This is used for Detailed Split.
* Keeps count of the total amount of orders.

## 7. names
* This is used for Detailed Split.
* Is in a form of an array consisting of certain properties.
<br> * number - An unique ID to keep track of the person value.
<br> * name - The name of each individual person .
<br> * cost - The amount this individual person has to pay, default at 0.

## 8. orders
* This is used for Detailed Split.
* Is in a form of an array consisting of certain properties.
<br> * number - An unique ID to keep track of the order value.
<br> * quantity - The quantity of each individual order.
<br> * order - The name of each individual order.
<br> * cost - The cost of each individual order.
<br> * total - The quantity * cost = total.
<br> * association - Who is associated with this order.