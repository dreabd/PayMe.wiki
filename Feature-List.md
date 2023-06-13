# MVP Feature List

PayMe, is a Venmo Clone in which users can create requests or receive requests for money.

## 1. Transactions
* ONLY Logged in users can CREATE a Trancaction request from another User
* Requester / Owner of Transaction Request can UPDATE and DELETE their requests ONLY  IF they have not been completed
* If the Payer side of the Transaction does not have enough money specified in the transaction inside of their current balance, they WILL be prompted to CREATE a card
* Users must create an account in order to access the transaction feature
  - They will be re-routed OR prompted to log in other wise

## 2. Cards
* ONLY logged in users can CREATE a card associated with their account
* ONLY the OWNER of a card could UPDATE, DELETE and READ the card / card's associated with their account

# Future Features
## 3. Friends
* Logged in users can CREATE a request to another user (~that's not themselves) to be friends
* Logged in users can DELETE their friendship status
* Logged in users can READ all of those who they are "friends" with

## 4. Groups
* Logged in users can CREATE groups ONLY with users they are friends with
  - ONLY the OWNER needs to be friends with everyone they want to add into the group
* ONLY the OWNER of a group can DELETE a group
* ONLY the OWNER of a group can UPDATE / ADD more people into the group

# Bonus Features
## 5. Budget / Finanace Tracker
* Logged in users can CREATE a budget in which they could list different financial goals that they have
* Logged in users can UPDATE or DELETE their budget
* Logged in access have access to READ a filtered version of their total transactions based of specific categories
* Logged in users are able to READ past budgets

## 6. Event Budgeting for Groups
* Logged in users who own a group can CREATE a budget that everyone IN the group can READ
* People who are not the owner of the group can make requests to UPDATE the budget in which the owner must approve
* ONLY the owner of a group can DELETE the group budget
