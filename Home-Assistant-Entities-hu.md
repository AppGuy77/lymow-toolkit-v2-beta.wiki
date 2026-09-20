🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# A fűnyíró a Home Assistantban

Két különböző dolog viseli itt a „Home Assistant” nevet, és érdemes tudni, melyikre van szüksége:

| | Mi ez |
|---|---|
| **[Az alkalmazás (add-on)](Install-Home-Assistant-hu)** | A teljes Toolkit-irányítópult, a Home Assistant gépén futtatva. |
| **Ez az oldal** | Közzéteszi a fűnyírót **a** Home Assistantban egy eszközként, entitásokkal, amelyekre automatizálni lehet. |

Együtt működnek, de bármelyik önmagában is használható. Ez az oldal a másodikról szól.

---

## Mit kap

Egy eszközt körülbelül **70 entitással**: akkumulátor, állapot és hibák, RTK-fix, pontosság, műholdak és a korrekció kora, WiFi vagy 4G jelerősséggel, vágásmagasság, kés- és haladási sebesség, munkamenet-terület, idő és haladás, élettartam-összesítők, térképleltár, firmware- és sorozatszámok.

Az **RTK fix** a Toolkit ítélete, nem a nyers jelző: a fűnyíró helymeghatározási jelzője, az RTK-vevő saját friss mérésével feljebb emelve, amikor az Fixet vagy Floatot jelent — ugyanaz az érték, amelyet a pontosságőr vizsgál (v2.2.2). A nyers jelző továbbra is elérhető **Position quality** néven.

A két leghasznosabb a **Current zone** (aktuális zóna) és a **Current channel** (aktuális átjáró). Egyiket sem jelenti a fűnyíró – a Toolkit a pozíciójából és a térképéből számítja ki. Ahol a zónák átfedik egymást, a Current zone az éppen nyírt zóna – az, amelyet a futó fűnyírás kiválasztott és még nem fejezett be –, nem pedig bármelyik sokszög, amelyben a fűnyíró éppen áll. Amikor az **In dock channel** bekapcsol, az tiszta garázsajtó-indító, sokkal jobb, mint pusztán az állapotból következtetni.

A **vezérlés** bekapcsolása (alapból ki van kapcsolva) hozzáadja a következőket: Dokkolás, Dokkolás és feladat megszakítása, Feladat megszakítása, Hiba törlése, Önellenőrzés, egy WiFi/4G-kapcsoló, egy Világítás-kapcsoló, egy Vágásmagasság-vezérlő és a vezetőgombok. **A gyári visszaállítás soha nem érhető el.**

> A v1.50.2-től nincs külön kamera-entitás vagy Kamera kapcsoló – az élő kamera az
> irányítópult távirányító-kártyáján él (maga a Toolkit Távirányító lapja, alább beágyazva). Ha megvolt a régi
> kamera-entitás, a frissítés eltávolítja Ön helyett.

---

## MQTT-brókerre van szükség

A Home Assistant az ilyen eszközökkel MQTT-n keresztül kommunikál, ezért szükség van egy brókerre. A szokásos választás a **Mosquitto broker** alkalmazás, amelyet a Home Assistant áruházából lehet telepíteni, ugyanúgy, mint bármely más alkalmazást. Jegyezze fel a hozzá megadott felhasználónevet és jelszót.

---

## Beállítás

**Beállítások → Home Assistant** a Toolkitben.

1. Kapcsolja be a **Közzététel a Home Assistantban** lehetőséget.
2. Töltse ki a bróker címét, portját, felhasználónevét és jelszavát.
3. Igény szerint jelölje be **A Home Assistant vezérelheti a fűnyírót** opciót. Hagyja kikapcsolva, ha csak leolvasásokat szeretne – kikapcsolva a gombok és kapcsolók egyáltalán nem kerülnek közzétételre.
4. Nyomja meg a **Mentés** gombot.

Már ennyitől megkapja az eszközt és entitásait: a Home Assistant magától felismeri őket, és nem kell YAML-t írni.

### Bízza a többit a Toolkitre

Ugyanennek a panelnek a tetején van a **Home Assistant beállítása**. Illesszen be egy hozzáférési tokent, nyomja meg a gombot, és a Toolkit:

- **telepíti és elindítja a Mosquitto brókert**, és létrehozza a bejelentkezését – a fenti „MQTT-brókerre van szükség” lépésre egyáltalán nincs szüksége
- hozzáadja az **MQTT-integrációt** a Home Assistanthoz
- a fűnyírót egy **Lawn** terület alá sorolja
- **irányítópultot** épít a fűnyírónak

**Először ellenőrzi, mi van már meg**, és felsorolja, majd csak a hiányzót teszi meg – így egy működő telepítésen újra megnyomva másodpercek alatt lefut. Minden lépés mutatja a **hátralévő időt**, és a munka magán a Toolkiten fut: elhagyhatja az oldalt, válthat lapot vagy újratölthet, és tovább dolgozik. Raspberry Pi-n az első futás néhány percig tart, aminek szinte az egésze a bróker telepítése.

**Token beszerzése:** a Home Assistantban kattintson a felhasználónevére az oldalsáv alján, nyissa meg a **Security** lapot, görgessen a **Long-lived access tokens** részhez, és kattintson a **Create Token** gombra. Másolja ki, és illessze be a Toolkitbe. Csak az Ön gépén tárolódik.

**A cím** üresen hagyható – ekkor a `homeassistant.local` címet használja a `8123`-as porton. Írjon be helyette egy IP-címet, ha ez a név nem oldódik fel a hálózatán. Nem kell kiderítenie, hogy HTTPS-t használ-e – a Toolkit mindkettőt kipróbálja, és azt tartja meg, amelyik válaszol.

Nyomja meg a gombot újra, amikor csak szeretné. A Toolkit **frissíti** azt, ami már megvan, ahelyett, hogy másolatokat készítene, így egy frissítés után is biztonságos újrafuttatni – és ha több fűnyírója van, mindegyik saját, a fűnyíróról elnevezett irányítópultot kap.

---

## Az épített irányítópult

Érzékelők, vezérlők, és – legfelül – maga a Toolkit **Távirányító lapja**: az élő kamera a rajta lévő joystickkal, a vezetés közben fontos telemetria, a világítás, valamint ugyanaz a vágásmagasság- és késvezérlés, amit a Toolkitben kap. A Dokkolás és a Megszakítás vezetés közben is működik, a **Stop** pedig kilép a távirányításból, ahelyett hogy abban hagyná a fűnyírót.

> ### ⚠️ A kések és a kamera
> A Toolkithez hasonlóan a távoli vezetés csak addig van feloldva, amíg az élő kamera képe érkezik,
> és a kések maguktól leállnak, ha az megáll. Lásd:
> **[Biztonság és felelősségkizárás](Safety-and-Disclaimer-hu)**.

### Ha a Home Assistantot HTTPS-en éri el

Egy böngésző nem jelenít meg `http` oldalt egy `https` oldalon belül – ezt nem lehet megkerülni, és nincs olyan beállítás, amely megváltoztatná. Ezért amikor a Home Assistant `https`-en van közzétéve (DDNS-név, fordított proxy, Nabu Casa), a távirányító-kártya az **otthonon kívüli hivatkozást** használja, amely `https`. Ezt a Toolkit magától kideríti, mert megkérdezi a Home Assistanttól, hogyan érhető el.

Ha a **Távoli elérés** ki van kapcsolva, nincs használható `https`-cím, ezért a kártya kimarad, és a beállítási jelentés megmondja, miért. Minden más – érzékelők, gombok, vágásmagasság – tovább működik. Kapcsolja vissza a Távoli elérést, és a kártya magától visszatér.

---

## Telefonos értesítések

Ha a **Közzététel a Home Assistantban** be van kapcsolva, a Toolkit a fűnyíró minden mozdulatát push-értesítésként küldi a telefon Home Assistant alkalmazásába: fűnyírás elkezdve, a fűnyíráshoz kiválasztott zónát ért el és elkezdte nyírni (az útközben csak átszelt zónákról nincs értesítés), zóna kész, haladási mérföldkövek, fűnyírás kész az összesítésekkel, visszatér a dokkolóhoz, visszaért a dokkolóra, teljesen feltöltve, szüneteltetve, hibák a hiba nevével, elakadt, felemelve, offline — plusz azt, amit a Toolkit maga tett (ütemezett indítás, automatikus folytatás, RTK- vagy kapcsolatőri szünet, dokkolás alacsony akkunál, biztonsági leállítás). Minden üzenet megnevezi a fűnyírót, így egy flottánál ez olvasható: „Johnny 5: visszaért a dokkolóra, tölt (62%)”.

A Home Assistanton keresztül mennek ki minden olyan telefonra, amelyen van Home Assistant Companion alkalmazás (a kiegészítőben nem kell hozzáférési token). A **Beállítások → Home Assistant → Telefonos értesítések** alatt kiválaszthatja a telefonokat, be- vagy kikapcsolhatja a négy eseménycsoportot, beállíthatja a haladási mérföldköveket és a teljes feltöltés szintjét, és a **Tesztértesítés küldése** gombbal pontosan láthatja, mit válaszolt a Home Assistant.

**Minden értesítésnek saját kapcsolója van** (v2.2.0). Az **Értesítések kiválasztása…** megnyitja annak az 66 üzenetnek a teljes listáját, amelyet a Toolkit kiküldhet — üzenetenként egy sor, nem csak a négy csoport —, mindegyik be/ki kapcsolóval, a pontos szöveggel, amelyet a telefon mutatni fog, és egy **Teszt** gombbal, amely azt az egy üzenetet azonnal elküldi a telefonjaira. Csoportonként Mind be / Mind ki, Alapértelmezés és keresőmező; a gomb melletti számláló mutatja, hány van bekapcsolva. Egyetlen lista az egész fiókra, a Toolkiten elmentve, így minden böngésző ugyanazt látja. Egy üzenet csak akkor megy ki, ha a Push-értesítések be van kapcsolva, a csoportja be van kapcsolva és a saját kapcsolója is be van kapcsolva; az eseményentitás továbbra is kiváltódik minden eseménynél. Az üzenetek, a műveletgombjaik és a példaszövegek a Beállításokban megadott nyelven érkeznek. A **Szünet, Folytatás, Dokkolás, Feladat megszakítása és Hiba törlése** gombok az értesítésen ülnek, és ugyanazon a parancsúton mennek, mint a műszerfal gombjai, így szükségük van erre: **A Home Assistant vezérelheti a fűnyírót**. Minden esemény fűnyírónként egy Home Assistant **eseményentitást** is kivált a saját automatizálásaihoz és hangszórós bejelentéseihez.

A fűnyíró saját üzenetei is kimennek — eső érzékelve, rendellenes töltés, geokerítés-zár, új firmware, saját ütemezett indítás, hiba miatt dokkolt — mindegyik külön sorral a listában, abban a csoportban, ahová tartozik.

Az értesítések nem függenek az eseménynaplótól: akkor is kimennek, ha az „Események naplózása” ki van kapcsolva.

---

## Újrakezdés – Adatok törlése

A beállítás mellett van az **Adatok törlése**. Eltávolít mindent, amit a Toolkit a Home Assistantba tett – az MQTT-integrációt, ennek a fűnyírónak az irányítópultját (és a régi kamera-entitását, ha még megvan), a Lawn területet, az általa létrehozott bejelentkezést és a Mosquitto add-ont –, majd törli a gépén mentett bróker-beállításokat, címet és tokent. Előbb rákérdez, és pontosan felsorolja, mit fog eltávolítani.

A fűnyírót, a térképeit és az előzményeit soha nem érinti, és a Home Assistantban semmi mást nem érint. Ha az irányítópultot is el szeretné távolítani, csatlakoztassa a fűnyírót a használat előtt – ezek egy adott fűnyíróról vannak elnevezve, ezért csak akkor találhatók meg, ha egy fűnyíró csatlakozik.

## Baj van?

**„Home Assistant already has an MQTT integration…”** – a Home Assistant csak egy MQTT-integrációt enged, és a fűnyíró egyik entitása sem érkezett a meglévőn keresztül, tehát az egy másik brókerre mutat. Távolítsa el a **Settings → Devices & Services → MQTT** alatt, majd nyomja meg újra a beállítást. Ha csak most kapcsolta be az adatfolyamot, előbb várjon néhány másodpercet, és próbálja újra.

**Semmi nem jelenik meg a Home Assistantban** – ellenőrizze, hogy a **Közzététel a Home Assistantban** be van-e kapcsolva, és a panel csatlakozottnak mutatja-e magát. A bróker címe, felhasználóneve és jelszava a szokásos ludasok.

**Hiányoznak a gombok és a kapcsolók** – **A Home Assistant vezérelheti a fűnyírót** ki van kapcsolva. Kikapcsolva egyáltalán nem kerülnek közzétételre, így nincs mit megtalálni a Home Assistantban.

**„Home Assistant rejected the token”** – a tokeneket vissza lehet vonni, és egyes visszaállításokat nem élnek túl. Hozzon létre egy újat, és illessze be ismét.

**„Not connected. Check the address, port, username and password.”** – általában a bróker bejelentkezését törölték a Home Assistantban. Nyomja meg újra a **Home Assistant beállítása** gombot: észreveszi, hogy a bejelentkezés már nem működik, létrehoz egy újat, és újracsatlakozik. A saját brókerét soha nem érinti.

Bővebben a **[Hibaelhárítás](Troubleshooting-hu)** oldalon.
