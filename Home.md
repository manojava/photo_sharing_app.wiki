## Photo_sharing_app
Steps

1. Create a new Rails application
   $rails new photo_sharing_app

2. After creating applicatin switch to that folder
   $cd photo_sharing_app

3. Start the web server
   $rails server

4. Create a controller.
    To create a controller, run the "controller" generator and a controller called "welcome" with an action called "index", tha is:
    $rails generate controller welcome index

5. Now the rails creates several routes. Set the application home page. Open the config/routes.rb, uncomment the line that strats with root, like this:
   root 'welcome#index'

6. Add resource method to config/routes.rb
   resources :pictures

7. If you run 'rake routes' you will get the routes for all standard RESTful functions.
          Prefix Verb   URI Pattern                  Controller#Action
welcome_index GET    /welcome/index(.:format)     welcome#index
     pictures GET    /pictures(.:format)          pictures#index
              POST   /pictures(.:format)          pictures#create
  new_picture GET    /pictures/new(.:format)      pictures#new
 edit_picture GET    /pictures/:id/edit(.:format) pictures#edit
      picture GET    /pictures/:id(.:format)      pictures#show
              PATCH  /pictures/:id(.:format)      pictures#update
              PUT    /pictures/:id(.:format)      pictures#update
              DELETE /pictures/:id(.:format)      pictures#destroy

8. Create a controller called PictureController,
   $rails g controller pictures
   If you open the app/controllers/pictures_controller.rb, you will see an empty file with

   class PicturesController < ApplicationController
end

9. Write all RESTful functions in app/controllers/pictures_controller.rb.
 
`````````````````````````````````````
   class PicturesController < ApplicationController

def index
  @pictures=Picture.all									
end

def show
  @picture = Picture.find(params[:id])							
end

def new
  @picture=Picture.new									
end 

def edit
  @picture=Picture.find(params[:id])							
end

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
 
def upload
  if @picture.update(picture_params)
    redirect_to @picture
  else
    render 'edit'
  end

end

def destroy
  @picture = Picture.find(params[:id])
  @picture.destroy
  redirect_to pictures_path
end

private
def picture_params									
  params.require(:picture).permit(:name, :description, :place)
end

end
````````````````````````````````````
    
10. Create a Picture model
    $ bin/rails generate model Picture image_url:string name:string description:text place:string

11. Run the migration,
    rake db:migrate

12. Create a new file with form method in app/views/pictures/new.html.erb
    ``````````````````````
    <h1>New Image</h1>

<%= link_to 'Back', pictures_path %>


<%= form_for(@picture, :html => { :multipart => true }) do |f| %>
  <div class="field">
    <%= f.label :filename, "Filename" %>
    <%= f.file_field :image %>
  </div>

  <p>
    <%= f.label :name %><br>
    <%= f.text_field :name %>
  </p>

  <p>
    <%= f.label :description %><br>
    <%= f.text_area :description %>
  </p>
 <p>
   <%= f.label :place %><br>
   <%= f.text_field :place %>
</p>

  <div class="actions">
    <%= f.submit "Post"%>
  </div>
<% end %>
``````````````````````````````````
13. Create a new file app/views/pictures/show.html.erb
```````````````````````````````````
    <p>
  <strong>Image:</strong>
  <%= image_tag(@picture.image_url, :alt => "Image", :class=>"new") %>		//displays uplaoded image
</p>

<p>
  <strong>Name:</strong>
  <%=@picture.name%>
</p>

<p>
  <strong>Description:</strong>
  <%=@picture.description%>
</p>

<p>
  <strong>Place:</strong>
  <%=@picture.place%>
</p>

<%= link_to 'Edit', edit_picture_path(@picture) %> |				//to edit the perticular picture  
<%= link_to 'Back', pictures_path %> 						//back to all photos


<%= stylesheet_link_tag "pictures.scss" %>					
 
`````````````````````````````````````````````
    
14. List the photos in app/views/pictures/index.html.erb
`````````````````````````````````````````
    <h1>Listing images</h1>
<%= link_to 'New picture', new_picture_path %>		
<table>
   <tr>
        <th>Image_Thumbnails</th>
        <th>Name</th>
        <th>Description</th>
	<th>Place</th>
	<th colspan="2"></th>
   </tr>
  <% @pictures.each do |picture| %>
   <tr>
	<td><%= image_tag(picture.image_url, :alt => "Image", :class=>"main") %></td> 
	<td><%=picture.name%></td> 
	<td><%=picture.description%></td>
	<td><%=picture.place%></td>
	<td><%=link_to 'Show', picture_path(picture)%></td>		          
	<td><%=link_to 'Edit', edit_picture_path(picture) %></td>	
	<td><%=link_to 'Destroy', picture_path(picture),		
              method: :delete,
              data: { confirm: 'Are you sure?' } %></td>
   </tr> 
 <%end%>
</table> 

<%= stylesheet_link_tag "pictures.scss" %>				
````````````````````````````````````````````````
15. Create a new file app/views/pictures/edit.html.erb
`````````````````````````````````````
    <h1>Edit image</h1>

<%= form_for @picture do |f| %>

  <p>
    <%= f.label :name %><br>
    <%= f.text_field :name %>
  </p>

  <p>
    <%= f.label :description %><br>
    <%= f.text_area :description %>
  </p>
 <p>
   <%= f.label :place %><br>
   <%= f.text_field :place %>
</p>
  <p>
    <%= f.submit %>
  </p>

<% end %>


 
<%= link_to 'Back', pictures_path %

``````````````````````````````````````````
16. Added usable links to corresponding views.

17. Open localhost:3000/pictures

18. New picture add using the link 'New Picture'