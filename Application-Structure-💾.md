
## Client / server flow

* The user starts with a blank welcome page. He/she then clicks on the "sign up" button to get started. 
* The user then reaches the "Sign up" page with all kinds of input fields. User fills in the required input fields to continue.
* Then user clicks on the "Sign up" button to become a member. User has now created a profile. 
* User is then redirected to the "login" page to log in to the site with the information provided. 
* After entering his/her email and password, he/she clicks on the "login" button. Congratulations, user is now successfully logged in. 
* He/she can search for new friends or choose the games you are interested in (theoretically, not practically). 
* When he/she have done everything he/she want to do, he/she can log out of his/her account by pressing the "log out" button.
* If he/she want to delete the whole account. He/she can delete of his/her account by pressing the "delete account" button. After that, the user can't log in again before registering again.

## What is happening with data?
Data is stored into the database. I have used two collections so far. First collection is for user itself ("users") and second one is some data about game images ("games") from GamerPower API. Here I will only show the "users" collection.

First I made an userSchema.

<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/userSchema.png" width="600">

***

Here I am creating an user, if user sign up with this form, the data will stored in the database.

<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/stored-user.png" width="600">

***

And now the stored data is used in the login form by the user.

<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/using-data.png" width="600">

***

Lastly, what happens if the user wants to log out or delete their account.

<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/logout-delete-user.png" width="600">







