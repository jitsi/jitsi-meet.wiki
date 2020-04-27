# A short summary of how to set up a dockerized Jibri in combination with a Jitsi Meet standard installation

1. Adjust the Jitsi Meet server like described on https://github.com/jitsi/jibri.
2. Create a docker environment on your server, eg a DigitalOcean Docker droplet.
3. Log into the new jibri server as root and set up the ALSA loopback like described as pre-requisite at https://github.com/jitsi/docker-jitsi-meet
4. Use ```nano jibri.yml``` to save the following code. 
```
version: '3'

services:
    jibri:
      image: jitsi/jibri
      volumes:
          - ${CONFIG}/jibri:/config
          - /dev/shm:/dev/shm
      cap_add:
          - SYS_ADMIN
          - NET_BIND_SERVICE
      devices:
          - /dev/snd:/dev/snd
      environment:
          - XMPP_AUTH_DOMAIN
          - XMPP_INTERNAL_MUC_DOMAIN
          - XMPP_RECORDER_DOMAIN
          - XMPP_SERVER
          - XMPP_DOMAIN
          - JIBRI_XMPP_USER
          - JIBRI_XMPP_PASSWORD
          - JIBRI_BREWERY_MUC
          - JIBRI_RECORDER_USER
          - JIBRI_RECORDER_PASSWORD
          - JIBRI_RECORDING_DIR
          - JIBRI_FINALIZE_RECORDING_SCRIPT_PATH
          - JIBRI_STRIP_DOMAIN_JID
          - JIBRI_LOGS_DIR
          - DISPLAY=:0
          - TZ
```
5. Use ```nano .env``` to save the following code. Remember to substitute the domain name and use the same usernames and passwords as you used in step 1.
```
# JIBRI CONFIG

# Internal XMPP domain for authenticated services
XMPP_AUTH_DOMAIN=auth.mydomain.com

# XMPP domain for the internal MUC used for jibri, jigasi and jvb pools
XMPP_INTERNAL_MUC_DOMAIN=internal.auth.mydomain.com

# XMPP domain for the jibri recorder
XMPP_RECORDER_DOMAIN=recorder.mydomain.com

# Internal XMPP server
XMPP_SERVER=mydomain.com

# Internal XMPP domain
XMPP_DOMAIN=mydomain.com

# XMPP user for Jibri client connections
JIBRI_XMPP_USER=jibri

# XMPP password for Jibri client connections
JIBRI_XMPP_PASSWORD=long-and-difficult-password

# MUC name for the Jibri pool
JIBRI_BREWERY_MUC=jibribrewery

# XMPP recorder user for Jibri client connections
JIBRI_RECORDER_USER=recorder

# XMPP recorder password for Jibri client connections
JIBRI_RECORDER_PASSWORD=another-long-and-difficult-password

# Directory for recordings inside Jibri container
JIBRI_RECORDING_DIR=/config/recordings

# The finalizing script. Will run after recording is complete
JIBRI_FINALIZE_RECORDING_SCRIPT_PATH=/config/finalize.sh

# When jibri gets a request to start a service for a room, the room
# jid will look like: roomName@optional.prefixes.subdomain.xmpp_domain
# We'll build the url for the call by transforming that into:
# https://xmpp_domain/subdomain/roomName
# So if there are any prefixes in the jid (like jitsi meet, which
# has its participants join a muc at conference.xmpp_domain) then
# list that prefix here so it can be stripped out to generate
# the call url correctly
JIBRI_STRIP_DOMAIN_JID=conference

# Directory for logs inside Jibri container
JIBRI_LOGS_DIR=/config/logs

DISPLAY=:0=
```

6. Run ```docker-compose -f jibri.yml up```.  If you'd like the container to restart on reboots or crashes: find the container ID with ```docker ps -a``` and use it with ```docker update --restart unless-stopped CONTAINER ID```.
7. Make sure that the recording and live stream-buttons in the Jitsi Meet instance at /usr/share/jitsi-meet/interface-config.js are activated in the toolbar settings.

Record your first session via the Jitsi interface :)