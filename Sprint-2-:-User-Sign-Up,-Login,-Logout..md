# Sprint 2

## User Accounts model - Lauren and Harry.

In order for users to have personalised access to ReciPeeps, we decided to work on account login functionality. This will allow users to see recipes, create new recipes, and have recipes attached to their account. Adding user account functionality is something Harry and I have never done before, so we both signed ourselves up to the job. We followed [this](https://www.railstutorial.org/book/sign_up) blog about Rails to set up what we needed. 

### Sign Up

In order to have a user sign up, we first needed to make a user model that will capture the data about our users. We used the command `rails generate controller Users new` to make a user controller, that would hold the CRUD methods that Rails needs to process our user data. Using this command makes a little database table about the users a db/migrate file for the users (via magic)

## Recipe Cards - Bart and Andy

### DB Table Structure

We diagramed the table structure that would back up our recipes and decided on a 3 table set up which would give the most flexibility. This translated to 3 models: recipe, ingredient, step which relate to a recipes, ingredients and steps table. A recipe has a 1 to many relationship with both ingredients and steps.

### Creating Recipe, Ingredient and Step controller (1 ingred and step per recipe)

We wrote a feature test for how a user would expect to interact with our site to create a recipe. The basic idea was create the recipe (name and description), submit this and be taken to a new ingredients page where you add one ingredient (name, value, unit) and then you are taken to a new step page (step description). Submitting the step would then take you to a show page for that new recipe that would display it. We used this feature test to drive development of the models, view and controllers, writing unit tests as we went. This wasn't too difficult.

### Adding multiple ingredients and steps (ruby)

We decided that a user would want to click a button on the ingredient/step page to generate another line of inputs (as recipe will have multiple ingredients and steps). Initially we did this with rails, so every time the button was pressed, a request was sent to the create controller which stored a 'counter' in a session and incremented it, then using this number in the view to generate more inputs. The controller was then updated to loop through groups of parameters to add multiple ingredients/steps. 

This worked but we didn't like this as a solution for two reasons: from the server perspective it meant multiple requests were required which adds undesirable to load; from the user perspective if they fill in some inputs and then decide they want to add more, the page will refresh and everything they have typed in so far will be lost.

We discussed these problems and decided both issues could be solved by using javascript in the front end to generate the extra inputs. This way the page only has to load once, and also adding new inputs does not result in the loss of data from the existing inputs.

### Adding multiple ingredients and steps (javascript)

We first tried to set up Jest for writing our JS tests but after spending a long time struggling to get the tests to import the code we decided to stick with just feature tests and come back to unit testing.

We then discovered an issue with our feature tests. Capybara wasn't running the javascript so it was testing against an incomplete web page. We eventually figured out how to mark those test scenarios as requiring JS e.g.  
`scenario 'I can add method steps to a recipe I have started to make', js: true do`.  
Then it was a case of adding selenium-webdriver to the gemfile. We hit more problems in travis with these tests and so had to configure webdriver to use chrome instead of firefox.

Finally we were able to write some javscript and we ended up with rails creating an empty form with a load of empty divs in the middle that had incrementing ids. The javascript code then initialises a counter on page load and every time the add button is pressed it calls our function which generates a new set of forms and inserts them into the div that matches the counter number. This way, existing inputs are not refreshed so data is not lost.
