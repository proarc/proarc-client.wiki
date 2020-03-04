# Nasazení klienta

## Instalace
1. Stáhněte zip archiv
[zde](https://github.com/proarc/proarc-client/releases/download/v0.1.0-beta/proarc-frontend.zip)

2. Obsah archivu nahrajte do složky, na kterou máte nasměrovaný web server s doménou pro klienta.

## Konfigurace klienta
Ve složce `/assets/` vytvořte složku `shared`, kde budete mít všechny vlastní lokální soubory, zejména:
*  `/assets/shared/globals.js` - konfigurační soubor

### globals.js

V souboru u `/assets/shared/globals.js` nastavte proměnné
1. **APP_GLOBAL.proarc_backend_url** URL ProArcu, např. "http://krameriustest.inovatika.cz/proarc-silvarium"
2. **APP_GLOBAL.ga** Google Analytics Tracking Id, např. "UA-159265713-1"

### Příklad konfigurace

```
var APP_GLOBAL = {
  proarc_backend_url: "http://krameriustest.inovatika.cz/proarc-silvarium",
  ga: "UA-159265713-1"
}
```


## Konfigurace web serveru
Je potřeba přesměrovat všechny requesty na neexistující stránky na stránku /index.html (aplikace se ve skutečnosti skládá pouze z této jediné stránky).

### Apache
V adresáři s aplikací vytvořit soubor .htaccess s následujícím obsahem

```
RewriteEngine On

# If the request is a file, folder or symlink that exists, serve it up
RewriteCond %{REQUEST_FILENAME} -s [OR]
RewriteCond %{REQUEST_FILENAME} -l [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^(.+)$ - [S=1]

# otherwise, serve your index.html app
RewriteRule ^(.+)$ /index.html
```

### Nginx
V /etc/nginx/sites-enabled/default
Přidat do definice serveru:

```
location / {
  try_files $uri $uri/ /index.html;
}
```

Např.
```
server {
  listen 80 default_server;
  listen [::]:80 default_server;
  root /home/kramerius/client;
  index index.html;
  server_name kramerius.example.com;
  location / {
    try_files $uri $uri/ /index.html;
  }
}
```







