# States:
## 1. currentStep
* Used to switch between steps and to indicate what step you are on.

## 2. uploads
* This is used for the image that will be uploaded.

## 3. text
* Used to store the text generated from the image.

## 4. subtotal
* Used to store the subtotal.

## 5. tax
* Used to store the tax.

## 6. taxPercent
* Used to store the percent tax.

## 7. total
* Used to store the total.

## 8. orders
* Is in a form of an array consisting of certain properties.
<br> * number - An unique ID to keep track of the order value.
<br> * quantity - The quantity of the order.
<br> * order - The name of the order.
<br> * cost - The cost of the order.
<br> * association - Who is associated with this order.

## 9. names
* This is used for Detailed Split.
* Is in a form of an array consisting of certain properties.
<br> * number - An unique ID to keep track of the person value.
<br> * name - The name of each individual person.
<br> * check - If this user needs to be checked in the database.
<br> * found - If this user is found in the database.
<br> * subtotal - The subtotal this individual person has to pay, default at 0.
<br> * tax - The tax this individual person has to pay, default at 0.
<br> * total - The total this individual person has to pay, default at 0.

## 10. failAttempts
* This is used to store the amount of fail attempts, default at 0.
* If this reaches 3, it will redirect the user to the User Input page.

## 11. found
* This is used to indicate if the text of an image is found, default at false.

## 11. loading
* This is used to indicate if a process is loading, default at false.