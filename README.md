# cis105-final

Bugs I Found and Fixed

The first bug makes the loyalty members pay more not less. 
Fix- Changed the operator from "+" to "-" and added a parentheses around code. 

The second bug makes the average order value wrong.
Fix- Remove the "-1" that does not count all the orders.

The third bug crashes the program before it finishes.
Fix- Spelt "address" correctly.

The fourth bug makes the low stock report miss an item that needs reordering.
Fix - Remove the "-1" in the loop that misses the item that needs reordering

What I Changed 

I refactored the repeated calculations into a function, removed the average and grand total code, and replaced it with a function that calculated one order minimum. 

I also added a search option that when a customer name is typed in, it shows what order the customer has.

What the program does 

The program tracks and calculate the order of the customers, it also calculate the total of each other, alongside with the receipts, and alert the users when there is a low stock. Then I added a search option to make finding an order easier.

How to Run the program 

To use the refactored totals correctly, you need to change the index of the "user_order" to display a different order. For the search feature, you just need to put in the name of the customer, and their order will show. 
