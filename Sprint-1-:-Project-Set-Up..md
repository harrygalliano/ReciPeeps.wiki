# Sprint 1

## Setting Up Test Tech - Bart and Lauren. 

For assistance with testing, We've decided to add the following to the project: 
* SimpleCov
* Rspec
* Rubocop
* Flog
* Capybara
* postgreSQL

These technologies will allow us to check our test coverage and our code quality, along with assisting with the set up of our databases. 

### To set up Rspec: 
1. Type `rspec --init` into your terminal in your project's root directory. This will create a .spec folder with a spec_helper file in it, along with a .rspec file. 
2. For more appealing test results, add `--format documentation` to the .rspec file. 
3. Add `gem 'rspec'` to your Gemfile.

### To set up SimpleCov: 
1. Add `require 'simpleCov'` and `require 'simplecov-console'`to your spec_helper.rb file.
2. Add `SimpleCov.formatter = SimpleCov::Formatter::MultiFormatter.new([
  SimpleCov::Formatter::Console,
])
SimpleCov.start 'rails'`
to the top of your spec_helper.rb file, underneath the require statements.

### To set up Rubocop: 
1. Rubocop comes with Rails, so to check that it's all working and happy, type into the terminal `rubocop` it should run and show you some corrections to be made. If you want to autocorrect, run `rubocop -a`. 

### To set up Flog: 
1. Add `gem 'rails-flog', :require => "flog"` to your Gemfile. 

### To set up Capybara: 
1. Add `gem 'capybara'` to your Gemfile, however, it should already be in there if you're using rails set up. 
2. Add `require 'capybara'` and `require 'capybara/rspec'` to your spec_helper.rb file.

### To set up PostgreSQL: 
1. Add `gem 'pg'` to your Gemfile, however, it should replace the sqlite3 gem that will already be in there if you're using rails set up. 

We had issues with our simplecov and rspec setup. To fix this, we tightened the loop to find that it was raising errors during requiring files.

## Setting up Travis.CI and Heroku - Harry and Andy.

### To set up Travis.
1. Make an account on Travis' website.
2. Link your travis account to your github account. Then add the repo that you would like to use along side with travis.
3. Make a .travis.yml file which include instructions and technologies that have to be used for in order for travis to have access to all of the information.
Here are the main parts of what we have in our .travis.yml file.

language: ruby
rvm:
- 2.6.0
before_script:
- bin/rails db:create
- bin/rails db:migrate
- bundle exec rake assets:precompile
before_install:
- gem update --system
- gem install bundler
deploy:
 run: bin/rails db:migrate
 provider: heroku
 app: recipeeps
 api_key:
   secure: Fh2foHFZ+tFgY4npkc9NLC2OIm2Mo484dcpHnvLWdwKeazHz9u2+2fiRSH7nYmXnfEk7F/OO1uzQcSoibDWm7wLvChqGj51/w3Y2HmMIEDWU7/9Qrvg5OjpQG9S99CuRx4CVyhC5pyXHi/w6JvFnzKfGm++KIafclljIuhlKo+omgvGLGiPHP5XtUlO6x7Q14Hbf7JdVSvVYsOXepFsyGo7q3uj9yH3Q7m5CfsaBJodo0fgILdV7ANMt6BFNsQg9+mkXHoN8q+DK9V7y5OkJ1s4XqPkXje943pUKkFs3F1uvvda8mkaz9x8KLMV0hUTOiEL/8J6HN5d2zF2YDA22LQGYnwE/Vh6nMGZIgBnQ8Gcx+QW3qp5ITA3RQiEE+WkBocEl6mwjhJMlKh27XXRdciXkKzvN0k6T5wh0hDYbPm/O3gSLJ3bKm5bi9LrPPUg+usQ6uH5Y+MjNsbNNi0FFml/hR0Se+KqW5CVyLtPG/toyyQO8ckomQpil4h8vXCSdfHdcL9mzkG9HWKeJG0metBOC18KRmTphEEJ6f5ernXGiurM07SCluJuaipkPCnScSz0tNqvBke/m0MMdTbzMqjKjN2Wi0K+0AnRF1qvdx5ycbxigJHaqa8yXIUlcveyXu0maLUzfGJTuXvLg4ObCbQ73QyRlzHnb6BcMxQL7jxM=
   on:
   repo: harrygalliano/ReciPeeps

### To set up Heroku.
1. Make a Heroku account and link it to your github.
2. Add the repository that you would like Heroku to deploy.
3. Get the api key (this took us a little while) and add it into the travis file in your repo. 
4. We had databases tables already set up automatically when we connected to Heroku, we reset them using the rails db:reset command.

