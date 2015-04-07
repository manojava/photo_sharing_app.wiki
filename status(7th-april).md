=> Modified the form_for of new.html.erb
```````````````````````
<%= form_for (@picture, require => true, :html => { :'dats-type' => 'json', :multipart => true}) do |f| %>


SyntaxError in PicturesController#new


/home/manojava/photo_sharing_app/app/views/pictures/new.html.erb:6: syntax error, unexpected ',', expecting ')' ...er.append= form_for (@picture, require => true, :html => { ... ... ^ /home/manojava/photo_sharing_app/app/views/pictures/new.html.erb:6: Can't assign to true ...for (@picture, require => true, :html => { :'dats-type' => '... ... ^ /home/manojava/photo_sharing_app/app/views/pictures/new.html.erb:6: syntax error, unexpected =>, expecting :: or '[' or '.' ...ture, require => true, :html => { :'dats-type' => 'json', :m... ... ^ /home/manojava/photo_sharing_app/app/views/pictures/new.html.erb:6: syntax error, unexpected ')', expecting keyword_end ...=> 'json', :multipart => true}) do |f| @output_buffer.safe_a... ... ^ /home/manojava/photo_sharing_app/app/views/pictures/new.html.erb:33: syntax error, unexpected keyword_ensure, expecting end-of-input
``````````````````````````

=> Created a new files called index.json.jbuilder and show.json.jbuilder in views folder

index.json.jbuilder
``````````````````````
json.array!(@pictures) do |picture|
  json.extract! picture, :id
  json.url picture_url(picture, format: :json)
end
``````````````````````

show.json.jbuilder
````````````````````````
json.extract! @picture, :id, :created_at, :updated_at, :name, :description, :place
``````````````````````````

=> When opened browser with localhost:3000/picture.json
````````````````````````````
[{"id":2,"url":"http://localhost:3000/pictures/2.json"},{"id":3,"url":"http://localhost:3000/pictures/3.json"},{"id":7,"url":"http://localhost:3000/pictures/7.json"},{"id":8,"url":"http://localhost:3000/pictures/8.json"}]
````````````````````````````

=> When opened browser with localhost:3000/picture/2.json
`````````````````````````````
{"id":2,"created_at":"2015-04-01T09:36:25.267Z","updated_at":"2015-04-02T10:06:38.551Z","name":"Anjaneya","description":"Benne Alankaara","place":"Mattur"}
``````````````````````````````

=> Changed pictures_controller.rb to
`````````````````````````````````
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
    respond_to do |format|
    format.json
    format.html { redirect_to(@picture)}
   end
  else
   redirect_to new_path
 end

end
```````````````````````````

=> Created a create.json.jbuilder
``````````````````````
json.extract! @picture, :id, :created_at, :updated_at, :name, :description, :place 
```````````````````````

=> update and delete methods of picture_controller.rb is madified
```````````````````````
def update
  p "in update"
 @picture = Picture.find(params[:id])
  if @picture.update(picture_params)
    respond_to do |format|
    format.json
    format.html { redirect_to(@picture)}
   end
  else
    render 'edit'
  end

end

def destroy
  p "in delete"
  @picture = Picture.find(params[:id])
  @picture.destroy
  respond_to do |format|
    format.json
    format.html { redirect_to(pictures_path)}
   end
end

```````````````````````

=> git commands are,
``````````````````````````
$ git pull origin master


remote: Counting objects: 10, done.
remote: Compressing objects: 100% (7/7), done.
remote: Total 10 (delta 6), reused 7 (delta 3), pack-reused 0
Unpacking objects: 100% (10/10), done.
From https://github.com/manojava/photo_sharing_app
 * branch            master     -> FETCH_HEAD
   545e5f7..a521456  master     -> origin/master
Updating 545e5f7..a521456
Fast-forward
 config/environments/production.rb | 5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)
`````````````````````````````

````````````````````````````````````
$ git add app/views/pictures/index.json.jbuilder


$ git add app/views/pictures/show.json.jbuilder


$ git add app/views/pictures/create.json.jbuilder


$ git add app/controllers/pictures_controller.rb
````````````````````````````````



`````````````````````````````````````
$ git commit -m "Writing .json.jbuilder files" 

[master 3be49d3] Writing .json.jbuilder files
 4 files changed, 20 insertions(+), 4 deletions(-)
 create mode 100644 app/views/pictures/create.json.jbuilder
 create mode 100644 app/views/pictures/index.json.jbuilder
 create mode 100644 app/views/pictures/show.json.jbuilder
```````````````````````````````


```````````````````````````````
$ git push origin master


Username for 'https://github.com': manojava
Password for 'https://manojava@github.com': 
Counting objects: 9, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (9/9), done.
Writing objects: 100% (9/9), 977 bytes | 0 bytes/s, done.
Total 9 (delta 5), reused 0 (delta 0)
To https://github.com/manojava/photo_sharing_app.git
   a521456..3be49d3  master -> master

``````````````````````````````````


```````````````````````````````
$ git push heroku master



Counting objects: 9, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (9/9), done.
Writing objects: 100% (9/9), 977 bytes | 0 bytes/s, done.
Total 9 (delta 5), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.0.0
remote: -----> Installing dependencies using 1.7.12
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        Using json 1.8.2
remote:        Using rake 10.4.2
remote:        Using i18n 0.7.0
remote:        Using minitest 5.5.1
remote:        Using thread_safe 0.3.5
remote:        Using builder 3.2.2
remote:        Using erubis 2.7.0
remote:        Using mini_portile 0.6.2
remote:        Using rack 1.6.0
remote:        Using mime-types 2.4.3
remote:        Using arel 6.0.0
remote:        Using addressable 2.3.8
remote:        Using coffee-script-source 1.9.1
remote:        Using execjs 2.4.0
remote:        Using thor 0.19.1
remote:        Using excon 0.45.1
remote:        Using multi_json 1.11.0
remote:        Using netrc 0.10.3
remote:        Using rubyzip 0.9.9
remote:        Using hike 1.2.3
remote:        Using pg 0.18.1
remote:        Using bundler 1.7.12
remote:        Using tilt 1.4.1
remote:        Using sass 3.4.13
remote:        Using rdoc 4.2.0
remote:        Using tzinfo 1.2.2
remote:        Using nokogiri 1.6.6.2
remote:        Using launchy 2.4.3
remote:        Using rack-test 0.6.3
remote:        Using mail 2.6.3
remote:        Using rest-client 1.6.7
remote:        Using uglifier 2.7.1
remote:        Using sdoc 0.4.1
remote:        Using activesupport 4.2.1
remote:        Using coffee-script 2.3.0
remote:        Using loofah 2.0.1
remote:        Using sprockets 2.12.3
remote:        Using rails-deprecated_sanitizer 1.0.3
remote:        Using heroku-api 0.3.23
remote:        Using globalid 0.3.3
remote:        Using activemodel 4.2.1
remote:        Using jbuilder 2.2.12
remote:        Using rails-html-sanitizer 1.0.2
remote:        Using rails-dom-testing 1.0.6
remote:        Using heroku 3.30.6
remote:        Using activerecord 4.2.1
remote:        Using activejob 4.2.1
remote:        Using actionview 4.2.1
remote:        Using actionpack 4.2.1
remote:        Using actionmailer 4.2.1
remote:        Using sprockets-rails 2.2.4
remote:        Using railties 4.2.1
remote:        Using coffee-rails 4.1.0
remote:        Using rails 4.2.1
remote:        Using jquery-rails 4.0.3
remote:        Using turbolinks 2.5.3
remote:        Using sass-rails 5.0.3
remote:        Your bundle is complete!
remote:        Gems in the groups development and test were not installed.
remote:        It was installed into ./vendor/bundle
remote:        Bundle completed (0.58s)
remote:        Cleaning up the bundler cache.
remote: -----> Preparing app for Rails asset pipeline
remote:        Running: rake assets:precompile
remote:        DEPRECATION WARNING: The configuration option `config.serve_static_assets` has been renamed to `config.serve_static_files` to clarify its role (it merely enables serving everything in the `public` folder and is unrelated to the asset pipeline). The `serve_static_assets` alias will be removed in Rails 5.0. Please migrate your configuration files accordingly. (called from block in <top (required)> at /tmp/build_18179a5dc37045e6c226d3b8c5a73dae/config/environments/production.rb:27)
remote:        Asset precompilation completed (2.21s)
remote:        Cleaning assets
remote:        Running: rake assets:clean
remote:        DEPRECATION WARNING: The configuration option `config.serve_static_assets` has been renamed to `config.serve_static_files` to clarify its role (it merely enables serving everything in the `public` folder and is unrelated to the asset pipeline). The `serve_static_assets` alias will be removed in Rails 5.0. Please migrate your configuration files accordingly. (called from block in <top (required)> at /tmp/build_18179a5dc37045e6c226d3b8c5a73dae/config/environments/production.rb:27)
remote: 
remote: ###### WARNING:
remote:        Include 'rails_12factor' gem to enable all platform features
remote:        See https://devcenter.heroku.com/articles/rails-integration-gems for more information.
remote: 
remote: ###### WARNING:
remote:        You have not declared a Ruby version in your Gemfile.
remote:        To set your Ruby version add this line to your Gemfile:
remote:        ruby '2.0.0'
remote:        # See https://devcenter.heroku.com/articles/ruby-versions for more information.
remote: 
remote: ###### WARNING:
remote:        No Procfile detected, using the default web server (webrick)
remote:        https://devcenter.heroku.com/articles/ruby-default-web-server
remote: json.array!(@pictures) do |picture|
  json.extract! picture, :id, :image_url, :name, :description, :place
  json.url picture_url(picture, format: :json)
end
remote: -----> Discovering process types
remote:        Procfile declares types -> (none)
remote:        Default types for Ruby  -> console, rake, web, worker
remote: 
remote: -----> Compressing... done, 30.3MB
remote: -----> Launching... done, v21
remote:        https://apricot-crisp-6005.herokuapp.com/ deployed to Heroku
remote: 
remote:  !   Cedar-10 will reach end-of-life on November 4th, 2015.
remote:  !   Upgrade to Cedar-14 at your earliest convenience.
remote:  !   For more information, check out the following Dev Center article:
remote:  !   https://devcenter.heroku.com/articles/cedar-14-migration
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/apricot-crisp-6005.git
   a521456..3be49d3  master -> master

````````````````````````````````````````


=> Some values are added again to index.json and show.json

`````````````````````````````````````
index.json.jbuilder

json.array!(@pictures) do |picture|
  json.extract! picture, :id, :image_url, :name, :description, :place
  json.url picture_url(picture, format: :json)
end
````````````````````````````````````


``````````````````````````````````````
show.json.jbuilder

json.extract! @picture, :id, :created_at, :updated_at, :image_url, :name, :description, :place 
`````````````````````````````````````

=> again ran 

$ git add


$ git commit


$ git push origin master


$ git push heroku master



=> Googled for how to document REST APIs.

http://www.infoq.com/research/api-documentation


https://docs.atlassian.com/confluence/REST/latest/


https://mestachs.wordpress.com/2012/08/06/rest-api-documentation/


http://apidocjs.com/


http://restlet.com/products/apispark/?utm_source=gglaw&gclid=Cj0KEQjwgI6pBRDak6aRovWNqLsBEiQA8zZSLsZbnYq2R9JFwOOHdG8MjlnU086baICoh0KdpRLEjWkaAk4u8P8HAQ


http://bocoup.com/weblog/documenting-your-api/


http://www.django-rest-framework.org/topics/documenting-your-api/




=> Documented some functions in wiki,

-> To fetch the list of pictures, 

hit the url 'http://apricot-crisp-6005.herokuapp.com/pictures.json'

When you hit the url, you will get a response like,

``````````````````````````````````````````````````
[{"id":3,"image_url":"/uploads/3","name":"Education","description":"Education description","place":"Bangalore","url":"http://apricot-crisp-6005.herokuapp.com/pictures/3.json"},{"id":4,"image_url":"/uploads/4","name":"Listing ","description":"screen shot:Listing image ","place":"banglore","url":"http://apricot-crisp-6005.herokuapp.com/pictures/4.json"},{"id":5,"image_url":"/uploads/5","name":"FB Ad","description":"Sample fb add description","place":"Shimoga","url":"http://apricot-crisp-6005.herokuapp.com/pictures/5.json"}]
``````````````````````````````````````````````````

-> To fetch individual picture,

hit the url 'http://apricot-crisp-6005.herokuapp.com/pictures/3.json'

When you hit the url, you will get a response like,

````````````````````````````````````````````````
{"id":3,"created_at":"2015-04-06T10:55:00.624Z","updated_at":"2015-04-06T10:55:00.640Z","image_url":"/uploads/3","name":"Education","description":"Education description","place":"Bangalore"}
````````````````````````````````````````````````

=> Documented picture creation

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
