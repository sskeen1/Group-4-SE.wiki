# 1. As a user, I can sign up for a new account and enter my information:

- Create a sign-up form with fields for username, email, password, confirm password, and role (buyer or seller).
- Implement frontend validation of email format and password matching.
- Implement backend validation to ensure unique usernames and email.
- Hash and securely store passwords in the MySQL database.
- Upon successful sign-up, redirect the user to the login page.

# 2. As a user, I can log in to my account after it has been created and be routed to my respective page:

-  Design a login form with fields for username and password.
- Verify user credentials against stored data in the MySQL database.
- Implement session management to keep users logged in across pages using Django’s user class.
- Redirect users to their respective pages based on their role (buyer, seller, admin) upon successful login.

# 3. As a buyer, I can browse all book listings on the site:

- Fetch all book listings from the MySQL database.
- Design and implement a page to display book listings with relevant information such as title, author, and price from the corresponding listing.

# 4. As a buyer, I use the search functionality to find a specific title or author:

- Implement a search bar allowing users to search by title or author.
- Create SQL queries to search the database for relevant book listings.
- Display search results with necessary book details, prices, and ratings.
- Ensure the search functionality is easily accessible from any page on the site.

# 5. As a buyer upon finding a book I want to purchase, I can add it to my cart with a single click:

- Design a user interface to display book details and provide an "Add to Cart" button.
- Implement functionality to add selected books to the user's shopping cart.
- Update the cart summary dynamically to reflect the added items.
- Ensure the user can add multiple items to the cart.

# 6. As a buyer, the cart summary is dynamically updated to reflect the added items and allows me to review and adjust my selection at any time:

- Design a user interface to display the user’s cart with all current items.
- Implement the functionality to allow increasing, decreasing, and removing current items from cart.
- Update any cart changes inside the database.
- Ensure the cart display always matches the current state of the cart

# 7. As a buyer when satisfied with my selections, I proceed to the checkout page where the checkout page prompts me to confirm my shipping address, choose a payment method, and review my order one final time before confirmation:

- Design a checkout page with sections for shipping address, payment method selection, and order review.
- Implement validation for shipping address and payment details.
- Provide users with the option to review and edit their order before final confirmation.
- Upon confirmation, process the order and update inventory accordingly.

# 8. As a buyer when satisfied with my selections, I proceed to the checkout page where the checkout page prompts me to confirm my shipping address, choose a payment method, and review my order one final time before confirmation.:

- Create a dashboard interface for sellers upon login.
- Implement authentication to ensure only authorized users can access the seller dashboard.
- Provide links or buttons for creating new listings, viewing existing listings, and managing orders.

# 9. As a seller, I can access the listing creation process which includes fields for book details, pricing, condition, and images to showcase the book effectively:

- Design a form allowing sellers to input book details, pricing, condition, and upload images.
- Implement validation to ensure required fields are filled and data is correctly formatted.
- Store listing information in the MySQL database upon submission.
- Provide feedback to sellers upon successful listing creation.

# 10. As a seller, I can access the dashboard to view, edit, and remove listings I have created:

- Implement functionality for sellers to view, edit, and remove their listings from the dashboard.
- Ensure sellers can easily navigate through their listings and perform necessary actions.
- Update database records accordingly when edits or deletions are made.

# 11. As a seller, when a buyer places an order for one of my listed books, I receive a real-time notification:

- Implement a notification system that alerts sellers when a buyer places an order for their listed book.
- When a seller logs in check the database for any pending notifications about their sold listings.
- If a notification is found display it to the screen for the seller with information about the sold listings.
- Ensure notifications are delivered reliably and accurately to sellers.

# 12. As a seller, I can securely receive the payments after a successful sale:

- Integrate a mock payment pathway that simulates paying a seller.
- Ensure sellers receive a notification about their sales with a display of payment received.
- Implement mechanisms to handle refunds and disputes if necessary.

# 13. As an admin, upon logging in, I can view all Scamazon users and all current book listings:

- Design an admin dashboard providing access to user management and listing moderation tools.
- Implement authentication to restrict access to authorized admin users only.
- Include links or buttons for viewing users, book listings, and managing site content.

# 14. As an admin, I can adjust user's roles and information as well as ban them from the site:

- Provide admin tools to view and modify user roles, information, and ban users if necessary.
- Implement CRUD operations for user and listing management to allow admins to make necessary changes.
- Ensure changes made by admins reflect accurately in the database and user interface.

# 15. As an admin, I can remove displayed book listings from the site if I see they violate terms of service:

- Implement functionality for admins to review and remove book listings that violate terms of service.
- Provide a reporting mechanism for users to flag inappropriate listings.
- Ensure removed listings are no longer displayed to users and are appropriately handled in the database.