# Nasazení klienta

## Instalace

1. Na stránce [Releases](https://github.com/proarc/proarc-client/releases) vyberte verzi klienta, která odpovídá nasazené verzi ProArc API, a stáhněte archiv `proarc-frontend.zip`.
2. Obsah archivu nahrajte do kořenového adresáře webu, ze kterého bude klient dostupný.
3. Nastavte adresu ProArc API v souboru `assets/shared/globals.js`.
4. Nastavte webový server tak, aby předával požadavky na `/api` do ProArc API a neexistující cesty klienta směroval na `/index.html`.

Distribuční archiv je připravený pro provoz v kořenové cestě samostatné domény, například `https://proarc.example.cz/`.

## Konfigurace klienta

Konfigurace se načítá ve třech vrstvách:

1. `assets/shared/globals.js` určí adresu ProArc API.
2. `assets/config.json5` obsahuje výchozí konfiguraci dodanou s klientem.
3. Volitelný externí soubor načtený přes ProArc API přepíše výchozí konfiguraci.

Pro místní úpravy je doporučená třetí možnost. Externí konfigurační soubor leží mimo instalaci klienta, takže se při aktualizaci distribučního archivu nepřepíše. Soubor `assets/config.json5` lze upravit přímo, při další instalaci klienta je ale nutné tyto změny přenést ručně.

### Adresa ProArc API

V souboru `assets/shared/globals.js` nastavte `APP_GLOBAL.proarcUrl`:

```js
var APP_GLOBAL = {
    proarcUrl: "/api"
}
```

Relativní adresa `/api` je doporučená, pokud klient i API zpřístupňuje stejný webový server. Server musí tuto cestu předávat do kontextu, ve kterém běží ProArc API, obvykle `/proarc`.

Použít lze také absolutní adresu:

```js
var APP_GLOBAL = {
    proarcUrl: "https://proarc-api.example.cz/proarc"
}
```

Při provozu klienta a API na různých doménách je nutné správně nastavit CORS, cookies a HTTPS. Varianta s relativní adresou a reverzní proxy je proto obvykle jednodušší.

### Externí konfigurace

V konfiguraci ProArc API `proarc.cfg` nastavte cestu k lokálnímu souboru s konfigurací klienta:

```properties
proarc.client.path.config=/cesta/ke/config.json5
```

Cesta se vyhodnocuje na serveru, kde běží ProArc API. Proces ProArc API musí mít právo soubor číst. Název souboru není předepsaný, jeho obsah ale musí být platný [JSON5](https://json5.org/).

Klient při inicializaci načte soubor přes ProArc API a jeho hodnotami přepíše výchozí nastavení z `assets/config.json5`. Externí soubor proto může obsahovat pouze hodnoty, které se mají lokálně změnit:

```json5
{
  primaryColor: "#456aa5",
  accentColor: "#aa0000",

  organizations: [
    "ABA007"
  ],

  defaultModel: "model:ndkmonographvolume",
  showWorkflow: true,
  showLogoutCounter: true,
  showFooter: true
}
```

Konfigurace se slučuje pouze podle vlastností na první úrovni. Hodnota uvedená v externím souboru nahradí celou původní hodnotu. Například pole `models`, `exports` nebo `profiles` se nepřidává k výchozímu poli, ale nahradí ho celé.

Aktuální výchozí hodnoty a úplný seznam používaných voleb jsou v souboru [`src/assets/config.json5`](https://github.com/proarc/proarc-client/blob/master/src/assets/config.json5) ve zdrojovém kódu klienta.

### Nejčastější volby

#### Vzhled

* `primaryColor`, `accentColor`, `warnColor` - základní barvy klienta
* `darkTheme` - zapnutí tmavého motivu
* `cssVars` - lokální přepsání CSS proměnných
* `navbarColor` - barva navigačního panelu

#### Dostupné funkce

* `showCommentEditor` - zobrazení editoru poznámky
* `showWorkflow` - zobrazení workflow v navigaci
* `showLogoutCounter` - zobrazení zbývajícího času přihlášení
* `showFooter` - zobrazení patičky
* `showPageIndex` - zobrazení indexu strany
* `showPageIdentifiers` - zobrazení identifikátorů strany
* `searchExpandTree` - výchozí rozbalení stromu ve vyhledávání
* `showSearchProcessor` - zobrazení zpracovatele ve vyhledávání

#### Modely, exporty a procesy

* `models` - dostupné modely
* `defaultModel` - výchozí model
* `exports` - dostupné typy exportu
* `profiles` - dostupné procesní profily
* `allowedCopyModels` - modely, které lze kopírovat
* `expandedModels` - modely, které se mají ve stromu automaticky rozbalovat
* `modelChanges` - povolené převody mezi modely a jejich API operace

#### Metadata a číselníky

* `organizations` - dostupné organizace
* `pageTypes`, `topPageTypes` - typy stran a preferované typy
* `languages`, `topLanguages` - jazyky a preferované jazyky
* `topLocations` - preferovaná místa uložení
* `identifiers`, `topIdentifiers` - identifikátory a preferované identifikátory
* `pagePositions` - pozice stran
* `chronicleIdentifiers`, `oldprintIdentifiers`, `eDocumentIdentifiers`, `musicDocumentIdentifiers` - identifikátory pro jednotlivé skupiny dokumentů
* `roleCodes` - dostupné kódy rolí
* `donators` - dostupné hodnoty donátora

## Konfigurace webového serveru

Klient používá směrování na straně prohlížeče. Webový server proto musí všechny požadavky na neexistující soubory vracet jako `/index.html`. Při doporučeném nastavení `proarcUrl: "/api"` musí zároveň předávat cestu `/api` do ProArc API.

### Apache HTTP Server

Příklad virtuálního serveru:

```apache
<VirtualHost *:443>
    ServerName proarc.example.cz
    DocumentRoot "/var/www/proarc-client"

    ProxyPass        /api http://127.0.0.1:8080/proarc
    ProxyPassReverse /api http://127.0.0.1:8080/proarc
    ProxyPassReverseCookiePath /proarc /api

    <Directory "/var/www/proarc-client">
        AllowOverride All
        Require all granted
    </Directory>

    SSLEngine on
    SSLCertificateFile /cesta/k/fullchain.pem
    SSLCertificateKeyFile /cesta/k/privkey.pem
</VirtualHost>
```

Je nutné mít zapnuté moduly `proxy`, `proxy_http`, `rewrite` a pro HTTPS také `ssl`.

V kořenovém adresáři klienta vytvořte `.htaccess`:

```apache
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]

RewriteRule ^ index.html [L]
```

### Nginx

```nginx
server {
    listen 443 ssl;
    server_name proarc.example.cz;

    root /var/www/proarc-client;
    index index.html;

    location /api/ {
        proxy_pass http://127.0.0.1:8080/proarc/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cookie_path /proarc /api;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }

    ssl_certificate /cesta/k/fullchain.pem;
    ssl_certificate_key /cesta/k/privkey.pem;
}
```

Adresu `127.0.0.1:8080` v příkladech nahraďte skutečnou adresou ProArc API. Pokud API běží v kontejneru, použijte název služby a její interní port, například `http://proarc:8080/proarc`.
