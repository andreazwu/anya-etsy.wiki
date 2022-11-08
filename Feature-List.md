## 1. New account creation, log in, log out, and guest/demo login

* New users can register a new account using username, email, and password. Registration form includes data validations for all fields.
* Returning users can log in to their account with valid credentials.
* Users can use a demo log in to try the site.
* Users can browse the site without logging in, but can't use certain features such as listing an item for sale, adding items to the shopping cart or leaving a review. 
* Logged out users are directed to the home page.

## 2. Product Listings

* Logged in users can list products to sell; on successful submission, logged in users will be directed to "shop manager" page.
* Logged in users can view all their listings under "shop manager".
* Logged in users can edit and delete their own product listings under "shop manager".
* Users can view product listings and product details without logging in, but they will not be able to add items to the shopping cart.
* Items will appear as "out of stock" when the quantity remaining is 0.

## 3. Shopping Cart

* A shopping cart will persist between sessions.
* Logged in users can see all items in their shopping cart.
* Logged in users can add items (that they do not own) in their shopping cart.
* Logged in users can update quantity of items in their shopping cart.
* Logged in users can delete items in their shopping cart.
* When the shopping cart is checked out, the cart will be emptied, and the stock will be updated.
* ???? When the shopping cart is checked out, logged in users will be directed to their purchase history page under "my purchases".

## 4. Reviews

* Logged in users can post reviews on a product (???? they have purchased, and they are not the owner of the product), including a star rating (1-5) and an optional comment.
* Logged in users can view all their reviews under "my reviews".
* Logged in users can edit and delete their own reviews under "my reviews".
* All users can view reviews on a product.

## 5. Search

* All users can search for products via keyword (case insensitive).

## 6. (Bonus, prioritize) Purchases

* Logged in users can view all their purchases under "my purchases". (???? "purchases and reviews").
* Logged in users can cancel their order before it is dispatched under "my purchases".
* ???? Logged in users can contact seller if there is a problem with their order. (???? Modal linked to seller email).

## 7. (Bonus) Messaging

* Logged in users can message the store owner from the product detail page.
* ???? Logged in users can message the store owner from the "purchases and reviews" page.
* Logged in users can go to the "message" page to manage their conversations.
* ???? Websocket something something ????

## 8. (Bonus) Favorites

* Logged in users can save product listings to their favorites.

## 9. (Bonus) Store

