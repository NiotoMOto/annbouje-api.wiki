#### Context
Serveurs node sous express derrière ngninx
Une api et un site front, le site front doit faire des requêtes coté client et serveur a l'api.
Coté serveur si l'appel ce fait en https il faut que l'api ai les certificats ssl.
#### Ressources 
https://medium.com/@yash.kulshrestha/using-lets-encrypt-with-express-e069c7abe625
#### BUT
Ajouter les certificats ssl au serveur api

#### Execution

##### Conf nginx 
Une conf coté ngnix pour le ssl était déja présente sur un autre domaine: 
```
server {
  server_name api.annbouje.guillemoto.io;
  listen 80;
  listen 443 ssl;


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

  location / {

    proxy_pass http://localhost:4011;
  }

  access_log      /home/logs/nginx/joel/access_annboujeApi.log;
  error_log       /home/logs/nginx/joel/error__annboujeFront.log;
}
```

##### Implementation coté node
Il faut servir un dossier static sur le domaine /.well-known/acme-challenge/

Pour cela exemple :
Créer un dossier static//.well-known/acme-challenge/ a la racine du projet.
Et rajouter le dossier en tant dossier static

```
const express = require('express');
const app = express();
app.use(express.static('static'));
app.listen(8080);
```

##### Génération des certificats
Une fois le projet déployé sur domaine en question, il faut générer les certificats.
Ce placer a la racine du projet.

```
certbot certonly --webroot -w ./static -d api.annbouje.guillemoto.io
```
La sortie de la commande indique ou sont mis les fichier pem, il faut donc adapter la conf ngninx en conséquence. 