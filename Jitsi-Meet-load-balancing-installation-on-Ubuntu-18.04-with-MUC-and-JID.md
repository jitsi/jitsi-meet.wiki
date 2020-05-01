## Why

Per default `jitsi-meet` comes with an already installed and fully configured videobridge instance when you follow the quick installation guide: https://github.com/jitsi/jitsi-meet/blob/master/doc/quick-install.md

If you have many users which will use Jitsi Meet, it is better to add more videobridge instances on separate servers so Jitsi Meet server can distribute the conference channels better over all available bridge-servers.

## How

There is a tutorial video on https://jitsi.org how to implement it in an old version of Jitsi Meet. However, don't use this video for the actual stable version (April 2020) available for Ubuntu 18.04. It is now very simple to add more bridge-servers as it was before (Of course you can look into the Video to understand how load balancing is meant by the jitsi-devs). Before you had to use XMPP; now MUC is all you need and if you use the install packages, nearly all is already preconfigured on Jitsi Meet server.

At the Time writing this documentation, we have version 2.0.4376-1 of `jitsi-meet`. I assume that you have already a running `jitsi-meet` instance.

**Definitions:**
- **JMS** - Your Jitsi Meet Server already installed and running (See the quick install guide for instruction).
- **JVB** - The additional Jitsi Videobridge Server we are going to install now

## Steps to get it to work:

Please note that all commands below are issued as a root user.

### 1. Update Ubuntu on JVB

````
echo 'deb https://download.jitsi.org stable/' >> /etc/apt/sources.list.d/jitsi-stable.list
wget -qO -  https://download.jitsi.org/jitsi-key.gpg.key | apt-key add -
apt-get install apt-transport-https
apt update
apt upgrade
````

### 2. Setup your firewall on JVB

````
ufw status
ufw allow ssh
ufw allow 443/tcp
ufw allow 4443/tcp
ufw allow 10000:20000/udp
ufw enable
````

### 3. Setup the firewall on JMS

````
ufw allow 5222/tcp
ufw reload
````

### 4. Install `jitsi-videobridge2` on JVB

````
apt -y install jitsi-videobridge2
````

Enter the DNS Name from your jitsi-meet server (JMS) during installation.

### 5. Configure `/etc/jitsi/videobridge/config` on JVB

Look into `/etc/jitsi/videobridge/config` on JVB. It should be like these:

````
# Jitsi Videobridge settings

# sets the XMPP domain (default: none)
JVB_HOSTNAME=<your jitsi-meet domain name which you entered during installation>

# sets the hostname of the XMPP server (default: domain if set, localhost otherwise)
JVB_HOST=

# sets the port of the XMPP server (default: 5275)
JVB_PORT=5347

# sets the shared secret used to authenticate to the XMPP server
JVB_SECRET=<your secret>

# extra options to pass to the JVB daemon
JVB_OPTS="--apis=,"

# adds java system props that are passed to jvb (default are for home and logging config file)
JAVA_SYS_PROPS="-Dnet.java.sip.communicator.SC_HOME_DIR_LOCATION=/etc/jitsi -Dnet.java.sip.communicator.SC_HOME_DIR_NAME=videobridge -Dnet.java.sip.communicator.SC_LOG_DIR_LOCATION=/var/log/jitsi -Djava.util.logging.config.file=/etc/jitsi/videobridge/logging.properties"
````

Copy those values on your JMS, and apply to `/etc/jitsi/videobridge/config` on JVB.

### 6. Edit `/etc/jitsi/videobridge/sip-communicator.properties`

- On JMS open the file `/etc/jitsi/videobridge/sip-communicator.properties`
- Copy the content to `/etc/jitsi/videobridge/sip-communicator.properties` on JVB, replacing its exiting content. The file on JVB should be like:

````
org.jitsi.videobridge.DISABLE_TCP_HARVESTER=true
org.jitsi.videobridge.ENABLE_STATISTICS=true
org.jitsi.videobridge.STATISTICS_TRANSPORT=muc
org.jitsi.videobridge.xmpp.user.shard.HOSTNAME=<your jitsi-meet Server as DNS like jitsi.example.tld>
org.jitsi.videobridge.xmpp.user.shard.DOMAIN=auth.<your jitsi-meet Server as DNS like jitsi.example.tld>
org.jitsi.videobridge.xmpp.user.shard.USERNAME=jvb
org.jitsi.videobridge.xmpp.user.shard.PASSWORD=<secret from JMS - keep it; do not change it>
org.jitsi.videobridge.xmpp.user.shard.MUC_JIDS=JvbBrewery@internal.auth.<your jitsi-meet Server as DNS like jitsi.example.tld>
org.jitsi.videobridge.xmpp.user.shard.MUC_NICKNAME=<any unique name here; important: unique value for each videobridge like "jvb2">
org.jitsi.videobridge.xmpp.user.shard.DISABLE_CERTIFICATE_VERIFICATION=true
````

The file on JMS should look nearly the same, only with a other MUC_NICKNAME (keep it from installation, it is fine) and be sure that the line `org.jitsi.videobridge.xmpp.user.shard.DISABLE_CERTIFICATE_VERIFICATION=true` is set.

### 7. Restart the videobridge-service on JVB

````
/etc/init.d/jitsi-videobridge2 restart
````

Check logs to see if everything is fine.

- On JVB: `/var/log/jitsi/jvb.log`
- On JMS: `/var/log/jitsi/jvb.log` and `/var/log/jitsi/jicofo.log`

On `jicofo.log` you should see the connecting bridges:

````
Jicofo INFORMATION: [30] org.jitsi.jicofo.xmpp.BaseBrewery.processInstanceStatusChanged().329 Added brewery instance: jvb
brewery@internal.auth.<your jitsi-domain>/<your JVB NICKNAME like jvb2>
Jicofo INFORMATION: [30] org.jitsi.jicofo.bridge.BridgeSelector.log() Added videobridge: jvbbrewery@internal.auth.<your jitsi-domain>/<your JVB NICKNAME like jvb2> v: null
````

## Test

To test the installation, shutdown the videobridge on JMS, and check if you still can connect to Jitsi Meet and do a videomeeting. The Jicofo service will automatically use an available server instead.

````
systemctl stop jitsi-videobridge2
````

If you checked all, start the videobridge on JMS:

````
systemctl start jitsi-videobridge2
````