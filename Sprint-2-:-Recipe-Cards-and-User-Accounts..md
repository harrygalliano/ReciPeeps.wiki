# Sprint 2

## User Accounts model - Lauren and Harry.

In order for users to have personalised access to ReciPeeps, we decided to work on account login functionality. This will allow users to see recipes, create new recipes, and have recipes attached to their account. Adding user account functionality is something Harry and I have never done before, so we both signed ourselves up to the job. We followed [this](https://www.railstutorial.org/book/sign_up) blog about Rails to set up what we needed. 

### Modelling Users

In order to have a user sign up, we first needed to make a user model that will capture the data about our users. We used the command `rails generate controller Users new` to make a user controller, that would hold the CRUD methods that Rails needs to process our user data. Using this command makes a little database table (along with other bunches of files) about the users a db/migrate file for the users (via magic - I'ma take a stab at the fact that if you ask for users, rails knows that you want a name and an email by default). The db/migrate files depict a timestamped transcript of what was added to the db in incremental steps, so every little thing you add, in little steps. Every time you add to the database, you'll get a new migrations file with the things you've added. Once your controller command makes your transcripts, use `rails db:migrate` to actually make the changes happen.

Next step is to validate users, we don't want just any old accounts signing up - they've got to be real. What we needed to do is set up some specifications that the user's details have to abide by. Cause we added rspec, rails made a spec file for our model. We added some tests in there, and 'red to green'ed' our requirements. We created a load of tests to ensure that our user: 

* had all details
* had a legit email (with an @ sign) 
* had a password longer than 6 characters long
* had a matching password and password confirmation
* accepted an email that had caps in them

In order to pass these requirements, our user model looks like this: 

```class User < ApplicationRecord
  # before_save { self.email = email.downcase! }
  validates :name,  presence: true, length: { maximum: 20 }
 VALID_EMAIL_REGEX = /@/
 validates :email, presence: true, length: { maximum: 60 },
                   format: { with: VALID_EMAIL_REGEX },
                   uniqueness: { case_sensitive: false }

  has_secure_password
  validates :password, presence: true, length: { minimum: 6 }
end
```

What's happening here, is that the `validates` is another one of rails' magic methods. The presence: true part checks that it's not null, and the other features do their thing (I feel its rather self explanatory). One thing I will explain is the Regex as it's cool. Basically, the email regex is a set of requirements that an email can/ has to contain. We originally had a super long one but it caused us a little trouble, so in the end, we settled for just an @ sign. After we added all these components in, our tests on name, and email passed so all was dandy. 

The next step following this, was to make a secure password. At the end of our user model, we have a line of code saying `has_secure_password`, and this is another rails method. This method allows a securely hashed password_digest attribute to be added to the database, helps the validation of the password / passowerd_confirmation, and adds an authenticate method which returns whether the user's password is correct or not. To make the changes to the database that this method needs, we ran `rails generate migration add_password_digest_to_users password_digest:string`. This made us a new migration with the new imposed changes, and running `rails db:migrate` made that change happen. The rails method `has_secure_password` uses a function called bcrypt, which makes your passwords a super long and hard to hack string. we added `gem 'bcrypt'` into our gemfile and ran `bundle install` to add this gem to our local repo. After refactoring our tests a bit, they were all passing for a secure password. To make sure all of this worked in functionality, we used `rails console` to actually make a new account and add it to our db. You could see in Table Plus (a program that makes looking at db's easy) that the password was incrypted and super long. 

### Sign Up

So all is well, our program knows about a user, and if we make one, it adds it to the DB. However, it's not too useful if our users can't actually sign up on their own accord. The next step is to make the signup functionality on our app. 

First of all, We need to add the `resources :users` to the config/routes.rb file. What this does is gives our users all the RESTful routes it needs (REST standing for Representational State Transfer)... basically, it gives you all the CRUD routes for your Users controller. This routing is pretty cool cause it basically links up a URL to an action for you. 

Next we use the app/views/users/show.html.erb file that Rails has made for us, and we put in `<%= @user.name %>, <%= @user.email %>`. This will just give us a simple page showing our user info. Next, we go to the users_controller which is in charge of routing everything to where it needs to be. Under the show method, we added `@user = User.find(params[:id])`. Here we are making an instance variable which can be accessed by our show page. The value of this user is the current user's id. We also added a Gravitar to the show page, which assigns a picture to a users email, so that it follows them around the site. This was just for showing purposes.

After this, we need to set up the routes for making a new user. We go back to the users_controller, and add `@user = User.new` to the new method in there. This basically assigns whatever is attached to the @user, to a new instance of user. To collect details, we'll need a form. So in app/views/users/new.html.erb, we'll add this form: 

```
<% provide(:title, 'Sign up') %>
<h1>Sign up</h1>

<div class="row">
  <div class="col-md-6 col-md-offset-3">
    <%= form_for(@user) do |f| %>
      <%= f.label :name %>
      <%= f.text_field :name %>

      <%= f.label :email %>
      <%= f.email_field :email %>

      <%= f.label :password %>
      <%= f.password_field :password %>

      <%= f.label :password_confirmation, "Confirmation" %>
      <%= f.password_field :password_confirmation %>

      <%= f.submit "Create my account", class: "btn btn-primary" %>
    <% end %>
  </div>
</div>
``` 
This form collects the details and assigns them to the params for @user, which then gets made into an actual user which is cool. 

We need to be able to cater for unsuccessful signups, seeing as we have a few restrictions. We wrote up a few feature and unit tests to make sure that only successful signups were saved, and that unsuccessful signups flashed a few errors. To do this, we'll adapt the controller to have an if statement that deals with the two alternatives. To do this, we added: 

```  def create
    @user = User.new(user_params)
    if @user.save
      flash[:success] = "Welcome to Recipeeps!"
      redirect_to '/login'
    else
      render 'new'
    end
  end

  private

    def user_params
      params.require(:user).permit(:name, :email, :password, :password_confirmation)
    end
``` 
to the users controller. This allows us to save the successful signups with the correct information, and reload the page if it's not successful. In further depth, the user_params makes sure that only the data we want gets put forward to be saved, and can only be saved if we have all these parameters. We then made some additions to our sign up form, that flash a little built-in rails error if the params are empty ( add `class: 'form-control'` to the end of your text fields) and flash successful signup when you're in! After ensuring all tests were passing, we were able to move on to logging in.  

### Logging in and out

To log in and out, we needed to add sessions into the mix. This would allow an existing user to sign back into their account. Following the draft up of a few controller unit/ feature tests, we started the code to make what we need. To do this, we generated a sessions controller that would be responsible for managing logging in and out and added the following routes to our routes.rb file: 

```  get    '/login',   to: 'sessions#new'
  post   '/login',   to: 'sessions#create'
  delete '/logout',  to: 'sessions#destroy'
``` 
This basically routes the urls to their corresponding methods (More rails magic). The next step is to make a view for the user log in form, to do this we added in another form to the app/views/sessions/new.html.erb file (similar to the last one). This results in a params hash which we'll use to authenticate the user. We added in this code: 

```  def create
    user = User.find_by(email: params[:session][:email].downcase)
    if user && user.authenticate(params[:session][:password])
      log_in user
      redirect_to user
    else
      flash[:danger] = 'Invalid email/password combination'
      redirect_to '/login'
    end
  end

  def destroy
    log_out
    redirect_to '/login'
  end
```
And what this does is take the user params from the form and compare them against the ones we have in the database, and deal with the request depending on the outcome of user.authenticate We have some helper methods in here such as log_in and log_out, they're defined in the sessions helper files and they basically do what they say. To make the sessions helpers work, you'll need to put `include SessionsHelper` in the application_controller.rb file. All that needed to be done after this was to link up the buttons and such in our views to these methods, and the rest is magic. 


## Recipe Cards - Bart and Andy

### DB Table Structure

We diagramed the table structure that would back up our recipes and decided on a 3 table set up which would give the most flexibility. This translated to 3 models: recipe, ingredient, a step which relate to a recipes, ingredients and steps table. A recipe has a 1 to many relationships with both ingredients and steps.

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
