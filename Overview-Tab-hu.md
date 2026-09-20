🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Áttekintés lap

A fő képernyő: élő állapot, a térkép, és a vezérlők, amelyek ténylegesen mozgatják a fűnyírót.

> **Két jelölés végig ezen a wikin**
> ✅ **A hivatalos alkalmazásban is** – valódi beállítást módosít a fűnyírón vagy a fiókon, így
> a hivatalos Lymow-alkalmazás is látja.
> 🧰 **Csak a Toolkitben** – a hivatalos alkalmazás erre nem képes. Ez is a valódi fűnyírón hat, de
> csak amíg a Toolkit fut.

## Állapotsor 🧰

Egy tömör sáv a tetején, amely a teljes képernyős kamerára és a térképre is ráúszik:

- **RTK-pontosságtű** — zöld = Fix (centiméteres pontosság), narancs = Float (közelítő), piros = nincs fix — az élő értékkel, pl. ±0,02 m. A szín a Toolkit ítélete két mérésből, a fűnyíró helymeghatározási jelzőjéből és az RTK-vevő saját friss állapotából; ha nem értenek egyet, a tű súgója megmondja, melyik döntött.
- **Akkumulátor** kijelző és százalék.
- **Állapot** szó – Nyírás, Szüneteltetve, Visszatérés a töltőállomásra, Töltés, Hiba és így tovább.
- **Wi-Fi** és **4G** ikonok – melyik kapcsolatot használja épp a fűnyíró.

A térkép alatti állapotkártyák ugyanezeket mutatják teljes egészében. Az **Állapot** kártyán van a
kerek 💡 lámpagomb, ugyanaz, mint a kamerán (világít = be, sötét = ki, szaggatott = a fűnyíró
még nem jelentette a lámpája állapotát); koppintson rá a lámpa kapcsolásához, és a **[Távirányító lapon](Remote-Tab-hu)**
olvashatja, hogyan erősítteti meg a Toolkit a fűnyíróval. A **WiFi / 4G** egyetlen kártya: elöl a WiFi sora,
alatta a 4G sora.
- Az aktuális nyírás **haladása %-ban**.
- **📡 kapcsolati sebesség** – élő bit/másodperc az RTK-rádiókapcsolaton.

Ha a Lymow felhőhöz fűződő kapcsolat nem megfelelő, a fejléc ezt őszintén kiírja – „újracsatlakozás…”, vagy „egy másik alkalmazás használja ezt a fiókot”, amikor valami más foglalta le azt az egyetlen kapcsolatot, amely a fiókjának engedélyezett (lásd **[Hibaelhárítás](Troubleshooting-hu)**).

## A térkép 🧰

A valódi RTK-zónái, műholdas vagy utcatérkép-felvételre rajzolva.

- A **Műholdkép** és az **Utcatérkép** egymástól függetlenül kapcsolható. **Kapcsolja ki mindkettőt** a háttér teljes elrejtéséhez és csak a zónák megjelenítéséhez – teljesen offline, és sokkal áttekinthetőbb lassú kapcsolaton. Ugyanez a választás vonatkozik a kameranézetek minitérképére is.
- **🔓 Kép rögzítése / igazítása** — a műholdképek általában kb. egy méterrel el vannak csúszva. Oldja fel,
  **húzza a képet**, amíg egybeesik a valódi zónáival, majd rögzítse újra. **A zónák sosem
  mozdulnak — csak a háttérkép**. Az igazítás **helyszínenként egyetlen beállítás**: az adott kert
  összes fűnyírója, minden böngésző, a kamera minitérképei és a telefonos hivatkozás ugyanazt használja (a helyszínhez
  nem rendelt fűnyíró az egész fiókra közös igazítást használ).
- A fűnyíró, a töltőállomás és az RTK-bázis **valós méretben** van kirajzolva (a fűnyíró 56 cm széles), és nagyításkor is a helyes méretben marad. A fűnyíró a GPS-frissítések között simán siklik, nem ugrál.
- **📷 Kamera ikon** (jobbra fent) megnyitja az élő nézetet a térkép elhagyása nélkül. A kamera már nem csak megtekintésre való: közvetlenül a képen ott a **Folytatás / Szünet**, a **Töltőállomás** (amely hiba esetén **⚠ Hiba törlése** gombbá válik) és a **Feladat megszakítása**, így cselekedhet aszerint, amit lát — törölhet egy hibát, töltőre küldheti, megszakíthatja — a kamera bezárása nélkül. Egy szalag jelzi, ha a fűnyíró hiba miatt megállt. A **Kamera bekapcsolva tartása** kapcsoló (a felugró ablakban és annak teljes képernyős nézetében) futni hagyja az élő nézetet, amikor egy másik ablakra kattint vagy kis méretre teszi, ahelyett hogy az adat megtakarítása érdekében leállna — csak erre a kamerára van hatással, a távirányításra soha, és 4G-n a mobiladatot továbbra is használja, amíg az ablak rejtve van.
- **🎯 Középre a fűnyíróra** (közvetlenül a kamera ikon alatt) a térképet a fűnyíróhoz ugratja, és ránagyít – amikor elhúzta a nézetet az egész telket vizsgálva, vagy egy zónára nagyított rá, és nem találja a gépet. Flottamódban, ha több fűnyíró van ugyanazon a térképen, egy választót nyit meg, hogy kiválassza, melyik fűnyírót helyezze középre; egy olyan fűnyíró, amely még nem jelzett élő pozíciót, megjelenik, de kiszürkítve. Csak a térképet mozgatja: a fűnyíróhoz nem nyúl, és a rétegei, valamint a felvétel igazítása változatlan marad. Csak **be** nagyít, így ha akkor koppint rá, amikor már közel van, újraközpontosít anélkül, hogy visszarántaná; utána pedig nem követi tovább.

### Térképrétegek

### A fűnyíróválasztó

A tetején lévő legördülő menü választja ki, melyik fűnyírót vezérli a Toolkit – minden lap ezt követi. A név utáni szó az adott fűnyíró elérhetőségét jelzi. A **v1.48.2 óta** ez a Toolkit használata közben újraellenőrződik, és amíg csatlakozva van, az adott fűnyírótól ténylegesen beérkező adatokból származik; korábban egyszer, indításkor olvasódott be, és soha többé, így egy fűnyíró, amely abban a pillanatban aludt, addig mutathatott **(offline)** állapotot, ameddig a Toolkit futott – miközben az élő adatai a képernyőn voltak. Ha az állapot nem erősíthető meg, a név önmagában jelenik meg, nem pedig egy olyan szó, amely mögé nem lehet kiállni.

Egy sor kapcsoló szabályozza, mi kerül rá a tetejére. Mindegyik megjegyzi, hogy bekapcsolva hagyta-e.

| Réteg | Mit mutat |
|---|---|
| **Lenyírva** | A ténylegesen lenyírt terület, ahogyan azt maga a fűnyíró jelenti – a kihagyott foltokkal együtt |
| **🛰 Pontossági hőtérkép** | Milyen jó a GPS/RTK-fix a telek egészén |
| **📡 Kapcsolati hőtérkép** | Mennyire egészséges az RTK-bázis ↔ fűnyíró rádiókapcsolat az egyes pontokon |
| **🌱 Frissesség** | Minden zóna aszerint színezve, mennyi ideje volt utoljára teljesen lenyírva |
| **📍 Jelölés hibánál** | Jelölőt helyez oda, ahol egy fűnyíró az Ön által kiválasztott hibakódba ütközött — az egész flottán belül |

A **Pontossági hőtérkép** és a **Kapcsolati hőtérkép** külön oldalt kap: **[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**. A **Frissesség** a **[Naptár és ütemezés](Calendar-and-Scheduling-hu)** oldalon szerepel.

### A Lenyírva réteg részletesen

Ez az, amelyik megmutatja a **kihagyott sávokat és az átfedést**.

- **Azt a talajt festi be, amelyről a fűnyíró azt jelenti, hogy lenyírta** – nem tippet, és nem mintavételezett pontok vékony nyomvonalát. A fűnyíró saját beszámolóját használja a lenyírt területről, ugyanazt, amit a Lymow-alkalmazás rajzol, és ez tartalmazza a **zónán belül hagyott lenyíratlan foltokat** is, amelyek átlátszanak, így pontosan látja, mi maradt ki.
- **Lépést tart, amíg a nyírás még fut**, így nézheti, ahogy a gyep kitöltődik, ahelyett hogy a nyírás végét várná.
- Csak ott, ahol a fűnyíró valóban nyír (a zónáin belül), **kék** ott, ahol egy átjárón halad át, és **soha** a tiltott zónákban vagy nyílt terepen.
- **A festés csak azt mutatja, amiről a fűnyíró jelentette, hogy lenyírta.** A v1.48.1-ig egy zóna teljesen kitöltődött abban a pillanatban, hogy a fűnyíró befejezettnek jelezte – ez pedig olyan talajt is lefedett, amelyet a fűnyíró soha nem ért el: akadályok körül, kihagyott sávokat, sarkokat, ahová nem tudott bejutni. A **v1.48.2 óta** ez a teljeszónás kitöltés megszűnt, így egy befejezett zóna valós hézagokat mutathat. Ez szándékos: egy hézag a térképen egy hézag a gyepen. Ez ugyanúgy vonatkozik a hagyományos és a keresztnyírásos nyírásokra.
- Az **aktuális nyírási munkamenetet** mutatja, és túléli a szüneteket és a menet közbeni újratöltéseket.
- **A v1.47 óta egy új nyírás csak azoknak a zónáknak törli a festését, amelyeket az a nyírás ténylegesen le fog nyírni** – akár a Toolkitből, akár a hivatalos alkalmazásból, akár egy ütemezésből indult. Nyírja le az elülső részt, és a hátsó pontosan úgy marad, ahogy hagyta. A v1.47 előtt bármely nyírás az adott fűnyíró teljes térképét törölte.
- **A keresztnyírás keresztirányú menete saját színnel van festve** (alapból narancssárga), az első menet tetejére, így egy még el nem ért sáv is lenyírtként látszik alatta, és kiemelkedik. A színt és annak átlátszóságát a **Keresztnyírás** jelölőnégyzet mellett lehet beállítani – lásd [Nyírási beállítások](Cutting-Settings-Explained-hu). Mindkét szín a nyírás után is a térképen marad, még megszakítás és a töltőállomásra való visszatérés után is.
- A kapcsoló melletti **színminta** az az élő négyzet, amely a választott festékszínt mutatja; kattintson rá a módosításához. A választása böngészőkön át megmarad.
- A **🗑️ gomb** kézzel törli a festést. Ez a törlés **végleges** – nem jelenik meg később újra, és túléli az újraindításokat –, amíg újra nem nyír.
- A kapcsoló **kikapcsolása csak elrejti** a festést. A rögzítés a háttérben tovább folyik.
- **Fűnyírónként** megőrizve, és túléli a nézet mozgatását, nagyítását, az újracsatlakozásokat, az alkalmazás újraindítását és a fűnyírók közötti váltást.

**A hivatalos Lymow-alkalmazásból indított nyírások.** Amikor egy nyírás a hivatalos alkalmazásból indul – vagy egy abban beállított ütemezésből –, a fűnyíró soha nem közli a Toolkittel, mely zónákat fedi le az a nyírás; csak akkor jelenti a zónákat, ahogy befejezi őket. A Toolkitből indított nyírásokat ez nem érinti. A gyakorlatban: ha egy alkalmazásból indított nyírást menet közben megszakítanak, a Toolkit nem tudja megállapítani, melyik zónához tartozik az a részleges festés, ezért a következő nyírás indításakor törlődik, nem pedig megmarad. A befejezett zónák mindkét esetben helyesen rögzülnek.

### A Jelölés hibánál részletesen 🧰

A **📍 Jelölés hibánál** kapcsoló egy színes, megérinthető **jelölőt helyez a térképre pontosan arra a helyre, ahol egy fűnyíró hibába ütközött** — így egyenesen a gyep problémás pontjához mehet, ahelyett hogy találgatná, hol történt a hiba.

- Nyissa meg a **⚙️** menüjét, és válassza ki az Önt érdeklő **hiba- vagy figyelmeztetéskódokat** (például *E44 — Lökhárító beszorult*). A lista ugyanaz a hibakatalógus, amelyet a fűnyíró jelent, így soha nem tér el. A **＋** gombbal kódot ad hozzá, a **✕** gombbal eltávolít egyet, majd **Mentés**.
- A kódok és a jelölő színe **globálisak — minden fűnyíróra vonatkoznak**. Ez a Flottamód: az egyes fűnyírók hibái **élőben** jelennek meg az egyetlen közös térképen, és minden jelölő **fel van címkézve azzal a fűnyíróval**, amelyik kiváltotta (vigye a mutatót egy jelölő fölé, vagy érintse meg, hogy lássa, melyik az), így az egymást átfedő jelölők soha nem többértelműek.
- Csak azok a hibák kerülnek megjelölésre, amelyek **a réteg bekapcsolása után** történnek — a régebbi hibák visszamenőleg nem kerülnek felvitelre. Ha kikapcsolja, majd újra bekapcsolja, a számlálás elölről kezdődik.
- Ha egy fűnyírónak a hiba bekövetkeztekor **nincs élő műholdas fixe** — tétlen, dokkolva, vagy éppen amikor megállt —, a jelölő az adott fűnyíró **utolsó ismert pozícióját** használja, és **hozzávetőlegesként** van megjelölve (szaggatott körvonal és egy `~` a címkén). Soha nem talál ki pozíciót.
- Minden megjelölt hiba az **Eseménynaplóba** is bekerül a szélességi és hosszúsági fokával együtt, így a jelölők **újratöltés után visszatérnek**.
- Egyetlen **jelölőszín** minden hibához, a ⚙️ menüben beállítva, mint a többi térképszín, és böngészők között elmentve. Érintsen meg egy jelölőt a fűnyíró, a kód, az időpont és a pontos pozíció megtekintéséhez.

### A térkép megjegyzi, hol hagyta *(v1.47)*

A nézet mozgatása és a nagyítás **fűnyírónként** megőrződik, így a Toolkit megnyitásakor oda kerül vissza, ahol volt, ahelyett hogy kiugrana az egész kertre. A teljes képernyő gomb alatt közvetlenül lévő **🔄️ gomb** visszaállítja a nézetet ismét az egész kertre.

### Nyírásiszög-előnézet ✔️

Amikor egyszerre több zónát választ ki, a nyírásiszög- és keresztnyírás-előnézet **minden zóna saját szögét** rajzolja ki, ahelyett hogy egyetlen közös szöget kényszerítene rá mindegyikre – így egy több zónát átfogó sakktáblás előnézet valóban pontos.

### Nyírandó zónák kiválasztása ✅

Koppintson a zónákra a térképen a kiválasztásukhoz.

- **Nincsenek mesterséges korlátok.** A Toolkit **bármely** zónát engedi kiválasztani és lenyírni – beleértve a több térképen átívelő zónákat és a hivatalos alkalmazásban épp most összevont, még névtelen zónákat is. Nem szürkíti ki és nem tiltja le a zónákat „nem elérhetőként”. Egy zóna akkor nyírható, amikor a **fűnyírón** engedélyezve van – ez ugyanaz a szabály, amit a hivatalos alkalmazás használ. Ha a fűnyíró valóban nem jut el valahová, *ő* jelzi, hogy „Zóna nem érhető el” – ez a döntés a Lymow firmware-éé, nem a Toolkité.
- **Zóna átnevezése – Bluetooth nélkül.** Válasszon ki egy zónát, és nyomja meg az **Átnevezés…** gombot. Az új név a felhőn keresztül jut el a fűnyíróhoz (ugyanazon a csatornán, amelyet a hivatalos alkalmazás használ), és a Toolkit **visszaolvassa a térképet**, hogy megerősítse az alkalmazást, mielőtt késznek jelentené. Hasznos egy frissen összevont zóna elnevezéséhez. Az átnevezés a hivatalos alkalmazásban is megjelenik.

Bővebben: **[Térképek, zónák és mentések](Maps-Zones-and-Backups-hu)**.

## Lebegő vezérlősáv 🧰 – ez mozgatja a valódi fűnyírót

Három nagy gomb a képernyő aljához rögzítve, így görgetés közben is a helyükön maradnak:

- **Nyírás / Szünet / Folytatás** – egyetlen gomb, amely a fűnyíró állapotát követi. Ha egy nyírás **menet közben megszakadt** – visszament tölteni, vagy a saját hibára-visszatérése hazavitte –, ez **Folytatás** feliratú lesz, nem Nyírás indítása, mert a feladat nincs befejezve. (Az ottani Nyírás indítása egy vadonatúj nyírást kezdene, és eldobná a hátralévő nyírást.) Amíg a fűnyíró **a töltőállomás felé halad**, az egyetlen választás a **Szünet**.
- **🏠 Dokkolás** – hazaküldi, felajánlva a *töltés és folytatás* vagy a *dokkolás és megszakítás* lehetőséget. Automatikusan **⚠ Hiba törlése** felirattá válik, amikor a fűnyírónak hibája van, így ugyanonnan törölheti.
- **Feladat megszakítása** – ott állítja le a nyírást, ahol van, dokkolás nélkül. Egy befejezetlen, a töltőállomáson álló nyíráshoz is elérhető marad, így eldobhatja, ahelyett hogy folytatná.

Egy befejezetlen nyírás **Nyírás felfüggesztve** állapotként is megjelenik azzal, hogy meddig jutott, az előző nyírás eredménye helyett.

**Az ezen az oldalon megjelenő riasztások csak hibákra vonatkoznak** – a fűnyíró hibái és figyelmeztetései, valamint a Toolkit ezek törlésére és az azokból való folytatásra tett kísérletei. A rutinesemények (nyírás elindult, dokkolt, beállítások kiírva) az **[Eseménynaplóba](Advanced-Data-Tab-hu)** kerülnek anélkül, hogy megzavarnák.

Minden fontos művelet (Nyírás indítása, Megszakítás, Dokkolás) előbb gyors megerősítést kér, és a megerősítések a **képernyő közepén** jelennek meg, hogy semmi ne takarhassa el őket.

## Nyírási beállítások ✂️

A térképen lévő **Nyírási beállítások** gomb mindent megnyit arról, *hogyan* nyír – magasság, sebesség, sávtávolság, késsebesség, minta, szög, nyírási sorrend, szegélykörök, akadályviselkedés –, a nyírási sávok élő előnézetével, ahogy a csúszkákat húzza. Egyetlen **Összes beállítás mentése** gomb megőrzi az egészet, és a fűnyíró a következő nyírástól ezeket használja.

Van egy szabály, amely eldönti, hogy egy beállítás bizonyos zónákra vagy mindenre mentődik-e, és érdemes megérteni, mielőtt bármit módosítana:

👉 **[Nyírási beállítások részletesen](Cutting-Settings-Explained-hu)**

## Többmenetes (felzárkóztató) nyírás ⧉ 🧰

Magas vagy elburjánzott fűhöz: nyírja le a kiválasztott zónákat **egy menetben többször**, mindegyik menetet a **saját vágásmagasságán**, így fokozatosan viszi lejjebb a füvet, ahelyett hogy tövig vágná.

- Kapcsolja be a **⧉ Többmenetes (felzárkóztató)** lehetőséget a térképvezérlők alatt.
- Húzza a **Menetek száma** csúszkát (1–9) – annyi vágásmagasság-sáv jelenik meg, ahány menet.
- Igény szerint jelölje be a **Minden menet más szögben** lehetőséget a tisztább, keresztirányú kidolgozáshoz.
- A **Határvonal (szegély)** szabályozza, mikor kerül lenyírásra a szegély: **Minden menet** (alapértelmezett), **Csak az első menet** vagy **Csak az utolsó menet**.
- Minden menet a saját **sávtávolságát**, **nyírási sebességét**, **késsebességét** és **mintáját** is hordozhatja – nemcsak a magasságot. Minden menet a fűnyírón kerül beállításra, és megerősítésre kerül, mielőtt nyírni kezdene, és ha egy menetet nem sikerül beállítani, a folyamat **leáll, és megmondja, melyik beállítás hibázott**, ahelyett hogy az előző menet beállításaival nyírná le.
- Nyomja meg a **Nyírás indítása** gombot. **A számítógépén** fut – bezárhatja az oldalt. A folyamatkártya a **X/N. menetet** és az összesített százalékot mutatja.
- **A menetek között nem megy haza.** A fűnyíró normál esetben visszatér a töltőállomásra abban a pillanatban, hogy egy nyírás befejeződik; a menetek között az az út nem nyírna semmit, ezért a Toolkit onnan folytatja a következő menetet, ahol a fűnyíró áll. Ha az akkumulátor valóban lemerült, a szokásos módon elmehet tölteni.
- A mentett vágásmagassága és szöge **automatikusan visszaáll**, amikor a folyamat befejeződik vagy megszakad.

## Több térkép használata 🧩 🧰

Fektessen egy másik mentett térkép zónáit az aktuálisra, koppintson a zónákra **mindkét** térképen a kívánt sorrendben, és nyírja le mindet egy menetben. Mindkét térképnek ugyanazt a töltőállomást és RTK-bázist kell használnia, hogy egybeessenek. A hivatalos alkalmazás egyáltalán nem tud térképeken átívelően nyírni. Lásd **[Térképek, zónák és mentések](Maps-Zones-and-Backups-hu)**.

## Több fűnyíró biztonsága 🔒 🧰

Ha egynél több fűnyírója van, minden fűnyíró térképe elkülönítve van tartva. A fűnyírók közötti váltáskor az **„A fűnyíró aktuális térképének betöltése…”** üzenet jelenik meg, amíg az adott fűnyíró saját élő térképe meg nem érkezik, így egy parancs soha nem küldhető el egy másik fűnyíró térképére – ami miatt egy robot elveszíthetné a pozícióját.

## Befejezés, előzmények és értesítések 🧰

- **Pontos befejezés.** Amikor egy nyírás véget ér, a Toolkit a fűnyíró **saját feladatvégi jelentését** olvassa be – így a pontos befejezési százalékot kapja, és azt, hogy **Befejezve** vagy **Megszakítva** lett-e, nem becslést. Minden befejezett nyírás (százalék, terület, futásidő) az előzményeibe mentődik.
- **Értesítések** abban a pillanatban, hogy a fűnyíró nyírni kezd, szünetel, folytatja, visszaindul a töltőállomásra vagy tölteni kezd – plusz a fűnyíró saját riasztásai, mint az eső észlelve → visszatérés a töltőállomásra, töltési probléma és új firmware elérhető.

## Élő diagnosztika 🧰

A térkép alatt: **motor- és késállapot** (túlmelegedés, elakadás/ellenállás, túláram, elakadva, megemelés/megdöntés) közérthetően, valamint **RTK/GPS** és **hálózat/mobilhálózat** kijelzések. A teljes készlet a **[Részletes adatok](Advanced-Data-Tab-hu)** oldalon található.
