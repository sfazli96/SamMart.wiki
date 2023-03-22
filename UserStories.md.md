## User Stories 

# Users 
Sign Up 
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
- When I'm on the /signup page:
       I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
       I would like the website to log me in upon successful completion of the sign-up form.
       So that I can seamlessly access the site's functionality
- When I enter invalid data on the sign-up form:
- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

- So that I can try again without needing to refill forms I entered valid data into.
# Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
- When I'm on the /login page:
      I would like to be able to enter my email and password on a clearly laid out form.
      I would like the website to log me in upon successful completion of the lob-up form.
      So that I can seamlessly access the site's functionality
- When I enter invalid data on the log-up form:
- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

- So that I can try again without needing to refill forms I entered valid data into.
# Demo User
- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
- When I'm on either the /signup or /login pages:
- I can click on a Demo User button to log me in and allow me access as a normal user.
- So that I can test the site's features and functionality without needing to stop and enter credentials.

# Log Out
- As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
- While on any page of the site: 
      I can log out of my account and be redirected to a page displaying recent FauxTweets.
      So that I can easily log out to keep my information secure.

## Prehistoric Reviews (1st feature FULL CRUD)
 Create Reviews 
- As a logged-in user, I want to be able to post a new review on the product of the prehistoric animal
- When I'm on the POST /api/product/:id/reviews (not on their own listing): 
      I can write and submit a new review.
      
 Get Reviews
- As a logged-in user or logged-out user, I want to be able to view all reviews that belong to the listing specified by id GET /api/product/:id/reviews

 Edit Prehistoric Animal Reviews
- As a logged-in user, I want to be able to edit my reviews by clicking an Edit button associated with the review anywhere that review appears. 
- When I'm on the /reviews, /reviews/:id, or /product/:id/reviews, I can click on "Edit" to make permanent changes to reviews I have posted. 
- I can also edit my review rating and it should update the average rating of all reviews whether I made 1 star or 5 stars or delete the review.

 Delete Prehistoric Animal Reviews
- A logged-in user, may delete one of their own review that they see a listing within causing a refresh/redirect DELETE /api/reviews/:id

## Shopping Cart (2nd FULL CRUD)
 Create Cart
- A logged-in user checkout a product or prehistoric animal that they want to buy so it shows in the shopping cart. POST /api/order Same post route as Orders post table.

 Get Cart
- A logged-in user can see what is in their shopping cart, but if they press checkout, the cart is empty and they can't check out anything.
- When a user is logged off while looking in their cart they CAN't checkout and purchase the order. GET /api/cart

 Edit and Remove the Cart
- Change the quantity in the cart and remove the prehistoric product/animal GET /api/cart/:id

## Favorites (3rd feature)
 Create a Favorites 
 - A logged-in user can create/post a there favorite prehistoric animal product that they want to buy later. 
 - If a different user is logged in they cant edit the favorites that another user has done.
 
 Get Favorites 
 - A logged-in user can see what is in their favorites on their my profiles page.
 - They can click on their favorites and go to the product page and checkout from there.
 - A logged-in user can have multiple favorites of prehistoric animals or products

 Edit or Remove Favorites 
 - A logged-in user can remove their favorites that they don't like or don't want.

## Prehistoric Booking (4th feature partial CRUD)
 Create a booking 
- A logged-in user can create/post a booking of a prehistoric animal for a grooming salon, POST /api/grooming/bookings

 Get all Booking or their booking 
- A logged-in user can get their current booking that they made or they can look at all the bookings. GET /api/grooming/bookings/:id

 Delete their booking 
- A logged-in user can delete an existing booking that they ONLY own. DELETE /api/grooming/bookings/:id

## Products (Only read and get, seed data)
 Get Prehistoric products/Listings/animal
- A user whether logged in or not can still view the individual product or prehistoric animals that they want to see, GET /api/products/:productId
- A user whether logged in or not can still view ALL the products or prehistoric animals, GET /api/products
- A user can't edit or delete the products or animals BUT they can make a review on it and add it to there favorites page.


## Search Prehistoric Animals(Bonus Partial)
 Get Search
- A user can search for specific types of prehistoric animals like categories, names, etc, GET /api/searchAnimals.

 Post Search (Bonus)
- A user logged in can create/post a search product POST /api/searchAnimals
 
 


