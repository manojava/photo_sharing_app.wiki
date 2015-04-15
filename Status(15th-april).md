### Enhancments

=> Added buttons to show.html

```````````````````````````````
<a class="btn btn-default" href="/pictures/<%= @picture.id %>/edit" role="button">Edit</a>
<a class="btn btn-default" href="/pictures" role="button">Back</a>
```````````````````````````````

=> new.html

``````````````````````````````````
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<link href="../../dist/css/bootstrap.min.css" rel="stylesheet">

</head>

<body>
<p> Select file to upload
<form action="" enctype="multipart/form-data" method="get">
  <input type="file" name="datafile" size="40">
</p>
  <div class="form-group">
    <label>Name</label>
    <input type="text" class="form-control" placeholder="name">
  </div>

  <div class="form-group">
    <label>Description</label>
    <input type="text" class="form-control" placeholder="description">
  </div>

  <div class="form-group">
    <label>Place</label>
    <input type="text" class="form-control" placeholder="place">
  </div>

  <div class="form-group">
    <input type="submit" value="upload">
  </div>
</form>

<a class="btn btn-default" href="/pictures" role="button">Back</a>
<script src="../../dist/js/bootstrap.min.js"></script>
````````````````````````````````````

=> Downloaded and installed the gimp.

=> Edited the images to the requested size.

=> Edited new.html to

````````````````````````````````
<body>
<p><h3> Select file to upload</h3>
<%= form_for(@picture, :html => { :multipart => true }) do |f| %>
  <div class="field">
    <%= f.file_field :image %>
  </div>
</p>

<div class="form-group">
 <label>Name</label>
 <input type="text_field" class="form-control" placeholder="name">
 </div>
  <div class="form-group">
  <label>Description</label></br>
    <input type="text_area" class="form-control" placeholder="description">
  </div>
  <div class="form-group">
 <label>Place</label>
    <input type="text_field" class="form-control" placeholder="place">
  </div>
  <div class="form-group">
    <input type="submit" value="upload">
  </div>
<% end %>

`````````````````````````````````

=> index.html

`````````````````````````````````
<td><%= image_tag(picture.image_url, :alt => "Image", :class=>"main") %></td>
        <td><%=picture.name%></td>
        <td><%=picture.description%></td>
        <td><%=picture.place%></td>
        <td><a class="btn btn-default" href="/pictures/<%= @picture.id %>/edit" role="button">Edit</a></td>
        <td><a class="btn btn-default" href="/pictures/<%= @picture.id %>" role="button">Show</a></td>
        <td><a class="btn btn-default" href="/pictures" role="button">Back</a></td>
        <td><%=link_to 'Destroy', picture_path(picture),    
              method: :delete,
              data: { confirm: 'Are you sure?' } %></td>
``````````````````````````````

=> edit.html

``````````````````````````````````
<a class="btn btn-default" href="/pictures" role="button">Back</a>
``````````````````````````````````

=> Installed openjdk 7.

````````````````````````````````````````````````````````````````````````````
$ sudo apt-get install openjdk-7-jre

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
  ca-certificates-java fonts-dejavu-extra java-common libatk-wrapper-java
  libatk-wrapper-java-jni libbonobo2-0 libbonobo2-common libgconf2-4 libgif4
  libgnome2-0 libgnome2-bin libgnome2-common libgnomevfs2-0
  libgnomevfs2-common liborbit-2-0 openjdk-7-jre-headless tzdata-java
Suggested packages:
  default-jre equivs libbonobo2-bin desktop-base libgnomevfs2-bin
  libgnomevfs2-extra gamin fam gnome-mime-data icedtea-7-plugin
  icedtea-7-jre-jamvm sun-java6-fonts fonts-ipafont-gothic
  fonts-ipafont-mincho ttf-wqy-microhei ttf-wqy-zenhei fonts-indic
The following NEW packages will be installed:
  ca-certificates-java fonts-dejavu-extra java-common libatk-wrapper-java
  libatk-wrapper-java-jni libbonobo2-0 libbonobo2-common libgconf2-4 libgif4
  libgnome2-0 libgnome2-bin libgnome2-common libgnomevfs2-0
  libgnomevfs2-common liborbit-2-0 openjdk-7-jre openjdk-7-jre-headless
  tzdata-java
0 upgraded, 18 newly installed, 0 to remove and 2 not upgraded.
Need to get 42.6 MB of archives.
After this operation, 72.1 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
WARNING: The following packages cannot be authenticated!
  ca-certificates-java java-common libgif4 libatk-wrapper-java
  libatk-wrapper-java-jni libbonobo2-common liborbit-2-0 libbonobo2-0
  libgnomevfs2-common libgnomevfs2-0 libgnome2-common libgnome2-bin
  libgnome2-0 fonts-dejavu-extra libgconf2-4
Install these packages without verification? [y/N] y
Get:1 http://security.ubuntu.com/ubuntu/ utopic-security/main tzdata-java all 2015b-0ubuntu0.14.10 [70.5 kB]
Get:2 http://in.archive.ubuntu.com/ubuntu/ utopic/main ca-certificates-java all 20140324 [12.3 kB]
Get:3 http://in.archive.ubuntu.com/ubuntu/ utopic/main java-common all 0.52 [131 kB]
Get:4 http://security.ubuntu.com/ubuntu/ utopic-security/main openjdk-7-jre-headless amd64 7u75-2.5.4-1~utopic1 [39.7 MB]
Get:5 http://in.archive.ubuntu.com/ubuntu/ utopic/main libgif4 amd64 4.1.6-11 [28.6 kB]
Get:6 http://in.archive.ubuntu.com/ubuntu/ utopic/main libatk-wrapper-java all 0.30.4-4 [30.2 kB]
Get:7 http://in.archive.ubuntu.com/ubuntu/ utopic/main libatk-wrapper-java-jni amd64 0.30.4-4 [25.2 kB]
Get:8 http://in.archive.ubuntu.com/ubuntu/ utopic/main libbonobo2-common all 2.32.1-3 [34.7 kB]
Get:9 http://in.archive.ubuntu.com/ubuntu/ utopic/main liborbit-2-0 amd64 1:2.14.19-0.3 [138 kB]
Get:10 http://in.archive.ubuntu.com/ubuntu/ utopic/main libbonobo2-0 amd64 2.32.1-3 [211 kB]
Get:11 http://in.archive.ubuntu.com/ubuntu/ utopic/main libgnomevfs2-common amd64 1:2.24.4-6ubuntu1 [23.0 kB]
Get:12 http://in.archive.ubuntu.com/ubuntu/ utopic/main libgnomevfs2-0 amd64 1:2.24.4-6ubuntu1 [210 kB]
Get:13 http://in.archive.ubuntu.com/ubuntu/ utopic/main libgnome2-common all 2.32.1-4ubuntu1 [33.3 kB]
Get:14 http://in.archive.ubuntu.com/ubuntu/ utopic/main libgnome2-bin amd64 2.32.1-4ubuntu1 [15.0 kB]
Get:15 http://in.archive.ubuntu.com/ubuntu/ utopic/main libgnome2-0 amd64 2.32.1-4ubuntu1 [43.2 kB]
Get:16 http://in.archive.ubuntu.com/ubuntu/ utopic/main fonts-dejavu-extra all 2.34-1ubuntu1 [1,736 kB]
Get:17 http://in.archive.ubuntu.com/ubuntu/ utopic/main libgconf2-4 amd64 3.2.6-2ubuntu1 [2,106 B]                                             
Get:18 http://security.ubuntu.com/ubuntu/ utopic-security/main openjdk-7-jre amd64 7u75-2.5.4-1~utopic1 [173 kB]                               
Fetched 42.6 MB in 11min 50s (59.9 kB/s)                                                                                                       
Selecting previously unselected package ca-certificates-java.
(Reading database ... 239729 files and directories currently installed.)
Preparing to unpack .../ca-certificates-java_20140324_all.deb ...
Unpacking ca-certificates-java (20140324) ...
Selecting previously unselected package tzdata-java.
Preparing to unpack .../tzdata-java_2015b-0ubuntu0.14.10_all.deb ...
Unpacking tzdata-java (2015b-0ubuntu0.14.10) ...
Selecting previously unselected package java-common.
Preparing to unpack .../java-common_0.52_all.deb ...
Unpacking java-common (0.52) ...
Selecting previously unselected package openjdk-7-jre-headless:amd64.
Preparing to unpack .../openjdk-7-jre-headless_7u75-2.5.4-1~utopic1_amd64.deb ...
Unpacking openjdk-7-jre-headless:amd64 (7u75-2.5.4-1~utopic1) ...
Selecting previously unselected package libgif4:amd64.
Preparing to unpack .../libgif4_4.1.6-11_amd64.deb ...
Unpacking libgif4:amd64 (4.1.6-11) ...
Selecting previously unselected package openjdk-7-jre:amd64.
Preparing to unpack .../openjdk-7-jre_7u75-2.5.4-1~utopic1_amd64.deb ...
Unpacking openjdk-7-jre:amd64 (7u75-2.5.4-1~utopic1) ...
Selecting previously unselected package libatk-wrapper-java.
Preparing to unpack .../libatk-wrapper-java_0.30.4-4_all.deb ...
Unpacking libatk-wrapper-java (0.30.4-4) ...
Selecting previously unselected package libatk-wrapper-java-jni:amd64.
Preparing to unpack .../libatk-wrapper-java-jni_0.30.4-4_amd64.deb ...
Unpacking libatk-wrapper-java-jni:amd64 (0.30.4-4) ...
Selecting previously unselected package libbonobo2-common.
Preparing to unpack .../libbonobo2-common_2.32.1-3_all.deb ...
Unpacking libbonobo2-common (2.32.1-3) ...
Selecting previously unselected package liborbit-2-0:amd64.
Preparing to unpack .../liborbit-2-0_1%3a2.14.19-0.3_amd64.deb ...
Unpacking liborbit-2-0:amd64 (1:2.14.19-0.3) ...
Selecting previously unselected package libbonobo2-0:amd64.
Preparing to unpack .../libbonobo2-0_2.32.1-3_amd64.deb ...
Unpacking libbonobo2-0:amd64 (2.32.1-3) ...
Selecting previously unselected package libgnomevfs2-common.
Preparing to unpack .../libgnomevfs2-common_1%3a2.24.4-6ubuntu1_amd64.deb ...
Unpacking libgnomevfs2-common (1:2.24.4-6ubuntu1) ...
Selecting previously unselected package libgnomevfs2-0:amd64.
Preparing to unpack .../libgnomevfs2-0_1%3a2.24.4-6ubuntu1_amd64.deb ...
Unpacking libgnomevfs2-0:amd64 (1:2.24.4-6ubuntu1) ...
Selecting previously unselected package libgnome2-common.
Preparing to unpack .../libgnome2-common_2.32.1-4ubuntu1_all.deb ...
Unpacking libgnome2-common (2.32.1-4ubuntu1) ...
Selecting previously unselected package libgnome2-bin.
Preparing to unpack .../libgnome2-bin_2.32.1-4ubuntu1_amd64.deb ...
Unpacking libgnome2-bin (2.32.1-4ubuntu1) ...
Selecting previously unselected package libgnome2-0:amd64.
Preparing to unpack .../libgnome2-0_2.32.1-4ubuntu1_amd64.deb ...
Unpacking libgnome2-0:amd64 (2.32.1-4ubuntu1) ...
Selecting previously unselected package fonts-dejavu-extra.
Preparing to unpack .../fonts-dejavu-extra_2.34-1ubuntu1_all.deb ...
Unpacking fonts-dejavu-extra (2.34-1ubuntu1) ...
Selecting previously unselected package libgconf2-4:amd64.
Preparing to unpack .../libgconf2-4_3.2.6-2ubuntu1_amd64.deb ...
Unpacking libgconf2-4:amd64 (3.2.6-2ubuntu1) ...
Processing triggers for ca-certificates (20141019ubuntu0.14.10.1) ...
Updating certificates in /etc/ssl/certs... 0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d....done.
Processing triggers for man-db (2.7.0.2-2) ...
Processing triggers for doc-base (0.10.6) ...
Processing 2 added doc-base files...
Processing triggers for mime-support (3.55ubuntu1.1) ...
Processing triggers for gnome-menus (3.10.1-0ubuntu2) ...
Processing triggers for desktop-file-utils (0.22-1ubuntu2) ...
Processing triggers for bamfdaemon (0.5.1+14.10.20140925-0ubuntu1) ...
Rebuilding /usr/share/applications/bamf-2.index...
Processing triggers for hicolor-icon-theme (0.13-1) ...
Processing triggers for gconf2 (3.2.6-2ubuntu1) ...
Processing triggers for fontconfig (2.11.1-0ubuntu3) ...
Setting up tzdata-java (2015b-0ubuntu0.14.10) ...
Setting up java-common (0.52) ...
Setting up libgif4:amd64 (4.1.6-11) ...
Setting up libbonobo2-common (2.32.1-3) ...
Setting up liborbit-2-0:amd64 (1:2.14.19-0.3) ...
Setting up libbonobo2-0:amd64 (2.32.1-3) ...
Setting up libgnomevfs2-common (1:2.24.4-6ubuntu1) ...
Setting up libgnomevfs2-0:amd64 (1:2.24.4-6ubuntu1) ...
Setting up libgnome2-common (2.32.1-4ubuntu1) ...
Setting up fonts-dejavu-extra (2.34-1ubuntu1) ...
Setting up libgconf2-4:amd64 (3.2.6-2ubuntu1) ...
Setting up openjdk-7-jre-headless:amd64 (7u75-2.5.4-1~utopic1) ...
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/rmid to provide /usr/bin/rmid (rmid) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/java to provide /usr/bin/java (java) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/keytool to provide /usr/bin/keytool (keytool) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/pack200 to provide /usr/bin/pack200 (pack200) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/rmiregistry to provide /usr/bin/rmiregistry (rmiregistry) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/unpack200 to provide /usr/bin/unpack200 (unpack200) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/orbd to provide /usr/bin/orbd (orbd) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/servertool to provide /usr/bin/servertool (servertool) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/tnameserv to provide /usr/bin/tnameserv (tnameserv) in auto mode
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/lib/jexec to provide /usr/bin/jexec (jexec) in auto mode
Setting up libatk-wrapper-java (0.30.4-4) ...
Setting up libgnome2-bin (2.32.1-4ubuntu1) ...
Setting up libgnome2-0:amd64 (2.32.1-4ubuntu1) ...
Setting up ca-certificates-java (20140324) ...
Adding debian:Visa_eCommerce_Root.pem
Adding debian:StartCom_Certification_Authority.pem
Adding debian:Swisscom_Root_EV_CA_2.pem
Adding debian:DigiCert_Assured_ID_Root_G2.pem
Adding debian:spi-cacert-2008.pem
Adding debian:XRamp_Global_CA_Root.pem
Adding debian:TC_TrustCenter_Universal_CA_I.pem
Adding debian:TURKTRUST_Certificate_Services_Provider_Root_1.pem
Adding debian:Hellenic_Academic_and_Research_Institutions_RootCA_2011.pem
Adding debian:Staat_der_Nederlanden_Root_CA.pem
Adding debian:thawte_Primary_Root_CA.pem
Adding debian:Security_Communication_RootCA2.pem
Adding debian:DST_ACES_CA_X6.pem
Adding debian:TWCA_Root_Certification_Authority.pem
Adding debian:Hongkong_Post_Root_CA_1.pem
Adding debian:Comodo_Trusted_Services_root.pem
Adding debian:Starfield_Class_2_CA.pem
Adding debian:NetLock_Business_=Class_B=_Root.pem
Adding debian:AffirmTrust_Commercial.pem
Adding debian:GeoTrust_Global_CA_2.pem
Adding debian:WellsSecure_Public_Root_Certificate_Authority.pem
Adding debian:D-TRUST_Root_Class_3_CA_2_2009.pem
Adding debian:Chambers_of_Commerce_Root_-_2008.pem
Adding debian:Microsec_e-Szigno_Root_CA_2009.pem
Adding debian:Baltimore_CyberTrust_Root.pem
Adding debian:CA_Disig.pem
Adding debian:T-TeleSec_GlobalRoot_Class_3.pem
Adding debian:NetLock_Arany_=Class_Gold=_Főtanúsítvány.pem
Adding debian:Buypass_Class_3_CA_1.pem
Adding debian:Staat_der_Nederlanden_Root_CA_-_G2.pem
Adding debian:Certigna.pem
Adding debian:Certum_Root_CA.pem
Adding debian:AffirmTrust_Premium_ECC.pem
Adding debian:AffirmTrust_Networking.pem
Adding debian:Comodo_Secure_Services_root.pem
Adding debian:AffirmTrust_Premium.pem
Adding debian:Verisign_Class_1_Public_Primary_Certification_Authority_-_G3.pem
Adding debian:Starfield_Root_Certificate_Authority_-_G2.pem
Adding debian:WoSign_China.pem
Adding debian:QuoVadis_Root_CA.pem
Adding debian:Swisscom_Root_CA_2.pem
Adding debian:Verisign_Class_1_Public_Primary_Certification_Authority.pem
Adding debian:VeriSign_Class_3_Public_Primary_Certification_Authority_-_G5.pem
Adding debian:ComSign_CA.pem
Adding debian:AddTrust_Qualified_Certificates_Root.pem
Adding debian:Certum_Trusted_Network_CA.pem
Adding debian:TÜBİTAK_UEKAE_Kök_Sertifika_Hizmet_Sağlayıcısı_-_Sürüm_3.pem
Adding debian:A-Trust-nQual-03.pem
Adding debian:CA_Disig_Root_R1.pem
Adding debian:Root_CA_Generalitat_Valenciana.pem
Adding debian:OISTE_WISeKey_Global_Root_GA_CA.pem
Adding debian:UbuntuOne-Go_Daddy_Class_2_CA.pem
Adding debian:DigiCert_Global_Root_G2.pem
Adding debian:Verisign_Class_3_Public_Primary_Certification_Authority_2.pem
Adding debian:EBG_Elektronik_Sertifika_Hizmet_Sağlayıcısı.pem
Adding debian:NetLock_Qualified_=Class_QA=_Root.pem
Adding debian:Network_Solutions_Certificate_Authority.pem
Adding debian:UTN_USERFirst_Hardware_Root_CA.pem
Adding debian:DST_Root_CA_X3.pem
Adding debian:Go_Daddy_Class_2_CA.pem
Adding debian:GTE_CyberTrust_Global_Root.pem
Adding debian:Global_Chambersign_Root_-_2008.pem
Adding debian:Juur-SK.pem
Adding debian:Verisign_Class_1_Public_Primary_Certification_Authority_-_G2.pem
Adding debian:GeoTrust_Global_CA.pem
Adding debian:UTN_DATACorp_SGC_Root_CA.pem
Adding debian:SwissSign_Platinum_CA_-_G2.pem
Adding debian:Swisscom_Root_CA_1.pem
Adding debian:Digital_Signature_Trust_Co._Global_CA_3.pem
Adding debian:DigiCert_High_Assurance_EV_Root_CA.pem
Adding debian:America_Online_Root_Certification_Authority_1.pem
Adding debian:CA_Disig_Root_R2.pem
Adding debian:TC_TrustCenter_Class_2_CA_II.pem
Adding debian:QuoVadis_Root_CA_2_G3.pem
Adding debian:Verisign_Class_4_Public_Primary_Certification_Authority_-_G3.pem
Adding debian:COMODO_Certification_Authority.pem
Adding debian:GlobalSign_Root_CA_-_R2.pem
Adding debian:NetLock_Express_=Class_C=_Root.pem
Adding debian:SecureSign_RootCA11.pem
Adding debian:SecureTrust_CA.pem
Adding debian:Starfield_Services_Root_Certificate_Authority_-_G2.pem
Adding debian:Izenpe.com.pem
Adding debian:Equifax_Secure_eBusiness_CA_1.pem
Adding debian:Autoridad_de_Certificacion_Firmaprofesional_CIF_A62634068.pem
Adding debian:Equifax_Secure_CA.pem
Adding debian:Go_Daddy_Root_Certificate_Authority_-_G2.pem
Adding debian:Camerfirma_Global_Chambersign_Root.pem
Adding debian:COMODO_ECC_Certification_Authority.pem
Adding debian:StartCom_Certification_Authority_2.pem
Adding debian:DigiCert_Assured_ID_Root_CA.pem
Adding debian:GeoTrust_Primary_Certification_Authority_-_G2.pem
Adding debian:ePKI_Root_Certification_Authority.pem
Adding debian:QuoVadis_Root_CA_3_G3.pem
Adding debian:Equifax_Secure_Global_eBusiness_CA.pem
Adding debian:WoSign.pem
Adding debian:NetLock_Notary_=Class_A=_Root.pem
Adding debian:TeliaSonera_Root_CA_v1.pem
Adding debian:DigiCert_Assured_ID_Root_G3.pem
Adding debian:StartCom_Certification_Authority_G2.pem
Adding debian:Verisign_Class_3_Public_Primary_Certification_Authority.pem
Adding debian:Buypass_Class_2_CA_1.pem
Adding debian:Taiwan_GRCA.pem
Adding debian:UbuntuOne-ValiCert_Class_2_VA.pem
Adding debian:Certplus_Class_2_Primary_CA.pem
Adding debian:SG_TRUST_SERVICES_RACINE.pem
Adding debian:Digital_Signature_Trust_Co._Global_CA_1.pem
Adding debian:E-Guven_Kok_Elektronik_Sertifika_Hizmet_Saglayicisi.pem
Adding debian:Verisign_Class_2_Public_Primary_Certification_Authority_-_G2.pem
Adding debian:T-TeleSec_GlobalRoot_Class_2.pem
Adding debian:America_Online_Root_Certification_Authority_2.pem
Adding debian:ssl-cert-snakeoil.pem
Adding debian:SwissSign_Gold_CA_-_G2.pem
Adding debian:VeriSign_Class_3_Public_Primary_Certification_Authority_-_G4.pem
Adding debian:Thawte_Server_CA.pem
Adding debian:Security_Communication_EV_RootCA1.pem
Adding debian:TC_TrustCenter_Class_3_CA_II.pem
Adding debian:AC_Raíz_Certicámara_S.A..pem
Adding debian:Cybertrust_Global_Root.pem
Adding debian:Sonera_Class_2_Root_CA.pem
Adding debian:D-TRUST_Root_Class_3_CA_2_EV_2009.pem
Adding debian:Security_Communication_Root_CA.pem
Adding debian:ApplicationCA_-_Japanese_Government.pem
Adding debian:DigiCert_Global_Root_G3.pem
Adding debian:TWCA_Global_Root_CA.pem
Adding debian:RSA_Security_2048_v3.pem
Adding debian:AddTrust_Public_Services_Root.pem
Adding debian:SwissSign_Silver_CA_-_G2.pem
Adding debian:DigiCert_Global_Root_CA.pem
Adding debian:Entrust_Root_Certification_Authority.pem
Adding debian:Sonera_Class_1_Root_CA.pem
Adding debian:Trustis_FPS_Root_CA.pem
Adding debian:GeoTrust_Universal_CA_2.pem
Adding debian:Comodo_AAA_Services_root.pem
Adding debian:PSCProcert.pem
Adding debian:IGC_A.pem
Adding debian:CNNIC_ROOT.pem
Adding debian:QuoVadis_Root_CA_3.pem
Adding debian:UbuntuOne-Go_Daddy_CA.pem
Adding debian:Buypass_Class_2_Root_CA.pem
Adding debian:GlobalSign_Root_CA_-_R3.pem
Adding debian:Atos_TrustedRoot_2011.pem
Adding debian:AddTrust_Low-Value_Services_Root.pem
Adding debian:GeoTrust_Primary_Certification_Authority.pem
Adding debian:Certinomis_-_Autorité_Racine.pem
Adding debian:Camerfirma_Chambers_of_Commerce_Root.pem
Adding debian:ACCVRAIZ1.pem
Adding debian:UTN_USERFirst_Email_Root_CA.pem
Adding debian:Secure_Global_CA.pem
Adding debian:EE_Certification_Centre_Root_CA.pem
Adding debian:certSIGN_ROOT_CA.pem
Adding debian:Verisign_Class_2_Public_Primary_Certification_Authority_-_G3.pem
Adding debian:ACEDICOM_Root.pem
Adding debian:thawte_Primary_Root_CA_-_G3.pem
Adding debian:ComSign_Secured_CA.pem
Adding debian:DigiCert_Trusted_Root_G4.pem
Adding debian:Thawte_Premium_Server_CA.pem
Adding debian:QuoVadis_Root_CA_1_G3.pem
Adding debian:GeoTrust_Primary_Certification_Authority_-_G3.pem
Adding debian:TURKTRUST_Certificate_Services_Provider_Root_2.pem
Adding debian:QuoVadis_Root_CA_2.pem
Adding debian:Verisign_Class_3_Public_Primary_Certification_Authority_-_G2.pem
Adding debian:S-TRUST_Authentication_and_Encryption_Root_CA_2005_PN.pem
Adding debian:Deutsche_Telekom_Root_CA_2.pem
Adding debian:GlobalSign_Root_CA.pem
Adding debian:TURKTRUST_Certificate_Services_Provider_Root_2007.pem
Adding debian:Verisign_Class_3_Public_Primary_Certification_Authority_-_G3.pem
Adding debian:VeriSign_Universal_Root_Certification_Authority.pem
Adding debian:EC-ACC.pem
Adding debian:Microsec_e-Szigno_Root_CA.pem
Adding debian:China_Internet_Network_Information_Center_EV_Certificates_Root.pem
Adding debian:GeoTrust_Universal_CA.pem
Adding debian:E-Tugra_Certification_Authority.pem
Adding debian:Buypass_Class_3_Root_CA.pem
Adding debian:Actalis_Authentication_Root_CA.pem
Adding debian:Entrust.net_Premium_2048_Secure_Server_CA.pem
Adding debian:AddTrust_External_Root.pem
Adding debian:thawte_Primary_Root_CA_-_G2.pem
done.
Setting up libatk-wrapper-java-jni:amd64 (0.30.4-4) ...
Setting up openjdk-7-jre:amd64 (7u75-2.5.4-1~utopic1) ...
update-alternatives: using /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/policytool to provide /usr/bin/policytool (policytool) in auto mode
Processing triggers for libc-bin (2.19-10ubuntu2.3) ...
Processing triggers for ca-certificates (20141019ubuntu0.14.10.1) ...
Updating certificates in /etc/ssl/certs... 0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d....
done.
done
````````````````````````````````````````````````````````````````````````````````

=> Downloded android sdk wit All Android Studio Packages.

=> Edited index.html to,

```````````````````````````````````````````````
<h1>Listing images</h1>
<a class="btn btn-default" href="/pictures/new" role="button">New picture</a>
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
        <td><%=link_to 'Show', picture_path(picture), :class=>"btn btn-default"%></td>
        <td><%=link_to 'Edit', edit_picture_path(picture), :class=>"btn btn-default"%></td>
        <td><%=link_to 'Destroy', picture_path(picture), :class=>"btn btn-default",
              method: :delete,
              data: { confirm: 'Are you sure?' }%></td>
   </tr>
 <%end%>
</table>
<%= stylesheet_link_tag "pictures.scss" %>
```````````````````````````````````````````````````

=> edit.html

``````````````````````````````````````
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<link href="../../dist/css/bootstrap.min.css" rel="stylesheet">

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

<a class="btn btn-default" href="/pictures" role="button">Back</a>
<script src="../../dist/js/bootstrap.min.js"></script>
</html>
````````````````````````````````````

=> show.html

``````````````````````````````````````
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<link href="../../dist/css/bootstrap.min.css" rel="stylesheet">

<p>
  <strong>Image:</strong>
  <%= image_tag(@picture.image_url, :alt => "Image", :class=>"new") %>          //displays uplaoded image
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

<a class="btn btn-default" href="/pictures/<%= @picture.id %>/edit" role="button">Edit</a>
<a class="btn btn-default" href="/pictures" role="button">Back</a>

<%= stylesheet_link_tag "pictures.scss" %>

<script src="../../dist/js/bootstrap.min.js"></script>
</html>
``````````````````````````````````````````````

=> new.html

````````````````````````````````````````````````````
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<link href="../../dist/css/bootstrap.min.css" rel="stylesheet">
<h3>New Image</h3>
</head>

<body>
<p><h4> Select a file to upload</h4>
<%= form_for(@picture, :html => { :multipart => true }) do |f| %>
  <div class="field">
    <%= f.file_field :image %>
  </div>
</p>
 <p>
    <%= f.label :name %><br>
    <%= f.text_field :name, :placeholder=>"name" %>
  </p>

  <p>
    <%= f.label :description %><br>
    <%= f.text_area :description, :placeholder=>"description" %>
  </p>
 <p>
   <%= f.label :place %><br>
   <%= f.text_field :place, :placeholder=>"place" %>
</p>

  <div class="actions">
    <%= f.submit "Post"%></br></br>
<% end %>

<a class="btn btn-default" href="/pictures" role="button">Back</a>

<script src="../../dist/js/bootstrap.min.js"></script>
```````````````````````````````````````````