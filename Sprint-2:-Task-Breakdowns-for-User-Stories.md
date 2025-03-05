## U0001 & U0002 (Users #1 and Users #2) - Users of Any Role Should be able to Create an Account and Log In/Out of their Accounts to Perform their Roles
1. Create a log in screen prompting users to create an account or enter their existing username and password to enter
2. If logging in, validate to see if credentials are correct
      - If username and/or password are correct, continue forward to the site
      - Else, if username and/or password are incorrect, display an invalid login message informing user that the login process has failed
3. If creating an account, send user to a new page asking them to create a username and password
      - If user inputs an invalid email or the password doesn't meet the criteria, display an error message saying email and/or password are invalid
      - If user inputs a valid username and password, continue back to the login page
3. Show the site with user's adjusted settings and data that matches their specific role
4. Provide a way for users to log out of their accounts

***

## B0001 & B0002 & B0003 (Buyer #1, Buyer #2, Buyer #3) - Buyers Should be Able to Search for Specific Products Using Key Words and Categories 
1. Create a search bar for users to type key words to search for
2. Implement search filters and sorting options
3. Implement different categories for different products (price, ratings, etc.)
4. Allow buyers to choose from a range of categories 
5. Display list of products, showing images of product, rating, and brief description of the product based on chosen category or key words in search bar

***

## B0004 & B0005 (Buyer #4 and Buyer #5) - Should be Able to Add Items to Cart and Proceed to Checkout to Purchase Products
1. Create a shopping cart button
2. Implement a button that allows buyers to add items to cart
3. Displays number of items within cart
4. Inside cart should display number of items purchased, total cost, quantities, and product details
5. Allow users to change the quantity of a specific item within the cart
6. Implement a checkout function which brings buyers to the payment page
7. Sends buyers to a payment page, allowing users to either input payment information (card, PayPal, etc.) and shipping address or reuse previous payment method and shipping address
8. Send buyers to order confirmation page to confirm order details

***

## B0006 (Buyer #6) - Buyers Should be Able to Compare Products
1. Create a compare button on items listing
2. Implement a way for buyers to be able to add items to comparison
3. Display the differences of all products up for comparison (price, rating, components, etc.)

***
## B0007 (Buyer #7) - Buyers Should be Able to Return Purchased Products
1. Create an "Orders" button that sends users to a page listing their past orders 
2. Implement a "Return" button next to the orders that can be returned
3. Display message asking for the reason why the Buyer is requesting to return product
4. Display a confirmation message after the return goes through

***

## S0001 (Seller #1) - Sellers Should be Able to Add Items to the Listing
1. Add a "Add Product" button to allow sellers to add an item for listing
2. Send Seller to a different page about the new item's information, allowing them to enter information about the product (price, description, image, etc.)
3. Add a "Save" and "Save as Draft" button on page to send the item to listing or to save it to edit later
4. Add a "Cancel" button to allow Seller to cancel adding new item
5. Display a confirmation message and take Seller back to main page
6. Display item on listing for Buyers to look at

***

## S0002 (Seller #2) - Sellers Should be Able to Edit Items on Listing
1. Add a "Edit Product" button next to their list of current products on listing
2. Send Seller to a new page showing all the information on the product
3. Add a "Save" button to the page for Sellers to save any changes
4. Add a "Cancel" button to revert changes back to how they were
5. Display confirmation that changes were made or reverted, depending if the Seller saved changes or canceled
       - If changes were made, display product on listing with new information

***

## S0003 (Seller #3) - Sellers Should be Able to Receive Payments for Items Purchased by Buyers
1. Create a "Payment Information" button that sends the Seller to a different page
2. Create an "Edit Information" button on the new page that prompts Sellers to verify their payment information
3. Verify payment method
4. If buyer purchased product from seller, send payment to Seller's payment information

***

## S0004 (Seller #4) - Sellers Should be Able to View All Orders of their Product
1. Create an "Orders" button, sending Sellers to a different page
2. Display list of orders Buyers made towards their product

***

## A0001 (Admin #1) - Administrators Should be Able to Manage User Accounts
1. Create a search bar function
2. Implement a search function that takes in keywords
3. Display search results, including user's name and their activity
4. Create a separate page for user's activity, showing their history, past orders, etc.
5. Implement a block and accept button that allows the administrator to approve or block new and existing users

***

## A0002 (Admin #2) - Administrators Should be Able to Manage Products
1. Create a search bar function
2. Implement search filters that sort based on different categories (price, rating, etc.)
3. Display the products found in search results and their price, image, description, etc.
4. Implement an add, delete, and edit function that allows administrators to modify the products and decide if it is acceptable to be on the listings

***

## A0003 (Admin #3) - Administrators Should be Able to Monitor Orders
1. Implement an orders page displaying all orders
2. Create a search bar function
3. Display search results based on orders made by a specific user
4. Implement a flagging function that allows administrators to flag specific orders 


