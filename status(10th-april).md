=> Bootstrap Installation.

Installed npm using

```````````````````````````
$ sudo apt-get install npm
```````````````````````````

Bootstrap installed using npm using,

``````````````````````````
$ npm install bootstrap

bootstrap@3.3.4 node_modules/bootstrap
``````````````````````````

=> To install Grunt, need to install node.js first.


````````````````````````````````````````
$ curl -sL https://deb.nodesource.com/setup | sudo bash -
[sudo] password for manojava: 

 Installing the NodeSource Node.js 0.10 repo...


 Populating apt-get cache...

+ apt-get update
Ign http://dl.google.com stable InRelease
Ign http://dl.google.com stable InRelease                                      
Ign http://in.archive.ubuntu.com utopic InRelease                              
Hit http://dl.google.com stable Release.gpg                                    
Hit http://dl.google.com stable Release.gpg                                    
Ign http://security.ubuntu.com utopic-security InRelease                       
Ign http://in.archive.ubuntu.com utopic-updates InRelease                      
Hit http://dl.google.com stable Release                                        
Ign http://extras.ubuntu.com utopic InRelease                                  
Ign http://in.archive.ubuntu.com utopic-backports InRelease                    
Hit http://dl.google.com stable Release                                        
Get:1 http://security.ubuntu.com utopic-security Release.gpg [933 B]           
Hit http://dl.google.com stable/main amd64 Packages                            
Hit http://in.archive.ubuntu.com utopic Release.gpg                            
Hit http://extras.ubuntu.com utopic Release.gpg                                
Hit http://dl.google.com stable/main i386 Packages                             
Get:2 http://security.ubuntu.com utopic-security Release [63.5 kB]             
Get:3 http://in.archive.ubuntu.com utopic-updates Release.gpg [933 B]          
Hit http://extras.ubuntu.com utopic Release                                    
Hit http://in.archive.ubuntu.com utopic-backports Release.gpg                  
Hit http://dl.google.com stable/main amd64 Packages                            
Hit http://dl.google.com stable/main i386 Packages                             
Hit http://in.archive.ubuntu.com utopic Release                                
Hit http://extras.ubuntu.com utopic/main Sources                               
Get:4 http://in.archive.ubuntu.com utopic-updates Release [63.5 kB]            
Get:5 http://security.ubuntu.com utopic-security/main Sources [51.3 kB]        
Hit http://extras.ubuntu.com utopic/main amd64 Packages                        
Hit http://extras.ubuntu.com utopic/main i386 Packages                         
Get:6 http://security.ubuntu.com utopic-security/restricted Sources [2,107 B]  
Hit http://in.archive.ubuntu.com utopic-backports Release                      
Get:7 http://security.ubuntu.com utopic-security/universe Sources [10.6 kB]    
Hit http://in.archive.ubuntu.com utopic/main Sources                           
Hit http://in.archive.ubuntu.com utopic/restricted Sources                     
Get:8 http://security.ubuntu.com utopic-security/multiverse Sources [1,951 B]  
Hit http://in.archive.ubuntu.com utopic/universe Sources                       
Ign http://dl.google.com stable/main Translation-en_IN                         
Get:9 http://security.ubuntu.com utopic-security/main amd64 Packages [171 kB]  
Ign http://toolbelt.heroku.com ./ InRelease                                    
Ign http://dl.google.com stable/main Translation-en                            
Hit http://in.archive.ubuntu.com utopic/multiverse Sources                     
Ign http://dl.google.com stable/main Translation-en_IN                         
Hit http://in.archive.ubuntu.com utopic/main amd64 Packages                    
Ign http://dl.google.com stable/main Translation-en                            
Hit http://in.archive.ubuntu.com utopic/restricted amd64 Packages              
Hit http://in.archive.ubuntu.com utopic/universe amd64 Packages                
Hit http://toolbelt.heroku.com ./ Release.gpg                                  
Hit http://in.archive.ubuntu.com utopic/multiverse amd64 Packages              
Hit http://in.archive.ubuntu.com utopic/main i386 Packages                     
Hit http://in.archive.ubuntu.com utopic/restricted i386 Packages               
Hit http://toolbelt.heroku.com ./ Release                                      
Hit http://in.archive.ubuntu.com utopic/universe i386 Packages                 
Hit http://in.archive.ubuntu.com utopic/multiverse i386 Packages               
Hit http://in.archive.ubuntu.com utopic/main Translation-en                    
Hit http://toolbelt.heroku.com ./ Packages                                     
Hit http://in.archive.ubuntu.com utopic/multiverse Translation-en              
Hit http://in.archive.ubuntu.com utopic/restricted Translation-en              
Ign http://extras.ubuntu.com utopic/main Translation-en_IN                     
Hit http://in.archive.ubuntu.com utopic/universe Translation-en                
Ign http://extras.ubuntu.com utopic/main Translation-en                        
Get:10 http://in.archive.ubuntu.com utopic-updates/main Sources [88.1 kB]      
Get:11 http://security.ubuntu.com utopic-security/restricted amd64 Packages [8,496 B]
Get:12 http://security.ubuntu.com utopic-security/universe amd64 Packages [61.8 kB]
Get:13 http://in.archive.ubuntu.com utopic-updates/restricted Sources [2,107 B]
Get:14 http://in.archive.ubuntu.com utopic-updates/universe Sources [23.2 kB]  
Ign http://toolbelt.heroku.com ./ Translation-en_IN                            
Get:15 http://security.ubuntu.com utopic-security/multiverse amd64 Packages [4,139 B]
Ign http://toolbelt.heroku.com ./ Translation-en                               
Get:16 http://security.ubuntu.com utopic-security/main i386 Packages [169 kB]  
Get:17 http://in.archive.ubuntu.com utopic-updates/multiverse Sources [1,951 B]
Get:18 http://in.archive.ubuntu.com utopic-updates/main amd64 Packages [247 kB]
Get:19 http://security.ubuntu.com utopic-security/restricted i386 Packages [8,438 B]
Get:20 http://security.ubuntu.com utopic-security/universe i386 Packages [61.6 kB]
Get:21 http://in.archive.ubuntu.com utopic-updates/restricted amd64 Packages [8,496 B]
Get:22 http://security.ubuntu.com utopic-security/multiverse i386 Packages [4,325 B]
Get:23 http://in.archive.ubuntu.com utopic-updates/universe amd64 Packages [90.8 kB]
Hit http://security.ubuntu.com utopic-security/main Translation-en             
Hit http://security.ubuntu.com utopic-security/multiverse Translation-en       
Hit http://security.ubuntu.com utopic-security/restricted Translation-en       
Hit http://security.ubuntu.com utopic-security/universe Translation-en         
Get:24 http://in.archive.ubuntu.com utopic-updates/multiverse amd64 Packages [4,139 B]
Get:25 http://in.archive.ubuntu.com utopic-updates/main i386 Packages [245 kB] 
Get:26 http://in.archive.ubuntu.com utopic-updates/restricted i386 Packages [8,438 B]
Get:27 http://in.archive.ubuntu.com utopic-updates/universe i386 Packages [90.7 kB]
Get:28 http://in.archive.ubuntu.com utopic-updates/multiverse i386 Packages [4,325 B]
Hit http://in.archive.ubuntu.com utopic-updates/main Translation-en            
Hit http://in.archive.ubuntu.com utopic-updates/multiverse Translation-en      
Hit http://in.archive.ubuntu.com utopic-updates/restricted Translation-en      
Hit http://in.archive.ubuntu.com utopic-updates/universe Translation-en        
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
Fetched 1,497 kB in 29s (51.2 kB/s)                                            
Reading package lists... Done

 Confirming "utopic" is supported...

+ curl -sLf -o /dev/null 'https://deb.nodesource.com/node_0.10/dists/utopic/Release'

 Adding the NodeSource signing key to your keyring...

+ curl -s https://deb.nodesource.com/gpgkey/nodesource.gpg.key | apt-key add -
OK

 Creating apt sources list file for the NodeSource Node.js 0.10 repo...

+ echo 'deb https://deb.nodesource.com/node_0.10 utopic main' > /etc/apt/sources.list.d/nodesource.list
+ echo 'deb-src https://deb.nodesource.com/node_0.10 utopic main' >> /etc/apt/sources.list.d/nodesource.list

 Running `apt-get update` for you...

+ apt-get update
Ign http://dl.google.com stable InRelease
Ign http://dl.google.com stable InRelease                                      
Hit http://dl.google.com stable Release.gpg                                    
Ign http://in.archive.ubuntu.com utopic InRelease                              
Hit http://dl.google.com stable Release.gpg                                    
Ign http://security.ubuntu.com utopic-security InRelease                       
Ign http://extras.ubuntu.com utopic InRelease                                  
Hit http://dl.google.com stable Release                                        
Hit http://dl.google.com stable Release                                        
Ign http://in.archive.ubuntu.com utopic-updates InRelease                      
Hit http://security.ubuntu.com utopic-security Release.gpg                     
Hit http://dl.google.com stable/main amd64 Packages                            
Hit http://extras.ubuntu.com utopic Release.gpg                                
Hit http://dl.google.com stable/main i386 Packages                             
Ign http://in.archive.ubuntu.com utopic-backports InRelease                    
Hit http://security.ubuntu.com utopic-security Release                         
Hit http://extras.ubuntu.com utopic Release                                    
Hit http://in.archive.ubuntu.com utopic Release.gpg                            
Hit http://security.ubuntu.com utopic-security/main Sources                    
Ign http://toolbelt.heroku.com ./ InRelease                                    
Hit http://dl.google.com stable/main amd64 Packages                            
Hit http://dl.google.com stable/main i386 Packages                             
Get:1 https://deb.nodesource.com utopic InRelease                              
Hit http://extras.ubuntu.com utopic/main Sources                               
Hit http://in.archive.ubuntu.com utopic-updates Release.gpg                    
Hit http://security.ubuntu.com utopic-security/restricted Sources              
Get:2 https://deb.nodesource.com utopic/main Sources                           
Hit http://in.archive.ubuntu.com utopic-backports Release.gpg                  
Hit http://extras.ubuntu.com utopic/main amd64 Packages                        
Hit http://security.ubuntu.com utopic-security/universe Sources                
Hit http://toolbelt.heroku.com ./ Release.gpg                                  
Get:3 https://deb.nodesource.com utopic/main amd64 Packages                    
Hit http://in.archive.ubuntu.com utopic Release                                
Hit http://security.ubuntu.com utopic-security/multiverse Sources              
Hit http://extras.ubuntu.com utopic/main i386 Packages                         
Get:4 https://deb.nodesource.com utopic/main i386 Packages                     
Hit http://in.archive.ubuntu.com utopic-updates Release                        
Hit http://security.ubuntu.com utopic-security/main amd64 Packages             
Get:5 https://deb.nodesource.com utopic/main Translation-en_IN                 
Hit http://in.archive.ubuntu.com utopic-backports Release                      
Hit http://toolbelt.heroku.com ./ Release                                      
Hit http://security.ubuntu.com utopic-security/restricted amd64 Packages       
Hit http://in.archive.ubuntu.com utopic/main Sources                           
Hit http://security.ubuntu.com utopic-security/universe amd64 Packages         
Hit http://in.archive.ubuntu.com utopic/restricted Sources                     
Hit http://security.ubuntu.com utopic-security/multiverse amd64 Packages       
Ign http://dl.google.com stable/main Translation-en_IN                         
Hit http://toolbelt.heroku.com ./ Packages                                     
Ign http://dl.google.com stable/main Translation-en                            
Hit http://in.archive.ubuntu.com utopic/universe Sources                       
Ign http://dl.google.com stable/main Translation-en_IN                         
Ign http://dl.google.com stable/main Translation-en                            
Hit http://in.archive.ubuntu.com utopic/multiverse Sources                     
Hit http://security.ubuntu.com utopic-security/main i386 Packages              
Hit http://in.archive.ubuntu.com utopic/main amd64 Packages                    
Hit http://security.ubuntu.com utopic-security/restricted i386 Packages        
Hit http://in.archive.ubuntu.com utopic/restricted amd64 Packages              
Hit http://security.ubuntu.com utopic-security/universe i386 Packages          
Hit http://in.archive.ubuntu.com utopic/universe amd64 Packages                
Hit http://security.ubuntu.com utopic-security/multiverse i386 Packages        
Ign https://deb.nodesource.com utopic/main Translation-en_IN                   
Hit http://in.archive.ubuntu.com utopic/multiverse amd64 Packages              
Ign http://extras.ubuntu.com utopic/main Translation-en_IN                     
Hit http://security.ubuntu.com utopic-security/main Translation-en             
Hit http://in.archive.ubuntu.com utopic/main i386 Packages                     
Hit http://security.ubuntu.com utopic-security/multiverse Translation-en       
Ign http://extras.ubuntu.com utopic/main Translation-en                        
Hit http://in.archive.ubuntu.com utopic/restricted i386 Packages               
Hit http://security.ubuntu.com utopic-security/restricted Translation-en       
Ign https://deb.nodesource.com utopic/main Translation-en                      
Hit http://security.ubuntu.com utopic-security/universe Translation-en         
Hit http://in.archive.ubuntu.com utopic/universe i386 Packages                 
Hit http://in.archive.ubuntu.com utopic/multiverse i386 Packages               
Hit http://in.archive.ubuntu.com utopic/main Translation-en                    
Ign http://toolbelt.heroku.com ./ Translation-en_IN                
Hit http://in.archive.ubuntu.com utopic/multiverse Translation-en              
Ign http://toolbelt.heroku.com ./ Translation-en                               
Hit http://in.archive.ubuntu.com utopic/restricted Translation-en              
Hit http://in.archive.ubuntu.com utopic/universe Translation-en                
Hit http://in.archive.ubuntu.com utopic-updates/main Sources                   
Hit http://in.archive.ubuntu.com utopic-updates/restricted Sources             
Hit http://in.archive.ubuntu.com utopic-updates/universe Sources               
Hit http://in.archive.ubuntu.com utopic-updates/multiverse Sources             
Hit http://in.archive.ubuntu.com utopic-updates/main amd64 Packages            
Hit http://in.archive.ubuntu.com utopic-updates/restricted amd64 Packages      
Hit http://in.archive.ubuntu.com utopic-updates/universe amd64 Packages        
Hit http://in.archive.ubuntu.com utopic-updates/multiverse amd64 Packages      
Hit http://in.archive.ubuntu.com utopic-updates/main i386 Packages             
Hit http://in.archive.ubuntu.com utopic-updates/restricted i386 Packages       
Hit http://in.archive.ubuntu.com utopic-updates/universe i386 Packages         
Hit http://in.archive.ubuntu.com utopic-updates/multiverse i386 Packages       
Hit http://in.archive.ubuntu.com utopic-updates/main Translation-en            
Hit http://in.archive.ubuntu.com utopic-updates/multiverse Translation-en      
Hit http://in.archive.ubuntu.com utopic-updates/restricted Translation-en      
Hit http://in.archive.ubuntu.com utopic-updates/universe Translation-en        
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
Fetched 6,428 B in 15s (417 B/s)                                               
Reading package lists... Done

 Run `apt-get install nodejs` (as root) to install Node.js 0.10 and npm
``````````````````````````````````````````````````````````````````

`````````````````````````````````````````````````````````````
$  sudo apt-get install -y nodejs

Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  gyp lib32z1 libc-ares-dev libc-ares2 libc6-i386 libjs-node-uuid
  libjs-underscore libv8-3.14-dev libv8-3.14.5 linux-headers-3.16.0-23
  linux-headers-3.16.0-23-generic linux-image-3.16.0-23-generic
  linux-image-extra-3.16.0-23-generic node-abbrev node-ansi
  node-ansi-color-table node-archy node-async node-block-stream
  node-combined-stream node-cookie-jar node-delayed-stream node-forever-agent
  node-form-data node-fstream node-fstream-ignore node-github-url-from-git
  node-glob node-graceful-fs node-gyp node-inherits node-ini
  node-json-stringify-safe node-lockfile node-lru-cache node-mime
  node-minimatch node-mkdirp node-mute-stream node-node-uuid node-nopt
  node-normalize-package-data node-npmlog node-once node-osenv node-qs
  node-read node-read-package-json node-request node-retry node-rimraf
  node-semver node-sha node-sigmund node-slide node-tar node-tunnel-agent
  node-underscore node-which
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  rlwrap
The following packages will be REMOVED:
  nodejs-dev npm
The following NEW packages will be installed:
  rlwrap
The following packages will be upgraded:
  nodejs
1 upgraded, 1 newly installed, 2 to remove and 4 not upgraded.
Need to get 4,175 kB of archives.
After this operation, 14.4 MB of additional disk space will be used.
Get:1 http://in.archive.ubuntu.com/ubuntu/ utopic/universe rlwrap amd64 0.37-5 [73.4 kB]
Get:2 https://deb.nodesource.com/node_0.10/ utopic/main nodejs amd64 0.10.38-1chl1~utopic1 [4,102 kB]
Fetched 4,175 kB in 1min 16s (54.6 kB/s)                                       
(Reading database ... 237575 files and directories currently installed.)
Removing npm (1.4.21+ds-2) ...
Processing triggers for doc-base (0.10.6) ...
Processing 4 removed doc-base files...
Processing triggers for man-db (2.7.0.2-2) ...
Selecting previously unselected package rlwrap.
(Reading database ... 236894 files and directories currently installed.)
Preparing to unpack .../rlwrap_0.37-5_amd64.deb ...
Unpacking rlwrap (0.37-5) ...
Processing triggers for man-db (2.7.0.2-2) ...
dpkg: nodejs-dev: dependency problems, but removing anyway as you requested:
 node-gyp depends on nodejs-dev.

(Reading database ... 236923 files and directories currently installed.)
Removing nodejs-dev (0.10.25~dfsg2-2ubuntu1) ...
(Reading database ... 236858 files and directories currently installed.)
Preparing to unpack .../nodejs_0.10.38-1chl1~utopic1_amd64.deb ...
Unpacking nodejs (0.10.38-1chl1~utopic1) over (0.10.25~dfsg2-2ubuntu1) ...
Processing triggers for man-db (2.7.0.2-2) ...
Processing triggers for doc-base (0.10.6) ...
Processing 1 removed doc-base file...
Setting up rlwrap (0.37-5) ...
update-alternatives: using /usr/bin/rlwrap to provide /usr/bin/readline-editor (readline-editor) in auto mode
Setting up nodejs (0.10.38-1chl1~utopic1) ...
``````````````````````````````````````````````````````````````````````

=> Now tried to install grunt globally by

```````````````````````````````
$ npm install -g grunt-cli
npm ERR! Error: EACCES, mkdir '/usr/lib/node_modules/grunt-cli'
npm ERR!  { [Error: EACCES, mkdir '/usr/lib/node_modules/grunt-cli']
npm ERR!   errno: 3,
npm ERR!   code: 'EACCES',
npm ERR!   path: '/usr/lib/node_modules/grunt-cli',
npm ERR!   fstream_type: 'Directory',
npm ERR!   fstream_path: '/usr/lib/node_modules/grunt-cli',
npm ERR!   fstream_class: 'DirWriter',
npm ERR!   fstream_stack: 
npm ERR!    [ '/usr/lib/node_modules/npm/node_modules/fstream/lib/dir-writer.js:36:23',
npm ERR!      '/usr/lib/node_modules/npm/node_modules/mkdirp/index.js:46:53',
npm ERR!      'Object.oncomplete (fs.js:108:15)' ] }
npm ERR! 
npm ERR! Please try running this command again as root/Administrator.

npm ERR! System Linux 3.16.0-34-generic
npm ERR! command "/usr/bin/node" "/usr/bin/npm" "install" "-g" "grunt-cli"
npm ERR! cwd /home/manojava
npm ERR! node -v v0.10.38
npm ERR! npm -v 1.4.28
npm ERR! path /usr/lib/node_modules/grunt-cli
npm ERR! fstream_path /usr/lib/node_modules/grunt-cli
npm ERR! fstream_type Directory
npm ERR! fstream_class DirWriter
npm ERR! code EACCES
npm ERR! errno 3
npm ERR! stack Error: EACCES, mkdir '/usr/lib/node_modules/grunt-cli'
npm ERR! fstream_stack /usr/lib/node_modules/npm/node_modules/fstream/lib/dir-writer.js:36:23
npm ERR! fstream_stack /usr/lib/node_modules/npm/node_modules/mkdirp/index.js:46:53
npm ERR! fstream_stack Object.oncomplete (fs.js:108:15)
npm ERR! 
npm ERR! Additional logging details can be found in:
npm ERR!     /home/manojava/npm-debug.log
npm ERR! not ok code 0
``````````````````````````````````````````````

=> Googled with the error and got the correct command and ran.

``````````````````````````````````````````````
$ sudo npm install -g grunt-cli
/usr/bin/grunt -> /usr/lib/node_modules/grunt-cli/bin/grunt
grunt-cli@0.1.13 /usr/lib/node_modules/grunt-cli
├── resolve@0.3.1
├── nopt@1.0.10 (abbrev@1.0.5)
└── findup-sync@0.1.3 (lodash@2.4.1, glob@3.2.11)
``````````````````````````````````````````````

=> Then move to the bootstrap directory, and ran npm install there

``````````````````````````````````````
$ cd node_modules

$ cd bootstrap

$ npm install

npm ERR! Error: EACCES, mkdir '/home/manojava/.npm/glob/5.0.5'
npm ERR!  { [Error: EACCES, mkdir '/home/manojava/.npm/glob/5.0.5']
npm ERR!   errno: 3,
npm ERR!   code: 'EACCES',
npm ERR!   path: '/home/manojava/.npm/glob/5.0.5',
npm ERR!   parent: 'bootstrap' }
npm ERR! 
npm ERR! Please try running this command again as root/Administrator.

npm ERR! System Linux 3.16.0-34-generic
npm ERR! command "/usr/bin/node" "/usr/bin/npm" "install"
npm ERR! cwd /home/manojava/node_modules/bootstrap
npm ERR! node -v v0.10.38
npm ERR! npm -v 1.4.28
npm ERR! path /home/manojava/.npm/glob/5.0.5
npm ERR! code EACCES
npm ERR! errno 3
npm ERR! stack Error: EACCES, mkdir '/home/manojava/.npm/glob/5.0.5'
npm ERR! 
npm ERR! Additional logging details can be found in:
npm ERR!     /home/manojava/node_modules/bootstrap/npm-debug.log
npm ERR! not ok code 0

`````````````````````````````````````

=> Read chapter 1 2 3 in the book Pro Git.

 