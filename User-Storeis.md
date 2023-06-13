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


## Transactions

### Create Request Transactions
* As a logged in user, I want to be able to Request Money.
  * When I'm on the `/transactions/new` page:
    * I can send a request to another user for money.
        * So that I can receive the money that the other user owes me 
    * Like wise I can complete transactions received from other users

### Viewing Transactions

* As a logged in user, I want to be able to view my recent transaction.
  * When I'm on the `/user/:userid` page:
    * I can view the ten most recent transactions that I made.
      * That way can I rememeber if I got compensated for paying for specific products or if I paid another user for their product

* As a logged in user, I want to be able to view a specific Transactioin.
  * When I'm on the `/transactions/:id` page:
    * I can view the content of the Transaction including the amount, description and a link to the other user's profile.

### Updating Request Transactions
* As a logged in user, I want to be able to edit Transactions that have not been completed yet 
  * When I'm on the '/transactions/:id' page or viewing my incompleted transactions, I can "edit" the transaction's details
    * That way I could fix any errors I make in my Request Transactions

### Updating / Completing Request Transactions:
* As a logged in user, I want to be able to complete payment requests that are associated with me. 
* If I have enough money in my BALANCE or have a CARD associated to my account, I can fullfill that request 
    

### Deleting Transactions

* As a logged in user, I want to be able to cancel my request transaction from another user ONLY if they have not been completed
  * When I'm on the `/user/:id/transactions` page I can permanently delete any mistaken transaction requests I made


## Cards
### Creating a Card
* As a logged in user, I can add an associated card to my account that I could use to fullfill requests IF my balance is not enough.
    * I could do so on the `/user/cards` page
### Viewing my Cards
* As a logged in user and owner, I can view all the cards in which I added 
    * I could do so on the `/user/cards` to view all the cards associated with the user
* Thus, if I wanted to view the details of a specific card, I could do so on the page `/user/cards/:cardId`
### Updating a Card
* As a logged in user and owner of a card, I can update information of a card
    * I could do so on the `/user/cards/:cardId` page where the previous card information will filled in 
### Deleting  a Card
* As a logged in user and owner of a card, I can delete a card that I no longer want
    * I could do so on on the `user/cards/:cardId` page
