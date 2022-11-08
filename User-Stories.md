## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` modals to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the profile dropdown menu.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.

## Product Listings

### Create Listing

* As a logged in user, I want to be able to post new product listing.
  * When I'm on the `/new-listing` page:
    * I can write and submit a new product listing.
      * Including name, description, price, product photos, number in stock.

### Viewing Listing

* As a logged in _or_ logged out user, I want to be able to view all listings on the homepage.
  * When I'm on the `/` page:
    * I can view all the listings.
      * So that I can purchase the listings I like.

* As a logged in _or_ logged out user, I want to be able to view the details of a specific listing.
  * When I'm on the `/listings/:id` page:
    * I can view the details of the listing, as well as the associated reviews.
      * If an item's remaining quantity is less than 5, it will appear as "low in stock".
      * If an item's remaining quantity is 0, it will appear as "out of stock".
      * If I am a logged in user, I can add this listing to my shopping cart.
      * If I am not logged in, I will be prompted to log in if I wish to add item to cart.

* As a logged in user, I want to be able to view my listings by clicking on the "shop manager" icon.
  * When I'm on the `/shop-manager` page:
    * I can view all my listings.

### Updating Listing

* As a logged in user, I want to be able to edit my listing by clicking an Edit button on the "shop manager" page.
  * When I'm on the `/shop-manager` page:
    * I can click "Edit" to make permanent changes to a listing I have posted via a modal.
      * So that I can update information about my listing.

### Deleting Listing

* As a logged in user, I want to be able to delete my listing by clicking a Delete button on the "shop manager" page.
  * When I'm on the `/shop-manager` page:
    * I can click "Delete" to permanently delete a listing I have posted.
      * So that when I create a listing by accident, I can easily remove it.

## Shopping Cart

### View Cart

* As a logged in user, I want to be able to view the products in my cart.
  * When I'm on the homepage or listing details page:
    * I would like to click on the cart icon and be directed to `/cart`.
      * So I can view all the products in my cart.
      * The products in the shopping cart will persist between sessions.

### Add Products to Cart

* As a logged in user, I want to be able to add products to the shopping cart.
  * When I'm on the `/listings/:id` page:
    * I can add the "in stock" product to my cart.
      * So that I can purchase the product I like.
      * Once I clicked the "add to cart" button, the product will be successfully added to my cart. There will be a success message showing on the product detail page "You added 1 item to your cart!"
    * If I'm not logged in, the "add to cart" button will be replace with "login to purchase".
      * you will not be able to add the product to the cart until you login.
      * once you click "login to purchase" button, the "login" modal will show.

### Edit Products in Cart

* As a logged in user, I want to be able to edit my cart.
  * When I'm on the `/cart` page:
    * I can click "-" or "+" sign to add or minus the quantity of the product.
    * The subtotal for the product will change automatically according to the quantity 
    * The minimum quantity of each product will be "1"

### Deleting Product in Cart

* As a logged in user, I want to be able to delete my product by clicking a "Remove" button in my cart.
  * When I'm on the `/cart` page:
    * I can click "Remove" to permanently delete a product in my cart.
     
### Check Out

* When the shopping cart is checked out, the cart will be emptied, and the stock will be updated.
* ???? When the shopping cart is checked out, logged in users will be directed to their purchase history page under "my purchases".

## Reviews

### View Product Reviews

* As a logged in or logged out user, I want to be able to view all the reviews for a product.
  * When I'm on the `/listings/:id` page:
    * I would like to be able to view all the reviews created for a product.

### Add Product Review

* As a logged in user, I want to be able to add a review to any product.

* As a logged in user 
