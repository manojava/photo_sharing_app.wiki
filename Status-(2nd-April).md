=> Read, A Guide to Testing Rails Applications

=> When I ran 
`````````````````````````   
$ bin/rails generate scaffold picture image_url:string name:string description:text place:string

	   invoke  active_record
   identical    db/migrate/20150401091922_create_pictures.rb
   identical    app/models/picture.rb
      invoke    test_unit
   identical      test/models/picture_test.rb
   identical      test/fixtures/pictures.yml
      invoke  resource_route
       route    resources :pictures
      invoke  scaffold_controller
    conflict    app/controllers/pictures_controller.rb
  Overwrite /home/manojava/photo_sharing_app/app/controllers/pictures_controller.rb? (enter "h" for help) [Ynaqdh] h
          Y - yes, overwrite
        n - no, do not overwrite
        a - all, overwrite this and all others
        q - quit, abort
        d - diff, show the differences between the old and the new
        h - help, show this help
  Overwrite /home/manojava/photo_sharing_app/app/controllers/pictures_controller.rb? (enter "h" for help) [Ynaqdh] n
        skip    app/controllers/pictures_controller.rb
      invoke    erb
       exist      app/views/pictures
    conflict      app/views/pictures/index.html.erb
    Overwrite /home/manojava/photo_sharing_app/app/views/pictures/index.html.erb? (enter "h" for help) [Ynaqdh] n

given no
`````````````````````````

=> Created an account in github.com

=> Created a new repository called photo_sharing_app.

=> Documented the steps followed in Photo_sharing_app in wiki of gethub.

=> Heroku account created and downloaded heroku toolbelt for ubuntu as follows,

`````````````````````````````
  $ wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh


This script requires superuser access to install apt packages.
You will be prompted for your password by sudo.
[sudo] password for manojava: 
--2015-04-02 10:32:51--  https://toolbelt.heroku.com/apt/release.key
Resolving toolbelt.heroku.com (toolbelt.heroku.com)... 23.23.230.173, 23.23.157.116, 54.235.221.131
Connecting to toolbelt.heroku.com (toolbelt.heroku.com)|23.23.230.173|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1737 (1.7K) [application/octet-stream]
Saving to: ‘STDOUT’

100%[======================================>] 1,737       --.-K/s   in 0s      

2015-04-02 10:32:52 (175 MB/s) - written to stdout [1737/1737]

OK
Ign http://dl.google.com stable InRelease
Hit http://dl.google.com stable Release.gpg                                    
Hit http://dl.google.com stable Release                                        
Ign http://extras.ubuntu.com utopic InRelease                                  
Hit http://dl.google.com stable/main amd64 Packages                            
Hit http://dl.google.com stable/main i386 Packages                             
Get:1 http://extras.ubuntu.com utopic Release.gpg [72 B]                       
Hit http://extras.ubuntu.com utopic Release                                    
Ign http://security.ubuntu.com utopic-security InRelease                       
Hit http://extras.ubuntu.com utopic/main Sources                               
Hit http://extras.ubuntu.com utopic/main amd64 Packages                        
Ign http://toolbelt.heroku.com ./ InRelease                                    
Get:2 http://security.ubuntu.com utopic-security Release.gpg [933 B]           
Ign http://dl.google.com stable/main Translation-en_IN                         
Hit http://extras.ubuntu.com utopic/main i386 Packages                         
Ign http://dl.google.com stable/main Translation-en                            
Get:3 http://security.ubuntu.com utopic-security Release [63.5 kB]             
Get:4 http://toolbelt.heroku.com ./ Release.gpg [473 B]                        
Ign http://in.archive.ubuntu.com utopic InRelease                              
Ign http://in.archive.ubuntu.com utopic-updates InRelease                      
Ign http://in.archive.ubuntu.com utopic-backports InRelease           
Get:5 http://toolbelt.heroku.com ./ Release [1,609 B]                 
Get:6 http://security.ubuntu.com utopic-security/main Sources [50.3 kB]        
Hit http://in.archive.ubuntu.com utopic Release.gpg                            
Ign http://extras.ubuntu.com utopic/main Translation-en_IN                     
Get:7 http://in.archive.ubuntu.com utopic-updates Release.gpg [933 B]          
Ign http://extras.ubuntu.com utopic/main Translation-en                        
Hit http://in.archive.ubuntu.com utopic-backports Release.gpg                  
Hit http://in.archive.ubuntu.com utopic Release                                
Get:8 http://security.ubuntu.com utopic-security/restricted Sources [2,107 B]  
Get:9 http://toolbelt.heroku.com ./ Packages [1,063 B]                         
Get:10 http://in.archive.ubuntu.com utopic-updates Release [63.5 kB]           
Get:11 http://security.ubuntu.com utopic-security/universe Sources [9,408 B]   
Get:12 http://security.ubuntu.com utopic-security/multiverse Sources [1,951 B] 
Hit http://in.archive.ubuntu.com utopic-backports Release                      
Get:13 http://security.ubuntu.com utopic-security/main amd64 Packages [166 kB] 
Hit http://in.archive.ubuntu.com utopic/main Sources                           
Hit http://in.archive.ubuntu.com utopic/restricted Sources                     
Hit http://in.archive.ubuntu.com utopic/universe Sources                       
Hit http://in.archive.ubuntu.com utopic/multiverse Sources                     
Hit http://in.archive.ubuntu.com utopic/main amd64 Packages                    
Hit http://in.archive.ubuntu.com utopic/restricted amd64 Packages              
Hit http://in.archive.ubuntu.com utopic/universe amd64 Packages                
Get:14 http://security.ubuntu.com utopic-security/restricted amd64 Packages [8,496 B]
Hit http://in.archive.ubuntu.com utopic/multiverse amd64 Packages              
Hit http://in.archive.ubuntu.com utopic/main i386 Packages                     
Hit http://in.archive.ubuntu.com utopic/restricted i386 Packages               
Get:15 http://security.ubuntu.com utopic-security/universe amd64 Packages [60.0 kB]
Hit http://in.archive.ubuntu.com utopic/universe i386 Packages                 
Ign http://toolbelt.heroku.com ./ Translation-en_IN                            
Hit http://in.archive.ubuntu.com utopic/multiverse i386 Packages               
Ign http://toolbelt.heroku.com ./ Translation-en                               
Hit http://in.archive.ubuntu.com utopic/main Translation-en                
Hit http://in.archive.ubuntu.com utopic/multiverse Translation-en              
Hit http://in.archive.ubuntu.com utopic/restricted Translation-en              
Hit http://in.archive.ubuntu.com utopic/universe Translation-en                
Get:16 http://security.ubuntu.com utopic-security/multiverse amd64 Packages [4,139 B]
Get:17 http://in.archive.ubuntu.com utopic-updates/main Sources [86.6 kB]      
Get:18 http://security.ubuntu.com utopic-security/main i386 Packages [165 kB]  
Get:19 http://in.archive.ubuntu.com utopic-updates/restricted Sources [2,107 B]
Get:20 http://in.archive.ubuntu.com utopic-updates/universe Sources [22.1 kB]  
Get:21 http://in.archive.ubuntu.com utopic-updates/multiverse Sources [1,951 B]
Get:22 http://in.archive.ubuntu.com utopic-updates/main amd64 Packages [241 kB]
Get:23 http://security.ubuntu.com utopic-security/restricted i386 Packages [8,438 B]
Get:24 http://security.ubuntu.com utopic-security/universe i386 Packages [59.8 kB]
Get:25 http://in.archive.ubuntu.com utopic-updates/restricted amd64 Packages [8,496 B]
Get:26 http://in.archive.ubuntu.com utopic-updates/universe amd64 Packages [89.0 kB]
Get:27 http://in.archive.ubuntu.com utopic-updates/multiverse amd64 Packages [4,139 B]
Get:28 http://security.ubuntu.com utopic-security/multiverse i386 Packages [4,325 B]
Get:29 http://in.archive.ubuntu.com utopic-updates/main i386 Packages [239 kB] 
Get:30 http://security.ubuntu.com utopic-security/main Translation-en [77.7 kB]
Hit http://security.ubuntu.com utopic-security/multiverse Translation-en       
Hit http://security.ubuntu.com utopic-security/restricted Translation-en       
Get:31 http://security.ubuntu.com utopic-security/universe Translation-en [32.8 kB]
Get:32 http://in.archive.ubuntu.com utopic-updates/restricted i386 Packages [8,438 B]
Get:33 http://in.archive.ubuntu.com utopic-updates/universe i386 Packages [89.0 kB]
Get:34 http://in.archive.ubuntu.com utopic-updates/multiverse i386 Packages [4,325 B]
Get:35 http://in.archive.ubuntu.com utopic-updates/main Translation-en [110 kB]
Hit http://in.archive.ubuntu.com utopic-updates/multiverse Translation-en      
Hit http://in.archive.ubuntu.com utopic-updates/restricted Translation-en      
Get:36 http://in.archive.ubuntu.com utopic-updates/universe Translation-en [48.7 kB]
Hit http://in.archive.ubuntu.com utopic-backports/main Sources                 
Hit http://in.archive.ubuntu.com utopic-backports/restricted Sources           
Hit http://in.archive.ubuntu.com utopic-backports/universe Sources             
Hit http://in.archive.ubuntu.com utopic-backports/multiverse Sources           
Hit http://in.archive.ubuntu.com utopic-backports/main amd64 Packages          
Hit http://in.archive.ubuntu.com utopic-backports/restricted amd64 Packages    
Hit http://in.archive.ubuntu.com utopic-backports/universe amd64 Packages      
Hit http://in.archive.ubuntu.com utopic-backports/multiverse amd64 Packages    
Hit http://in.archive.ubuntu.com utopic-backports/main i386 Packages           
Hit http://in.archive.ubuntu.com utopic-backports/restricted i386 Packages     
Hit http://in.archive.ubuntu.com utopic-backports/universe i386 Packages       
Hit http://in.archive.ubuntu.com utopic-backports/multiverse i386 Packages     
Hit http://in.archive.ubuntu.com utopic-backports/main Translation-en          
Hit http://in.archive.ubuntu.com utopic-backports/multiverse Translation-en    
Hit http://in.archive.ubuntu.com utopic-backports/restricted Translation-en    
Hit http://in.archive.ubuntu.com utopic-backports/universe Translation-en      
Fetched 1,737 kB in 29s (59.8 kB/s)                                            
Reading package lists... Done
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  lib32z1 libc6-i386
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  foreman heroku
The following NEW packages will be installed:
  foreman heroku heroku-toolbelt
0 upgraded, 3 newly installed, 0 to remove and 6 not upgraded.
Need to get 868 kB of archives.
After this operation, 0 B of additional disk space will be used.
Get:1 http://toolbelt.heroku.com/ubuntu/ ./ foreman 0.75.0 [114 kB]
Get:2 http://toolbelt.heroku.com/ubuntu/ ./ heroku 3.30.4 [753 kB]
Get:3 http://toolbelt.heroku.com/ubuntu/ ./ heroku-toolbelt 3.30.4 [670 B]     
Fetched 868 kB in 10s (81.1 kB/s)                                              
E: Can not write log (Is stdout a terminal?) - tcgetattr (25: Inappropriate ioctl for device)
Selecting previously unselected package foreman.
(Reading database ... 202093 files and directories currently installed.)
Preparing to unpack .../foreman_0.75.0_all.deb ...
Unpacking foreman (0.75.0) ...
Selecting previously unselected package heroku.
Preparing to unpack .../archives/heroku_3.30.4_all.deb ...
Unpacking heroku (3.30.4) ...
Selecting previously unselected package heroku-toolbelt.
Preparing to unpack .../heroku-toolbelt_3.30.4_all.deb ...
Unpacking heroku-toolbelt (3.30.4) ...
Setting up foreman (0.75.0) ...
Setting up heroku (3.30.4) ...
Setting up heroku-toolbelt (3.30.4) ...
`````````````````````````````

=> Logged in using $heroku login

authentication successful.


=> Preparing the App
````````````````````````````````
$ git clone https://github.com/heroku/photo_sharing_app.git
````````````````````````````````
fatal: destination path 'photo_sharing_app' already exists and is not an empty directory.
```````````````````
$ cd photo_sharing_app
```````````````````````
=> Deplaoying the app.
```````````````````
$heroku create

Creating polar-inlet-4930... done, stack is cedar-14
http://polar-inlet-4930.herokuapp.com/ | https://git.heroku.com/polar-inlet-4930.git
Git remote heroku added
```````````````````````

`````````````````````
$ git push heroku master

Counting objects: 91, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (79/79), done.
Writing objects: 100% (91/91), 109.13 KiB | 0 bytes/s, done.
Total 91 (delta 4), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.0.0
remote: -----> Installing dependencies using 1.7.12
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
remote:        Installing arel 6.0.0
remote:        Installing coffee-script-source 1.9.1
remote:        Installing execjs 2.4.0
remote:        Installing hike 1.2.3
remote:        Installing thor 0.19.1
remote:        Using bundler 1.7.12
remote:        Installing json 1.8.2
remote:        Installing multi_json 1.11.0
remote:        Installing tilt 1.4.1
remote:        Installing tzinfo 1.2.2
remote:        Installing sass 3.4.13
remote:        Gem::Installer::ExtensionBuildError: ERROR: Failed to build gem native extension.
remote:        /tmp/build_5e478cb9057915229dcf3c5085c6f887/vendor/ruby-2.0.0/bin/ruby extconf.rb
remote:        checking for sqlite3.h... no
remote:        sqlite3.h is missing. Try 'port install sqlite3 +universal',
remote:        'yum install sqlite-devel' or 'apt-get install libsqlite3-dev'
remote:        and check your shared library search path (the
remote:        location where your sqlite3 shared library is located).
remote:        *** extconf.rb failed ***
remote:        Could not create Makefile due to some reason, probably lack of necessary
remote:        libraries and/or headers.  Check the mkmf.log file for more details.  You may
remote:        need configuration options.
remote:        Provided configuration options:
remote:        --with-opt-dir
remote:        --without-opt-dir
remote:        --with-opt-include
remote:        --without-opt-include=${opt-dir}/include
remote:        --with-opt-lib
remote:        --without-opt-lib=${opt-dir}/lib
remote:        --with-make-prog
remote:        --without-make-prog
remote:        --srcdir=.
remote:        --curdir
remote:        --ruby=/tmp/build_5e478cb9057915229dcf3c5085c6f887/vendor/ruby-2.0.0/bin/ruby
remote:        --with-sqlite3-dir
remote:        --without-sqlite3-dir
remote:        --with-sqlite3-include
remote:        --without-sqlite3-include=${sqlite3-dir}/include
remote:        --with-sqlite3-lib
remote:        --without-sqlite3-lib=${sqlite3-dir}/
remote:        Gem files will remain installed in /tmp/build_5e478cb9057915229dcf3c5085c6f887/vendor/bundle/ruby/2.0.0/gems/sqlite3-1.3.10 for inspection.
remote:        Results logged to /tmp/build_5e478cb9057915229dcf3c5085c6f887/vendor/bundle/ruby/2.0.0/gems/sqlite3-1.3.10/ext/sqlite3/gem_make.out
remote:        Installing mail 2.6.3
remote:        Installing nokogiri 1.6.6.2
remote:        An error occurred while installing sqlite3 (1.3.10), and Bundler cannot
remote:        continue.
remote:        Make sure that `gem install sqlite3 -v '1.3.10'` succeeds before bundling.
remote:        Bundler Output: Fetching gem metadata from https://rubygems.org/.........
remote:        Installing i18n 0.7.0
remote:        Installing rake 10.4.2
remote:        Installing minitest 5.5.1
remote:        Installing thread_safe 0.3.5
remote:        Installing builder 3.2.2
remote:        Installing mini_portile 0.6.2
remote:        Installing erubis 2.7.0
remote:        Installing mime-types 2.4.3
remote:        Installing rack 1.6.0
remote:        Installing arel 6.0.0
remote:        Installing coffee-script-source 1.9.1
remote:        Installing execjs 2.4.0
remote:        Installing hike 1.2.3
remote:        Installing thor 0.19.1
remote:        Using bundler 1.7.12
remote:        Installing json 1.8.2
remote:        Installing multi_json 1.11.0
remote:        Installing tilt 1.4.1
remote:        Installing tzinfo 1.2.2
remote:        Installing sass 3.4.13
remote:        
remote:        Gem::Installer::ExtensionBuildError: ERROR: Failed to build gem native extension.
remote:        
remote:        /tmp/build_5e478cb9057915229dcf3c5085c6f887/vendor/ruby-2.0.0/bin/ruby extconf.rb
remote:        checking for sqlite3.h... no
remote:        sqlite3.h is missing. Try 'port install sqlite3 +universal',
remote:        'yum install sqlite-devel' or 'apt-get install libsqlite3-dev'
remote:        and check your shared library search path (the
remote:        location where your sqlite3 shared library is located).
remote:        *** extconf.rb failed ***
remote:        Could not create Makefile due to some reason, probably lack of necessary
remote:        libraries and/or headers.  Check the mkmf.log file for more details.  You may
remote:        need configuration options.
remote:        
remote:        Provided configuration options:
remote:        --with-opt-dir
remote:        --without-opt-dir
remote:        --with-opt-include
remote:        --without-opt-include=${opt-dir}/include
remote:        --with-opt-lib
remote:        --without-opt-lib=${opt-dir}/lib
remote:        --with-make-prog
remote:        --without-make-prog
remote:        --srcdir=.
remote:        --curdir
remote:        --ruby=/tmp/build_5e478cb9057915229dcf3c5085c6f887/vendor/ruby-2.0.0/bin/ruby
remote:        --with-sqlite3-dir
remote:        --without-sqlite3-dir
remote:        --with-sqlite3-include
remote:        --without-sqlite3-include=${sqlite3-dir}/include
remote:        --with-sqlite3-lib
remote:        --without-sqlite3-lib=${sqlite3-dir}/
remote:        
remote:        
remote:        Gem files will remain installed in /tmp/build_5e478cb9057915229dcf3c5085c6f887/vendor/bundle/ruby/2.0.0/gems/sqlite3-1.3.10 for inspection.
remote:        Results logged to /tmp/build_5e478cb9057915229dcf3c5085c6f887/vendor/bundle/ruby/2.0.0/gems/sqlite3-1.3.10/ext/sqlite3/gem_make.out
remote:        Installing mail 2.6.3
remote:        Installing nokogiri 1.6.6.2
remote:        An error occurred while installing sqlite3 (1.3.10), and Bundler cannot
remote:        continue.
remote:        Make sure that `gem install sqlite3 -v '1.3.10'` succeeds before bundling.
remote:  !
remote:  !     Failed to install gems via Bundler.
remote:  !     
remote:  !     Detected sqlite3 gem which is not supported on Heroku.
remote:  !     https://devcenter.heroku.com/articles/sqlite3
remote:  !
remote: 
remote:  !     Push rejected, failed to compile Ruby app
remote: 
remote: Verifying deploy...
remote: 
remote: !	Push rejected to cherry-custard-2763.
remote: 
To https://git.heroku.com/cherry-custard-2763.git
 ! [remote rejected] master -> master (pre-receive hook declined)
error: failed to push some refs to 'https://git.heroku.com/cherry-custard-2763.git'
````````````````````````````

=> By using the below link, moved further.

     https://devcenter.heroku.com/articles/git
```````````````````````
$ git remote -v

heroku	https://git.heroku.com/cherry-custard-2763.git (fetch)
heroku	https://git.heroku.com/cherry-custard-2763.git (push)
origin	https://github.com/manojava/photo_sharing_app.git (fetch)
origin	https://github.com/manojava/photo_sharing_app.git (push)

$  heroku git:remote -a falling-wind-1624
 !    You do not have access to the app falling-wind-1624.

$ heroku git:remote -a cherry-custard-2763
Git remote heroku updated

$ git push heroku master
``````````````````````````````
 
  When I hit the enter the same error displayed as earlier, that is

error: failed to push some refs to 'https://git.heroku.com/cherry-custard-2763.git'

=> Written some codes in end of Gemfile
```````````````````````````
group :production, :staging do
  gem "pg"
end

group :development, :test do
  gem "sqlite3-ruby", "~> 1.3.0", :require => "sqlite3"
end
``````````````````````````
=> Again tried to ran
```````````````````````````
$git add .
$git commit -m "Initial commit"

[master 04fe845] Initial commit
 3 files changed, 13 insertions(+), 1 deletion(-)
 create mode 100644 app/views/pictures/edit.html.erb

$git push heroku master

Counting objects: 100, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (88/88), done.
Writing objects: 100% (100/100), 109.82 KiB | 0 bytes/s, done.
Total 100 (delta 10), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.0.0
remote: -----> Installing dependencies using 1.7.12
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        You are trying to install in deployment mode after changing
remote:        your Gemfile. Run `bundle install` elsewhere and add the
remote:        updated Gemfile.lock to version control.
remote:        You have added to the Gemfile:
remote:        * pg
remote:        * sqlire3-ruby (~> 1.3.0)
remote:        Bundler Output: You are trying to install in deployment mode after changing
remote:        your Gemfile. Run `bundle install` elsewhere and add the
remote:        updated Gemfile.lock to version control.
remote:        
remote:        You have added to the Gemfile:
remote:        * pg
remote:        * sqlire3-ruby (~> 1.3.0)
remote:  !
remote:  !     Failed to install gems via Bundler.
remote:  !
remote: 
remote:  !     Push rejected, failed to compile Ruby app
remote: 
remote: Verifying deploy...
remote: 
remote: !	Push rejected to apricot-crisp-6005.
remote: 
To https://git.heroku.com/apricot-crisp-6005.git
 ! [remote rejected] master -> master (pre-receive hook declined)
error: failed to push some refs to 'https://git.heroku.com/apricot-crisp-6005.git'
```````````````````````
=> Changed config/database.yml to
``````````````````````````
# SQLite version 3.x
#   gem install sqlite3
#
#   Ensure the SQLite 3 gem is defined in your Gemfile
#   gem 'sqlite3'
#
default: &default
  adapter: postgresql
  pool: 5
  timeout: 5000

development:
  <<: *default
  database: my_database_development

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: my_database_test

production:
  <<: *default
  database: my_database_production
````````````````````````````

=> Tried to install psotgresql locally by doin
``````````````````````````
$sudo apt-get install postgresql


[sudo] password for manojava: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  lib32z1 libc6-i386
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  libpq5 postgresql-9.4 postgresql-client-9.4 postgresql-client-common
  postgresql-common
Suggested packages:
  postgresql-doc oidentd ident-server locales-all postgresql-doc-9.4
The following NEW packages will be installed:
  libpq5 postgresql postgresql-9.4 postgresql-client-9.4
  postgresql-client-common postgresql-common
0 upgraded, 6 newly installed, 0 to remove and 5 not upgraded.
Need to get 3,921 kB of archives.
After this operation, 16.1 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main libpq5 amd64 9.4.1-0ubuntu0.14.10 [76.6 kB]
Get:2 http://in.archive.ubuntu.com/ubuntu/ utopic/main postgresql-client-common all 162 [27.3 kB]
Get:3 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main postgresql-client-9.4 amd64 9.4.1-0ubuntu0.14.10 [816 kB]
Get:4 http://in.archive.ubuntu.com/ubuntu/ utopic/main postgresql-common all 162 [145 kB]
Get:5 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main postgresql-9.4 amd64 9.4.1-0ubuntu0.14.10 [2,849 kB]
Get:6 http://in.archive.ubuntu.com/ubuntu/ utopic/main postgresql all 9.4+162 [5,768 B]
Fetched 3,921 kB in 1min 1s (63.7 kB/s)                                        
Preconfiguring packages ...
Selecting previously unselected package libpq5:amd64.
(Reading database ... 202865 files and directories currently installed.)
Preparing to unpack .../libpq5_9.4.1-0ubuntu0.14.10_amd64.deb ...
Unpacking libpq5:amd64 (9.4.1-0ubuntu0.14.10) ...
Selecting previously unselected package postgresql-client-common.
Preparing to unpack .../postgresql-client-common_162_all.deb ...
Unpacking postgresql-client-common (162) ...
Selecting previously unselected package postgresql-client-9.4.
Preparing to unpack .../postgresql-client-9.4_9.4.1-0ubuntu0.14.10_amd64.deb ...
Unpacking postgresql-client-9.4 (9.4.1-0ubuntu0.14.10) ...
Selecting previously unselected package postgresql-common.
Preparing to unpack .../postgresql-common_162_all.deb ...
Adding 'diversion of /usr/bin/pg_config to /usr/bin/pg_config.libpq-dev by postgresql-common'
Unpacking postgresql-common (162) ...
Selecting previously unselected package postgresql-9.4.
Preparing to unpack .../postgresql-9.4_9.4.1-0ubuntu0.14.10_amd64.deb ...
Unpacking postgresql-9.4 (9.4.1-0ubuntu0.14.10) ...
Selecting previously unselected package postgresql.
Preparing to unpack .../postgresql_9.4+162_all.deb ...
Unpacking postgresql (9.4+162) ...
Processing triggers for man-db (2.7.0.2-2) ...
Processing triggers for ureadahead (0.100.0-16) ...
ureadahead will be reprofiled on next reboot
Setting up libpq5:amd64 (9.4.1-0ubuntu0.14.10) ...
Setting up postgresql-client-common (162) ...
Setting up postgresql-client-9.4 (9.4.1-0ubuntu0.14.10) ...
update-alternatives: using /usr/share/postgresql/9.4/man/man1/psql.1.gz to provide /usr/share/man/man1/psql.1.gz (psql.1.gz) in auto mode
Setting up postgresql-common (162) ...
Adding user postgres to group ssl-cert

Creating config file /etc/postgresql-common/createcluster.conf with new version

Creating config file /etc/logrotate.d/postgresql-common with new version
Building PostgreSQL dictionaries from installed myspell/hunspell packages...
  en_us
Removing obsolete dictionary files:
 * No PostgreSQL clusters exist; see "man pg_createcluster"
Processing triggers for ureadahead (0.100.0-16) ...
Setting up postgresql-9.4 (9.4.1-0ubuntu0.14.10) ...
Creating new cluster 9.4/main ...
  config /etc/postgresql/9.4/main
  data   /var/lib/postgresql/9.4/main
  locale en_IN
  port   5432
update-alternatives: using /usr/share/postgresql/9.4/man/man1/postmaster.1.gz to provide /usr/share/man/man1/postmaster.1.gz (postmaster.1.gz) in auto mode
 * Starting PostgreSQL 9.4 database server                               [ OK ] 
Setting up postgresql (9.4+162) ...
Processing triggers for libc-bin (2.19-10ubuntu2.3) ...
````````````````````````````
=> Again ran
``````````````````
$ git add .

$ git commit -m "Inotial commit"

$ git push heroku master

*same as earlier*

remote:        You have added to the Gemfile:
remote:        * pg
remote:        * sqlire3-ruby (~> 1.3.0)
remote:        Bundler Output: You are trying to install in deployment mode after changing
remote:        your Gemfile. Run `bundle install` elsewhere and add the
remote:        updated Gemfile.lock to version control.
remote:        
remote:        You have added to the Gemfile:
remote:        * pg
remote:        * sqlire3-ruby (~> 1.3.0)
remote:  !
remote:  !     Failed to install gems via Bundler.
remote:  !
remote: 
remote:  !     Push rejected, failed to compile Ruby app
remote: 
remote: Verifying deploy...
remote: 
remote: !	Push rejected to apricot-crisp-6005.
remote: 
To https://git.heroku.com/apricot-crisp-6005.git
 ! [remote rejected] master -> master (pre-receive hook declined)
error: failed to push some refs to 'https://git.heroku.com/apricot-crisp-6005.git'
`````````````````````````````
=> Based on the comment, that is

I was stuck on this for hours looking at every answer here, but I couldn't get enough details to make it come together. This paged walked me through everything. http://railsapps.github.io/rails-heroku-tutorial.html


=>Use SQLite Locally and PostgreSQL on Heroku:

As a general practice, you should use the same environment for local development as you do for production, which means using the same database systems locally and in production. In practice, with ActiveRecord isolating the database system, this may not be critically important.

If you don’t want to develop using PostgreSQL locally, you can set up your Gemfile to use SQLite for development and PostgreSQL for production. To switch from SQLite to PostgreSQL for deployment to Heroku, edit your Gemfile and change this line:
```````
gem 'sqlite3'
``````````
To this:
```````````````````
group :development, :test do
  gem 'sqlite3'
end
group :production do
  gem 'pg'
end
`````````````````````
Run bundle install --without production to update your gems. The flag --without production allows you to skip local installation of the pg gem; otherwise, you will have to install PostgreSQL locally (the pg gem won’t install if PostgreSQL is not installed).

````````````````````````
 bundle install --without production
Fetching gem metadata from https://rubygems.org/..........
Fetching version metadata from https://rubygems.org/..
Resolving dependencies...
Using rake 10.4.2
Using i18n 0.7.0
Using json 1.8.2
Using minitest 5.5.1
Using thread_safe 0.3.5
Using tzinfo 1.2.2
Using activesupport 4.2.1
Using builder 3.2.2
Using erubis 2.7.0
Using mini_portile 0.6.2
Using nokogiri 1.6.6.2
Using rails-deprecated_sanitizer 1.0.3
Using rails-dom-testing 1.0.6
Using loofah 2.0.1
Using rails-html-sanitizer 1.0.2
Using actionview 4.2.1
Using rack 1.6.0
Using rack-test 0.6.3
Using actionpack 4.2.1
Using globalid 0.3.3
Using activejob 4.2.1
Using mime-types 2.4.3
Using mail 2.6.3
Using actionmailer 4.2.1
Using activemodel 4.2.1
Using arel 6.0.0
Using activerecord 4.2.1
Using debug_inspector 0.0.2
Using binding_of_caller 0.7.2
Using bundler 1.8.5
Using columnize 0.9.0
Using byebug 4.0.4
Using coffee-script-source 1.9.1
Using execjs 2.4.0
Using coffee-script 2.3.0
Using thor 0.19.1
Using railties 4.2.1
Using coffee-rails 4.1.0
Using hike 1.2.3
Using multi_json 1.11.0
Using jbuilder 2.2.12
Using jquery-rails 4.0.3
Using tilt 1.4.1
Using sprockets 2.12.3
Using sprockets-rails 2.2.4
Using rails 4.2.1
Using rdoc 4.2.0
Using sass 3.4.13
Using sass-rails 5.0.3
Using sdoc 0.4.1
Using spring 1.3.3
Using sqlite3 1.3.10
Using turbolinks 2.5.3
Using uglifier 2.7.1
Using web-console 2.1.2
Bundle complete! 13 Gemfile dependencies, 55 gems now installed.
Gems in the group production were not installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
`````````````````````

=>Ran again 

```````````````````
git add.
git commit
git push heroku master

Counting objects: 124, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (112/112), done.
Writing objects: 100% (124/124), 111.76 KiB | 0 bytes/s, done.
Total 124 (delta 27), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.0.0
remote: -----> Installing dependencies using 1.7.12
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        Fetching gem metadata from https://rubygems.org/...........
remote:        Installing i18n 0.7.0
remote:        Installing rake 10.4.2
remote:        Installing thread_safe 0.3.5
remote:        Installing minitest 5.5.1
remote:        Installing builder 3.2.2
remote:        Installing erubis 2.7.0
remote:        Installing mini_portile 0.6.2
remote:        Installing rack 1.6.0
remote:        Installing mime-types 2.4.3
remote:        Installing arel 6.0.0
remote:        Installing coffee-script-source 1.9.1
remote:        Installing execjs 2.4.0
remote:        Installing hike 1.2.3
remote:        Installing thor 0.19.1
remote:        Installing multi_json 1.11.0
remote:        Using bundler 1.7.12
remote:        Installing tilt 1.4.1
remote:        Installing sass 3.4.13
remote:        Installing tzinfo 1.2.2
remote:        Installing json 1.8.2
remote:        Installing rack-test 0.6.3
remote:        Installing mail 2.6.3
remote:        Installing coffee-script 2.3.0
remote:        Installing sprockets 2.12.3
remote:        Installing activesupport 4.2.1
remote:        Installing rdoc 4.2.0
remote:        Installing uglifier 2.7.1
remote:        Installing rails-deprecated_sanitizer 1.0.3
remote:        Installing globalid 0.3.3
remote:        Installing activemodel 4.2.1
remote:        Installing jbuilder 2.2.12
remote:        Installing sdoc 0.4.1
remote:        Installing activejob 4.2.1
remote:        Installing activerecord 4.2.1
remote:        Installing nokogiri 1.6.6.2
remote:        Installing rails-dom-testing 1.0.6
remote:        Installing loofah 2.0.1
remote:        Installing pg 0.18.1
remote:        Installing rails-html-sanitizer 1.0.2
remote:        Installing actionview 4.2.1
remote:        Installing actionpack 4.2.1
remote:        Installing sprockets-rails 2.2.4
remote:        Installing actionmailer 4.2.1
remote:        Installing railties 4.2.1
remote:        Installing coffee-rails 4.1.0
remote:        Installing jquery-rails 4.0.3
remote:        Installing sass-rails 5.0.3
remote:        Installing turbolinks 2.5.3
remote:        Installing rails 4.2.1
remote:        Your bundle is complete!
remote:        Gems in the groups development and test were not installed.
remote:        It was installed into ./vendor/bundle
remote:        Post-install message from rdoc:
remote:        Depending on your version of ruby, you may need to install ruby rdoc/ri data:
remote:        <= 1.8.6 : unsupported
remote:        = 1.8.7 : gem install rdoc-data; rdoc-data --install
remote:        = 1.9.1 : gem install rdoc-data; rdoc-data --install
remote:        >= 1.9.2 : nothing to do! Yay!
remote:        Bundle completed (80.17s)
remote:        Cleaning up the bundler cache.
remote: -----> Preparing app for Rails asset pipeline
remote:        Running: rake assets:precompile
remote:        I, [2015-04-02T09:02:03.478344 #1122]  INFO -- : Writing /tmp/build_95cf44fd591629489caa8d37da7ca02d/public/assets/application-e6cff9c2977be77554fe3f6532a420dc.js
remote:        I, [2015-04-02T09:02:03.536664 #1122]  INFO -- : Writing /tmp/build_95cf44fd591629489caa8d37da7ca02d/public/assets/application-6aebeb15e940edb8775e3c68eda659aa.css
remote:        Asset precompilation completed (14.13s)
remote:        Cleaning assets
remote:        Running: rake assets:clean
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
remote: -----> Compressing... done, 23.1MB
remote: -----> Launching... done, v6
remote:        https://apricot-crisp-6005.herokuapp.com/ deployed to Heroku
remote: 
remote:  !   Cedar-10 will reach end-of-life on November 4th, 2015.
remote:  !   Upgrade to Cedar-14 at your earliest convenience.
remote:  !   For more information, check out the following Dev Center article:
remote:  !   https://devcenter.heroku.com/articles/cedar-14-migration
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/apricot-crisp-6005.git
 * [new branch]      master -> master
```````````````````````````

=>Use PostgreSQL Locally and on Heroku

If you’d like to use PostgreSQL both locally and on Heroku for production, edit your Gemfile and change this line:
`````````````````
gem 'sqlite3'
```````````````
To this:
```````````
gem 'pg'
```````````
You’ll have to install PostgreSQL locally before running bundle install.


=> To see the logs,
`````````````````````````````
$ heroku logs -t

2015-04-02T05:44:48.740343+00:00 heroku[api]: Release v2 created by manojava.koushik93@gmail.com
2015-04-02T05:44:48.740308+00:00 heroku[api]: Enable Logplex by manojava.koushik93@gmail.com
2015-04-02T06:46:05.732643+00:00 heroku[router]: at=info code=H81 desc="Blank app" method=GET path="/" host=apricot-crisp-6005.herokuapp.com request_id=46f4df2a-c2a2-426d-ac04-d793a8ea2fde fwd="61.3.23.219" dyno= connect= service= status=502 bytes=
2015-04-02T06:46:06.118107+00:00 heroku[router]: at=info code=H81 desc="Blank app" method=GET path="/favicon.ico" host=apricot-crisp-6005.herokuapp.com request_id=ff192686-1edb-48e3-b059-386c550cc975 fwd="61.3.23.219" dyno= connect= service= status=502 bytes=
2015-04-02T09:02:17.500947+00:00 heroku[api]: Set LANG, RAILS_ENV, RACK_ENV, SECRET_KEY_BASE, RAILS_SERVE_STATIC_FILES config vars by manojava.koushik93@gmail.com
2015-04-02T09:02:17.500947+00:00 heroku[api]: Release v3 created by manojava.koushik93@gmail.com
2015-04-02T09:02:18.190723+00:00 heroku[api]: Set DATABASE_URL config vars by manojava.koushik93@gmail.com
2015-04-02T09:02:18.190723+00:00 heroku[api]: Release v4 created by manojava.koushik93@gmail.com
2015-04-02T09:02:18.282146+00:00 heroku[api]: Release v5 created by manojava.koushik93@gmail.com
2015-04-02T09:02:18.282146+00:00 heroku[api]: Attach HEROKU_POSTGRESQL_GREEN resource by manojava.koushik93@gmail.com
2015-04-02T09:02:18.738762+00:00 heroku[api]: Scale to web=1 by manojava.koushik93@gmail.com
2015-04-02T09:02:18.833342+00:00 heroku[api]: Release v6 created by manojava.koushik93@gmail.com
2015-04-02T09:02:18.833342+00:00 heroku[api]: Deploy 5440a0e by manojava.koushik93@gmail.com
2015-04-02T09:02:22.166728+00:00 heroku[web.1]: Starting process with command `bin/rails server -p 50763 -e production`
2015-04-02T09:02:27.606777+00:00 app[web.1]: [2015-04-02 09:02:27] INFO  WEBrick::HTTPServer#start: pid=3 port=50763
2015-04-02T09:02:27.606208+00:00 app[web.1]: [2015-04-02 09:02:27] INFO  WEBrick 1.3.1
2015-04-02T09:02:27.606305+00:00 app[web.1]: [2015-04-02 09:02:27] INFO  ruby 2.0.0 (2015-02-25) [x86_64-linux]
2015-04-02T09:02:27.995397+00:00 heroku[web.1]: State changed from starting to up
2015-04-02T09:09:20.254999+00:00 heroku[router]: at=info method=GET path="/" host=apricot-crisp-6005.herokuapp.com request_id=0d695974-490d-426c-a6e0-80e7e8243e81 fwd="117.192.80.12" dyno=web.1 connect=2ms service=76ms status=404 bytes=1829
2015-04-02T09:09:20.731830+00:00 heroku[router]: at=info method=GET path="/favicon.ico" host=apricot-crisp-6005.herokuapp.com request_id=df315474-0b31-4341-ae92-4667b64d776b fwd="117.192.80.12" dyno=web.1 connect=2ms service=5ms status=200 bytes=228
2015-04-02T09:09:26.564081+00:00 heroku[router]: at=info method=GET path="/" host=apricot-crisp-6005.herokuapp.com request_id=abfa8182-6162-4392-aae0-64a1e32b7283 fwd="117.192.80.12" dyno=web.1 connect=6ms service=12ms status=404 bytes=1829
2015-04-02T09:09:27.102915+00:00 heroku[router]: at=info method=GET path="/favicon.ico" host=apricot-crisp-6005.herokuapp.com request_id=1612fc92-056a-4270-ac3b-0f546dab8fc9 fwd="117.192.80.12" dyno=web.1 connect=2ms service=4ms status=200 bytes=228
2015-04-02T09:09:33.052144+00:00 heroku[router]: at=info method=GET path="/pictures" host=apricot-crisp-6005.herokuapp.com request_id=315fca88-9de1-4c6c-bb56-4c5f85487949 fwd="117.192.80.12" dyno=web.1 connect=1ms service=39ms status=500 bytes=1754
2015-04-02T09:09:39.474296+00:00 heroku[router]: at=info method=GET path="/" host=apricot-crisp-6005.herokuapp.com request_id=09650d09-3c0b-4da9-b40d-816a8824f328 fwd="117.192.80.12" dyno=web.1 connect=2ms service=6ms status=404 bytes=1829
2015-04-02T09:09:43.826148+00:00 heroku[router]: at=info method=GET path="/index.html" host=apricot-crisp-6005.herokuapp.com request_id=3fe46b66-2228-41a6-9221-44c2c1ff84f5 fwd="117.192.80.12" dyno=web.1 connect=3ms service=6ms status=404 bytes=1829
2015-04-02T09:10:47.516465+00:00 heroku[router]: at=info method=GET path="/" host=apricot-crisp-6005.herokuapp.com request_id=e89cc826-87bb-4ada-88e5-106bf1e263e8 fwd="117.192.80.12" dyno=web.1 connect=2ms service=7ms status=404 bytes=1829
2015-04-02T09:10:47.924614+00:00 heroku[router]: at=info method=GET path="/favicon.ico" host=apricot-crisp-6005.herokuapp.com request_id=10d7ae06-c8da-44f4-88cf-99f85934a274 fwd="117.192.80.12" dyno=web.1 connect=1ms service=4ms status=304 bytes=133
 
```````````````````````````````````````````


=> Meaning of  at=info code=H81 desc="Blank app" method=GET path="/" host=apricot-crisp-6005.herokuapp.com request_id=46f4df2a-c2a2-426d-ac04-d793a8ea2fde fwd="61.3.23.219" dyno= connect= service= status=502 bytes=


    method: HTTP request method
    path: HTTP request path and query string
    host: HTTP request Host header value
    fwd: HTTP request X-Forwarded-For header value
    dyno: name of the dyno that serviced the request
    connect: amount of time in milliseconds spent establishing a connection to the backend web process
    service: amount of time in milliseconds spent proxying data between the backend web process and the client
    status: HTTP response code
    bytes:Number of bytes transferred from the backend web process to the client
    
    code: Heroku error code
    desc: description of error


=>. Uploaded Screenshots to wiki page.
   a. clicked on issues that is on the right side of the github homepage.
   b. created a new issue
   c. drag and dropped the images. While doing this image URL is automatically generated and copied the URL.
   d. In wiki page, clicked on insert image and there URL is pasted and inserted the image. 

=> Config/routes.rb edited to
   `````````````````
   default: &default
  adapter: postgresql
  pool: 5
  timeout: 5000

development:
  <<: *default
  database: my_database_development

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: my_database_test

production:
  <<: *default
  database: my_database_production
`````````````````
Again ran 
```````````````
git push origin master

git push heroku master

Verifying deploy... done.
To https://git.heroku.com/apricot-crisp-6005.git
   0aa862b..d2952db  master -> master
`````````````````````


 But not running on https://apricot-crisp-6005.herokuapp.com/.