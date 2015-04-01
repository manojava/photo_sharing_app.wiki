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
   
10. Create a Picture model
    $ bin/rails generate model Picture image_url:string name:string description:text place:string

11. Run the migration,
    rake db:migrate

12. Create a new file with form method in app/views/pictures/new.html.erb

13. Create a new file app/views/pictures/show.html.erb
    
14. List the photos in app/views/pictures/index.html.erb

15. Add usable links to corresponding views.

16. Open localhost:3000/pictures

17. New picture add using the link 'New Picture'