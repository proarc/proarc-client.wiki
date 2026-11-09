## Instalace

1. Na stránce [Releases](https://github.com/proarc/proarc-client/releases) vyberte verzi klienta, která odpovídá nasazené verzi ProArc API, a stáhněte archiv `proarc-frontend.zip`.
2. Obsah archivu nahrajte do kořenového adresáře webu, ze kterého bude klient dostupný.
3. Nastavte adresu ProArc API v souboru `assets/shared/globals.js`.
4. Nastavte webový server tak, aby předával požadavky na `/api` do ProArc API a neexistující cesty klienta směroval na `/index.html`.

Distribuční archiv je připravený pro provoz v kořenové cestě samostatné domény, například `https://proarc.example.cz/`.

## Konfigurace klienta

Ověřeno podle masteru klienta ve verzi **2.5.6** (commit `d79000ed`, 9. 11. 2026).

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

Aktuální výchozí konfigurace je v souboru [`src/assets/config.json5`](https://github.com/proarc/proarc-client/blob/master/src/assets/config.json5). Další výchozí hodnoty a způsob slučování definuje třída [`Configuration`](https://github.com/proarc/proarc-client/blob/master/src/app/shared/configuration.ts).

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
* `sessionCheckRetryCount` - počet dodatečných pokusů při chybě kontroly přihlášení, výchozí hodnota `5`; podrobnosti níže
* `showUpgradeMods38` - zobrazení funkce pro převod do MODS 3.8 v nabídce administrace, výchozí hodnota `true`; dostupnost dále závisí na úložišti Akubra a oprávnění uživatele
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
* `updateInSource` - zobrazení akce aktualizace záznamu v katalogu, výchozí hodnota `true`; dostupnost závisí také na oprávnění uživatele a modelech podporovaných API
* `exportUpdateCatalog` - nabídka aktualizace katalogu při exportu do Krameria, výchozí hodnota `true`; vyžaduje oprávnění uživatele a podporu cílové instance (`catalogUpdateAvailable`)

#### Metadata a číselníky

* `organizations` - dostupné organizace
* `pageTypes`, `topPageTypes` - typy stran a preferované typy
* `languages`, `topLanguages` - jazyky a preferované jazyky
* `topLocations` - preferovaná místa uložení
* `identifiers`, `topIdentifiers` - identifikátory a preferované identifikátory
* `pagePositions` - pozice stran
* `chronicleIdentifiers`, `oldprintIdentifiers`, `eDocumentIdentifiers`, `musicDocumentIdentifiers` - identifikátory pro jednotlivé skupiny dokumentů
* `roleCodes` - dostupné kódy rolí
* `donators` - dostupní donátoři jako objekty s kódem a jazykovými popisky; příklad níže

#### Formát donátorů

Pole `donators` nyní obsahuje objekty s vlastnostmi `code` a `label`. Původní pole řetězců, například `donators: ['norway']`, je potřeba převést:

```json5
{
  donators: [
    { code: 'norway', label: { cs: 'Norské fondy (staré logo)', en: 'Norway Grants (old logo)' } },
    { code: 'dkrvo24-28', label: { cs: 'DKRVO 2024 - 2028', en: 'DKRVO 2024 - 2028' } }
  ]
}
```

Do metadat se ukládá `code`, proto při převodu zachovejte stávající kódy. Popisek se vybírá podle jazyka rozhraní; pokud chybí, použije se postupně `cs`, `en` nebo samotný kód. Vlastní donátory lze přidat stejným způsobem. Externí pole nahradí celý výchozí seznam.

#### Aktualizace katalogu

Původní volba `updateInSourceModels` se již nepoužívá. Podporované modely klient načítá z ProArc API přes `GET /export/catalogUpdateModels`; interní hodnotu `catalogUpdateModels` proto nenastavujte v konfiguračním souboru. Pokud načtení selže, klient použije prázdný seznam a samostatná akce aktualizace katalogu nebude dostupná.

Samostatnou akci řídí `updateInSource`. Nová volba `exportUpdateCatalog` řídí nabídku aktualizace katalogu při exportech `kramerius`, `ndk_psp_upload_kramerius`, `ndk_oldprint_upload_kramerius` a `ndk_sip_upload_kramerius`. Obě volby jsou ve výchozím nastavení zapnuté, nadále ale platí kontrola oprávnění a podpory na straně API.

#### Kontrola přihlášení a Keycloak

Volba `sessionCheckRetryCount` určuje počet okamžitých opakování neúspěšného požadavku na `/isLogged` nebo odpovědi v neočekávaném formátu. Výchozí hodnota `5` znamená jeden původní pokus a nejvýše pět opakování. Hodnota `0` opakování vypne; neplatná hodnota nebo záporné číslo se nahradí hodnotou `5`. Platná odpověď `state: 'nologged'` vede k odhlášení bez opakování.

Režim přihlášení klient nově zjišťuje z ProArc API přes `GET /auth/config`. Pro Keycloak API vrací režim `keycloak`, adresu `issuer` a `clientId`; tyto údaje se nezadávají do `globals.js` ani do `config.json5`. Reverzní proxy musí zpřístupnit také tuto cestu pod nastaveným `proarcUrl`. V režimu Keycloak se kontrola `/isLogged` ani `sessionCheckRetryCount` nepoužívají a odpočet řízený volbou `showLogoutCounter` zobrazuje zbývající platnost přístupového tokenu.

#### Modely, profily a typy stran

Pokud v externí konfiguraci přepisujete následující pole, porovnejte je s výchozí konfigurací nové verze:

* `models` nově zahrnuje modely jednotek fondu `model:ndkclippingcollection`, `model:ndkclippingdirectory`, `model:ndkclippingunit`, `model:ndkclippingindex` a `model:ndkcardindex`.
* `profiles` nově zahrnuje `internalProfile.indexObjectsToSolr`, `internalProfile.indexParentsToSolr`, `internalProfile.objectDistribution`, `internalProfile.upgradeMods38` a `externalProfile.thumbnail`.
* `modelChanges` obsahuje novou skupinu převodů pro `origin: 'ndkeperiodical'`. Při vlastním seznamu převezměte potřebné definice z výchozí konfigurace.

Nabídka typů stran se omezuje také podle nadřazeného modelu. U čísla a přílohy NDK periodika (`model:ndkperiodicalissue`, `model:ndkperiodicalsupplement`) se nenabízejí typy `appendix`, `frontispiece`, `impressum`, `edge` a `imprimatur`, ani když jsou uvedené v `pageTypes`.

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
