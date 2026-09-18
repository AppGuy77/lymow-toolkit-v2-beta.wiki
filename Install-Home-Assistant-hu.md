🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# A Home Assistant-alkalmazás (bővítmény) telepítése

A teljes Toolkit-irányítópult Home Assistant-alkalmazásként futtatva. Remek otthon a Toolkitnek: a Home
Assistant mindig be van kapcsolva, így az ütemezés, a biztonsági védelmek és az előzmények rögzítése
éjjel-nappal működik.

> **Home Assistant OS vagy Supervised kell hozzá.** Alkalmazások (bővítmények) nem léteznek **HA Container**
> vagy **HA Core** esetén – azokon használja inkább a **[Docker](Install-Docker-hu)**-csomagot. Ugyanaz az
> alkalmazás.

> ### 📛 A „bővítmények” (Add-ons) neve mostantól „alkalmazások” (Apps)
> A Home Assistant **2026.2** (2026. február) a felületen mindenhol **Apps**-ra nevezte át az **Add-ons**
> menüpontot. A működésük nem változott – csak a feliratok. Ez az oldal az új
> neveket használja, zárójelben a régiekkel. Ha a Home Assistant régebbi a 2026.2-nél, ott, ahol alább
> **Apps** és **App Store** áll, keresse az **Add-ons** és **Add-on Store** menüpontokat.


> **🧪 v2 Béta:** adja hozzá a `https://github.com/AppGuy77/lymow-toolkit-v2-beta` béta tárolót a bővítményboltban, és
> telepítse a **Lymow Toolkit v2 Beta** bővítményt. A Home Assistant második bővítményként kezeli, saját adatokkal: jelentkezzen be újra
> benne, és **állítsa le a v1 bővítményt, amíg a béta fut** (mindkettő a gazdahálózatot használja a 8787-es porton). A visszalépéshez
> állítsa le a béta bővítményt, és indítsa el a v1-est — annak adataihoz senki sem nyúlt.

## 1. A tároló hozzáadása

1. A Home Assistantban nyissa meg a **Settings → Apps** menüt, majd válassza az **Install app** lehetőséget.
   *(2026.2 előtt: **Settings → Add-ons → Add-on Store**.)*
2. Nyissa meg a **⋮** menüt (jobb felül) → **Repositories**.
3. Illessze be ezt az URL-t, és kattintson az **Add** gombra:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Rövidítés:** [**az alkalmazásbolt megnyitása a saját Home Assistanton**](https://my.home-assistant.io/redirect/supervisor_store/)
– ez a hivatkozás magától kitalálja a példány címét, így nincs mit begépelni. Akkor is működik, ha a Home
Assistant átrendezi a dolgokat, ahogyan az a 2026.2-ben történt. Ezután folytassa a fenti 2. lépéstől.

## 2. Telepítés

Keresse meg a **Lymow Toolkit** elemet a bolt listájában – frissítse az oldalt, ha nem jelenik meg azonnal –,
és kattintson az **Install** gombra.

Az alkalmazás **készre csomagolva töltődik le a gépedre** (a v2.1.7-től már nem az eszközön épül), így az első
telepítés jó kapcsolattal egy-két percet vesz igénybe. A Home Assistant minden frissítéskor eltávolítja az előző
verzió képfájlját. Támogatott architektúrák: `amd64`, `aarch64`, `armv7`.

## 3. Indítás és megnyitás

Kattintson a **Start**, majd az **Open Web UI** gombra, és jelentkezzen be a Lymow-fiókkal.

A **„Bejelentkezés Google-fiókkal”** és a **„Bejelentkezés Apple-lel”** itt minden további beállítás nélkül működik – egy gépen futó
böngészőt nyit meg közvetlenül az irányítópulton belül (az alkalmazás ehhez tartalmazza a Chromiumot), ott jelentkezik be
a Google- vagy Apple-fiókba, és magától befejeződik. Nincs másolás/beillesztés. Apple esetén az Apple-fiók e-mail-címét
és jelszavát, valamint a 6 jegyű kódot használja. Ezután lásd:
**[Első indítás és bejelentkezés](First-Run-and-Sign-In-hu)**.

> **Gyenge teljesítményű Home Assistant-rendszeren** (régebbi Raspberry Pi, kis virtuális gép) a Google- vagy Apple-bejelentkezés
> **lassú vagy nehézkes** lehet – valódi böngészőt futtat a gépen, és a kevés memória vagy a lassú lemez
> megnehezítheti a dolgát. Egy számítógép, egy Mac vagy egy gyorsabb gép könnyedén kezeli. Ha a Google-bejelentkezés
> nem jön elő egy kis gépen, **jelentkezzen be inkább e-mail-címmel és jelszóval** – ahhoz semmi nem kell
> ebből a böngészőből.

> **Első beállítás a v1.50.0-ra frissítés után** (ez a kiadás hozta az oldalsáv-panelt): ha a
> panel vagy a fűnyíró entitásai közvetlenül a frissítés után rosszul néznek ki, nyissa meg a Toolkit **Home
> Assistant** beállítását, válassza az **Adatok törlése** lehetőséget, majd ismét a **Home Assistant beállítása** gombot – és **ha kell, ismételje meg
> néhányszor**, amíg tisztán fel nem áll. Ez egyszeri beállás az ingress-
> változás után, nem a fűnyíró hibája.

## Amit érdemes tudni

- **Két bejárat, mindkettő él.** A **v1.50.0** verziótól a Toolkit megjelenik a Home Assistant oldalsávjában
  (ingress): rákattintva a HA-n belül nyílik meg, a Home Assistant-bejelentkezéssel – nincs port, nincs második
  jelszó, és a Nabu Casa távoli elérésen keresztül is működik. Az alábbi közvetlen cím pontosan úgy működik
  tovább, mint eddig, és egy dologhoz továbbra is kell: a telefonos QR-hivatkozáshoz (a QR-kódot beolvasó
  telefon nincs a Home Assistanton belül). A régi különálló kameraentitás a v1.50.2-től megszűnt – az élő kamera
  a Toolkit-panelben él, és a frissítés a régi entitást eltávolítja.

- **8787-es port.** Az alkalmazás a Home Assistant gazdagépének saját hálózatán fut, így a helyi hálózaton
  bármi közvetlenül elérheti a `http://<home-assistant-ip>:8787` címen – ettől működik a telefonos elérés
  alapból. A port az alkalmazás **Configuration** lapján módosítható. Egy sima `http://` oldalon böngésző
  Windows PC-hez a WiFi-kamera képe ugyanezen a hálózaton, a **8788**-as porton (UDP + TCP) érkezik;
  a Home Assistant OS-en nincs mit megnyitni.
- **Hagyja elindítva.** A *Start on boot* alapból be van kapcsolva. Az ütemezett nyírások és a hibák
  automatikus helyreállítása az alkalmazásból fut, így ha le van állítva, ezek nem történnek meg.
- **Az adatok megmaradnak.** A bejelentkezés, a beállítások és a térképmentések az alkalmazás állandó
  adatmappájában élnek, és minden frissítést és újraépítést túlélnek.
- **Entitásokat is szeretne?** Ez az alkalmazás a Toolkit-irányítópult. A Toolkit *ezenkívül* közzé tudja tenni a
  fűnyírót a Home Assistantban eszközként, mintegy 70 entitással és gombbal, és irányítópultot is épít hozzá – lásd:
  **[A fűnyíró a Home Assistantban](Home-Assistant-Entities-hu)**. Ez attól függetlenül működik, hogy a Toolkit ebben az
  alkalmazásban vagy bármely más gépen fut.
  A **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** egy másik út az entitásokhoz; mindezek
  megférnek egymás mellett, az alábbi egyetlen kikötéssel.

> ### ⚠️ Lymow-fiókonként egy kapcsolat
> A Lymow-felhő **fiókonként egy kapcsolatot** enged. Ha a hivatalos telefonos alkalmazás, egy második
> Toolkit-telepítés (mondjuk egy NAS *és* ez az alkalmazás) vagy egy másik integráció egyszerre van
> bejelentkezve, felváltva lökik ki egymást. A Toolkit ezt észleli, és nyíltan jelzi a fejlécben
> („egy másik alkalmazás használja ezt a fiókot”), ahelyett hogy harcolna a
> kapcsolatért – a megoldás azonban az, hogy **egy** Toolkit fusson, és a hivatalos alkalmazást zárja be, amikor
> nem használja. Lásd: **[Hibaelhárítás](Troubleshooting-hu)**.

## Automatikus frissítések

A Home Assistant **Update** gombot mutat a bővítmény oldalán, ha új verzió jelent meg, a Toolkit pedig ⚠️ jelzést
a saját fejlécében.

Ha nem szeretne semmit megnyomni, kapcsolja be az **Auto update** lehetőséget a bővítmény oldalán. A mellette lévő
**Watchdog** újraindítja a bővítményt, ha valaha leállna – felügyelt fűnyíró mellett érdemes bekapcsolva tartani.

A bővítmények frissítése a Supervisor dolga, amely már tudja, hogyan tegye ezt biztonságosan, ezért a Toolkit itt
nem próbálja frissíteni önmagát.

## Frissítés

Amikor új Toolkit-verzió jelenik meg, a Home Assistant **Update** gombot mutat az alkalmazás oldalán. Kattintson
rá – a bejelentkezés, a beállítások és a mentések megmaradnak.

## Eltávolítás

Az alkalmazás oldala → **Uninstall**. Ez eltávolítja az alkalmazást és az adatait. Ha a tároló követését is meg
szeretné szüntetni: **⋮ → Repositories** → távolítsa el az URL-t.

## Gond van?

- **A Toolkit nem jelenik meg a boltban** → frissítse az oldalt, majd töltse újra a böngészőt. Ellenőrizze, hogy
  a tároló URL-je pontosan a fentiek szerint lett-e hozzáadva.
- **A telepítés vagy a frissítés letöltés közben megszakad** → általában lassú vagy megszakadt kapcsolat az oka.
  Próbáld újra, és a tényleges hibát az alkalmazás naplójában találod.
- **A Frissítések keresése nem mutat semmit, és a Home Assistant saját Tárhely vagy Naplók oldala nem nyílik meg**
  → valószínűleg megtelt a Home Assistant lemeze: 2 GB szabad hely alatt a Home Assistant elutasítja a bővítmények
  frissítését. Nyisd meg a Toolkitet, és nézd meg a **Speciális adatok → A Toolkit számítógépe** részt, amely az adott
  lemez szabad helyét mutatja. A v2.1.7 előtti verziók frissítésenként egy képfájlt hagytak hátra; szabadítsd fel őket
  egyszer a Home Assistant konzoljából (`login`, majd `docker image prune -a -f`), aztán indítsd újra a Home Assistantot.
- **A webes felület nem nyílik meg** → győződjön meg róla, hogy az alkalmazás **Started** állapotú, majd nézze meg
  a **Log** lapját.

Bővebben: **[Hibaelhárítás](Troubleshooting-hu)**.
