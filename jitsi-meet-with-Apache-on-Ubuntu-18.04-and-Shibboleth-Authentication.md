> Commands are issed as root user

> it is important to first install apache and after that jitsi-meet!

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
Please Refer to the Quick-Installation Guide to install jitsi: https://github.com/jitsi/jitsi-meet/blob/master/doc/quick-install.md
### Set up Shibboleth Authentication
```
apt install libapache2-mod-shib2 shibboleth-sp2-common shibboleth-sp2-utils
```
> Configure Shibboleth as you would do it for other Services:
> Edit the File `/etc/shibboleth/shibboleth2.xml` to your needs (Certificates, Provider, etc.), e.g.:
```
         <Sessions ...>
            <SSO entityID="https://<your-shibboleth-server-dns-name>/shibboleth">
              SAML2
            </SSO>

            <!-- Extension service that generates "approximate" metadata based on SP configuration. -->
            <Handler type="MetadataGenerator" Location="/Metadata" signing="true">
                    <UIInfo>
                            <DisplayName xml:lang="de">Jitsimeet Login</DisplayName>
                            <DisplayName xml:lang="en">Jitsimeet Login</DisplayName>
                            <Description xml:lang="de">Loggen Sie sich hier an Jitsimeet ein.</Description>
                            <Description xml:lang="en">Login for Jitsimeet.</Description>
                            <Logo height="65" width="192">https://<yourserver>logo.gif</Logo>
                    </UIInfo>
                    <Organization>
                            <OrganizationName xml:lang="de"><your orgname></OrganizationName>
                            <OrganizationName xml:lang="en"><your orgname en></OrganizationName>
                            <OrganizationDisplayName xml:lang="de"><your orgname></OrganizationDisplayName>
                            <OrganizationDisplayName xml:lang="en"><your orgname en></OrganizationDisplayName>
                            <OrganizationURL xml:lang="de">https://<your url></OrganizationURL>
                            <OrganizationURL xml:lang="en">https://<your url></OrganizationURL>
                    </Organization>
                    <ContactPerson contactType="support">
                            <GivenName>CHANGEME</GivenName>
                            <SurName>CHANGEME</SurName>
                            <EmailAddress>CHANGEME</EmailAddress>
                    </ContactPerson>
                    <ContactPerson contactType="technical">
                            <GivenName>CHANGEME</GivenName>
                            <SurName>CHANGEME</SurName>
                            <EmailAddress>CHANGEME</EmailAddress>
                    </ContactPerson>
                    <ContactPerson contactType="administrative">
                            <GivenName>CHANGEME</GivenName>
                            <SurName>CHANGEME</SurName>
                            <EmailAddress>CHANGEME</EmailAddress>
                    </ContactPerson>
            </Handler>

            <!-- Status reporting service. -->
            <Handler type="Status" Location="/Status" acl="127.0.0.1 ::1"/>

            <!-- Session diagnostic service. -->
            <Handler type="Session" Location="/Session" showAttributeValues="false"/>

            <!-- JSON feed of discovery information. -->
            <Handler type="DiscoveryFeed" Location="/DiscoFeed"/>
        </Sessions>
   ...
        <MetadataProvider type="XML" url="https://<your idp url>/idp/shibboleth"
                backingFilePath="/etc/shibboleth/metadata/idp-metadata.xml">
        </MetadataProvider>
   ...
         <!-- Simple file-based resolver for using a single keypair. -->
        <CredentialResolver type="File" key="/etc/ssl/<yourkeyfileforjitsimeetserver>.key" certificate="/etc/ssl/<yourcertfileforjitsimeetserver>.crt"/>
```
> create metadata directory and change ownership:
```
mkdir -p /etc/shibboleth/metadata
chown -R _shibd:_shibd /etc/shibboleth/metadata
```

> enable the apache2 shib2 module: 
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
