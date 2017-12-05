we must install java8 packages before try to use the 'quick install'. therefore the following commands should be executed first,


$ sudo apt-add-repository ppa:webupd8team/java <br/>
$ sudo apt-get update -y
$ sudo apt-get install -y oracle-java8-installer
$ java -version
$ sudo apt-get install -y nginx
$ sudo apt-get install -y jitsi-meet
$ /usr/share/jitsi-meet/scripts/install-letsencrypt-cert.sh
