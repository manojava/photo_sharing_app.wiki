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

5. Open app/views/welcome/index.html.erb. Erase the contents and replace that by
   <h1>New Rails</h1>

6. Now the rails creates several routes. Set the application home page. Open the config/routes.rb, uncomment the line that strats with root, like this:
   root 'welcome#index'

7. Add resource method to config/routes.rb
   resources :pictures

8. If you run 'rake routes' you will get the routes for all standard RESTful functions.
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

9. Create a controller called PictureController,
   $rails g controller pictures
   If you open the app/controllers/pictures_controller.rb, you will see an empty file with

   class PicturesController < ApplicationController
end

10. Write all RESTful functions in app/controllers/pictures_controller.rb.
   
12. Create a Picture model
    $ bin/rails generate model Picture image_url:string name:string description:text place:string

13. Run the migration,
    rake db:migrate

14. Create a new file with form method in app/views/pictures/new.html.erb

15. Create a new file app/views/pictures/show.html.erb
    
16. List the photos in app/views/pictures/index.html.erb

17. Add usable links to corresponding views.

18. Open localhost:3000/pictures

19. New picture add using the link 'New Picture'