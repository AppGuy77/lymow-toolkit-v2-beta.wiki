🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# A nyírási beállítások magyarázata

Nyissa meg a **Nyírási beállítások** panelt a térképről az **[Áttekintés lapon](Overview-Tab-hu)**. Minden
csúszkával állítható (telefonon is kényelmes), és egy **élő nyírásiszög-előnézet** rajzolja a nyírási sávokat a
zónáira, ahogy húzza a csúszkát.

Egyetlen **Összes beállítás mentése** gomb menti az egész panelt, és a Toolkit **megjegyzi** a választásait –
nem ugranak vissza a régi értékekre, és egy friss böngészőt is túlélnek.

> **Itt semmi nem változtat meg egy már futó nyírást.** *(v1.47.1)* A fűnyíró eltárolja ezeket a
> beállításokat, és a **következő** nyírástól használja őket – így működik a gép, nem a Toolkit
> korlátozása. Ha másik beállítást szeretne kipróbálni az éppen nyírt füvön: állítsa le a nyírást, mentsen, és
> indítsa újra. A korábbi verziókban volt egy **Alkalmazás a fűnyírón** gomb, amely mást sugallt; ezt
> eltávolítottuk, az „élő” és a „térkép” beállítások közötti felosztással együtt.

---

## 🔑 Az egyetlen szabály, amely eldönti, hová kerül egy beállítás

> **Nincs kijelölés → a beállítások GLOBÁLISak, minden zónára.**
> **Zónák kijelölve a térképen → csak a globálistól ELTÉRŐ értékek válnak azoknak a zónáknak az
> egyéni beállításaivá.** Minden más továbbra is a globálist követi.

Ugyanez a szabály érvényes a hivatalos alkalmazásban is. Vonatkozik a magasságra, a sebességre, a szögre, a
mintára, a keresztnyírásra, a sávtávolságra, a szegélyre és az akadálybeállításokra.

**Ha globális beállításokat ment, miközben néhány zóna egyénileg van beállítva, a Toolkit rákérdez, mit tegyen** *(v1.51.7)*:
**Egyéni megtartása** – minden zóna csak az egyénileg beállított értékeit tartja meg; minden más beállítás minden
zónán az új globálist követi. **Zónák felülírása** – a zónák egyéni beállításai törlődnek a fűnyírón, így minden
zóna a globálisat használja, és egy eredményablak mutatja, mit tartott meg valójában a fűnyíró.

**A Toolkit és a hivatalos alkalmazás közös beállításkészletet használ.** Mindkettő ugyanazt a globális
konfigurációt és ugyanazokat a zónánkénti konfigurációkat olvassa és írja a fűnyírón, és zónánként az utolsó
mentés érvényesül. A Toolkitben mentett globális beállítás megjelenik az alkalmazásban; az alkalmazásban
módosított globális beállítást a Toolkit akkor veszi át, amikor a fűnyíró legközelebb elküldi a térképét.

A különböző beállítású zónák **egyetlen menetben, együtt nyírhatók** – minden zóna a saját beállításait hordozza
a fűnyírón, így a nyírást nem kell felosztani.

A zónánkénti beállítások ✅ **a fűnyírón tárolódnak**: a sávtávolság, a minta, a keresztnyírási szög, a nyírási
sorrend, a szegélykörök és -irány, a tiltott zóna körei, az akadályérzékelés, a szegélykövetés, a kifelé kidobás,
a vágásmagasság, a nyírási sebesség és a késsebesség mind a kijelölt zónához mentődik. Az egyénileg nem
beállított zónák a globális beállításokat követik, és azokkal együtt változnak. A **Térképkonfiguráció-vizsgálat**
(Beállítások → Haladó) minden zónához felsorolja, mit tárol saját magának, és mivel fogja nyírni.

---

## A nyírási beállítások ✅

Ezek valódi fűnyíró-beállítások, így a hivatalos Lymow-alkalmazás is látja őket. Mindegyik a következő nyírástól
kezdve érvényesül.

| Beállítás | Megjegyzés |
|---|---|
| **Vágásmagasság** | A vágóegység magassága. |
| **Nyírási sebesség** | Milyen gyorsan halad nyírás közben. |
| **Sávtávolság** | **25 / 30 / 35 cm** – ezeket az értékeket fogadja el a fűnyíró. |
| **Késsebesség** | **Eco · Normál · Erős · Turbo**, négy gombként megjelenítve, a beállított értéke kiemelve *(v1.47.1)* – lásd lent. |

Az **Átjáróhasználat** a panel alján, saját fejléc alatt található: **átjáró vágóegység-magassága**, **átjáró
akadályérzékelése** (alapértelmezés: **Intelligens**) és az **omnikerekek felemelése**. Ezek magukat az
átjárókat állítják be, ezért az egész gépre érvényesek – akkor is alkalmazódnak, ha nincs zóna kijelölve. A
Toolkit menti őket, és **minden nyírás indításakor újra alkalmazza**, így nem állhatnak vissza csendben a
fűnyíró alapértelmezéseire.

### A késsebesség egy szint, nem fordulatszám

A fűnyíró **négy késszintet** fogad el – **Eco**, **Normál**, **Erős** és **Turbo**. A v1.47.1 óta ez négy gomb a
panelen, a beállítottat kiemelve, így egyetlen ablak megnyitása nélkül látja a késsebességet.

A Toolkit szándékosan csak a neveket mutatja. A korábbi verziók fordulatszámot (3000–6000) kínáltak, amit a
fűnyíró a maximumára korlátozott – vagyis a kés **folyamatosan Turbón** járt, bármit is állított be. Ez
megoldódott; ha régi verzióban fordulatszámot állított be, az átkerül a megfelelő szintre.

(A **ténylegesen mért** fordulatszám, amellyel a kés valójában forog, külön, valós leolvasás – a **[Részletes
adatok](Advanced-Data-Tab-hu)** diagnosztikájában található.)

### Zónánkénti késsebesség ✅

A késszintet **zónánként** is beállíthatja, és az a zóna többi beállításával együtt a fűnyírón tárolódik, készen
annak a zónának a következő nyírására.

---

## A térképbeállítások ✅ *(a térképbe mentve, ha nincs zóna kijelölve)*

Ezek magába a térképbe íródnak, ugyanolyan gondosan, ahogy a hivatalos alkalmazás teszi:

> **A fűnyírónak tétlennek kell lennie**, és **csak azt írja ki, amit módosított** (olvasás-egyesítés-írás) – így
> egyetlen beállítás mentése nem állíthatja véletlenül vissza a többit.

| Beállítás | Lehetőségek |
|---|---|
| **Nyírási szög** | **Optimalizált**, vagy egy rögzített szög 0–180° között |
| **Keresztnyírási szög** | A Sakktábla által használt keresztezési szög |
| **Keresztnyírás festékszíne** | A szín, amellyel a térkép a keresztező menetet festi (v1.47) |
| **Keresztnyírás átlátszósága** | Mennyire átlátszó ez a szín, hogy össze tudja hasonlítani a két menetet (v1.47) |
| **Sávtávolság** | **25 / 30 / 35 cm** (ezeket az értékeket fogadja el a fűnyíró) |
| **Nyírási sorrend** | **Először a belső rész**, **Először a szegély**, vagy **Csak a belső rész** |
| **Szegélykörök** | Hány szegélykör |
| **Szegély iránya** | **Óramutató irányában**, **Óramutatóval ellentétesen**, vagy **Véletlenszerű** |
| **Tiltott zóna szegélykörei** | Körök a tiltott területek körül |
| **Akadálykerülés** | Be/ki |
| **Akadályérzékelés a szegélyen** | Be/ki |
| **Szegélykövetés** | **Pontos** vagy **Eltolt** |
| **Kifelé kidobás** | Be/ki |

**Mindegyik meg van erősítve a fűnyírón az írás után** – beleértve a „ki” vagy nulla értékre állított
beállításokat is. Ez lényeges: ezek korábban csendben elvesztek a fűnyíró felé vezető úton, így az „Először a
szegély” kiválasztása (vagy valaminek a kikapcsolása) mentettnek látszott, de valójában soha nem érvényesült.
Ha egy írás nem erősödik meg, a Toolkit szól, ahelyett hogy sikert állítana.

---

## 🎨 Nyírási minta ✅

| Minta | Mit csinál |
|---|---|
| **Cikcakk** | A szokásos oda-vissza haladás. |
| **Sakktábla** | Keresztnyírás / sakktáblaminta – két keresztező menet, az Ön által választott keresztezési szögben. |
| **Adaptív cikcakk** | A zóna alakjához igazodó cikcakk. |

A sakktáblaminta pontosan azzal a beállításkombinációval kerül elküldésre, amelyre a fűnyírónak szüksége van a
két keresztező menet helyes lefektetéséhez – valódi gépen ellenőrizve. Ha a Sakktábla korábban sosem tűnt
működőnek, ez az oka.

### Annak megtekintése, mit fedett le a keresztező menet *(v1.47)*

A keresztnyírás ugyanazt a zónát **kétszer, két irányban** nyírja. Korábban mindkettő ugyanazzal a zölddel volt
festve, így nem lehetett megállapítani, hogy a második menet kihagyott-e egy sávot.

A keresztező menet mostantól **saját színnel** – alapértelmezetten narancssárgával – kerül az első fölé. Ahová
még nem ért el, ott alatta továbbra is nyírtként látszik, így a kihagyás kitűnik, amíg még érdemes tenni ellene.

A szín és az is, hogy **mennyire átlátszó**, közvetlenül a **Keresztnyírás** jelölőnégyzet mellett található, itt és
a többmenetes panelen is. Ez egyetlen beállítás: bárhol módosítja, a másik követi. Csökkentse az átlátszóságot,
hogy a második menet alatt lássa az elsőt, és össze tudja hasonlítani őket.

Mindkét szín a nyírás után is a térképen marad – befejezett nyírás, megszakított nyírás és a töltőállomásra való
visszatérés után is. Új nyírás indítása **csak azoknak a zónáknak** törli a festést, **amelyeket az a nyírás
valóban nyírni fog**; minden más úgy marad, ahogy hagyta. A 🗑️ gomb továbbra is mindent töröl az adott
fűnyírónál.

> **Javítva a v1.47.1-ben:** a v1.47.0-ban ez a szín olyan nyíráson is megjelenhetett, amely **nem** volt
keresztnyírás –
> a térkép zöldre festette, ahogy a fűnyíró nyírt, majd egy részét narancssárgára színezte át a gép mögött. Egy
> közönséges menethatárt (a belső résztől a szegélykörökig, vagy a következő zónára lépést) a keresztező menet
> kezdeteként kezelt. A keresztezési szín mostantól csak ott jelenik meg, ahol a zóna valóban keresztnyírásra
> van állítva. Ha ebből maradt narancssárgája, az frissítéskor magától eltűnik – a
> lefedettségét ez nem érinti.

---

## ⧉ Többmenetes (felzárkóztató) nyírás 🧰

Magas vagy elburjánzott fűhöz – nyírja ugyanazokat a zónákat egyetlen menetben többször, fokozatosan hozva le
a füvet ahelyett, hogy tövig vágná. Részletesen az **[Áttekintés lap](Overview-Tab-hu)** oldalán.

**Minden menet a saját három beállítását hordozza:**

| Menetenként | |
|---|---|
| **Vágásmagasság** | milyen alacsonyra megy az a menet |
| **Nyírási sebesség** | a lassabb sűrű fűben jobban vág, és kíméletesebb a késmotorhoz |
| **Késsebesség** | Eco / Normál / Erős / Turbo az adott menethez |
| **Sávtávolság** | milyen távol fekteti a vonalait az a menet (25/30/35 cm) – elöl szélesebben a nagyjából, szűkebben a befejezéskor |

Így egy kétmenetes nyírás az első menetben Turbón és 4"-en kúszhat át, majd gyorsabban és halkabban fejezhet
be 2"-en. A szokásos beállításai automatikusan visszaállnak, amikor a nyírás véget ér.

**Egy töltésnél nagyobb zónák is működnek.** Ha az akkumulátor menet közben lemerül, a fűnyíró dokkol,
feltölt, és magától befejezi azt a menetet (az automatikus utántöltés és folytatás viselkedése) – a nyírás
függőben marad, és a következő menet csak akkor indul, ha az aktuális menet valóban véget ért. Az Áttekintésen
ezt látja: „1/2. menet felfüggesztve – töltés”, amíg vár. Ha az automatikus utántöltés és folytatás ki van
kapcsolva a fűnyírón, a nyírás a töltőállomásnál vár, amíg Ön magának folytatja a befejezetlen menetet.

### Egy menet keresztnyírása

Állítsa be **magán a többmenetes panelen**, a Szegély alatt – jelölje be a **Keresztnyírási (sakktábla) menet
hozzáadása** lehetőséget, és válasszon:

- **Csak az utolsó menet** – a szokásos választás. A rendes menetek lehozzák a füvet; a befejező menet
  keresztnyírás a végső magasságon.
- **Csak az első menet**
- **Minden menet**

A keresztezési szög is itt állítható. Egy keresztnyírási menet automatikusan az **Optimalizált** nyírási szögre
vált, mert ezen a fűnyírón a sakktáblamintához erre van szükség – rögzített szög esetén egy menetet nyír, majd
dokkol. A szokásos mintája visszaáll, amikor a nyírás befejeződik.

A **Normál menet nyírási szöge** lehetővé teszi, hogy a nem keresztező menetek rögzített szöget használjanak
akkor is, amikor keresztnyírást végez, a **Minden menet más szögben** pedig a meneteket az Ön szögéből (nem
0°-tól) legyezi szét. Ez a jelölőnégyzet csak akkor nem érhető el, amikor nincs miből elforgatni – Optimalizált
szög keresztnyírási menet nélkül.

## 🔄 Nyírási szög eltolásának beállítása — soha ne fektesse le kétszer ugyanazokat a sávokat 🧰

A Térkép lapon a **Többmenetes** mellett található a **Nyírási szög eltolásának beállítása**. Kapcsolja be, és a fűnyíró
**minden befejezett nyírás után kissé elforgatja a nyírási szögét**, így soha nem nyír kétszer egymás után ugyanabba
az irányba — a végeredmény egyenletesebb lesz, és kevésbé valószínű a keréknyomok kialakulása.

**Zónánként működik, pontosan úgy, mint minden más nyírási beállítás**: **jelöljön ki zónákat** a térképen, hogy
csak azokra a zónákra állítsa be, vagy **ne jelöljön ki semmit**, hogy beállítsa az **alapértelmezettet minden más zónára**. Egy Ön által
testreszabott zóna mindig felülírja az alapértelmezettet.

- **Elforgatás nyírásonként** — hány fokkal tolódjon el minden nyírás (**1–179°**). A szög 180°-nál körbefordul.
- Az **Optimalizáltra** állított zóna abból az irányból forog, amelyet a fűnyíró választana, így még az automatikus szögű
  zónák is változnak.
- A **Sakktábla** és az **Adaptív cikcakk** zónák érintetlenül maradnak — ezek a minták maguk választják meg a saját
  irányukat.
- Az **Elforgatás visszaállítása** visszaállítja az egyes érintett zónákat az eredeti szögükre; az elforgatás ezután onnan folytatódik.

A Többmenetes nyírás (felzárkóztató) **helyett** fut, nem amellett. Az **[ütemezőnek](Calendar-and-Scheduling-hu)**
ugyanez az ötlete van az ismétlődő nyírásokhoz: a **Nyírási szög elforgatása minden futásnál** most lehetővé teszi az elforgatás
futásonkénti megválasztását (1–179°) a rögzített 30° helyett.

## Gyakorlati receptek

**„Elszaladt velem a fű.”**
Többmenetes nyírás, 3 menet, lépcsőzetesen csökkenő magasságokkal (pl. magas → közepes → a szokásos
magassága), jelölje be a *Minden menet más szögben* lehetőséget, Szegély = *Csak az utolsó menet*.

**"Olyan sávokat szeretnék, amelyek nem koptatnak mintát a gyepbe."**
Kapcsolja be a Térkép lapon a **Nyírási szög eltolásának beállítása** funkciót, és válassza ki, hány fokkal tolódjon el minden nyírás; vagy
ütemezett nyírásokhoz használja az **[ütemező](Calendar-and-Scheduling-hu)** **Nyírási szög elforgatása minden futásnál** beállítását
a kívánt elforgatással.

**„Az egyik zóna durva, a másik dísztárgy.”**
Jelölje ki a durva zónát → állítson be nagyobb vágásmagasságot, Erős kést, szélesebb sávtávolságot → Mentés.
Ne jelöljön ki semmit → állítsa be a szokásos beállításait globális alapértelmezésként → Mentés (a kérdésnél
válassza az **Egyéni megtartása** lehetőséget). Mindkét zóna egyetlen menetben nyír, mindegyik a saját
beállításaival.

**„Tövig vág a szél közelében.”**
Próbálja a **Szegélykövetés: Eltolt** beállítást és kevesebb szegélykört, és ellenőrizze a vágásmagasságot
konkrétan abban a zónában.

**„Nem jelenik meg a sakktáblás hatás.”**
Minta = **Sakktábla**, és állítson be a fő nyírási szögtől jól elkülönülő **keresztnyírási szöget** (45–90°-os
eltérés olvasható a legjobban).


## Olyan minta jelenik meg az előnézetben, amelyet sosem választott?

A fűnyíró addig megőrzi a beállításait, amíg valami felül nem írja őket – így egy régen (a Toolkitben vagy a
hivatalos alkalmazásban) beállított keresztnyírás továbbra is TÁROLVA lehet a fűnyírón, hiába nem választja ki
semmi a Toolkitben. A v1.51.1 óta az előnézetek és a mintamező őszintén mutatják ezt a tárolt állapotot. A
törléséhez: szüntesse meg minden zóna kijelölését, nyissa meg a Nyírási paramétereket, válassza a **Cikcakk**
lehetőséget, **Mentés** – a fűnyíró felülíródik, és minden előnézet véglegesen kitisztul.
