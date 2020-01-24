The original nginx example does not include a SSL example so this can be used to show nginx with a SSL configuration. 

Please note that the cipher strength may prevent elder browsers from loading the page correctly. You may add ECHDE-RSA-RC4-SHA to allow more elder browsers to load the page.

```
server {
      listen       80;
      listen   [::]:80;
      server_name  chat.example.net;
      rewrite ^ https://$http_host$request_uri? permanent;	# force redirect http to https
  }
  server {
      listen 443;
      listen   [::]:443;
      add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
      ssl on;
      ssl_certificate /etc/nginx/ssl/chat.example.net/chat-ssl-bundle.crt;            # path to your cacert.pem
      ssl_certificate_key /etc/nginx/ssl/chat.example.net/chat.example.net.key;	# path to your privkey.pem
      server_name chat.example.net;    
      # global SSL options with Perfect Forward Secrecy (PFS) high strength ciphers
      # first. PFS ciphers are those which start with ECDHE which means (EC)DHE
      # which stands for (Elliptic Curve) Diffie-Hellman Ephemeral.
      ssl_ciphers ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA;
      ssl_ecdh_curve secp521r1;
      ssl_prefer_server_ciphers on;
      ssl_protocols TLSv1.2 TLSv1.1 TLSv1;
      ssl_session_timeout 5m;  #SPDY timeout=180sec, keepalive=20sec; connection close=session expires
      ssl_session_cache shared:SSL:12m;
      resolver 8.8.8.8;
      ssl_stapling on; 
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