# Browse Book Test
-Inputs: made 5 book objects with properties labeled 0-4 and made a test buyer user

-Expected Outputs: the view to display the browse book template and populate it with all five of the books with their correct information

-Produced Outputs: matched expected outputs

# Buyer Dashboard View Test:
-Inputs: made 3 book objects with properties labeled 0-3 and made a test buyer user

-Expected Outputs: the view to display the buyer dashboard template and populate it with the correct number of books and display the correct user type

-Produced Outputs: matched expected outputs

# Browse Author View Test
-Inputs: made 5 book objects with properties labeled 0-4 and made a test buyer user

-Expected Outputs: the view to display the author dashboard template and populate it with the correct number of authors and display the correct author information

-Produced Outputs: matched expected outputs

# Author View Test
-Inputs: made 5 book objects with properties labeled 0-4, made a test buyer user, and made an extra book with the same author as book 4

-Expected Outputs: the view to display all books by a particular author on the browse books template if the author exists and to display a null author template if the author does not exist

-Produced Outputs: matched expected outputs
    
# Book View Test
-Inputs: made 2 book objects with different properties, made a test buyer, a test seller user, and made 2 listings of the first book object listed by the test seller

-Outputs: display, on the book page, all listings with correct information of the particular book if listings exist and if they don't display a help message

-Produced Outputs: matched expected outputs
   
# Add To Cart Test
-Inputs: made 2 book objects with different properties, made a test buyer, a test seller user, and made 2 listings of the first book object listed by the test seller. Posted different combinations of the listings to the users cart

-Outputs: Create cart objects for the requesting user of the listing they want

-Produced Outputs: matched expected outputs
   
# Remove From Cart Test 
-Inputs: made 2 book objects with different properties, made a test buyer, a test seller user, and made 2 listings of the first book object listed by the test seller. Also created a cart instances of each listing (2 total) for the test buyer with quantity 1 each. Posted different combinations of the listings to the users cart for removal

-Outputs: remove cart objects for the requesting user of the listing they want removed

-Produced Outputs: matched expected outputs

# Pull Cart View Test
-Inputs: made 2 book objects with different properties, made a test buyer, a test seller user, and made 2 listings of the first book object listed by the test seller. Also created a cart instances for each listing (2 total) for the test buyer with quantity 1 each. 

-Outputs: view is displaying the correct cart template and populating it with the correct number of listings with the correct information

-Produced Outputs: matched expected outputs

# Checkout Test
-Inputs: made 2 book objects with different properties, made a test buyer, a test seller user, and made 2 listings of the first book object listed by the test seller. Also created a cart instances for each listing (2 total) for the test buyer with quantity 1 each. 

-Outputs: display the checkout from when getting the page and clear cart and take down listings when posting checkout

-Produced Outputs: matched expected outputs

# Search Test
-Inputs: made 2 book objects with different properties, made a test buyer, a test seller user, and made 2 listings of the first book object listed by the test seller. Also created a cart instances for each listing (2 total) for the test buyer with quantity 1 each. Search by name, author, and isbn

-Outputs: display appropriate books on the browse books template based on search and display null template if there were no matching entries

-Produced Outputs: matched expected outputs

# Signup Test
-Inputs: routed to the signup page and created test form with test user info

-Outputs: view displays the sign up form on the correct template and signed up user is added as well as information being required appropriately

-Produced Outputs: matched expected outputs

# Router Test
-Inputs: created 3 users, a buyer, a seller, and a non type user

-Outputs: route buyer to buyer page, seller to seller page, and non type user to the signup page

-Produced Outputs: matched expected outputs

        
# Increase and Decrease Cart Test
-Inputs: made 2 book objects with different properties, made a test buyer, a test seller user, and made 2 listings of the first book object listed by the test seller. Also created a cart instances for each listing (2 total) for the test buyer with quantity 1 each.

-Outputs: increase or decrease cart quantity appropriately, delete cart object if quantity is 0, and don't allow increasing quantity if there are not enough in the listing

-Produced Outputs: matched expected outputs