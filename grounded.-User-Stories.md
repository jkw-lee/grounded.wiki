# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Products

### Create Products

* As a logged in user, I want to be able to post a new product.
  * When I'm on the `/new-product` page:
    * I can write and submit a new product.
      * So that I can sell my products to any and all users.

### Viewing Products

* As a logged in _or_ logged out user, I want to be able to view all products.
  * When I'm on the `/products` page:
    * I can view a preview of products being sold.

### Updating Products

* As a logged in user, I want to be able to edit my products by clicking an Edit button associated with the product as the users products page.
  * When I'm on the `/products/:id`, or `/users/:id/user_products` pages:
    * I can click "Edit" to make permanent changes to products I have posted.
      * So that I can fix any errors I make in my products.

### Deleting Products

* As a logged in user, I want to be able to delete my products by clicking a Delete button associated with the product.
  * When I'm on the `/products/:id`, or `/users/:id/user_products` pages:
    * I can click "Delete" to permanently delete a product I have posted.

## Shopping Cart

### Add Products To Shopping Cart

* As a logged in user, I want to be able to add a new product to the shopping cart.
  * When I'm on the `/products` page:
    * I can add to cart a new product.
      * So that I can purchase the products.

### Viewing Shopping Cart

* As a logged in user, I want to be able to view all products in my shopping cart.
  * When I'm on the `/shopping_cart` page:
    * I can view a preview of products being purchased.

### Updating Shopping Cart

* As a logged in user, I want to be able to edit my products quantity in my shopping cart by clicking an "+" or "-" button associated with the product within the shopping carts page.
  * When I'm on the `/shopping_cart pages:
    * I can click "+" or "-" to make permanent changes to quantity of products I have added to my cart.
      * So that I can fix how much of a product I would like to buy.

* As a logged in user, I want to be able to checkout the products in my shopping cart by clicking an "Check Out" button associated with the shopping carts page.
  * When I'm on the `/shopping_cart pages:
    * I can click "Check Out" to purchase all the items in my cart and return to an empty shopping cart.
      * So that I can purchase my items.

### Deleting Products in Shopping Cart

* As a logged in user, I want to be able to delete my products in my shopping cart by clicking a Delete button associated with the product.
  * When I'm on the `/shopping_cart` pages:
    * I can click "Delete" to permanently delete a product I have added to my cart.

## Articles

### Create Articles

* As a logged in user, I want to be able to post a new article.
  * When I'm on the `/articles/current` page:
    * I can write and submit a new product by clicking on the 'list another article to share' link.
      * So that I allow any and all users to read the shared article.

### Viewing Articles

* As a logged in user, I want to be able to view all articles available.
  * When I'm on the `/articles` page:
    * I can view a preview of all articles.

### Updating Articles

* As a logged in user, I want to be able to edit my articles within the articles link by clicking an "edit articles" button on the top left hand corner.
  * When I'm on the `/articles/current` page:
    * I can click "edit" to make permanent changes to all aspects of the article.

### Deleting Articles

* As a logged in user, I want to be able to delete articles that I have uploaded by clicking a Delete button associated with the article after clicking the 'edit article' button.
  * When I'm on the `/articles/current` pages:
    * I can click "Delete" to permanently delete a article I have uploaded.