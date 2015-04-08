-> When /picture is loaded, processing starts from index of the controller and index.html is rendered.

-> When "New picture" link is clicked, control goes to new method of controller and new.html is rendered.

-> While entering data to the fields, all data stores in a temporary file.

-> When it is posted, it will enter to the create method of the controller. Inserts values into the database and redirects to /pictures/"id". Control now goes to show method of controller and renders show.html.

-> HTTP methods,

 To create a new picture POST method.

 To fetch current picture GET method.

-> From browser parameters are passed to rails are,
`````````````````````````````````````````
parameters: {@original_filename="IMG-20140207-WA0013.jpg", @content_type="image/jpeg", @headers="Content-Disposition: form-data; name=\"picture[image]\"; filename=\"IMG-20140207-WA0013.jpg\"\r\nContent-Type: image/jpeg\r\n">, "name"=>"Train", "description"=>"Interior of maharajan express", "place"=>"India"}
``````````````````````````````````````````

-> To update the particular data, click on Edit link. Now control goes to edit method of the controller and redirects to /picture/"id".

   Parameters passed from browser to rails are,
`````````````````````````````````````````
parameters:{"picture"=>{"name"=>"Railways", "description"=>"Interior of maharajan express", "place"=>"India"}, "commit"=>"Update Picture", "id"=>"27"}
`````````````````````````````````````````  
-> Later control again moves to show method of controller and show.html is rendered with updated data.

-> When destroy link is clicked to delete a particular data. Control goes to delete method of the controller and redirects to /pictures.

  parameter passed is,
````````````````````````````
 parameter:{"id"=>"7"}
`````````````````````````

-> Now again process starts from index method of the controller and renders index.html.