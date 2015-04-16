=> Edited new.html

```````````````````````````````````````
<div class="actions">
    <%= f.submit "Post", :class=>"btn btn-default" %></br></br>
<% end %>
`````````````````````````````````````````

=> Pushed the app to heroku.

``````````````````````````````````````````
$ git pull origin master
From https://github.com/manojava/photo_sharing_app
 * branch            master     -> FETCH_HEAD
Already up-to-date.


$ git add app/views/pictures/index.html.erb 


$ git add app/views/pictures/show.html.erb 


$ git add app/views/pictures/new.html.erb 


$ git add app/views/pictures/edit.html.erb 


$ git commit -m "Enhancing the views"
[master 8cb3865] Enhancing the views
 4 files changed, 68 insertions(+), 29 deletions(-)
``````````````````````````````````````````````````````


```````````````````````````````````````````````````````
$ git push origin master
Username for 'https://github.com': manojava
Password for 'https://manojava@github.com': 
Counting objects: 9, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (9/9), done.
Writing objects: 100% (9/9), 2.19 KiB | 0 bytes/s, done.
Total 9 (delta 4), reused 0 (delta 0)
To https://github.com/manojava/photo_sharing_app.git
   7682a2a..8cb3865  master -> master
```````````````````````````````````````````````````


`````````````````````````````````````````````
$ git push heroku master
Counting objects: 9, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (9/9), done.
Writing objects: 100% (9/9), 2.19 KiB | 0 bytes/s, done.
Total 9 (delta 4), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.0.0
remote: -----> Installing dependencies using 1.7.12
remote:        Ruby version change detected. Clearing bundler cache.
remote:        Old: ruby 2.0.0p643 (2015-02-25 revision 49749) [x86_64-linux]
remote:        New: ruby 2.0.0p645 (2015-04-13 revision 50299) [x86_64-linux]
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        Fetching gem metadata from https://rubygems.org/.........
remote:        Installing i18n 0.7.0
remote:        Installing rake 10.4.2
remote:        Installing minitest 5.5.1
remote:        Installing thread_safe 0.3.5
remote:        Installing builder 3.2.2
remote:        Installing mini_portile 0.6.2
remote:        Installing erubis 2.7.0
remote:        Installing mime-types 2.4.3
remote:        Installing rack 1.6.0
remote:        Installing json 1.8.2
remote:        Installing arel 6.0.0
remote:        Installing addressable 2.3.8
remote:        Installing coffee-script-source 1.9.1
remote:        Installing execjs 2.4.0
remote:        Installing thor 0.19.1
remote:        Installing multi_json 1.11.0
remote:        Installing excon 0.45.1
remote:        Installing netrc 0.10.3
remote:        Installing hike 1.2.3
remote:        Using bundler 1.7.12
remote:        Installing rubyzip 0.9.9
remote:        Installing tilt 1.4.1
remote:        Installing sass 3.4.13
remote:        Installing tzinfo 1.2.2
remote:        Installing mail 2.6.3
remote:        Installing rest-client 1.6.7
remote:        Installing rack-test 0.6.3
remote:        Installing rdoc 4.2.0
remote:        Installing launchy 2.4.3
remote:        Installing coffee-script 2.3.0
remote:        Installing uglifier 2.7.1
remote:        Installing heroku-api 0.3.23
remote:        Installing sprockets 2.12.3
remote:        Installing activesupport 4.2.1
remote:        Installing sdoc 0.4.1
remote:        Installing heroku 3.30.6
remote:        Installing rails-deprecated_sanitizer 1.0.3
remote:        Installing globalid 0.3.3
remote:        Installing activemodel 4.2.1
remote:        Installing jbuilder 2.2.12
remote:        Installing activejob 4.2.1
remote:        Installing activerecord 4.2.1
remote:        Installing nokogiri 1.6.6.2
remote:        Installing rails-dom-testing 1.0.6
remote:        Installing loofah 2.0.1
remote:        Installing rails-html-sanitizer 1.0.2
remote:        Installing actionview 4.2.1
remote:        Installing actionpack 4.2.1
remote:        Installing actionmailer 4.2.1
remote:        Installing railties 4.2.1
remote:        Installing pg 0.18.1
remote:        Installing sprockets-rails 2.2.4
remote:        Installing coffee-rails 4.1.0
remote:        Installing jquery-rails 4.0.3
remote:        Installing sass-rails 5.0.3
remote:        Installing rails 4.2.1
remote:        Installing turbolinks 2.5.3
remote:        Your bundle is complete!
remote:        Gems in the groups development and test were not installed.
remote:        It was installed into ./vendor/bundle
remote:        Post-install message from rdoc:
remote:        Depending on your version of ruby, you may need to install ruby rdoc/ri data:
remote:        <= 1.8.6 : unsupported
remote:        = 1.8.7 : gem install rdoc-data; rdoc-data --install
remote:        = 1.9.1 : gem install rdoc-data; rdoc-data --install
remote:        >= 1.9.2 : nothing to do! Yay!
remote:        Post-install message from heroku:
remote:        !    The `heroku` gem has been deprecated and replaced with the Heroku Toolbelt.
remote:        !    Download and install from: https://toolbelt.heroku.com
remote:        !    For API access, see: https://github.com/heroku/heroku.rb
remote:        Bundle completed (51.26s)
remote:        Cleaning up the bundler cache.
remote: -----> Preparing app for Rails asset pipeline
remote:        Running: rake assets:precompile
remote:        DEPRECATION WARNING: The configuration option `config.serve_static_assets` has been renamed to `config.serve_static_files` to clarify its role (it merely enables serving everything in the `public` folder and is unrelated to the asset pipeline). The `serve_static_assets` alias will be removed in Rails 5.0. Please migrate your configuration files accordingly. (called from block in <top (required)> at /tmp/build_3b6898e5839608d1ce378cd582b89383/config/environments/production.rb:27)
remote:        Asset precompilation completed (3.97s)
remote:        Cleaning assets
remote:        Running: rake assets:clean
remote:        DEPRECATION WARNING: The configuration option `config.serve_static_assets` has been renamed to `config.serve_static_files` to clarify its role (it merely enables serving everything in the `public` folder and is unrelated to the asset pipeline). The `serve_static_assets` alias will be removed in Rails 5.0. Please migrate your configuration files accordingly. (called from block in <top (required)> at /tmp/build_3b6898e5839608d1ce378cd582b89383/config/environments/production.rb:27)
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
remote: 
remote: -----> Discovering process types
remote:        Procfile declares types -> (none)
remote:        Default types for Ruby  -> console, rake, web, worker
remote: 
remote: -----> Compressing... done, 30.3MB
remote: -----> Launching... done, v24
remote:        https://apricot-crisp-6005.herokuapp.com/ deployed to Heroku
remote: 
remote:  !   Cedar-10 will reach end-of-life on November 4th, 2015.
remote:  !   Upgrade to Cedar-14 at your earliest convenience.
remote:  !   For more information, check out the following Dev Center article:
remote:  !   https://devcenter.heroku.com/articles/cedar-14-migration
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/apricot-crisp-6005.git
   7682a2a..8cb3865  master -> master
`````````````````````````````````````````````````````

=> Added some files and pushed again to heroku


`````````````````````````````````````````````````````
$ git pull origin master
From https://github.com/manojava/photo_sharing_app
 * branch            master     -> FETCH_HEAD
Already up-to-date.


$ git add app/assets/javascripts/application.js


$ git add app/assets/stylesheets/application.css


$ git add vendor/assets/javascripts/bootstrap.min.js 


$ git add vendor/assets/stylesheets/bootstrap.min.css 


$ git commit -m "Some stylesheets and javascripts"
[master cf41c8a] Some stylesheets and javascripts
 4 files changed, 26 insertions(+)
 create mode 100644 vendor/assets/javascripts/bootstrap.min.js
 create mode 100644 vendor/assets/stylesheets/bootstrap.min.css
`````````````````````````````````````````````````````````````````


```````````````````````````````````````````````````````````````
$ git push origin master
Username for 'https://github.com': manojava
Password for 'https://manojava@github.com': 
Counting objects: 14, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (13/13), done.
Writing objects: 100% (14/14), 29.30 KiB | 0 bytes/s, done.
Total 14 (delta 5), reused 0 (delta 0)
To https://github.com/manojava/photo_sharing_app.git
   8cb3865..cf41c8a  master -> master
````````````````````````````````````````````````````````````````````


````````````````````````````````````````````````````````````````````````
$ git push heroku master
Counting objects: 14, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (13/13), done.
Writing objects: 100% (14/14), 29.30 KiB | 0 bytes/s, done.
Total 14 (delta 5), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.0.0
remote: -----> Installing dependencies using 1.7.12
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        Using rake 10.4.2
remote:        Using i18n 0.7.0
remote:        Using json 1.8.2
remote:        Using minitest 5.5.1
remote:        Using builder 3.2.2
remote:        Using erubis 2.7.0
remote:        Using mini_portile 0.6.2
remote:        Using rack 1.6.0
remote:        Using thread_safe 0.3.5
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
remote:        Using rdoc 4.2.0
remote:        Using sass 3.4.13
remote:        Using nokogiri 1.6.6.2
remote:        Using tzinfo 1.2.2
remote:        Using rack-test 0.6.3
remote:        Using mail 2.6.3
remote:        Using rest-client 1.6.7
remote:        Using launchy 2.4.3
remote:        Using coffee-script 2.3.0
remote:        Using uglifier 2.7.1
remote:        Using heroku-api 0.3.23
remote:        Using sprockets 2.12.3
remote:        Using loofah 2.0.1
remote:        Using activesupport 4.2.1
remote:        Using sdoc 0.4.1
remote:        Using heroku 3.30.6
remote:        Using rails-html-sanitizer 1.0.2
remote:        Using rails-deprecated_sanitizer 1.0.3
remote:        Using globalid 0.3.3
remote:        Using activemodel 4.2.1
remote:        Using jbuilder 2.2.12
remote:        Using rails-dom-testing 1.0.6
remote:        Using activejob 4.2.1
remote:        Using activerecord 4.2.1
remote:        Using actionview 4.2.1
remote:        Using actionpack 4.2.1
remote:        Using railties 4.2.1
remote:        Using actionmailer 4.2.1
remote:        Using sprockets-rails 2.2.4
remote:        Using coffee-rails 4.1.0
remote:        Using jquery-rails 4.0.3
remote:        Using sass-rails 5.0.3
remote:        Using turbolinks 2.5.3
remote:        Using rails 4.2.1
remote:        Your bundle is complete!
remote:        Gems in the groups development and test were not installed.
remote:        It was installed into ./vendor/bundle
remote:        Bundle completed (0.71s)
remote:        Cleaning up the bundler cache.
remote: -----> Preparing app for Rails asset pipeline
remote:        Running: rake assets:precompile
remote:        DEPRECATION WARNING: The configuration option `config.serve_static_assets` has been renamed to `config.serve_static_files` to clarify its role (it merely enables serving everything in the `public` folder and is unrelated to the asset pipeline). The `serve_static_assets` alias will be removed in Rails 5.0. Please migrate your configuration files accordingly. (called from block in <top (required)> at /tmp/build_7e9fa7aaa0087982668329c4f763186d/config/environments/production.rb:27)
remote:        I, [2015-04-16T14:38:52.935162 #592]  INFO -- : Writing /tmp/build_7e9fa7aaa0087982668329c4f763186d/public/assets/application-e0d32c9a428c8bf757d22aecf4510a8c.js
remote:        I, [2015-04-16T14:38:54.254503 #592]  INFO -- : Writing /tmp/build_7e9fa7aaa0087982668329c4f763186d/public/assets/application-4ddde6d3107ccae2ac28a89de7035bcd.css
remote:        Asset precompilation completed (9.90s)
remote:        Cleaning assets
remote:        Running: rake assets:clean
remote:        DEPRECATION WARNING: The configuration option `config.serve_static_assets` has been renamed to `config.serve_static_files` to clarify its role (it merely enables serving everything in the `public` folder and is unrelated to the asset pipeline). The `serve_static_assets` alias will be removed in Rails 5.0. Please migrate your configuration files accordingly. (called from block in <top (required)> at /tmp/build_7e9fa7aaa0087982668329c4f763186d/config/environments/production.rb:27)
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
remote: 
remote: -----> Discovering process types
remote:        Procfile declares types -> (none)
remote:        Default types for Ruby  -> console, rake, web, worker
remote: 
remote: -----> Compressing... done, 30.6MB
remote: -----> Launching... done, v25
remote:        https://apricot-crisp-6005.herokuapp.com/ deployed to Heroku
remote: 
remote:  !   Cedar-10 will reach end-of-life on November 4th, 2015.
remote:  !   Upgrade to Cedar-14 at your earliest convenience.
remote:  !   For more information, check out the following Dev Center article:
remote:  !   https://devcenter.heroku.com/articles/cedar-14-migration
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/apricot-crisp-6005.git
   8cb3865..cf41c8a  master -> master
```````````````````````````````````````````````````