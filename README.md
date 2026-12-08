# cis105-final

# What the program does:
This program tracks and calculates orders and inventory for customers at a coffee supply shop. The customers orders are already present and there are several functions which calculate the grand total of all of the orders depending on if they are a member or not, the average of the orders, and a search feature which can help to find customers easily. There is also an inventory of items listed with a loop that determines when items are low in stock. And finally, there is a for loop which prints out customer receipts.


# How to run it:
The program is run the same as any other average program.


# Bugs I found and fixed
1. The first bug was subtracting a discount from customers who are members instead of adding a discount to their total. I changed the sign to addition.
2. The second bug was dividing the grand total by the wrong number so I removed the unneeded -1 from the parenthesis
3. The third bug was crashing the program because there was a spelling mistake with the variable "adress" so I changed it to the correct spelling so the program could read it correctly.
4. The last bug was making the program skip over an item that needed to be restocked because another unneeded -1 was causing the wrong calculation to be done so I deleted it from the code.


# What I changed
- For the refactor I created two new functions called calculate_order_total and calculate_average_order_value which do exactly as they say. I replaced the long and repetitive calculations with these functions because it makes the code a lot simpler. Then I changed the "o" variable in these calculations to "order" to cause less confusion.
- I added a function called find_orders which can take a customers name and then return their list of items that they ordered. I tested this function by creating a Customer order search section and inserted one of the customers names, which shows that the output works correctly. 
