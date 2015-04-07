1. when /picture is loaded, processing starts from index of controller and index.html is rendered.

2. when new picture link is clicked, control goes to new method of controller and new.html is rendered.

3. During entering data to the fields, all data stores in a temporary file.

4. when it is posted, it will enter to the create method of controller. Inserts values into the database and redirects to /pictures/22. Control now comes to show method of controller and renders show.html

5. HTTP methods,

 To create a new picture POST method.

 To fetch current picture GET method.

6. From browser parameters are passed to rails are,
`````````````````````````````````````````
parameters: {@original_filename="IMG-20140207-WA0013.jpg", @content_type="image/jpeg", @headers="Content-Disposition: form-data; name=\"picture[image]\"; filename=\"IMG-20140207-WA0013.jpg\"\r\nContent-Type: image/jpeg\r\n">, "name"=>"Train", "description"=>"Interior of maharajan express", "place"=>"India"}
``````````````````````````````````````````
  