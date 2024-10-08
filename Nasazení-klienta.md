# Nasazení klienta

## Instalace
1. Stáhněte zip archiv
[zde](https://github.com/proarc/proarc-client/releases/download/v1.0.9/proarc-frontend.zip)

2. Obsah archivu nahrajte do složky, na kterou máte nasměrovaný web server s doménou pro klienta.

## Konfigurace klienta
Ve složce `/assets/` vytvořte složku `shared`, kde budete mít všechny vlastní lokální soubory, zejména:
*  `/assets/shared/globals.js` - konfigurační soubor

### globals.js

V souboru u `/assets/shared/globals.js` nastavte hodnoty
* **APP_GLOBAL.proarcUrl** URL ProArcu, např. "http://proarc.inovatika.dev/api"
* **APP_GLOBAL.ga** Google Analytics Tracking Id, např. "UA-159265713-1"

Následující hodnoty nejsou povinné. Všechny mají své výchozí hodnoty.

* **APP_GLOBAL.exports** seznam dostupných exportů 
* **APP_GLOBAL.organizations** seznam dostupných organizací ([Dokumentace](https://docs.google.com/spreadsheets/d/1dTwirnEImuZ5WNGPUFtyLIIQa_T1yeqPeByFuF3SkpU/edit?usp=sharing) dostupných exportů s vazbou na modely)
* **APP_GLOBAL.models** seznam dostupných modelů (nevyplňuje, pokud chcete všechny) 
* **APP_GLOBAL.defaultModel** výchozí model
* **APP_GLOBAL.showCommentEditor** zobrazovat editor s poznámkou
* **APP_GLOBAL.pageTypes** seznam typů stránky
* **APP_GLOBAL.topPageTypes** seznam výchozích preferovaných typů stránky
* **APP_GLOBAL.languages** seznam jazyků
* **APP_GLOBAL.topLanguages** seznam výchozích preferovaných jazyků
* **APP_GLOBAL.locations** seznam míst uložení
* **APP_GLOBAL.topLocations** seznam výchozích preferovaných míst uložení
* **APP_GLOBAL.identifiers** seznam identifikátorů
* **APP_GLOBAL.topIdentifiers** seznam výchozích preferovaných identifikátorů
* **APP_GLOBAL.showWorkflow** zobrazovat záměry v navbaru
* **APP_GLOBAL.pagePositions** seznam pozice stran  

### Příklad konfigurace

```
var APP_GLOBAL = {
    proarcUrl: "http://proarc.inovatika.dev/api",   
    ga: "UA-159265713-1",
    exports:[

        'archive',
        'archive_stt',
        'kramerius',
        'ndk_psp',
        'datastream_full',
        'datastream_raw',
        'cejsh',
        'crossref',
        'kwis'
    ],
    organizations: [
        'ABA007',
        'BOA001',
        'ABA010',
        'ABA012',
        'HKA001',
        'ABE301',
        'ABG001',
        'ABD068',
        'ABD103',
        'PAG001',
        'JIG001',
        "Inovatika"
    ],
    models: [
        'model:ndkperiodical',
        'model:ndkperiodicalvolume',
        'model:ndkperiodicalissue',
        'model:ndkperiodicalsupplement',
        'model:ndkarticle',
        'model:ndkpicture',
        'model:ndkmonographtitle',
        'model:ndkmonographvolume',
        'model:ndkmonographsupplement',
        'model:ndkchapter',
        'model:ndkmap',
        'model:ndksheetmusic',
        'model:ndkpage',
        'model:page',
        'model:oldprintomnibusvolume',
        'model:oldprintmonographtitle',
        'model:oldprintvolume',
        'model:oldprintsupplement',
        'model:oldprintchapter',
        'model:oldprintgraphics',
        'model:oldprintmap',
        'model:oldprintsheetmusic',
        'model:oldprintpage',
        'model:ndkeperiodical',
        'model:ndkeperiodicalvolume',
        'model:ndkeperiodicalissue',
        'model:ndkearticle',
        'model:ndkemonographtitle',
        'model:ndkemonographvolume',
        'model:ndkechapter',
        'model:ndkphonographcylinder',
        'model:ndkmusicdocument',
        'model:ndksong',
        'model:ndktrack',
        'model:ndkaudiopage',
        'model:chronicletitle',
        'model:chroniclevolume',
        'model:chroniclesupplement',
        'model:bdmarticle'
    ],
    defaultModel: 'model:ndkmonographvolume',
    showCommentEditor: false,
    showWorkflow: true,
    topPageTypes: [
        'normalPage',
        'blank'
    ],
    topLanguages: ['cze', 'ger', 'lat'],
    languages: ['cze', 'eng', 'fre', 'heb', 'ita', 'pol', 'por', 'rus', 'gre', 'slo', 'grc', 'spa', 'mul', 'zxx'],
    topLocations: ['BOA001', 'ABA000'],
    identifiers: [ 'barcode', 'issn', 'isbn', 'ccnb', 'uuid', 'urnnbn', 'oclc', 'sysno', 'permalink', 'sici', 'id', 'localId'],
    pagePositions: [ 'left_right', 'right_left', 'left', 'right', 'singlePage']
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







