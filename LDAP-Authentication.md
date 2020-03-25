# LDAP authentication for jitsi-meet

I have managed to enable LDAP authentication for my basic installation on a debian machine. The following is what was necessary to doso:

Install the necessary `prosody-modules` and its recommended `lua-ldap` package:

```
sudo apt-get install prosody-modules lua-ldap
```

> TODO: Difference to lualdap? Do both work (I have lualdap working).
> [Balu]: Probably just a different package name on Ubuntu?
> [andreas]: They both exist on my machine - not sure if they are any different though

> **Note:** If you want to install lualdap with luarocks, at least on current versions of Ubuntu the distribution version of luarocks is 5.1 but 5.2 is required. In this case you need to manually install luarocks 5.2 as described here: https://stackoverflow.com/a/39761123
> Then install the SSL 1.0 headers `apt-get install libssl1.0-dev`, followed by `luarocks-5.2 install lualdap && luarocks-5.2 install luacrypto && luarocks-5.2 install jwt-jitsi`

Configure the LDAP module in `/etc/prosody/conf.avail/ldap.cfg.lua`

```
-- https://modules.prosody.im/mod_lib_ldap.html
-- https://modules.prosody.im/mod_auth_ldap2.html
authentication = 'ldap2'

ldap = {
    hostname = 'ldap.example.com',
    bind_dn = 'cn=admin,dc=example,dc=com',
    bind_password = 's3cr37',
    use_tls = true,
    user = {
        usernamefield = 'uid',
        basedn = 'ou=people,dc=example,dc=com',
        filter = '(objectClass=*)',
	-- admin?
        --namefield = 'cn',
    },
}
```

Link the configuration into the config directory:

```
ln -sf /etc/prosody/conf.avail/ldap.cfg.lua /etc/prosody/conf.d/
```

Add the following line to `/etc/prosody/prosody.cfg.lua`. I have added this in front of the final include. It might be possible to just include it into the `ldap.cfg.lua` from above. It is to allow BOSH connections when requiring encryption, even if unencrypted (see https://prosody.im/doc/modules/mod_bosh).

```
consider_bosh_secure = true
```

To finally enable LDAP authentication, edit  `/etc/prosody/conf.avail/jitsi.example.com.cfg.lua` and change the authentication to ldap2:

```
authentication = "ldap2"
```

Finally restart the modified service:

```
sudo service prosody restart
```

## Hosts + Guests

To configure jitsi so that authenticated hosts can create rooms and guests can join, I followed the example for [Jicofo - Secure domains](https://github.com/jitsi/jicofo#secure-domain)

In `/etc/prosody/conf.avail/jitsi.example.com.cfg.lua` add a VirtualHost:
```
VirtualHost "guest.jitsi.example.com"
    authentication = "anonymous"
    c2s_require_encryption = false
```

In `/etc/jitsi/meet/jitsi.example.com-config.js` enable and modify the line:
```
anonymousdomain: 'guest.jitsi.example.com',
```

In `/etc/jitsi/jicofo/sip-communicator.properties` add:
```
org.jitsi.jicofo.auth.URL=XMPP:jitsi.example.com
```

I am not using jigasi, so you have to follow the above link and check that configuration.

Finally restart the modified services and refresh your browser:

```
sudo service prosody restart; sudo service jicofo restart
```