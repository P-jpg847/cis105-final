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

I refactored the repeated calculations into a function, removed the average and grand total code, and replaced it with a function that calculated one order minimum. To change what order is shown, you will need to change the index in the user_order line. 

I also added a search option that when a customer name is typed in, it shows what order the customer has.
