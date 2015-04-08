=> Picture creation document updated to,


-> To update the particular data, click on Edit link. Now control goes to edit method of the controller and redirects to /picture/"id".


Parameters passed from browser to rails are,


```````````````````````````````````````````````````
parameters:{"picture"=>{"name"=>"Railways", "description"=>"Interior of maharajan express", "place"=>"India"}, "commit"=>"Update Picture", "id"=>"27"}
``````````````````````````````````````````````````


-> Later control again moves to show method of controller and show.html is rendered with updated data.


-> When destroy link is clicked to delete a particular data. Control goes to delete method of the controller and redirects to /pictures.


parameter passed is,

````````````````````````````

 parameter:{"id"=>"7"}
`````````````````````````````

-> Now again process starts from index method of the controller and renders index.html.

## The complete Picture creation document is here,


-> When /picture is loaded, processing starts from index of the controller and index.html is rendered.


-> When "New picture" link is clicked, control goes to new method of controller and new.html is rendered.


-> While entering data to the fields, all data stores in a temporary file.


-> When it is posted, it will enter to the create method of the controller. Inserts values into the database and redirects to /pictures/"id". Control now goes to show method of controller and renders show.html.


-> HTTP methods,


To create a new picture POST method.


To fetch current picture GET method.


-> From browser parameters are passed to rails are,
````````````````````````````````````````````````
parameters: {@original_filename="IMG-20140207-WA0013.jpg", @content_type="image/jpeg", @headers="Content-Disposition: form-data; name=\"picture[image]\"; filename=\"IMG-20140207-WA0013.jpg\"\r\nContent-Type: image/jpeg\r\n">, "name"=>"Train", "description"=>"Interior of maharajan express", "place"=>"India"}
````````````````````````````````````````````````

-> To update the particular data, click on Edit link. Now control goes to edit method of the controller and redirects to /picture/"id".


Parameters passed from browser to rails are,

```````````````````````````````````````````````````
parameters:{"picture"=>{"name"=>"Railways", "description"=>"Interior of maharajan express", "place"=>"India"}, "commit"=>"Update Picture", "id"=>"27"}
``````````````````````````````````````````````````

-> Later control again moves to show method of controller and show.html is rendered with updated data.


-> When destroy link is clicked to delete a particular data. Control goes to delete method of the controller and redirects to /pictures.


parameter passed is,
````````````````````````````

 parameter:{"id"=>"7"}
`````````````````````````````

-> Now again process starts from index method of the controller and renders index.html.



## Test cases


-> Updated app/models/picture.rb to,

```````````````````````````````
class Picture < ActiveRecord::Base
validates :name, presence: true
validates :description, presence: true
validates :place, presence: true
end
```````````````````````````````

=> Written test cases in test/models/picture_test.rb,

Test case for picture should not save without name

````````````````````````````````````````
   test "should not save picture without name" do
     picture= Picture.new
     assert_not picture.save
   end
`````````````````````````````````````````



`````````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_should_not_save_picture_without_name

Run options: -n test_should_not_save_picture_without_name --seed 47038

 Running:

.

Finished in 0.232266s, 4.3054 runs/s, 4.3054 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```````````````````````````````````````````



Test case for picture should not save without description

``````````````````````````````````````````````
   test "should not save picture without description" do
     picture= Picture.new
     assert_not picture.save
   end
`````````````````````````````````````````````




````````````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_should_not_save_picture_without_description

Run options: -n test_should_not_save_picture_without_description --seed 13501

 Running:

.

Finished in 0.320905s, 3.1162 runs/s, 3.1162 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips

``````````````````````````````````````````````




Test case for picture should not save without place

`````````````````````````````````````````````````
   test "should not save picture without place" do
     picture= Picture.new
     assert_not picture.save
   end
````````````````````````````````````````````````````



```````````````````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_should_not_save_picture_without_place

Run options: -n test_should_not_save_picture_without_place --seed 63476

 Running:

.

Finished in 0.196363s, 5.0926 runs/s, 5.0926 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips

`````````````````````````````````````````````````  



Here,  

````````````````````````````````````
       . indicates success
      
 	F indicates failure
 
	E indicates Errors
````````````````````````````````````````



Test case for name should be a single word.

```````````````````````````````````
 test "name should not be a multiple word " do
     picture= Picture.new
     assert_no_match A-Za-z^  picture.save
   end
``````````````````````````````````````



```````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_name_should_not_be_a_multiple_word

Run options: -n test_name_should_not_be_a_multiple_word --seed 16407

 Running:



Finished in 0.002183s, 0.0000 runs/s, 0.0000 assertions/s.

0 runs, 0 assertions, 0 failures, 0 errors, 0 skips

NOT EXECUTING
``````````````````````````````````````



When it is ran with -n option

`````````````````````````````````````````
$ bin/rake test -n test/models/picture_test.rb test_place_should_not_be_a_multiple_word
** Invoke test (first_time)
** Execute (dry run) test
** Invoke test/models/picture_test.rb (first_time, not_needed)
rake aborted!
```````````````````````````````````



Place should be a single word

````````````````````````````````````````
test "place should not be a multiple word " do
     picture= Picture.new
     assert_no_match A-Za-z^  picture.save
   end
```````````````````````````````````````




```````````````````````````````````````
$ bin/rake test test/models/picture_test.rb test_place_should_not_be_a_multiple_word

Run options: -n test_place_should_not_be_a_multiple_word --seed 16407

 Running:



Finished in 0.002183s, 0.0000 runs/s, 0.0000 assertions/s.

0 runs, 0 assertions, 0 failures, 0 errors, 0 skips

NOT EXECUTING
````````````````````````````````````````



When it is ran with -n option

``````````````````````````````````
$ bin/rake test -n test/models/picture_test.rb test_place_should_not_be_a_multiple_word
** Invoke test (first_time)
** Execute (dry run) test
** Invoke test/models/picture_test.rb (first_time, not_needed)
rake aborted!
`````````````````````````````````


## API documentation.

### To create a new picture

HTTP method = POST

URL = /pictures.json


Form Parameters

picture[image] - This should be used a name of input field in which file is getting uploaded

picture[name] - 

picture[description] -

picture[place] -

### To Update a picture

HTTP method = PUT

URL = /picture/3.json

Form Parameters

picture[image] - This should be used a name of input field in which file is getting uploaded

picture[name] - 

picture[description] -

picture[place] -

### To delete a picture

HTTP method = DELETE

URL = /picture/3.json

Parameter- "id"=>"3"

### To fetch the list of pictures, 

URL = 'http://apricot-crisp-6005.herokuapp.com/pictures.json'

When you hit the url, you will get a response like,

``````````````````````````````````````````````````
[{"id":3,"image_url":"/uploads/3","name":"Education","description":"Education description","place":"Bangalore","url":"http://apricot-crisp-6005.herokuapp.com/pictures/3.json"},{"id":4,"image_url":"/uploads/4","name":"Listing ","description":"screen shot:Listing image ","place":"banglore","url":"http://apricot-crisp-6005.herokuapp.com/pictures/4.json"},{"id":5,"image_url":"/uploads/5","name":"FB Ad","description":"Sample fb add description","place":"Shimoga","url":"http://apricot-crisp-6005.herokuapp.com/pictures/5.json"}]
``````````````````````````````````````````````````

### To fetch individual picture,

URL = 'http://apricot-crisp-6005.herokuapp.com/pictures/3.json'

When you hit the url, you will get a response like,

````````````````````````````````````````````````
{"id":3,"created_at":"2015-04-06T10:55:00.624Z","updated_at":"2015-04-06T10:55:00.640Z","image_url":"/uploads/3","name":"Education","description":"Education description","place":"Bangalore"}
````````````````````````````````````````````````

=> Test case for file should be an image. 


-> Tried by update app/models/picture.rb to
``````````````````````````````
validates :image_url, allow_blank: true, format: {
  with: %r{\.gif|jpg|png}i,
  message: 'must be a url for gif, jpg, or png image.'
}
`````````````````````````````


When rake test is ran

`````````````````````````````````````````````````
$ rake test
Run options: --seed 54369

 Running:

EEEEE

Finished in 0.008710s, 574.0599 runs/s, 0.0000 assertions/s.

  1) Error:
PictureTest#test_should_not_save_picture_without_place:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    


  2) Error:
PictureTest#test_should_not_save_picture_without_description:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    


  3) Error:
PictureTest#test_should_not_save_picture_without_name:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    


  4) Error:
PictureTest#test_the_truth:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    


  5) Error:
WelcomeControllerTest#test_should_get_index:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    

Error:
WelcomeControllerTest#test_should_get_index:
NoMethodError: undefined method `each' for nil:NilClass
    

5 runs, 0 assertions, 0 failures, 5 errors, 0 skips
`````````````````````````````````````````````````

and

`````````````````````````````
validates_format_of :image, :with => %r{\.(png|jpg|jpeg)$}i, :message => "whatever"
`````````````````````````````


When rake test is ran,

```````````````````````````````
$ rake test
Run options: --seed 54369

 Running:

EEEEE

Finished in 0.008710s, 574.0599 runs/s, 0.0000 assertions/s.

  1) Error:
PictureTest#test_should_not_save_picture_without_place:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    


  2) Error:
PictureTest#test_should_not_save_picture_without_description:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    


  3) Error:
PictureTest#test_should_not_save_picture_without_name:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    


  4) Error:
PictureTest#test_the_truth:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    


  5) Error:
WelcomeControllerTest#test_should_get_index:
SyntaxError: /home/manojava/photo_sharing_app/app/models/picture.rb:8: syntax error, unexpected keyword_end, expecting '}'
    

Error:
WelcomeControllerTest#test_should_get_index:
NoMethodError: undefined method `each' for nil:NilClass
    

5 runs, 0 assertions, 0 failures, 5 errors, 0 skips
`````````````````````````````````````````
Even app did not work properly. There was an error called variable new_path is not defined.


=> Links referred are,

-> http://stackoverflow.com/questions/7540601/rails-how-to-validate-file-format


-> http://stackoverflow.com/questions/7091816/rails-validation-of-image-simple-form


-> http://ruby-doc.org/stdlib-1.9.3/libdoc/test/unit/rdoc/Test/Unit/Assertions.html


=> Later ran

$ git add

$ git commit

$ git push origin master

$ git push heroku master
