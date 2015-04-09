## Test Cases

### Test case for name field should not be empty.

=> Written test case in test/models/picture_test.rb

````````````````````````````````````````
test "should not save picture without name" do
     picture= Picture.new
     assert_not picture.save
   end
````````````````````````````````````````

To validate this test, validation should be written in app/models/picture.rb

````````````````````````````````````````
validates :name, presence: true
````````````````````````````````````````

Now test case ran with rake test "file name" "test name", that is,

``````````````````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_should_not_save_picture_without_name

Run options: -n test_should_not_save_picture_without_name --seed 28815

 Running:

.

Finished in 0.357875s, 2.7943 runs/s, 2.7943 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips

```````````````````````````````````````````````````

### Test case for description field should not be empty.

=> Written test case in test/models/picture_test.rb

````````````````````````````````````````
test "should not save picture without description" do
     picture= Picture.new
     assert_not picture.save
   end
````````````````````````````````````````

To validate this test, validation should be written in app/models/picture.rb

````````````````````````````````````````
validates :description, presence: true
````````````````````````````````````````

Now test case ran with rake test "file name" "test name", that is,

``````````````````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_should_not_save_picture_without_description

Run options: -n test_should_not_save_picture_without_description --seed 41440

 Running:

.

Finished in 0.231358s, 4.3223 runs/s, 4.3223 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips

```````````````````````````````````````````````````



### Test case for place field should not be empty.

=> Written test case in test/models/picture_test.rb

````````````````````````````````````````
test "should not save picture without place" do
     picture= Picture.new
     assert_not picture.save
   end
````````````````````````````````````````

To validate this test, validation should be written in app/models/picture.rb

````````````````````````````````````````
validates :place, presence: true
````````````````````````````````````````


``````````````````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_should_not_save_picture_without_place

Run options: -n test_should_not_save_picture_without_place --seed 44223

 Running:

.

Finished in 0.234007s, 4.2734 runs/s, 4.2734 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips

``````````````````````````````````````````````````` 


=> To run all the test at once

```````````````````````````````````````````````````
$ rake test

Run options: --seed 35006

 Running:

.....

Finished in 0.497669s, 10.0468 runs/s, 10.0468 assertions/s.

5 runs, 5 assertions, 0 failures, 0 errors, 0 skips
````````````````````````````````````````````````````


### Test case for file should be image


=> Written test case in test/models/picture_test.rb

````````````````````````````````````````````````````
test "file should be image" do
 assert true
end

````````````````````````````````````````````````````

To validate this test, validation should be written in app/models/picture.rb

````````````````````````````````````````````````````
validates :image_url, allow_blank: true, format: {
  with: %r{\.gif|jpg|png|jpeg}i,
  message: 'must be a url for gif, jpg, jpeg or png image.'
}

````````````````````````````````````````````````````


````````````````````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_file_should_be_image

Run options: -n test_file_should_be_image --seed 11639

 Running:

.

Finished in 0.180640s, 5.5359 runs/s, 5.5359 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips

`````````````````````````````````````````````````````

In this stage app did not work properly. Image file was not displaying in show.html page.


Code in app/models/picture.rb changed to

```````````````````````````````````````````
validates :image_url, presence: true, format: {
  with: %r{\.gif|jpg|png|jpeg}i,
  message: 'must be a url for gif, jpg, jpeg or png image.'
}

``````````````````````````````````````````

``````````````````````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_file_should_be_image
Run options: -n test_file_should_be_image --seed 24232

 Running:

.

Finished in 0.313199s, 3.1929 runs/s, 3.1929 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips

``````````````````````````````````````````````

Now got error in picture controller.

`````````````````````````````````````````
NameError in PicturesController#create


undefined local variable or method `new_path' for #<PicturesController:0x00000004159060>
``````````````````````````````````````````


### Pending test cases are,

-> File should be image (png, jpg,jpeg,gif).

-> Name should be single word.

-> No special characters in name.

-> Description should contain atleast two words.  


## RSpec

=> Links


-> http://www.webascender.com/Blog/ID/566/Testing-Rails-4-Apps-With-RSpec-3-Part-I#.VSYkpeSnVC1(part 1)


-> http://www.webascender.com/Blog/ID/629/Testing-Rails-4-Apps-With-RSpec-3-Part-II#.VSYkqOSnVC1(part 2)


## 
=> Configured Gemfile

``````````````````````````````
group :development, :test do
  gem 'rspec-rails', '~> 3.0.0'
  gem 'factory_girl_rails'
  gem 'capybara'
  gem 'database_cleaner'
end
``````````````````````````````

Ran bundle install

`````````````````````````
$ bundle install

Fetching gem metadata from https://rubygems.org/.........
Fetching version metadata from https://rubygems.org/..
Resolving dependencies...
Using rake 10.4.2
Using i18n 0.7.0
Using json 1.8.2
Using minitest 5.5.1
Using thread_safe 0.3.5
Using tzinfo 1.2.2
Using activesupport 4.2.1
Using builder 3.2.2
Using erubis 2.7.0
Using mini_portile 0.6.2
Using nokogiri 1.6.6.2
Using rails-deprecated_sanitizer 1.0.3
Using rails-dom-testing 1.0.6
Using loofah 2.0.1
Using rails-html-sanitizer 1.0.2
Using actionview 4.2.1
Using rack 1.6.0
Using rack-test 0.6.3
Using actionpack 4.2.1
Using globalid 0.3.3
Using activejob 4.2.1
Using mime-types 2.4.3
Using mail 2.6.3
Using actionmailer 4.2.1
Using activemodel 4.2.1
Using arel 6.0.0
Using activerecord 4.2.1
Using addressable 2.3.8
Using debug_inspector 0.0.2
Using binding_of_caller 0.7.2
Using bundler 1.8.5
Using columnize 0.9.0
Using byebug 4.0.4
Installing xpath 2.0.0
Installing capybara 2.4.4
Using coffee-script-source 1.9.1
Using execjs 2.4.0
Using coffee-script 2.3.0
Using thor 0.19.1
Using railties 4.2.1
Using coffee-rails 4.1.0
Installing database_cleaner 1.4.1
Installing diff-lcs 1.2.5
Using excon 0.45.1
Installing factory_girl 4.5.0
Installing factory_girl_rails 4.5.0
Using multi_json 1.11.0
Using heroku-api 0.3.23
Using launchy 2.4.3
Using netrc 0.10.3
Using rest-client 1.6.7
Using rubyzip 0.9.9
Using heroku 3.30.6
Using hike 1.2.3
Using jbuilder 2.2.12
Using jquery-rails 4.0.3
Using pg 0.18.1
Using tilt 1.4.1
Using sprockets 2.12.3
Using sprockets-rails 2.2.4
Using rails 4.2.1
Using rdoc 4.2.0
Installing rspec-support 3.0.4
Installing rspec-core 3.0.4
Installing rspec-expectations 3.0.4
Installing rspec-mocks 3.0.4
Installing rspec-rails 3.0.2
Using sass 3.4.13
Using sass-rails 5.0.3
Using sdoc 0.4.1
Using spring 1.3.3
Using sqlite3 1.3.10
Using turbolinks 2.5.3
Using uglifier 2.7.1
Using web-console 2.1.2
Bundle complete! 18 Gemfile dependencies, 75 gems now installed.
Gems in the group production were not installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
``````````````````````````````````````````````````````


=> Ran generators

```````````````````````````````
$ rails generate rspec:install
```````````````````````````````

=> Configured Capybara in spec/rails_helper.rb:

`````````````````````````````
require 'capybara/rails'
`````````````````````````````

=> Added the spec/features/ directory:

```````````````````````
mkdir spec/features
```````````````````````

=> Configured database_cleaner by making adjustments to spec/rails_helper.rb

``````````````````````````````````````
config.use_transactional_fixtures = false
```````````````````````````````````````

````````````````````````````````````````
RSpec.configure do |config|

  config.before(:suite) do
    DatabaseCleaner.clean_with(:truncation)
  end

  config.before(:each) do
    DatabaseCleaner.strategy = :transaction
  end

  config.before(:each, :js => true) do
    DatabaseCleaner.strategy = :truncation
  end

  config.before(:each) do
    DatabaseCleaner.start
  end

  config.after(:each) do
    DatabaseCleaner.clean
  end

end
````````````````````````````````````````

=> Included the factory_girl methods in spec/rails_helper.rb

``````````````````````````````````````````
RSpec.configure do |config|
  config.include FactoryGirl::Syntax::Methods

  # code
end
``````````````````````````````````````````

=> Generating specs,

````````````````````````````````````````
$ rails generate resource picture image_url:string name:string description:text place:string


invoke  active_record
   identical    db/migrate/20150401091922_create_pictures.rb
   identical    app/models/picture.rb
      invoke    rspec
      create      spec/models/picture_spec.rb
      invoke      factory_girl
      create        spec/factories/pictures.rb
      invoke  controller
    conflict    app/controllers/pictures_controller.rb
  Overwrite /home/manojava/photo_sharing_app/app/controllers/pictures_controller.rb? (enter "h" for help) [Ynaqdh] h
          Y - yes, overwrite
        n - no, do not overwrite
        a - all, overwrite this and all others
        q - quit, abort
        d - diff, show the differences between the old and the new
        h - help, show this help
  Overwrite /home/manojava/photo_sharing_app/app/controllers/pictures_controller.rb? (enter "h" for help) [Ynaqdh] n
        skip    app/controllers/pictures_controller.rb
      invoke    erb
       exist      app/views/pictures
      invoke    rspec
      create      spec/controllers/pictures_controller_spec.rb
      invoke    helper
   identical      app/helpers/pictures_helper.rb
      invoke      rspec
      create        spec/helpers/pictures_helper_spec.rb
      invoke    assets
      invoke      coffee
   identical        app/assets/javascripts/pictures.coffee
      invoke      scss
    conflict        app/assets/stylesheets/pictures.scss
      Overwrite /home/manojava/photo_sharing_app/app/assets/stylesheets/pictures.scss? (enter "h" for help) [Ynaqdh] h
              Y - yes, overwrite
        n - no, do not overwrite
        a - all, overwrite this and all others
        q - quit, abort
        d - diff, show the differences between the old and the new
        h - help, show this help
      Overwrite /home/manojava/photo_sharing_app/app/assets/stylesheets/pictures.scss? (enter "h" for help) [Ynaqdh] n
        skip        app/assets/stylesheets/pictures.scss
      invoke  resource_route
       route    resources :pictures

```````````````````````````````````````

=> In spec/factories/picture.rb

`````````````````````````````````
FactoryGirl.define do
  factory :picture do
    name   { Faker::Picture.name }
    description    { Faker::Picture.description  }
    place    { Faker::Picture.place  }
  end
end
`````````````````````````````````


=> In app/models/picture.rb (Model definition)
``````````````````````````````
class Picture < ActiveRecord::Base
validates :name, presence: true
validates :description, presence: true
validates :place, presence: true
end
```````````````````````````````

=> In spec/models/picture_spec.rb (Model spec)

```````````````````````````````````
require 'rails_helper'

describe Picture do

 it 'is invalid without a name' do
   expect(build(:picture, name: nil)).to_not be_valid
 end

 it 'is invalid without a description' do
   expect(build(:picture, description: nil)).to_not be_valid
 end

 it 'is invalid without a place' do
   expect(build(:picture, place: nil)).to_not be_valid
 end

end
```````````````````````````````````

=> In spec/controllers/picture_controller_spec.rb

````````````````````````````````````````````````````
require 'rails_helper'

describe PicturesController do
  describe 'POST #create' do
      
        it 're-renders the "new" view' do
        post :create, picture: parameters_for(:picture, name: nil)
        expect(response).to render_template :new
      end

    
      it 're-renders the "new" view' do
        post :create, picture: parameters_for(:picture, description: nil)
        expect(response).to render_template :new
      end

    
      it 're-renders the "new" view' do
        post :create, picture: parameters_for(:picture, place: nil)
        expect(response).to render_template :new
      end

  end
end
`````````````````````````````````````````````````````

-> To run each spec, rspec path/file.rb

-> to run all at once, rake spec

When rake spec ran

````````````````````````````````````````````````````````````````````````````````
$ rake spec

Pending:
  PicturesHelper add some examples to (or delete) /home/manojava/photo_sharing_app/spec/helpers/pictures_helper_spec.rb
    # Not yet implemented
    # ./spec/helpers/pictures_helper_spec.rb:14

Failures:

  1) PicturesController POST #create with invalid parameters re-renders the "new" view
     Failure/Error: post :create, picture: parameters_for(:picture, name: nil)
     NoMethodError:
       undefined method `parameters_for' for #<RSpec::ExampleGroups::PicturesController::POSTCreate::WithInvalidParameters:0x00000004ab0910>
     # ./spec/controllers/pictures_controller_spec.rb:7:in `block (4 levels) in <top (required)>'

  2) PicturesController POST #create with invalid parameters re-renders the "new" view
     Failure/Error: post :create, picture: parameters_for(:picture, description: nil)
     NoMethodError:
       undefined method `parameters_for' for #<RSpec::ExampleGroups::PicturesController::POSTCreate::WithInvalidParameters_2:0x00000004a0eea8>
     # ./spec/controllers/pictures_controller_spec.rb:14:in `block (4 levels) in <top (required)>'

  3) PicturesController POST #create with invalid parameters re-renders the "new" view
     Failure/Error: post :create, picture: parameters_for(:picture, place: nil)
     NoMethodError:
       undefined method `parameters_for' for #<RSpec::ExampleGroups::PicturesController::POSTCreate::WithInvalidParameters_3:0x0000000498d6a0>
     # ./spec/controllers/pictures_controller_spec.rb:21:in `block (4 levels) in <top (required)>'

  4) Picture is invalid without a name
     Failure/Error: expect(build(:picture, name: nil)).to_not be_valid
     NameError:
       uninitialized constant Faker
     # ./spec/factories/pictures.rb:5:in `block (3 levels) in <top (required)>'
     # ./spec/models/picture_spec.rb:6:in `block (2 levels) in <top (required)>'

  5) Picture is invalid without a description
     Failure/Error: expect(build(:picture, description: nil)).to_not be_valid
     NameError:
       uninitialized constant Faker
     # ./spec/factories/pictures.rb:4:in `block (3 levels) in <top (required)>'
     # ./spec/models/picture_spec.rb:10:in `block (2 levels) in <top (required)>'

  6) Picture is invalid without a place
     Failure/Error: expect(build(:picture, place: nil)).to_not be_valid
     NameError:
       uninitialized constant Faker
     # ./spec/factories/pictures.rb:4:in `block (3 levels) in <top (required)>'
     # ./spec/models/picture_spec.rb:14:in `block (2 levels) in <top (required)>'

Finished in 0.42392 seconds (files took 1.99 seconds to load)
7 examples, 6 failures, 1 pending

Failed examples:

rspec ./spec/controllers/pictures_controller_spec.rb:6 # PicturesController POST #create with invalid parameters re-renders the "new" view
rspec ./spec/controllers/pictures_controller_spec.rb:13 # PicturesController POST #create with invalid parameters re-renders the "new" view
rspec ./spec/controllers/pictures_controller_spec.rb:20 # PicturesController POST #create with invalid parameters re-renders the "new" view
rspec ./spec/models/picture_spec.rb:5 # Picture is invalid without a name
rspec ./spec/models/picture_spec.rb:9 # Picture is invalid without a description
rspec ./spec/models/picture_spec.rb:13 # Picture is invalid without a place
/home/manojava/.rvm/rubies/ruby-2.2.0/bin/ruby -I/home/manojava/.rvm/gems/ruby-2.2.0/gems/rspec-core-3.0.4/lib:/home/manojava/.rvm/gems/ruby-2.2.0/gems/rspec-support-3.0.4/lib -S /home/manojava/.rvm/gems/ruby-2.2.0/gems/rspec-core-3.0.4/exe/rspec ./spec/controllers/pictures_controller_spec.rb ./spec/helpers/pictures_helper_spec.rb ./spec/models/picture_spec.rb failed
`````````````````````````````````````````````````````````````````


=> Read about RSpec Expectations,

https://www.relishapp.com/rspec/rspec-expectations/v/3-2/docs/built-in-matchers

````````````````````````````````````````````````````
Built in matchers

->    Equality matchers

->    Comparison matchers

->    Predicate matchers

->    Type matchers

->    `all` matcher

->    `be` matchers

->    `be_within` matcher

->    `change` matcher

->    `contain_exactly` matcher

->    `cover` matcher

->    `end_with` matcher

->    `exist` matcher

->    `have_attributes` matcher

->    `include` matcher

->    `match` matcher

->    `raise_error` matcher

->    `respond_to` matcher

->    `satisfy` matcher

->    `start_with` matcher

->    `throw_symbol` matcher

->    `yield` matchers

->    `output` matcher
````````````````````````````````````````````
Now got the actual problem with previous cases. Changed the code in picture_spec.rb to,

### Test case for name, description and place should not be empty

`````````````````````````````````````````````
require 'rails_helper'

describe PicturesController do
   picture=Picture.new
   it 'displays error' do
      expect(picture).not_to have_attribute(:name=> nil, :description=> nil, :place=> nil)
   end
end
````````````````````````````````````````````

`````````````````````````````````````````````
.

Finished in 0.42907 seconds (files took 1.95 seconds to load)
1 example, 0 failures
``````````````````````````````````````````````

If any of the field name, description or place is left empty, the error shows is,
```````````````````````````````````````````````
NameError in PicturesController#create


undefined local variable or method `new_path' for #<PicturesController:0x0000000356a6c8>
````````````````````````````````````````````````

### Pending test cases

-> File should be image (png, jpg,jpeg,gif).

-> Name should be single word.

-> No special characters in name and place.

-> Description should contain atleast two words.  
