=> Added the Heroku gem to your application’s Gemfile
```````````
gem 'heroku'

```````````

Now ran 
````````````````````````
$ bindle install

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
Installing addressable 2.3.8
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
Installing excon 0.45.1
Using multi_json 1.11.0
Installing heroku-api 0.3.23
Installing launchy 2.4.3
Installing netrc 0.10.3
Installing rest-client 1.6.7
Installing rubyzip 0.9.9
Installing heroku 3.30.6
Using hike 1.2.3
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
Bundle complete! 13 Gemfile dependencies, 63 gems now installed.
Gems in the group production were not installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
Post-install message from heroku:
 !    The `heroku` gem has been deprecated and replaced with the Heroku Toolbelt.
 !    Download and install from: https://toolbelt.heroku.com
 !    For API access, see: https://github.com/heroku/heroku.rb
````````````````````````

Download and install from: https://toolbelt.heroku.com

toolbet has already installed in my system.


=> Gem file is altered from
``````````
gem 'sqlite3
```````````

to

````````````
group :development, :test do
  gem 'sqlite3'
end
group :production, :staging do
  gem 'pg'
end
`````````````
And ran bundle install again with --without production,

```````````````````````````
$ bundle install --without production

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
Using addressable 2.3.8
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
Using excon 0.45.1
Using multi_json 1.11.0
Using heroku-api 0.3.23
Using launchy 2.4.3
Using netrc 0.10.3
Using rest-client 1.6.7
Using rubyzip 0.9.9
Using heroku 3.30.6
Using hike 1.2.3
Using jbuilder 2.2.12
Using jquery-rails 4.0.3

Gem::Ext::BuildError: ERROR: Failed to build gem native extension.

    /home/manojava/.rvm/rubies/ruby-2.2.0/bin/ruby -r ./siteconf20150403-6172-17nwrc0.rb extconf.rb 
checking for pg_config... yes
Using config values from /usr/bin/pg_config
You need to install postgresql-server-dev-X.Y for building a server-side extension or libpq-dev for building a client-side application.
You need to install postgresql-server-dev-X.Y for building a server-side extension or libpq-dev for building a client-side application.
checking for libpq-fe.h... no
Can't find the 'libpq-fe.h header
*** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.

Provided configuration options:
	--with-opt-dir
	--without-opt-dir
	--with-opt-include
	--without-opt-include=${opt-dir}/include
	--with-opt-lib
	--without-opt-lib=${opt-dir}/lib
	--with-make-prog
	--without-make-prog
	--srcdir=.
	--curdir
	--ruby=/home/manojava/.rvm/rubies/ruby-2.2.0/bin/$(RUBY_BASE_NAME)
	--with-pg
	--without-pg
	--enable-windows-cross
	--disable-windows-cross
	--with-pg-config
	--without-pg-config
	--with-pg_config
	--without-pg_config
	--with-pg-dir
	--without-pg-dir
	--with-pg-include
	--without-pg-include=${pg-dir}/include
	--with-pg-lib
	--without-pg-lib=${pg-dir}/lib

extconf failed, exit code 1

Gem files will remain installed in /home/manojava/.rvm/gems/ruby-2.2.0/gems/pg-0.18.1 for inspection.
Results logged to /home/manojava/.rvm/gems/ruby-2.2.0/extensions/x86_64-linux/2.2.0/pg-0.18.1/gem_make.out
An error occurred while installing pg (0.18.1), and Bundler cannot continue.
Make sure that `gem install pg -v '0.18.1'` succeeds before bundling.
`````````````````````````````

=> To install pg gem,
```````````````````````````````
$ sudo apt-get install postgresql-client libpq5 libpq-dev


Reading package lists... Done
Building dependency tree       
Reading state information... Done
libpq5 is already the newest version.
libpq5 set to manually installed.
The following packages were automatically installed and are no longer required:
  lib32z1 libc6-i386
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  comerr-dev krb5-multidev libgssrpc4 libkadm5clnt-mit9 libkadm5srv-mit9 libkdb5-7
Suggested packages:
  krb5-doc krb5-user postgresql-doc-9.4
The following NEW packages will be installed:
  comerr-dev krb5-multidev libgssrpc4 libkadm5clnt-mit9 libkadm5srv-mit9 libkdb5-7 libpq-dev postgresql-client
0 upgraded, 8 newly installed, 0 to remove and 4 not upgraded.
Need to get 478 kB of archives.
After this operation, 2,694 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main libgssrpc4 amd64 1.12.1+dfsg-10ubuntu0.1 [54.4 kB]
Get:2 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main libkadm5clnt-mit9 amd64 1.12.1+dfsg-10ubuntu0.1 [36.9 kB]
Get:3 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main libkdb5-7 amd64 1.12.1+dfsg-10ubuntu0.1 [37.0 kB]
Get:4 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main libkadm5srv-mit9 amd64 1.12.1+dfsg-10ubuntu0.1 [51.3 kB]
Get:5 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main comerr-dev amd64 2.1-1.42.10-1.1ubuntu1.2 [38.4 kB]
Get:6 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main krb5-multidev amd64 1.12.1+dfsg-10ubuntu0.1 [114 kB]
Get:7 http://in.archive.ubuntu.com/ubuntu/ utopic-updates/main libpq-dev amd64 9.4.1-0ubuntu0.14.10 [141 kB]                                   
Get:8 http://in.archive.ubuntu.com/ubuntu/ utopic/main postgresql-client all 9.4+162 [5,786 B]                                                 
Fetched 478 kB in 11s (43.1 kB/s)                                                                                                              
Selecting previously unselected package libgssrpc4:amd64.
(Reading database ... 203304 files and directories currently installed.)
Preparing to unpack .../libgssrpc4_1.12.1+dfsg-10ubuntu0.1_amd64.deb ...
Unpacking libgssrpc4:amd64 (1.12.1+dfsg-10ubuntu0.1) ...
Selecting previously unselected package libkadm5clnt-mit9:amd64.
Preparing to unpack .../libkadm5clnt-mit9_1.12.1+dfsg-10ubuntu0.1_amd64.deb ...
Unpacking libkadm5clnt-mit9:amd64 (1.12.1+dfsg-10ubuntu0.1) ...
Selecting previously unselected package libkdb5-7:amd64.
Preparing to unpack .../libkdb5-7_1.12.1+dfsg-10ubuntu0.1_amd64.deb ...
Unpacking libkdb5-7:amd64 (1.12.1+dfsg-10ubuntu0.1) ...
Selecting previously unselected package libkadm5srv-mit9:amd64.
Preparing to unpack .../libkadm5srv-mit9_1.12.1+dfsg-10ubuntu0.1_amd64.deb ...
Unpacking libkadm5srv-mit9:amd64 (1.12.1+dfsg-10ubuntu0.1) ...
Selecting previously unselected package comerr-dev.
Preparing to unpack .../comerr-dev_2.1-1.42.10-1.1ubuntu1.2_amd64.deb ...
Unpacking comerr-dev (2.1-1.42.10-1.1ubuntu1.2) ...
Selecting previously unselected package krb5-multidev.
Preparing to unpack .../krb5-multidev_1.12.1+dfsg-10ubuntu0.1_amd64.deb ...
Unpacking krb5-multidev (1.12.1+dfsg-10ubuntu0.1) ...
Selecting previously unselected package libpq-dev.
Preparing to unpack .../libpq-dev_9.4.1-0ubuntu0.14.10_amd64.deb ...
Unpacking libpq-dev (9.4.1-0ubuntu0.14.10) ...
Selecting previously unselected package postgresql-client.
Preparing to unpack .../postgresql-client_9.4+162_all.deb ...
Unpacking postgresql-client (9.4+162) ...
Processing triggers for install-info (5.2.0.dfsg.1-4) ...
Processing triggers for man-db (2.7.0.2-2) ...
Processing triggers for doc-base (0.10.6) ...
Processing 1 added doc-base file...
Setting up libgssrpc4:amd64 (1.12.1+dfsg-10ubuntu0.1) ...
Setting up libkadm5clnt-mit9:amd64 (1.12.1+dfsg-10ubuntu0.1) ...
Setting up libkdb5-7:amd64 (1.12.1+dfsg-10ubuntu0.1) ...
Setting up libkadm5srv-mit9:amd64 (1.12.1+dfsg-10ubuntu0.1) ...
Setting up comerr-dev (2.1-1.42.10-1.1ubuntu1.2) ...
Setting up krb5-multidev (1.12.1+dfsg-10ubuntu0.1) ...
Setting up libpq-dev (9.4.1-0ubuntu0.14.10) ...
Setting up postgresql-client (9.4+162) ...
Processing triggers for libc-bin (2.19-10ubuntu2.3) ...
manojava@manojava-TM4750:~/photo_sharing_app$ mv ~/.rvm/usr/lib ~/.rvm/usr/lib_rvm 
mv: cannot stat ‘/home/manojava/.rvm/usr/lib’: No such file or directory
manojava@manojava-TM4750:~/photo_sharing_app$ gem install pg  --   --with-pg-lib=/usr/lib
Building native extensions with: '--with-pg-lib=/usr/lib'
This could take a while...
Successfully installed pg-0.18.1
invalid options: -f fivefish
(invalid options are ignored)
Parsing documentation for pg-0.18.1
Installing ri documentation for pg-0.18.1
Done installing documentation for pg after 4 seconds
1 gem installed
`````````````````````````````
=> Now ran budle install agian,
`````````````````````````````````
$bundle install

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
Using addressable 2.3.8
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
Using excon 0.45.1
Using multi_json 1.11.0
Using heroku-api 0.3.23
Using launchy 2.4.3
Using netrc 0.10.3
Using rest-client 1.6.7
Using rubyzip 0.9.9
Using heroku 3.30.6
Using hike 1.2.3
Using jbuilder 2.2.12
Using jquery-rails 4.0.3
Using pg 0.18.1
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
Bundle complete! 14 Gemfile dependencies, 64 gems now installed.
Gems in the group production were not installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
``````````````````````````````

=> Continued with
``````````
$ git add .
$ git commit
$ git push origin master
$ git push heroku master
````````````
Opend in browser http://apricot-crisp-6005.herokuapp.com/pictures, Now got a error message something went wrong.


=> Later database.yml again changed to
````````````````````````````
default: &default
  adapter: postgresql
  pool: 5
  timeout: 5000

development:
adapter: sqlite3
pool: 5
timeout: 5000
database: db/development.sqlite3



# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: my_database_test

production:
  <<: *default
  database: my_database_production
`````````````````````````

And ran
``````````
$ heroku run rake db:migrate

Running `rake db:migrate` attached to terminal... up, run.4037

$ git add .

$ git commit -m "Editing files"

$ git push origin master

$ git push heroku master

``````````````````
Now Opend in browser http://apricot-crisp-6005.herokuapp.com/pictures, Now got a error message Aplication error.


=> Read A Guide to Testing Rails Applications,

While ran
``````````````````
$ bin/rails generate scaffold picture image_url:string name:string description:text place:string


/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/connection_specification.rb:248:in `resolve_symbol_connection': 'sqlite3' database is not configured. Available: ["default", "development", "adapter", "pool", "timeout", "database", "test", "production"] (ActiveRecord::AdapterNotSpecified)
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/connection_specification.rb:231:in `resolve_string_connection'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/connection_specification.rb:213:in `resolve_connection'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/connection_specification.rb:139:in `resolve'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/connection_specification.rb:151:in `block in resolve_all'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/connection_specification.rb:150:in `each'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/connection_specification.rb:150:in `resolve_all'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:69:in `resolve'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/core.rb:46:in `configurations='
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/railtie.rb:117:in `block (2 levels) in <class:Railtie>'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/lazy_load_hooks.rb:38:in `instance_eval'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/lazy_load_hooks.rb:38:in `execute_hook'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/lazy_load_hooks.rb:45:in `block in run_load_hooks'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/lazy_load_hooks.rb:44:in `each'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/lazy_load_hooks.rb:44:in `run_load_hooks'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/base.rb:316:in `<module:ActiveRecord>'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/base.rb:26:in `<top (required)>'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:319:in `active_record_configured?'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:251:in `disconnect_database'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:97:in `preload'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:143:in `serve'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:131:in `block in run'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:125:in `loop'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:125:in `run'
	from /home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application/boot.rb:18:in `<top (required)>'
	from /home/manojava/.rvm/rubies/ruby-2.2.0/lib/ruby/site_ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require'
	from /home/manojava/.rvm/rubies/ruby-2.2.0/lib/ruby/site_ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require'
	from -e:1:in `<main>'
```````````````````````````````````````

=> App pushed successfully to heroku. Now its working both in local system and at http://apricot-crisp-6005.herokuapp.com/pictures.
  
  Error was indentation in yml file.

=> Again ran wit scaffold,

 It is asking to use --skip or --force to resolve conflict.

=> I tried for differnt application with --force option. But the app is not working now.
  so i did not try for the main application.