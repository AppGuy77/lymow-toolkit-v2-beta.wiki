🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Ez a wiki és a letöltései a Lymow Toolkit v2 BÉTÁJÁHOZ tartoznak.** A stabil eszköztárnak (v1.54.x) saját oldalai vannak: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Kinek szól a béta

A v2 a **flottamód**: két vagy több fűnyíró működtetése egyként. Egy fűnyíróval is működik, de egyelőre azoknak ajánlott, akiknek **két vagy több fűnyírója** van — ők kapják az új funkciókat, és ők tudják megmondani, hogy helytáll-e. Egy fűnyíróval semmit sem veszít, ha a stabil eszköztárnál marad, amíg a v2 a stabil eszköztár nem lesz.

## Mit jelent a "béta"

- A v2 vonal kész, és a szerző saját flottáján tesztelt. Most valódi flottákra, valódi hálózatokra és valódi hibákra van szüksége.
- A béta buildek **ebben** a tárolóban jelennek meg, és az eszköztáron belülről frissülnek, mint bármelyik kiadás — de csak újabb bétákra. A stabil eszköztár sosem lát bétát, és a béta sosem látja a stabil csatornát.
- Amikor elegen elégedettek vele, a v2 lesz a stabil eszköztár, és ez a béta csatorna bezárul. Az utolsó béta megmondja, hová menjen.

## Mi változik a gépén

- A béta a jelenlegi eszköztár **fölé települ** — ugyanaz a program, ugyanaz a háttérszolgáltatás, ugyanaz az adatmappa. A bejelentkezés, a térképek, a beállítások, az ütemezések, az előzmények és a hőtérképek megmaradnak.
- **Visszalépés:** telepítse újra a stabil eszköztárat innen: https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Az adatai mindkét irányban megmaradnak.
- **Home Assistant:** a béta **külön bővítménytároló** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). A Home Assistant második bővítményként kezeli, saját adatokkal, tehát abban újra bejelentkezik, és **állítsa le a v1 bővítményt**, amíg a béta fut — mindkettő a gazdahálózatot használja a 8787-es porton. Lásd [Telepítés — Home Assistant](Install-Home-Assistant-hu).
- **Docker:** a béta image a `ghcr.io/appguy77/lymow-toolkit-v2-beta`. A béta csomag compose fájljai már erre mutatnak.
- A bétákhoz **nincs Google Drive mappa**; a letöltések csak a kiadások oldalán vannak.

## Verziószámok

A béták: `2.0.0-beta`, majd `2.1.0-beta` az új funkciókhoz és `2.0.1-beta` (és így tovább) a javításokhoz — mindig `-beta` utótaggal. Az eszköztár frissítési értesítése helyesen rendezi őket.

## Hogyan jelentsen problémát

1. Nyissa meg a **Részletes adatok → Eseménynapló** részt, és másolja ki az időpont körüli sorokat — minden parancs, amit az eszköztár küldött, minden hiba, amit a fűnyíró jelentett, és minden megerősített vagy elutasított írás ott van név szerint.
2. Jegyezze fel a fűnyírót (név), hogy mit tett (melyik oldal, melyik gomb), és mit várt.
3. Nyisson egy hibajegyet: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — vagy írjon a [Facebook-csoportba](https://www.facebook.com/share/g/1Jc7YfPStf/).

Biztonsági problémák: lásd [Hibák és biztonság jelentése](Reporting-Bugs-and-Security-hu).

## Ismert korlátok ebben a bétában

- A térkép kamerarácsa kameránként egy továbbítót futtat a számítógépén; egy nagyon nagy flotta kis gépen (egy Pi-n) nehezen bírhatja a sok egyidejű WiFi-kamerát.
- A másik helyszín fűnyírói csak akkor láthatók, ha az a helyszín (vagy a "Minden helyszín") van kiválasztva a fejlécben.
- A flottamódban létrehozott ütemezés fűnyírónként tárolódik; egy fűnyíró saját másolatának törlése azt a fűnyírót kiveszi belőle.
