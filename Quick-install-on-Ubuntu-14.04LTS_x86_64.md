we must install java8 packages before try to use the 'quick install'. therefore the following commands should be executed first,


$ sudo apt-add-repository ppa:webupd8team/java <br/>
$ sudo apt-get update -y <br/>
$ sudo apt-get install -y oracle-java8-installer <br/>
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
