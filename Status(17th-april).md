=> Ran the below command to work css on heroku

```````````````````````````````````````````
$ vi config/environments/production. set

2 files to edit
`````````````````````````````````````

=> config/environments/production. set contains,

```````````````````````````````````````````````````
config.cache_classes = true
config.serve_static_assets = true
config.assets.compile = true
config.assets.digest = true
`````````````````````````````````````````````

=> And ran,

`````````````````````````````````````````````````````````````````
$ env RAILS_ENV=production DATABASE_URL=postgresql://user:pass@127.0.0.1/photo_sharing_app_production bundle exec rake assets:precompile 2>&1

DEPRECATION WARNING: The configuration option `config.serve_static_assets` has been renamed to `config.serve_static_files` to clarify its role (it merely enables serving everything in the `public` folder and is unrelated to the asset pipeline). The `serve_static_assets` alias will be removed in Rails 5.0. Please migrate your configuration files accordingly. (called from block in <top (required)> at /home/manojava/photo_sharing_app/config/environments/production.rb:27)
I, [2015-04-17T10:03:01.802469 #3599]  INFO -- : Writing /home/manojava/photo_sharing_app/public/assets/application-e692329a48a49082c6e3c53aa30800ab.js
I, [2015-04-17T10:03:02.702078 #3599]  INFO -- : Writing /home/manojava/photo_sharing_app/public/assets/application-4ddde6d3107ccae2ac28a89de7035bcd.css
```````````````````````````````````````````````````````````````````

=> Ran

```````````````````````````````````
$ git pull origin master

$ git add

$ git commit

$ git push origin master

$ git push heroku master
```````````````````````````````````

=> Read the chapter Github in pro git book.


### Installing Oracle Java JDK.

``````````````````````````````````````````````````````````````````
$ sudo apt-add-repository ppa:webupd8team/java

 Oracle Java (JDK) Installer (automatically downloads and installs Oracle JDK7 / JDK8 / JDK9). There are no actual Java files in this PPA.

More info (and Ubuntu installation instructions):
- for Oracle Java 7: http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html
- for Oracle Java 8: http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html

Debian installation instructions:
- Oracle Java 7: http://www.webupd8.org/2012/06/how-to-install-oracle-java-7-in-debian.html
- Oracle Java 8: http://www.webupd8.org/2014/03/how-to-install-oracle-java-8-in-debian.html

Important!!! For now, you should continue to use Java 8 because Oracle Java 9 is available as an early access release (it should be released in 2016)! You should only use Oracle Java 9 if you explicitly need it, because it may contain bugs and it might not include the latest security patches! Also, some Java options were removed in JDK9, so you may encounter issues with various Java apps. More information and installation instructions (Ubuntu / Linux Mint / Debian): http://www.webupd8.org/2015/02/install-oracle-java-9-in-ubuntu-linux.html
 More info: https://launchpad.net/~webupd8team/+archive/ubuntu/java
Press [ENTER] to continue or ctrl-c to cancel adding it

gpg: keyring `/tmp/tmpbubwwyrx/secring.gpg' created
gpg: keyring `/tmp/tmpbubwwyrx/pubring.gpg' created
gpg: requesting key EEA14886 from hkp server keyserver.ubuntu.com
gpg: /tmp/tmpbubwwyrx/trustdb.gpg: trustdb created
gpg: key EEA14886: public key "Launchpad VLC" imported
gpg: Total number processed: 1
gpg:               imported: 1  (RSA: 1)
OK

`````````````````````````````````````````````````````````````````````

``````````````````````````````````````````````
$  sudo apt-get update

Ign http://dl.google.com stable InRelease
Ign http://in.archive.ubuntu.com utopic InRelease                              
Ign http://ppa.launchpad.net utopic InRelease                                  
Ign http://dl.google.com stable InRelease                                      
Get:1 http://ppa.launchpad.net utopic Release.gpg [316 B]                      
Ign http://in.archive.ubuntu.com utopic-updates InRelease                      
Hit http://dl.google.com stable Release.gpg                                    
Hit http://dl.google.com stable Release.gpg                                    
Hit http://dl.google.com stable Release                                        
Ign http://in.archive.ubuntu.com utopic-backports InRelease                    
Hit http://dl.google.com stable Release                                        
Hit http://dl.google.com stable/main amd64 Packages                            
Hit http://in.archive.ubuntu.com utopic Release.gpg                            
Hit http://dl.google.com stable/main i386 Packages                             
Ign http://toolbelt.heroku.com ./ InRelease                                    
Get:2 http://in.archive.ubuntu.com utopic-updates Release.gpg [933 B]          
Get:3 http://ppa.launchpad.net utopic Release [15.1 kB]                        
Get:4 http://in.archive.ubuntu.com utopic-backports Release.gpg [933 B]        
Ign http://security.ubuntu.com utopic-security InRelease                       
Ign http://extras.ubuntu.com utopic InRelease                                  
Hit http://dl.google.com stable/main amd64 Packages                            
Hit http://toolbelt.heroku.com ./ Release.gpg                                  
Hit http://dl.google.com stable/main i386 Packages                             
Hit http://in.archive.ubuntu.com utopic Release                                
Hit http://extras.ubuntu.com utopic Release.gpg                                
Get:5 http://in.archive.ubuntu.com utopic-updates Release [63.5 kB]            
Hit http://extras.ubuntu.com utopic Release                                    
Hit http://toolbelt.heroku.com ./ Release                                      
Hit http://extras.ubuntu.com utopic/main Sources                               
Hit http://extras.ubuntu.com utopic/main amd64 Packages                        
Hit http://toolbelt.heroku.com ./ Packages                                     
Hit http://extras.ubuntu.com utopic/main i386 Packages                         
Get:6 http://security.ubuntu.com utopic-security Release.gpg [933 B]           
Get:7 http://ppa.launchpad.net utopic/main amd64 Packages [3,354 B]            
Get:8 http://ppa.launchpad.net utopic/main i386 Packages [3,354 B]             
Get:9 http://security.ubuntu.com utopic-security Release [63.5 kB]             
Ign http://extras.ubuntu.com utopic/main Translation-en_IN                     
Ign http://extras.ubuntu.com utopic/main Translation-en                        
Get:10 http://ppa.launchpad.net utopic/main Translation-en [1,556 B]           
Ign http://dl.google.com stable/main Translation-en_IN                         
Ign http://dl.google.com stable/main Translation-en                            
Ign http://dl.google.com stable/main Translation-en_IN                         
Ign http://dl.google.com stable/main Translation-en                            
Ign http://toolbelt.heroku.com ./ Translation-en_IN                            
Ign http://toolbelt.heroku.com ./ Translation-en                               
Hit https://deb.nodesource.com utopic InRelease                   
Hit https://deb.nodesource.com utopic/main Sources                             
Hit https://deb.nodesource.com utopic/main amd64 Packages                      
Hit https://deb.nodesource.com utopic/main i386 Packages                       
Get:11 https://deb.nodesource.com utopic/main Translation-en_IN                
Ign https://deb.nodesource.com utopic/main Translation-en_IN                   
Ign https://deb.nodesource.com utopic/main Translation-en          
Get:12 http://in.archive.ubuntu.com utopic-backports Release [63.5 kB]  
Get:13 http://security.ubuntu.com utopic-security/main Sources [52.3 kB]       
Hit http://in.archive.ubuntu.com utopic/main Sources                           
Hit http://in.archive.ubuntu.com utopic/restricted Sources                     
Hit http://in.archive.ubuntu.com utopic/universe Sources                       
Hit http://in.archive.ubuntu.com utopic/multiverse Sources                     
Hit http://in.archive.ubuntu.com utopic/main amd64 Packages                    
Hit http://in.archive.ubuntu.com utopic/restricted amd64 Packages              
Hit http://in.archive.ubuntu.com utopic/universe amd64 Packages                
Hit http://in.archive.ubuntu.com utopic/multiverse amd64 Packages              
Hit http://in.archive.ubuntu.com utopic/main i386 Packages                     
Hit http://in.archive.ubuntu.com utopic/restricted i386 Packages               
Hit http://in.archive.ubuntu.com utopic/universe i386 Packages                 
Hit http://in.archive.ubuntu.com utopic/multiverse i386 Packages               
Hit http://in.archive.ubuntu.com utopic/main Translation-en                    
Hit http://in.archive.ubuntu.com utopic/multiverse Translation-en              
Hit http://in.archive.ubuntu.com utopic/restricted Translation-en              
Hit http://in.archive.ubuntu.com utopic/universe Translation-en                
Get:14 http://in.archive.ubuntu.com utopic-updates/main Sources [89.7 kB]      
Get:15 http://in.archive.ubuntu.com utopic-updates/restricted Sources [2,107 B]
Get:16 http://in.archive.ubuntu.com utopic-updates/universe Sources [24.4 kB]  
Get:17 http://in.archive.ubuntu.com utopic-updates/multiverse Sources [1,947 B]
Get:18 http://in.archive.ubuntu.com utopic-updates/main amd64 Packages [251 kB]
Get:19 http://in.archive.ubuntu.com utopic-updates/restricted amd64 Packages [8,496 B]
Get:20 http://in.archive.ubuntu.com utopic-updates/universe amd64 Packages [94.9 kB]
Get:21 http://in.archive.ubuntu.com utopic-updates/multiverse amd64 Packages [4,131 B]
Get:22 http://in.archive.ubuntu.com utopic-updates/main i386 Packages [249 kB] 
Get:23 http://in.archive.ubuntu.com utopic-updates/restricted i386 Packages [8,438 B]
Get:24 http://in.archive.ubuntu.com utopic-updates/universe i386 Packages [94.8 kB]
Get:25 http://in.archive.ubuntu.com utopic-updates/multiverse i386 Packages [4,321 B]
Hit http://in.archive.ubuntu.com utopic-updates/main Translation-en            
Hit http://in.archive.ubuntu.com utopic-updates/multiverse Translation-en      
Hit http://in.archive.ubuntu.com utopic-updates/restricted Translation-en      
Hit http://in.archive.ubuntu.com utopic-updates/universe Translation-en        
Get:26 http://in.archive.ubuntu.com utopic-backports/main Sources [1,526 B]    
Get:27 http://in.archive.ubuntu.com utopic-backports/restricted Sources [28 B] 
Get:28 http://in.archive.ubuntu.com utopic-backports/universe Sources [11.2 kB]
Get:29 http://in.archive.ubuntu.com utopic-backports/multiverse Sources [28 B] 
Get:30 http://in.archive.ubuntu.com utopic-backports/main amd64 Packages [1,625 B]
Get:31 http://in.archive.ubuntu.com utopic-backports/restricted amd64 Packages [28 B]
Get:32 http://in.archive.ubuntu.com utopic-backports/universe amd64 Packages [13.4 kB]
Get:33 http://in.archive.ubuntu.com utopic-backports/multiverse amd64 Packages [28 B]
Get:34 http://in.archive.ubuntu.com utopic-backports/main i386 Packages [1,632 B]
Get:35 http://in.archive.ubuntu.com utopic-backports/restricted i386 Packages [28 B]
Get:36 http://in.archive.ubuntu.com utopic-backports/universe i386 Packages [12.7 kB]
Get:37 http://in.archive.ubuntu.com utopic-backports/multiverse i386 Packages [28 B]
Hit http://in.archive.ubuntu.com utopic-backports/main Translation-en          
Hit http://in.archive.ubuntu.com utopic-backports/multiverse Translation-en    
Hit http://in.archive.ubuntu.com utopic-backports/restricted Translation-en    
Hit http://in.archive.ubuntu.com utopic-backports/universe Translation-en      
Get:38 http://security.ubuntu.com utopic-security/restricted Sources [2,107 B] 
Get:39 http://security.ubuntu.com utopic-security/universe Sources [11.4 kB]
Get:40 http://security.ubuntu.com utopic-security/multiverse Sources [1,947 B]
Get:41 http://security.ubuntu.com utopic-security/main amd64 Packages [172 kB]
Get:42 http://security.ubuntu.com utopic-security/restricted amd64 Packages [8,496 B]
Get:43 http://security.ubuntu.com utopic-security/universe amd64 Packages [65.7 kB]
Get:44 http://security.ubuntu.com utopic-security/multiverse amd64 Packages [4,131 B]
Get:45 http://security.ubuntu.com utopic-security/main i386 Packages [171 kB]  
Get:46 http://security.ubuntu.com utopic-security/restricted i386 Packages [8,438 B]
Get:47 http://security.ubuntu.com utopic-security/universe i386 Packages [65.6 kB]
Get:48 http://security.ubuntu.com utopic-security/multiverse i386 Packages [4,321 B]
Hit http://security.ubuntu.com utopic-security/main Translation-en             
Hit http://security.ubuntu.com utopic-security/multiverse Translation-en       
Hit http://security.ubuntu.com utopic-security/restricted Translation-en       
Hit http://security.ubuntu.com utopic-security/universe Translation-en         
Get:49 http://security.ubuntu.com utopic-security/main Sources [52.3 kB]       
Fetched 1,671 kB in 2min 42s (10.3 kB/s)                             
Reading package lists... Done

```````````````````````````````````````````````

````````````````````````````````````````````````````````
$ sudo apt-get install oracle-java8-installer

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
  gsfonts-x11
Suggested packages:
  binfmt-support visualvm ttf-baekmuk ttf-unfonts ttf-unfonts-core
  ttf-kochi-gothic ttf-sazanami-gothic ttf-kochi-mincho ttf-sazanami-mincho
  ttf-arphic-uming
The following NEW packages will be installed:
  gsfonts-x11 oracle-java8-installer
0 upgraded, 2 newly installed, 0 to remove and 2 not upgraded.
Need to get 31.2 kB of archives.
After this operation, 340 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://in.archive.ubuntu.com/ubuntu/ utopic/main gsfonts-x11 all 0.22 [9,108 B]
Get:2 http://ppa.launchpad.net/webupd8team/java/ubuntu/ utopic/main oracle-java8-installer all 8u45+8u33arm-1~webupd8~0 [22.1 kB]
Fetched 31.2 kB in 0s (33.7 kB/s)                
Preconfiguring packages ...
Selecting previously unselected package oracle-java8-installer.
(Reading database ... 240640 files and directories currently installed.)
Preparing to unpack .../oracle-java8-installer_8u45+8u33arm-1~webupd8~0_all.deb ...
Unpacking oracle-java8-installer (8u45+8u33arm-1~webupd8~0) ...
Selecting previously unselected package gsfonts-x11.
Preparing to unpack .../gsfonts-x11_0.22_all.deb ...
Unpacking gsfonts-x11 (0.22) ...
Processing triggers for shared-mime-info (1.2-0ubuntu3) ...
Processing triggers for mime-support (3.55ubuntu1.1) ...
Processing triggers for gnome-menus (3.10.1-0ubuntu2) ...
Processing triggers for desktop-file-utils (0.22-1ubuntu2) ...
Processing triggers for bamfdaemon (0.5.1+14.10.20140925-0ubuntu1) ...
Rebuilding /usr/share/applications/bamf-2.index...
Processing triggers for fontconfig (2.11.1-0ubuntu3) ...
Setting up oracle-java8-installer (8u45+8u33arm-1~webupd8~0) ...
Downloading Oracle Java 8...
--2015-04-17 12:41:19--  http://download.oracle.com/otn-pub/java/jdk/8u45-b14/jdk-8u45-linux-x64.tar.gz
Resolving download.oracle.com (download.oracle.com)... 117.239.141.75, 117.239.141.32
Connecting to download.oracle.com (download.oracle.com)|117.239.141.75|:80... connected.
HTTP request sent, awaiting response... 302 Moved Temporarily
Location: https://edelivery.oracle.com/otn-pub/java/jdk/8u45-b14/jdk-8u45-linux-x64.tar.gz [following]
--2015-04-17 12:41:20--  https://edelivery.oracle.com/otn-pub/java/jdk/8u45-b14/jdk-8u45-linux-x64.tar.gz
Resolving edelivery.oracle.com (edelivery.oracle.com)... 184.27.54.140
Connecting to edelivery.oracle.com (edelivery.oracle.com)|184.27.54.140|:443... connected.
HTTP request sent, awaiting response... 302 Moved Temporarily
Location: http://download.oracle.com/otn-pub/java/jdk/8u45-b14/jdk-8u45-linux-x64.tar.gz?AuthParam=1429254801_dfa76676e30861e6c5d2e4ed35c9ae53 [following]
--2015-04-17 12:41:22--  http://download.oracle.com/otn-pub/java/jdk/8u45-b14/jdk-8u45-linux-x64.tar.gz?AuthParam=1429254801_dfa76676e30861e6c5d2e4ed35c9ae53
Connecting to download.oracle.com (download.oracle.com)|117.239.141.75|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 173271626 (165M) [application/x-gzip]
Saving to: ‘jdk-8u45-linux-x64.tar.gz’

     0K ........ ........ ........ ........ ........ ........  1% 33.4K 82m52s
  3072K ........ ........ ........ ........ ........ ........  3% 54.8K 65m28s
  6144K ........ ........ ........ ........ ........ ........  5% 58.7K 57m57s
  9216K ........ ........ ........ ........ ........ ........  7% 58.8K 53m45s
 12288K ........ ........ ........ ........ ........ ........  9% 58.3K 50m57s
 15360K ........ ........ ........ ........ ........ ........ 10% 58.6K 48m45s
 18432K ........ ........ ........ ........ ........ ........ 12% 58.9K 46m55s
 21504K ........ ........ ........ ........ ........ ........ 14% 59.0K 45m18s
 24576K ........ ........ ........ ........ ........ ........ 16% 58.8K 43m52s
 27648K ........ ........ ........ ........ ........ ........ 18% 58.7K 42m33s
 30720K ........ ........ ........ ........ ........ ........ 19% 58.7K 41m20s
 33792K ........ ........ ........ ........ ........ ........ 21% 58.6K 40m10s
 36864K ........ ........ ........ ........ ........ ........ 23% 59.1K 39m1s
 39936K ........ ........ ........ ........ ........ ........ 25% 58.7K 37m56s
 43008K ........ ........ ........ ........ ........ ........ 27% 59.0K 36m51s
 46080K ........ ........ ........ ........ ........ ........ 29% 58.3K 35m50s
 49152K ........ ........ ........ ........ ........ ........ 30% 58.7K 34m49s
 52224K ........ ........ ........ ........ ........ ........ 32% 58.0K 33m50s
 55296K ........ ........ ........ ........ ........ ........ 34% 57.8K 32m52s
 58368K ........ ........ ........ ........ ........ ........ 36% 55.7K 31m58s
 61440K ........ ........ ........ ........ ........ ........ 38% 58.2K 31m1s
 64512K ........ ........ ........ ........ ........ ........ 39% 59.0K 30m2s
 67584K ........ ........ ........ ........ ........ ........ 41% 58.7K 29m5s
 70656K ........ ........ ........ ........ ........ ........ 43% 58.7K 28m8s
 73728K ........ ........ ........ ........ ........ ........ 45% 53.2K 27m18s
 76800K ........ ........ ........ ........ ........ ........ 47% 58.7K 26m21s
 79872K ........ ........ ........ ........ ........ ........ 49% 58.0K 25m25s
 82944K ........ ........ ........ ........ ........ ........ 50% 58.7K 24m29s
 86016K ........ ........ ........ ........ ........ ........ 52% 58.8K 23m33s
 89088K ........ ........ ........ ........ ........ ........ 54% 55.1K 22m40s
 92160K ........ ........ ........ ........ ........ ........ 56% 58.9K 21m44s
 95232K ........ ........ ........ ........ ........ ........ 58% 58.8K 20m49s
 98304K ........ ........ ........ ........ ........ ........ 59% 58.7K 19m53s
101376K ........ ........ ........ ........ ........ ........ 61% 58.5K 18m58s
104448K ........ ........ ........ ........ ........ ........ 63% 58.3K 18m4s
107520K ........ ........ ........ ........ ........ ........ 65% 59.0K 17m9s
110592K ........ ........ ........ ........ ........ ........ 67% 58.8K 16m14s
113664K ........ ........ ........ ........ ........ ........ 68% 58.7K 15m19s
116736K ........ ........ ........ ........ ........ ........ 70% 53.6K 14m27s
119808K ........ ........ ........ ........ ........ ........ 72% 58.8K 13m32s
122880K ........ ........ ........ ........ ........ ........ 74% 58.8K 12m38s
125952K ........ ........ ........ ........ ........ ........ 76% 58.8K 11m44s
129024K ........ ........ ........ ........ ........ ........ 78% 58.7K 10m49s
132096K ........ ........ ........ ........ ........ ........ 79% 58.5K 9m55s
135168K ........ ........ ........ ........ ........ ........ 81% 58.8K 9m1s
138240K ........ ........ ........ ........ ........ ........ 83% 59.0K 8m7s
141312K ........ ........ ........ ........ ........ ........ 85% 58.8K 7m13s
144384K ........ ........ ........ ........ ........ ........ 87% 58.7K 6m20s
147456K ........ ........ ........ ........ ........ ........ 88% 58.9K 5m26s
150528K ........ ........ ........ ........ ........ ........ 90% 58.8K 4m32s
153600K ........ ........ ........ ........ ........ ........ 92% 58.7K 3m38s
156672K ........ ........ ........ ........ ........ ........ 94% 59.0K 2m45s
159744K ........ ........ ........ ........ ........ ........ 96% 55.0K 1m51s
162816K ........ ........ ........ ........ ........ ........ 98% 16.8K 60s
165888K ........ ........ ........ ........ ........ ........ 99% 38.9K 5s
168960K ...                                                  100% 57.1K=51m44s

2015-04-17 13:33:06 (54.5 KB/s) - ‘jdk-8u45-linux-x64.tar.gz’ saved [173271626/173271626]

Download done.
Removing outdated cached downloads...
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/ControlPanel to provide /usr/bin/ControlPanel (ControlPanel) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/java to provide /usr/bin/java (java) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/javaws to provide /usr/bin/javaws (javaws) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/jcontrol to provide /usr/bin/jcontrol (jcontrol) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/jjs to provide /usr/bin/jjs (jjs) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/keytool to provide /usr/bin/keytool (keytool) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/orbd to provide /usr/bin/orbd (orbd) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/pack200 to provide /usr/bin/pack200 (pack200) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/policytool to provide /usr/bin/policytool (policytool) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/rmid to provide /usr/bin/rmid (rmid) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/rmiregistry to provide /usr/bin/rmiregistry (rmiregistry) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/servertool to provide /usr/bin/servertool (servertool) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/tnameserv to provide /usr/bin/tnameserv (tnameserv) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/bin/unpack200 to provide /usr/bin/unpack200 (unpack200) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/lib/jexec to provide /usr/bin/jexec (jexec) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/appletviewer to provide /usr/bin/appletviewer (appletviewer) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/extcheck to provide /usr/bin/extcheck (extcheck) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/idlj to provide /usr/bin/idlj (idlj) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jar to provide /usr/bin/jar (jar) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jarsigner to provide /usr/bin/jarsigner (jarsigner) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/javac to provide /usr/bin/javac (javac) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/javadoc to provide /usr/bin/javadoc (javadoc) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/javafxpackager to provide /usr/bin/javafxpackager (javafxpackager) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/javah to provide /usr/bin/javah (javah) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/javap to provide /usr/bin/javap (javap) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/javapackager to provide /usr/bin/javapackager (javapackager) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jcmd to provide /usr/bin/jcmd (jcmd) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jconsole to provide /usr/bin/jconsole (jconsole) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jdb to provide /usr/bin/jdb (jdb) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jdeps to provide /usr/bin/jdeps (jdeps) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jhat to provide /usr/bin/jhat (jhat) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jinfo to provide /usr/bin/jinfo (jinfo) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jmap to provide /usr/bin/jmap (jmap) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jmc to provide /usr/bin/jmc (jmc) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jps to provide /usr/bin/jps (jps) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jrunscript to provide /usr/bin/jrunscript (jrunscript) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jsadebugd to provide /usr/bin/jsadebugd (jsadebugd) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jstack to provide /usr/bin/jstack (jstack) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jstat to provide /usr/bin/jstat (jstat) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jstatd to provide /usr/bin/jstatd (jstatd) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/jvisualvm to provide /usr/bin/jvisualvm (jvisualvm) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/native2ascii to provide /usr/bin/native2ascii (native2ascii) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/rmic to provide /usr/bin/rmic (rmic) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/schemagen to provide /usr/bin/schemagen (schemagen) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/serialver to provide /usr/bin/serialver (serialver) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/wsgen to provide /usr/bin/wsgen (wsgen) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/wsimport to provide /usr/bin/wsimport (wsimport) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-oracle/bin/xjc to provide /usr/bin/xjc (xjc) in auto mode
Oracle JDK 8 installed
update-alternatives: using /usr/lib/jvm/java-8-oracle/jre/lib/amd64/libnpjp2.so to provide /usr/lib/mozilla/plugins/libjavaplugin.so (mozilla-javaplugin.so) in auto mode
Oracle JRE 8 browser plugin installed
Setting up gsfonts-x11 (0.22) ...
W: Operation was interrupted before it could finish


````````````````````````````````````````````````````````

```````````````````````````````
=> $ javac -version

javac 1.8.0_45
````````````````````````````````

```````````````````````````````
=> $ java -version

java version "1.8.0_45"
Java(TM) SE Runtime Environment (build 1.8.0_45-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.45-b02, mixed mode)
````````````````````````````````````


=> This completes the jdk installation. Now to install android studio.

### Installation of Android Studio.

=> Downloaded the android studio file and extracted and copied to home.

=> Now move to bin of android-studio.
````````````````````````````````````````````````````````
$ cd android-studio/bin

$ sudo chmod 777 -R studio.sh
[sudo] password for manojava: 

$ ./studio.sh
`````````````````````````````````````````````````````````

=> Installed andriod studio successfully.


### Enhancement in photo_sharing_app

new.html.erb

``````````````````````````````````````````````````````````````````
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<link href="signin.css" rel="stylesheet">
<link href="../../dist/css/bootstrap.min.css" rel="stylesheet">
<script src="../../assets/js/ie-emulation-modes-warning.js"></script>

</head>

<body>
 <div class="jumbotron">
<h1>New Image</h1>
</div>
<div class="container">

<h3 class="form-signin-heading">Select a file to upload</h3>
<%= form_for(@picture, :html => { :multipart => true }, :class=>"form-signin") do |f| %>
  <div class="field">
    <%= f.file_field :image %></br>
  </div>
<div class="form-group">
 <p>
<%= f.label :name %><br>
<%= f.text_field :name, :id=>"inputEmail", :class=>"form-control", :placeholder=>"name" %>
  </p>
</div>
<div class="form-group">
  <p>
    <%= f.label :description %><br>
    <%= f.text_area :description, :id=>"inputEmail", :class=>"form-control", :placeholder=>"description" %>
  </p>
</div>
<div class="form-group">
 <p>
   <%= f.label :place %><br>
   <%= f.text_field :place, :placeholder=>"place", :id=>"inputEmail", :class=>"form-control" %>
</p>
</div>
  <div class="actions">
    <%= f.submit "Post", :class=>"btn btn-lg btn-primary" %></br</br></br></br>
<% end %>
</div>
<a class="btn btn-warning" href="/pictures" role="button">Back</a>

<script src="../../assets/js/ie10-viewport-bug-workaround.js"></script>
<script src="../../dist/js/bootstrap.min.js"></script>

</body>
</html>

`````````````````````````````````````````````````````````````````````

show.html.erb

```````````````````````````````````````````````````````````````````````
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<link href="../../dist/css/bootstrap.min.css" rel="stylesheet">
<div class="page-header">
 <div class="alert alert-success" role="alert">
        <strong>Well done!</strong> You successfully uploaded image.
      </div>
<p>
  <strong>Image:</strong>
</div>
 <%= image_tag(@picture.image_url, :alt => "A generic square placeholder image with a white border around it, making it resemble a photograph taken with an old instant camera", :class=>"new", data: { src: "holder.js/200x200" } ) %>
</p>
<div class="jumbotron">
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

<a class="btn btn-primary" href="/pictures/<%= @picture.id %>/edit" role="button">Edit</a>
<a class="btn btn-warning" href="/pictures" role="button">Back</a>
</div>
<%= stylesheet_link_tag "pictures.scss" %>

<script src="../../dist/js/bootstrap.min.js"></script>
</html>
````````````````````````````````````````````````````````````````````````````````

edit.html.erb

``````````````````````````````````````````````````````````````````````````````````
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<link href="../../dist/css/bootstrap.min.css" rel="stylesheet">

<div class="jumbotron">
<h1>Edit image</h1>
</div>
<div class="container">
<%= form_for @picture do |f| %>
<div class="form-group">
 <p>
<%= f.label :name %><br>
<%= f.text_field :name, :id=>"inputEmail", :class=>"form-control", :placeholder=>"name" %>
  </p>
</div>
<div class="form-group">
 <p>
    <%= f.label :description %><br>
    <%= f.text_area :description, :id=>"inputEmail", :class=>"form-control", :placeholder=>"description" %>
  </p>
</div>
<div class="form-group">
 <p>
   <%= f.label :place %><br>
   <%= f.text_field :place, :placeholder=>"place", :id=>"inputEmail", :class=>"form-control" %>
</p>
</div>
  <div class="actions">
    <%= f.submit "Submit", :class=>"btn btn-lg btn-primary" %></br></br>
</div>
<% end %>
<a class="btn btn-warning" href="/pictures" role="button">Back</a>
</div>
<script src="../../dist/js/bootstrap.min.js"></script>
</html>
```````````````````````````````````````````````````````````````````````````

index.html.erb

```````````````````````````````````````````````````````````````````````````
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<link href="../../dist/css/bootstrap.min.css" rel="stylesheet">
<div class="jumbotron">
<h1>Listing images</h1>
<a class="btn btn-success" href="/pictures/new" role="button">New picture</a>
</div>
<div class="row">
<div class="col-md-6">
<table class="table table-bordered"">
 <thead>
  <tr>
     <th>Image_Thumbnails</th>
     <th>Name</th>
     <th>Description</th>
     <th>Place</th>
  </tr>
 </thead>
<tbody>
 <% @pictures.each do |picture| %>
  <tr class="info">
   <td><%= image_tag(picture.image_url, :alt => "Image", :class=>"main") %></td>
   <td><%=picture.name%></td>
   <td><%=picture.description%></td>
   <td><%=picture.place%></td>
   <td><%=link_to 'Show', picture_path(picture), :class=>"btn btn-info"%></td>
   <td><%=link_to 'Edit', edit_picture_path(picture), :class=>"btn btn-primary"%></td>
   <td><%=link_to 'Destroy', picture_path(picture), :class=>"btn btn-danger",
              method: :delete,
              data: { confirm: 'Are you sure?' }%></td>
   </tr>
 <%end%>
</tbody>
</table>
</div>
</div>
<%= stylesheet_link_tag "pictures.scss" %>
<script src="../../dist/js/bootstrap.min.js"></script>
</html>
```````````````````````````````````````````````````````````````````````