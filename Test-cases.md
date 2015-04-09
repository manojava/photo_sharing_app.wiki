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


=> To run all the tests at once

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
```````````````````````````````````````````````````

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

1. File should be image (png, jpg,gpeg,gif).

2. Name should be single word.

3. No special characters in name.

4. Description should contain atleast two words.  