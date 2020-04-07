> Commands are issed as root user

### Install a clean Ubuntu 18.04 and update it
```
apt update
apt upgrade
```
### Check Firewall
```
ufw status
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 4443/tcp
ufw allow 10000:20000/udp
ufw allow ssh
ufw enable
```
### Install apache2 Webserver
```
apt install -y apache2
```
### Install jitsi-meet
Before installing Jitsi, 
Please Refer to the Quick-Installation Guide: https://github.com/jitsi/jitsi-meet/blob/master/doc/quick-install.md
### Set up Shibboleth Authentication
```
apt install libapache2-mod-shib2 shibboleth-sp2-common shibboleth-sp2-utils
```
> Configure Shibboleth as you would do it for other Services:
> Edit the File `/etc/shibboleth/shibboleth2.xml` to your needs (Certificates, Provider, etc.)

enable the apache2 shib2 module: 
```
a2enmod shib2
```
and edit the jitsi apache config file. Add this section to the file `/etc/apache2/sites-enabled/<DNS-Name>.conf`:
```
<Location /login>
    AuthType shibboleth
    ShibRequestSetting requireSession true
    ShibRequestSetting redirectToSSL 443
    ShibUseHeaders On
    Require valid-user
    Sethandler shib
    ProxyPass http://localhost:8888/login
    ProxyPassReverse http://localhost:8888/login
</Location>
```
Edit `/etc/jitsi/jicofo/sip-communicator.properties` file and add following lines:
```
org.jitsi.jicofo.auth.URL=shibboleth:default
org.jitsi.jicofo.auth.LOGOUT_URL=shibboleth:default
```
Restart services: shibd, jicofo, apache2. After visiting jitsi-meet URL the user should be asked for authentication after he clicks on "i'm the host".
