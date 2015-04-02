Photo_sharing_app
##Steps

###Create a new Rails application
`````````````   
$rails new photo_sharing_app
``````````
After creating applicatin switch to that folder
```````````   
$cd photo_sharing_app
````````````
Start the web server
```````````` 
  $rails server
````````````
###Create a controller.
  To create a controller, run the "controller" generator and a controller called "welcome" with an action called "index", tha is:
``````````````````    
$rails generate controller welcome index
``````````````````
Now the rails creates several routes. Set the application home page. Open the config/routes.rb, uncomment the line that strats with root, like this:
```````````````   
root 'welcome#index'
```````````````
Add resource method to config/routes.rb
````````````````   
resources :pictures
``````````````
Run 'rake routes' you will get the routes for all standard RESTful functions.
    






### Create a controller called PictureController,
`````````````````   
$rails g controller pictures
```````````````

### Write all RESTful functions in app/controllers/pictures_controller.rb.
```ruby 

class PicturesController < ApplicationController

 def create
  @picture = Picture.new(picture_params)						
  if @picture.save
     @picture.image_url="/uploads/#{@picture.id}"					
     @picture.save
     uploaded_io = params[:picture][:image]
     File.open(Rails.root.join('public', 'uploads', @picture.id.to_s), 'wb') do |file|	
     file.write(uploaded_io.read)
    end  
   p @picture
   redirect_to @picture					
  else
   redirect_to new_path
 end

end
end 

```
    
### Create a Picture model
    $ bin/rails generate model Picture image_url:string name:string description:text place:string

Run the migration,
````````````````   
 rake db:migrate
````````````````
### Create a new file with form method in app/views/pictures/new.html.erb
   ```````` ``````````````````````
 <%= form_for(@picture, :html => { :multipart => true }) do |f| %>
  <div class="field">
    <%= f.label :filename, "Filename" %>
    <%= f.file_field :image %>
  </div>

  <div class="actions">
    <%= f.submit "Post"%>
  </div>
<% end %>
``````````````````````````````````
### Create a new file app/views/pictures/show.html.erb
```````````````````````````````````
    <p>
  <strong>Image:</strong>
  <%= image_tag(@picture.image_url, :alt => "Image", :class=>"new") %>		//displays uplaoded image
</p>

`````````````````````````````````````````````
    
### List the photos in app/views/pictures/index.html.erb
`````````````````````````````````````````
    <h1>Listing images</h1>
	
<table>
   <tr>
        <th>Image_Thumbnails</th>
   </tr>
  <% @pictures.each do |picture| %>
   <tr>
	<td><%= image_tag(picture.image_url, :alt => "Image", :class=>"main") %></td> 

````````````````````````````````````````````````
Finally


  Add usable links to corresponding views.

  Open localhost:3000/pictures

## Screenshots of output

![](https://cloud.githubusercontent.com/assets/11749501/6963719/0122ec5c-d960-11e4-984c-738e44489a63.png)


![](https://cloud.githubusercontent.com/assets/11749501/6963539/1714d5ae-d95e-11e4-9448-27dbec535440.png)


![](https://cloud.githubusercontent.com/assets/11749501/6963537/14080520-d95e-11e4-82b3-64f78d54721a.png)




