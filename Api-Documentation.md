## To fetch the list of pictures, 

hit the url 'http://apricot-crisp-6005.herokuapp.com/pictures.json'

When you hit the url, you will get a response like,

``````````````````````````````````````````````````
[{"id":3,"image_url":"/uploads/3","name":"Education","description":"Education description","place":"Bangalore","url":"http://apricot-crisp-6005.herokuapp.com/pictures/3.json"},{"id":4,"image_url":"/uploads/4","name":"Listing ","description":"screen shot:Listing image ","place":"banglore","url":"http://apricot-crisp-6005.herokuapp.com/pictures/4.json"},{"id":5,"image_url":"/uploads/5","name":"FB Ad","description":"Sample fb add description","place":"Shimoga","url":"http://apricot-crisp-6005.herokuapp.com/pictures/5.json"}]
``````````````````````````````````````````````````

## To fetch individual picture,

hit the url 'http://apricot-crisp-6005.herokuapp.com/pictures/3.json'

When you hit the url, you will get a response like,

````````````````````````````````````````````````
{"id":3,"created_at":"2015-04-06T10:55:00.624Z","updated_at":"2015-04-06T10:55:00.640Z","image_url":"/uploads/3","name":"Education","description":"Education description","place":"Bangalore"}
````````````````````````````````````````````````
