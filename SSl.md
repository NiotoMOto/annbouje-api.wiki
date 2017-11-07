#### Context
Serveurs node sous express derrière ngninx
Une api et un site front, le site front doit faire des requêtes coté client et serveur a l'api.
Coté serveur si l'appel ce fait en https il faut que l'api ai les certificats ssl.

#### BUT
Ajouter les certificats ssl au serveur api

#### Execution
Une conf coté ngnix pour le ssl était déja présente sur un autre domaine: 
```
#SSL
  ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
  ssl_prefer_server_ciphers on;
  ssl_ciphers "ECDH+AESGCM:DH+AESGCM:ECDH+AES256:DH+AES256:ECDH+AES128:DH+AES:ECDH+3DES:DH+3DES:RSA+AESGCM:RSA+AES:RSA+3DES:!aNULL:!MD5";
  ssl_ecdh_curve            secp521r1;
  ssl_session_cache         shared:SSL:10m;
  ssl_session_timeout       10m;
  ssl_stapling              on;
  ssl_stapling_verify       on;
  #ssl_dhparam               /etc/nginx/ssl/dhparam4.pem;
  ssl_dhparam               /etc/nginx/ssl/dsatemp.pem;
  ssl_certificate           /etc/letsencrypt/live/api.annbouje.guillemoto.io/fullchain.pem;
  ssl_certificate_key       /etc/letsencrypt/live/api.annbouje.guillemoto.io/privkey.pem;
  ssl_trusted_certificate   /etc/letsencrypt/live/api.annbouje.guillemoto.io/fullchain.pem;
  resolver_timeout          5s;
  add_header Strict-Transport-Security "max-age=15552000; preload";
```