we must install java8 packages before try to use the 'quick install'. therefore the following commands should be executed first,


$ sudo apt-add-repository ppa:webupd8team/java <br/>
$ sudo apt-get update -y <br/>
$ sudo apt-get install -y oracle-java8-installer <br/>
$ java -version <br/>
$ sudo apt-get install -y nginx <br/>
$ sudo apt-get install -y jitsi-meet <br/>
$ /usr/share/jitsi-meet/scripts/install-letsencrypt-cert.sh <br/>
