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
                    <!-- Don't forget to add xmlns:mdui="urn:oasis:names:tc:SAML:metadata:ui" in the namespace defintion at SPConfig on top of this file if you want to use UIInfo -->
                    <mdui:UIInfo>
                            <mdui:DisplayName xml:lang="de">Jitsimeet Login</mdui:DisplayName>
                            <mdui:DisplayName xml:lang="en">Jitsimeet Login</mdui:DisplayName>
                            <mdui:Description xml:lang="de">Loggen Sie sich hier an Jitsimeet ein.</mdui:Description>
                            <mdui:Description xml:lang="en">Login for Jitsimeet.</mdui:Description>
                            <mdui:Logo height="65" width="192">https://<yourserver>logo.gif</mdui:Logo>
                    </mdui:UIInfo>
                    <md:Organization>
                            <md:OrganizationName xml:lang="de"><your orgname></md:OrganizationName>
                            <md:OrganizationName xml:lang="en"><your orgname en></md:OrganizationName>
                            <md:OrganizationDisplayName xml:lang="de"><your orgname></md:OrganizationDisplayName>
                            <md:OrganizationDisplayName xml:lang="en"><your orgname en></md:OrganizationDisplayName>
                            <md:OrganizationURL xml:lang="de">https://<your url></md:OrganizationURL>
                            <md:OrganizationURL xml:lang="en">https://<your url></md:OrganizationURL>
                    </md:Organization>
                    <md:ContactPerson contactType="support">
                            <md:GivenName>CHANGEME</md:GivenName>
                            <md:SurName>CHANGEME</md:SurName>
                            <md:EmailAddress>CHANGEME</md:EmailAddress>
                    </md:ContactPerson>
                    <md:ContactPerson contactType="technical">
                            <md:GivenName>CHANGEME</md:GivenName>
                            <md:SurName>CHANGEME</md:SurName>
                            <md:EmailAddress>CHANGEME</md:EmailAddress>
                    </md:ContactPerson>
                    <md:ContactPerson contactType="administrative">
                            <md:GivenName>CHANGEME</md:GivenName>
                            <md:SurName>CHANGEME</md:SurName>
                            <md:EmailAddress>CHANGEME</md:EmailAddress>
                    </md:ContactPerson>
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


***

It is possible to use any authentications system to protect **/login** location when jicofo's Shibboleth authentication is enabled.
There are two mandatory HTTP headers that should be passed to Jicofo (port 8888) after successful authentication:
1. mail
1. displayName

You can configure [https://github.com/zmartzone/mod_auth_openidc](https://github.com/zmartzone/mod_auth_openidc) as connector for any OpenID Connect provider and use following clauses to mimic Shibboleth's behaviour:

```
OIDCPassClaimsAs both
RequestHeader set mail %{OIDC_CLAIM_email}e
RequestHeader set displayName %{OIDC_CLAIM_name}e
```

And even more, you can try with other authenticator - **mod_authnz_ldap** can query LDAP directory and expose received attributes as environment variables in Apache to let you fill required RequestHeader.
All you need are that headers.

Here is a PR to replace **Fellow Jitster** with **displayName** value taken from your SSO or LDAP
[https://github.com/jitsi/jicofo/pull/328](https://github.com/jitsi/jicofo/pull/328)

