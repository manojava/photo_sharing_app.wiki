### cordova

=> Included path using export command

``````````````````````````````````````````````
$ export PATH=$PATH:/home/manojava/Android/Sdk/tools

$ which android

/home/manojava/Android/Sdk/tools/android
`````````````````````````````````````````````````

=> Now emulated the android,

```````````````````````````````````````````````````
$ cordova emulate android

Running command: /home/manojava/hello/platforms/android/cordova/run --emulator
WARNING : no emulator specified, defaulting to Nexus_5_API_21_x86
Waiting for emulator...
emulator: emulator window was out of view and was recentered

Booting up emulator (this may take a while)...........................BOOT COMPLETE

/home/manojava/hello/platforms/android/cordova/node_modules/q/q.js:126
                    throw e;
                          ^
Error: Failed to run "ant -version", make sure you have ant installed and added to your PATH.
    at /home/manojava/hello/platforms/android/cordova/lib/check_reqs.js:43:27
    at ChildProcess.exithandler (child_process.js:662:7)
    at ChildProcess.emit (events.js:98:17)
    at maybeClose (child_process.js:766:16)
    at Socket.<anonymous> (child_process.js:979:11)
    at Socket.emit (events.js:95:17)
    at Pipe.close (net.js:466:12)
Error: /home/manojava/hello/platforms/android/cordova/run: Command failed with exit code 8
    at ChildProcess.whenDone (/usr/lib/node_modules/cordova/node_modules/cordova-lib/src/cordova/superspawn.js:131:23)
    at ChildProcess.emit (events.js:98:17)
    at maybeClose (child_process.js:766:16)
    at Process.ChildProcess._handle.onexit (child_process.js:833:5)
``````````````````````````````````````````````````````

=> Again export command ran,

````````````````````````````````````````
$ export PATH=$PATH:/home/manojava/Android/Sdk/tools/ant

$ which ant
//no output
`````````````````````````````````````````

=> Installed ant

``````````````````````````````````````````````
$ sudo apt-get install ant

[sudo] password for manojava: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  gyp libc-ares-dev libc-ares2 libjs-node-uuid libjs-underscore libv8-3.14-dev libv8-3.14.5 linux-headers-3.16.0-23
  linux-headers-3.16.0-23-generic linux-image-3.16.0-23-generic linux-image-extra-3.16.0-23-generic node-abbrev node-ansi
  node-ansi-color-table node-archy node-async node-block-stream node-combined-stream node-cookie-jar node-delayed-stream node-forever-agent
  node-form-data node-fstream node-fstream-ignore node-github-url-from-git node-glob node-graceful-fs node-gyp node-inherits node-ini
  node-json-stringify-safe node-lockfile node-lru-cache node-mime node-minimatch node-mkdirp node-mute-stream node-node-uuid node-nopt
  node-normalize-package-data node-npmlog node-once node-osenv node-qs node-read node-read-package-json node-request node-retry node-rimraf
  node-semver node-sha node-sigmund node-slide node-tar node-tunnel-agent node-underscore node-which
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  ant-optional libxerces2-java libxml-commons-external-java libxml-commons-resolver1.1-java
Suggested packages:
  ant-doc ant-gcj ant-optional-gcj antlr javacc junit jython libbcel-java libbsf-java libcommons-logging-java libcommons-net-java
  libgnumail-java libjaxp1.3-java libjdepend-java libjsch-java liblog4j1.2-java liboro-java libregexp-java libxalan2-java libxerces2-java-doc
  libxerces2-java-gcj libxml-commons-resolver1.1-java-doc
The following NEW packages will be installed:
  ant ant-optional libxerces2-java libxml-commons-external-java libxml-commons-resolver1.1-java
0 upgraded, 5 newly installed, 0 to remove and 0 not upgraded.
Need to get 3,884 kB of archives.
After this operation, 5,225 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://in.archive.ubuntu.com/ubuntu/ utopic/main libxml-commons-resolver1.1-java all 1.2-7build1 [91.6 kB]
Get:2 http://in.archive.ubuntu.com/ubuntu/ utopic/main libxml-commons-external-java all 1.4.01-2build1 [245 kB]
Get:3 http://in.archive.ubuntu.com/ubuntu/ utopic/main libxerces2-java all 2.11.0-7 [1,362 kB]
Get:4 http://in.archive.ubuntu.com/ubuntu/ utopic/main ant all 1.9.4-1 [1,880 kB]                                                              
Get:5 http://in.archive.ubuntu.com/ubuntu/ utopic/main ant-optional all 1.9.4-1 [305 kB]                                                       
Fetched 3,884 kB in 1min 2s (62.4 kB/s)                                                                                                        
Selecting previously unselected package libxml-commons-resolver1.1-java.
(Reading database ... 240728 files and directories currently installed.)
Preparing to unpack .../libxml-commons-resolver1.1-java_1.2-7build1_all.deb ...
Unpacking libxml-commons-resolver1.1-java (1.2-7build1) ...
Selecting previously unselected package libxml-commons-external-java.
Preparing to unpack .../libxml-commons-external-java_1.4.01-2build1_all.deb ...
Unpacking libxml-commons-external-java (1.4.01-2build1) ...
Selecting previously unselected package libxerces2-java.
Preparing to unpack .../libxerces2-java_2.11.0-7_all.deb ...
Unpacking libxerces2-java (2.11.0-7) ...
Selecting previously unselected package ant.
Preparing to unpack .../archives/ant_1.9.4-1_all.deb ...
Unpacking ant (1.9.4-1) ...
Selecting previously unselected package ant-optional.
Preparing to unpack .../ant-optional_1.9.4-1_all.deb ...
Unpacking ant-optional (1.9.4-1) ...
Processing triggers for man-db (2.7.0.2-2) ...
Setting up libxml-commons-resolver1.1-java (1.2-7build1) ...
Setting up libxml-commons-external-java (1.4.01-2build1) ...
Setting up libxerces2-java (2.11.0-7) ...
Setting up ant (1.9.4-1) ...
Setting up ant-optional (1.9.4-1) ...
``````````````````````````````````````````````````````````````````

### Adding ssh key.

-> Generate ssh key using following command.

$  ssh-keygen -t rsa -b 4096

   a. In terminal while running this command, press enter for Enter the file in which to save the key.

   b. Enter a password and re-enter it for passphrase.


-> Save the identification in .ssh/id_rsa.pub

-> Copy the content of .ssh/id_rsa.pub into your bitbucket/github account of SSH key section.


=> Read handlerjs.