🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# GYIK

## Az alapok

**Mi ez?**
Ingyenes kiegészítő irányítópult a Lymow One-hoz. A saját számítógépen fut; a Lymow-fiókkal jelentkezik be,
és a valódi fűnyírót vezérli – ráadásul ütemezőt, nyírási előzménynaptárat, frissességi térképet, RTK- és
rádiókapcsolati hőtérképeket, valamint automatikus biztonsági védelmeket ad hozzá.

**A Lymow készítette?**
Nem. Független közösségi projekt – **a Lymow-hoz nem kötődik, a Lymow nem támogatja és nem hagyta jóvá**.
Ne kérdezze róla a Lymow ügyfélszolgálatát.

**Kerül valamibe?**
Nem. Ingyenes és nyílt forráskódú (GNU AGPL v3).

**Kiváltja a hivatalos alkalmazást?**
Nem – kiegészíti. A térképezés (zónák rajzolása, felosztása, egyesítése) továbbra is a hivatalos alkalmazásban
történik. Minden más általában kényelmesebb itt.

**Elveszíthetem miatta a garanciát?**
Ugyanúgy kommunikál a fűnyíróval, mint a hivatalos alkalmazás, a saját fiókjával. A garanciális feltételek és
a helyi jogszabályok betartásáért azonban Ön felel. Lásd:
**[Biztonság és felelősségkizárás](Safety-and-Disclaimer-hu)**.

---

### Használhatom a Toolkitet a saját nyelvemen?

Igen. A Beállítások → **Nyelv** 17 nyelvet kínál, és a bejelentkezési képernyőn ugyanez a választó megtalálható.
A választás a szerveren mentődik, így minden eszköz, amely megnyitja a Toolkitet, követi. A saját nyelven létező
wikioldalakra a 📚 gomb az adott nyelven hivatkozik; a még le nem fordított oldalak angolul nyílnak meg.
Lásd: [Beállítások](Settings-Tab#-language-).

## Futtatás

**Bekapcsolva kell maradnia a számítógépnek?**
**Igen, minden automatikus dologhoz.** Az ütemezés, a biztonsági védelmek, a hőtérképek és az előzmények
rögzítése mind a számítógépről fut. A **böngészőlapnak nem kell nyitva lennie** – a programnak viszont futnia
kell.

**Melyik a legjobb gép a futtatásához?**
Valami mindig bekapcsolt és csendes: Raspberry Pi, NAS vagy Home Assistant. Egy asztali PC is megfelel, ha nem
altatja el.

**Ugyanazon a hálózaton kell lennie, mint a fűnyíró?**
**Nem** – minden a felhőn keresztül fut. Az **egyetlen** kivétel az ingyenes WiFi-kamera útvonala. Máshová
telepítve a kamera mindig **4G/mobiladatot** használ. Lásd: **[Távirányító lap](Remote-Tab-hu)**.

**Futtathatom egyszerre két számítógépen?**
Nem igazán – a Lymow-felhő **fiókonként egy kapcsolatot** enged, így két példány (vagy egy példány plusz a
hivatalos alkalmazás) felváltva löki ki egymást. Válasszon egyet.

**Működik több fűnyíróval?**
Igen. Válassza ki a fűnyírót a fejlécben. Minden fűnyíró térképe szigorúan el van különítve, így egy parancs
sosem érheti a rosszat.

**Mely régiók támogatottak?**
USA, Európa, Sydney és Hongkong – azt válassza, amelyikhez a Lymow-fiók tartozik.

---

## Biztonság és vezérlés

**Nyírhat, amíg nem vagyok otthon?**
Igen – erre való az ütemezés. De kérjük, olvassa el a
**[Biztonság és felelősségkizárás](Safety-and-Disclaimer-hu)** oldalt: egy felügyelet nélkül, forgó késekkel
futó robot az Ön döntése és az Ön felelőssége.

**Mi történik, ha nyírás közben megszakad az internet?**
A fűnyíró tovább nyír – önálló. Ami leáll, az a Toolkit *felügyelete*: a védelmek nem tudják szüneteltetni,
és Ön nem látja. Amikor a kapcsolat visszatér, a Toolkit újracsatlakozik, és felveszi az előzményeket.

**Forognak a kések, ha távirányítás közben kiesik a kamera?**
Nem. A kézi késforgatás a Távirányító lapon csak **addig engedélyezett, amíg élő kamerakép érkezik**, és ezt
maga a Toolkit kényszeríti ki. Ha megszakad a videó, a kések leállnak. A normál önálló nyírást ez nem érinti.

**Le tudja állítani a fűnyírót, ha romlik a GPS?**
Igen – ez az **RTK pontosságvédelem**, külön **kapcsolatvédelemmel** arra az esetre, ha a bázisállomás
rádiókapcsolata kiesik. Lásd: **[Biztonsági védelmek](Safety-Guards-and-Auto-Recovery-hu)**.

---

## Funkciók

**Miért Eco/Normál/Erős/Turbo a késsebesség, és nem fordulatszám?**
Mert a fűnyíró valójában ezt fogadja el – négy szintet. A korábbi verziók fordulatszámot kínáltak, amelyet a
fűnyíró a maximumra korlátozott, vagyis a kés **folyton Turbo fokozaton** járt. A nevek megjelenítése őszinte.
A *mért* fordulatszám a **[Részletes adatok](Advanced-Data-Tab-hu)** diagnosztikájában található.

**Miért nem módosíthatom a nyírási sebességet nyírás közben?**
Nincs rá felhőparancs – a hivatalos alkalmazásban ez a vezérlő csak Bluetoothon működik. A nyírási sebesség a
nyírás **kezdetén** lép érvénybe. A Toolkit nem mutat olyan csúszkát, amely nem csinálna semmit.

**Miért „pontosság” (precision) áll, és nem „helyesség” (accuracy)?**
Mert ez két különböző dolog, és a fűnyíró által jelentett szám az első. A **pontosság** azt jelenti, milyen
szorosan tudja a fűnyíró a saját meggyőződése szerint a pozícióját – ez a ±0,02 m érték. A **helyesség** az,
hogy ez a pozíció ténylegesen milyen közel van ahhoz, ahol a gép valójában áll. Lehet valami rendkívül pontos
és teljesen rossz: egy magabiztos fix, amely egy méterrel arrébb van, pontos és helytelen. A Toolkit csak a
fűnyíró saját pontosságbecslését látja, ezért így is nevezi.

**Beállíthatom a védelmeket eltérően a kert különböző részein?**
Igen – mindkettőt, zónánként és átjárónként. A pontossági határ lehet lazább a nyílt részen és szigorúbb egy
út mellett; a kapcsolatvédelemnek megmondható, hogy hagyja figyelmen kívül a gyenge kapcsolatot, vagy egyáltalán
ne szüneteltessen egy igazolt LoRa-holttérben, ahol a fűnyíró a kamerájával jól tájékozódik. Ahol a zónák
átfedik egymást, a legszigorúbb beállítás nyer. Lásd: **[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**.

**A dokkolóm egy garázsban van, és a fűnyíró nem indul el. Mit állítsak be?**
Emelje meg a **Kihagyás a dokkoló közelében** értékét — a pontosságvédelemhez és a kapcsolatvédelemhez is elérhető,
legfeljebb 15 m. Ezen a sugáron belül a védelmek csendben maradnak, és ez így helyes: a Lymow saját dokkolása és
indulása a kamerát használja, nem a műholdas fixet.

**Csak megnéztem egy beállítási ablakot, és most megváltoztak a beállításaim.**
Használja a **Mégse** gombot a Kész helyett – minden beállítási ablakban van, és mindent pontosan úgy állít
vissza, ahogy találta, a térképszíneket és a rétegkapcsolókat is beleértve. (Ezek az ablakok élőben alkalmazzák a
módosításokat, hogy a térkép-előnézet húzás közben frissüljön, ezért létezik a Mégse.)

**Miért marad piros egy zóna a Frissességben, pedig lenyírtam?**
A Frissesség csak azokat a zónákat írja jóvá, amelyekről egy **befejezett** nyírás ténylegesen jelentette, hogy
lenyírta. Sosem találgat. Egy megszakított nyírás nem számít.

**Miért van a műholdkép eltolódva a zónáimhoz képest?**
A műholdképek általában kb. egy méterrel el vannak csúszva. A **🔓 Rögzítés / műholdkép igazítása** gombbal húzza a
*képet* a helyére — **a zónák sosem mozdulnak**. Az igazítás helyszínenként egyetlen beállítás, amelyet az ottani
összes fűnyíró, minden böngésző és a kamera minitérképei közösen használnak.

**Nyírhatok két különböző térkép zónáit egy menetben?**
Igen – **Több térkép használata**. A két térképnek ugyanazt a töltőállomást és RTK-bázist kell használnia. A
hivatalos alkalmazás erre egyáltalán nem képes.

**Átnevezhetek egy zónát Bluetooth nélkül?**
Igen, a felhőn keresztül, és a Toolkit visszaolvassa a térképet, hogy megerősítse az alkalmazását. Az
átnevezés a hivatalos alkalmazásban is megjelenik.

**Támogatja a csak szegély vagy csak belső rész nyírását?**
A nyírási sorrend lehetőségei: **Először a belső rész**, **Először a szegély** és **Csak a belső rész**. Lásd:
**[Nyírási beállítások](Cutting-Settings-Explained-hu)**.

**Exportálhatom az adataimat?**
Igen – az RTK-naplók CSV/TXT formátumba exportálhatók, az Eseménynaplónak van **📋 Másolás** gombja, a
térképmentések pedig asztali böngészőből `.zip` formában letölthetők.

---

### Miért vált a WiFi-kamerám mindig 4G-re?

Szinte mindig a **router multicast-beállításai** miatt. A WiFi-kép közvetlenül a telefonról/PC-ről megy a
fűnyíróhoz, és a kettő multicasttal találja meg egymást – ha tehát a router ezt blokkolja, sosem találkoznak,
és a kamera 4G-re esik vissza (amely ehelyett a felhőn keresztül megy).

Kapcsolja BE **mindkettőt**: a **multicast routing** (általában LAN → IPTV) és az **IGMP Snooping**
(általában Wireless → Professional) beállítást. Az IGMP Snooping kikapcsolása elrontja a WiFi-kamerát.

Arról ismerhető fel, hogy ez az ok, hogy a **hivatalos Lymow-alkalmazás WiFi-kamerája is hibázik** – ugyanezt
igényli. Részletek és egy ismert, működő példa: **[Hibaelhárítás](Troubleshooting-hu)**.

A v2.1.8-tól a Toolkit először a saját reléjét próbálja („WiFi a Toolkiten keresztül”: a Toolkit lekéri a kamerát
az otthoni hálózaton, és továbbadja Önnek), így a multicastot blokkoló router mellett is általában van WiFi-kép –
a 4G már csak a végső megoldás.

## Adatvédelem és biztonság

**Hová kerülnek a bejelentkezési adataim?**
A Lymow-felhőbe, ugyanúgy, mint a hivatalos alkalmazásnál. A **saját** gépen tárolódnak. Senki más nem kapja
meg őket.

**Elküldi valahová az adataimat?**
Nincs harmadik féltől származó analitika, nincs telemetria a projekt felé. A térkép, az előzmények és a
beállítások a Toolkit adatmappájában maradnak a számítógépen.

**Biztonságos a távoli hivatkozás?**
Az irányítópultot elérhetővé teszi az internetről, az irányítópult-jelszóval védve. Használjon erős, egyedi
jelszót, vagy maradjon a LAN/VPN-elérésnél. Ki van kapcsolva, amíg be nem kapcsolja. Lásd:
**[Távoli elérés](Remote-Access-and-Phone-hu)**.

**Miért jelöli meg a Windows Defender az .exe fájlt?**
Aláíratlan telepítő téves riasztása. Használja az **`.msi`**-t. Részletek:
**[Telepítés Windowsra](Install-Windows-hu)**.

---

## Frissítések és támogatás

**Hogyan frissítek?**
Töltse le újra a [legújabb kiadást](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest),
és telepítse a meglévőre. Az adatok megmaradnak. Lásd: **[Frissítés](Updating-hu)**.

**Honnan tudom, mi változott?**
**[Kiadási előzmények](Release-History)** – közérthetően megírva.

**Hol kapok segítséget?**
Kérdésekhez a [Facebook-csoport](https://www.facebook.com/share/g/1Jc7YfPStf/), hibákhoz az
[issue-k](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose), biztonsági problémákhoz pedig
egy [privát bejelentés](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new).
Lásd: **[Hibák bejelentése](Reporting-Bugs-and-Security-hu)**.

**Hozzájárulhatok, vagy kérhetek új funkciót?**
Igen – nyisson egy
[funkciókérést](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
A **hibák helyreállításáról** szóló valós visszajelzés különösen értékes: melyik hibakód, és mi történt.
