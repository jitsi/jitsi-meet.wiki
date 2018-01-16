We must install openjdk-8 packages before try to use the 'quick install'. Therefore the following commands should be executed:

$ sudo add-apt-repository ppa:openjdk-r/ppa <br/>
$ sudo apt-get update <br/>
$ sudo apt-get install openjdk-8-jre-headless <br/>
$ java -version <br/>
\# if you want to serve jitsi-meet using nginx <br/>
\# $ sudo apt-get install -y nginx <br/>
\# if you want to serve jitsi-meet using apache2 <br/>
\# $ sudo apt-get install -y apache2 <br/>
\# by default jitsi-meet will be served using jetty embedded in jvb <br/>
$ sudo echo 'deb https://download.jitsi.org stable/' >> /etc/apt/sources.list.d/jitsi-stable.list <br/>
$ sudo wget -qO -  https://download.jitsi.org/jitsi-key.gpg.key | apt-key add - <br/>
$ sudo apt-get update <br/>
$ sudo apt-get install -y jitsi-meet <br/>
$ /usr/share/jitsi-meet/scripts/install-letsencrypt-cert.sh <br/>
