# ProArc

### Novinky ###
Poslední vydané stabilní verze:
* [Jádro 4.1.3](https://github.com/proarc/proarc/releases/tag/v4.1.3)
* [Klient 2.2.2](https://github.com/proarc/proarc-client/releases/tag/v2.2.2)


## ProArc - produkční a archivační systém ##

### Stručný popis
ProArc je systém pro produkci digitálních dokumentů a jejich archivaci. 
Využití stejného produkčního a archivačního nástroje pomůže rozšířit interoperabilitu a sdílení dat mezi jednotlivými digitalizačními projekty. ProArc umožní rychlou částečně automatizovanou produkci digitálních dokumentů zahrnující popisná, strukturální a archivační metadata i OCR/ALTO. Systém je volně dostupný pod licencí [GNU GPLv3](https://github.com/proarc/proarc/blob/master/LICENSE.txt) a skládá se z [jádra](https://github.com/proarc/proarc/) a [klientské aplikace](https://github.com/proarc/proarc-client/).  
Dokumentace aplikace je dostupná na [wiki](https://github.com/proarc/proarc/wiki). 

ProArc produkuje data kompatibilní se systémem **Kramerius** a podporuje publikované standardy Národní knihovny ČR pro digitalizaci http://www.ndk.cz/standardy-digitalizace/metadata.

Archivační část řešení je vytvářena s ohledem na standardy pro dlouhodobou archivaci. 
Systém je produkčně nasazen v **Digitalizačním centru Knihovny AV ČR**, v Moravské zemské knihovně, ve Studijní a vědecké knihovně v Hradci Králové, v Městské knihovně v Praze, Národním Muzeu a dalších institucích.

### Kontakt  
Pro zájemce a uživatele ProArcu je zřízena mailová konference, která slouží pro zasílání informací o novinkách v systému: https://groups.google.com/g/proarc-users/about

Vývojový tým je složen ze zástupců Knihovny Akademie věd ČR, Studijní a vědecké knihovny v Hradci Králové, Moravské zemské knihovny v Brně a 
Městské knihovny v Praze.  

Pro kontaktování je možné využít emailovou adresu info@proarc.cz 

Koordinátorem vývoje je Knihovna Akademie věd ČR zastoupená Ing. Martinem Lhotákem.  
Ing. Martin Lhoták,  
Knihovna AV ČR, v. v. i.,  
Národní 3, 115 22 Praha 1,  
lhotak@knav.cz  

### Financování
Financování vývoje je průběžně hrazeno zejména díky podpoře z dotačních programů Ministerstva kultury ČR NAKI a VISK.

### Zapojení
V případě, že bude mít některá organizace zájem o rozšíření ProArcu/Krameria a začlenění nové funkcionality do hlavní vývojové větve systému,  musí se specifikací zadání souhlasit vývojový tým.  

### Funkcionality systému
**ProArc je systém pro**
  * vznik a editaci záznamů kompatibilních se standardy Národní digitální knihovny a s digitální knihovnou v systému Kramerius
  * vytváření a archivaci záznamů a digitálních objektů

**Funkcionalita systému:**

  * Podporuje stavající datové modely systému Kramerius.
  * Umožňuje editaci metadat.
  * Podporuje dávkové/hromadné úpravy.
  * Umožňuje vytváření zcela nových objektů.
  * Podporuje přebírání dat z externích systémů (Aleph/RDCZ/...).
  * Fedora objekt integruje metadata a digitalni obsah
  * Generuje UUID.
  * Umožňuje vyhledávání v metadatech.
  * Umožňuje rozšíření o dalších datové modely.
  * Podporuje standardy NK ČR (plná podpora MODS, příprava podpory ADM a TECH metadat).

**Technologie**

  * open source code
  * Fedora Commons repository >> Akubra
  * Java
  * PostgreSQL

**Systémy, které navazují nebo poskytují dostupnou funkcionalitu**
  * Systém Kramerius https://github.com/ceskaexpedice/kramerius