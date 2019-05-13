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