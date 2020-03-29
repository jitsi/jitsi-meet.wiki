The original nginx example does not include a SSL example so this can be used to show nginx with a SSL configuration. 

Please note that the cipher strength may prevent elder browsers from loading the page correctly. 
* Actual recommended Settings can be found under:
https://ssl-config.mozilla.org/
* To test your configuration and to see, which Clients can connect, see:
https://www.ssllabs.com/ssltest/
* For a test which Security Headers your Webserver deliver, see:
https://securityheaders.com/

```
server {
      listen 80;
      listen [::]:80;
      server_name  chat.example.net;
      rewrite ^ https://$http_host$request_uri? permanent;	# force redirect http to https
  }
  server {
      listen 443 ssl http2;
      listen   [::]:443 ssl http2;
      server_name chat.example.net;

      ssl on;
      ssl_certificate /etc/nginx/ssl/chat.example.net/chat-ssl-bundle.crt;            # path to your cacert.pem
      ssl_certificate_key /etc/nginx/ssl/chat.example.net/chat.example.net.key;	# path to your privkey.pem

      # global SSL options with Perfect Forward Secrecy (PFS) high strength ciphers
      # first. PFS ciphers are those which start with ECDHE which means (EC)DHE
      # which stands for (Elliptic Curve) Diffie-Hellman Ephemeral.
      ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
      ssl_protocols TLSv1.2 TLSv1.3;
      ssl_session_timeout 1d;
      ssl_session_cache shared:MozSSL:10m;  # about 40000 sessions
      resolver 8.8.8.8;
      ssl_stapling on;
      ssl_stapling_verify on;

      # this are optional but recommended Security Headers
      # thats the HSTS Header - it will enforce that all connections regarding this host and the subdomains will only used with encryption
      add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
      # this tells the browser that when click on links in the chat / pad, the referrer is only set when the link points to hosts site and encrypted
      add_header Referrer-Policy strict-origin;
      # this tells the browser that jitsi can't be embedded in a Frame
      add_header X-Frame-Options "DENY";
      add_header X-Content-Type-Options nosniff;
      add_header X-XSS-Protection "1; mode=block";
      add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; img-src 'self'; style-src 'self' 'unsafe-inline'; font-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'none'; block-all-mixed-content";
      # List of Browser-Features which are allowed / denied for this Site
    add_header Feature-Policy "geolocation 'none'; camera 'self'; microphone 'self'; speaker 'self'; autoplay 'none'; battery 'none'; accelerometer 'none'; autoplay 'none'; payment 'none';";


      root /srv/chat.example.net;
      index index.html;
    
      location ~ ^/(?!(http-bind|external_api\.|xmpp-websocket))([a-zA-Z0-9=_äÄöÖüÜß\?\-]+)$ {
          rewrite ^/(.*)$ / break;
      }
      # BOSH
      location /http-bind {
          proxy_pass      http://localhost:5280/http-bind;
          proxy_set_header X-Forwarded-For $remote_addr;
          proxy_set_header Host $http_host;
      }
      # xmpp websockets
      location /xmpp-websocket {
          proxy_pass http://localhost:5280;
          proxy_http_version 1.1;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "upgrade";
          proxy_set_header Host $host;
          tcp_nodelay on;
      }
 }
```