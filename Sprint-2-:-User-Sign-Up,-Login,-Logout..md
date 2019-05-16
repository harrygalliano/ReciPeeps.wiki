# Sprint 2

## User Accounts model - Lauren and Harry.

In order for users to have personalised access to ReciPeeps, we decided to work on account login functionality. This will allow users to see recipes, create new recipes, and have recipes attached to their account. Adding user account functionality is something Harry and I have never done before, so we both signed ourselves up to the job. We followed [this](https://www.railstutorial.org/book/sign_up) blog about Rails to set up what we needed. 

### Sign Up

In order to have a user sign up, we first needed to make a user model that will capture the data about our users. We used the command `rails generate controller Users new` to make a user controller, that would hold the CRUD methods that Rails needs to process our user data. Using this command makes a little database table about the users a db/migrate file for the users (via magic)