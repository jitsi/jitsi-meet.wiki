Additional to the working nginix configuration, the following allows Etherpad to be working inside the conference session

1) Install Etherpad according to
[https://github.com/ether/etherpad-lite#installation](https://github.com/ether/etherpad-lite#installation)

2) Add the following to /etc/nginx/sites-available/chat.example.net  

```
   # Etherpad-lite
    location ^~ /etherpad/ {
        proxy_pass http://localhost:9001/;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_buffering off;
        proxy_set_header       Host $host;
    }
```
3) Add the following to /etc/jitsi/meet/chat.example.net-config.js

```
      etherpad_base: 'https://chat.example.net/etherpad/p/',
```


Note 2020-JUN-06 -> These instructions are incomplete. 
