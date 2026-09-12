🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Flottamód

A flottamód **két vagy több fűnyírót egyként** működtet. Ez az oka a v2 létezésének. Itt mindenhez a fejléc 🚜 kapcsolója kell, amely csak akkor jelenik meg, ha a Lymow-fiókjában egynél több fűnyíró van.

## A kapcsoló

🚜 a fejlécben. **Be:** a kiválasztott helyszín minden fűnyírója egy térképen látszik, és a nyírásvezérlők a flottára hatnak. **Ki:** az egyfűnyírós eszköztár pontosan úgy, mint eddig, a fűnyíró-választóval a fejlécben. A választást a szerver megjegyzi, így túléli az újraindításokat, más böngészőket és a frissítéseket.

## Helyszínek

**Beállítások → Helyszínek.** Hozzon létre elnevezett helyszíneket ("Otthon", "Nyaraló"), és rendeljen minden fűnyírót az egyikhez. A fejléc fűnyíró-választója flottamódban **helyszínválasztó** lesz: a térkép, a kamerák, a flottaválasztók és minden fűnyíró-választó csak annak a helyszínnek a fűnyíróit mutatja. A "Minden helyszín" minden fűnyírót mutat. A hozzá nem rendelt fűnyíró csak a "Minden helyszín" alatt látszik.

**Beállítások → Időzóna → A helyszínek időzónái:** minden helyszínnek lehet saját zónája. Az ütemezett nyírások, az éjszakai fény és a helyszín fűnyíróinak hivatalos alkalmazásbeli ütemezései ehhez igazodnak. Hagyja a helyszínt "Az eszköztár időzónája" értéken a fenti zóna használatához; helyszínek nélkül ez az egy zóna vonatkozik minden fűnyíróra.

## A flottatérkép

Minden fűnyíró zónái egy térképen, minden fűnyíró körvonala **saját színnel**, plusz az élő pozíciója nyírás közben vagy a dokkolója nyugalomban. A térkép megnyitáskor a helyszínre nagyít. A bekapcsolt fedvények — lenyírt terület, frissesség, pontossági hőtérkép, kapcsolati hőtérkép — minden fűnyíróhoz kirajzolódnak. A lenyírt terület és a frissesség minden fűnyíró saját felhőelőzményeiből jön, így minden telepítés ugyanazt a képet mutatja.

**Fűnyírószínek:** az összesítőben a fűnyíró neve melletti pont egy színválasztó. Egy másik fűnyíró által már használt szín elutasításra kerül. A szín a szerveren mentődik, és a térképen, a jelmagyarázatban, a naptárban és a kamerarácsban használatos.

**Az állapotjelző** a térkép felett számlálja a flottát: "1 Nyír · 1 Tölt · 0 Szünetel", plusz Vár, Dokkol, Hiba vagy Távirányítás, ha egy fűnyíró abban az állapotban van.

## Nyírásvezérlők flottamódban

A lebegő sáv marad. Az változik, hogy hová megy egy parancs:

- **Nyírás indítása:** a Nyírás gomb mindig a sávban van, még akkor is, amikor egy másik fűnyíró kint van vagy szünetel, így a fűnyírókat egyesével küldheti ki. Válasszon zónákat a flottatérképen — bármelyik fűnyírótól —, és minden zóna ahhoz a fűnyíróhoz kerül, amelyikhez tartozik. Semmi kiválasztva = Ön választja ki, mely fűnyírók nyírják az összes zónájukat. Így is, úgy is a választó csak azokat a fűnyírókat kínálja fel, amelyek most el tudnak indulni — az, amelyik már nyír, úton van a töltőállomásra, vagy befejezetlen, folytatásra váró nyírása van, nem szerepel a listában.
- **Szünet, Folytatás, Dokkolás, Feladat megszakítása, Hiba törlése:** egy választó nyílik meg **csak azokkal a fűnyírókkal, amelyekre a művelet éppen vonatkozik** — nyírók a Szünethez, szüneteltetettek a Folytatáshoz, hibásak a Hiba törléséhez. Koppintson a választáshoz, erősítse meg. A szüneteltetett fűnyíró mindig kap **Folytatás** gombot, minden oldalon, akkor is, amíg egy másik fűnyíró nyír.
- A töltő fűnyírónak **befejezetlen nyírással** a **Folytatás** ajánlott fel, sosem a Nyírás indítása (az indítás eldobná a nyírás hátralévő részét). A Dokkolás rejtve van, amíg egy fűnyíró dokkol, tölt vagy feltöltött.
- **Többmenetes nyírás** flottamódban: válasszon zónákat, állítsa be a meneteket, Indítás — minden fűnyíró a saját zónáival futtatja a saját többmenetes nyírását.

Minden parancs, amit a flotta küld, annak a fűnyírónak az eseménynaplójába kerül: "Parancs elküldve: Hiba törlése (flottaválasztó)".

## Fűnyírónkénti lapok

Flottamódban a **Távirányítás**, a **Részletes adatok** és a **Beállítások** lap tetején egy **Fűnyíró** választó jelenik meg a kiválasztott helyszín fűnyíróival. Válasszon egy fűnyírót, és a lapon minden újratöltődik hozzá: a Távirányítás újracsatlakoztatja a socketet és a kamerát, a Részletes adatok újratölt minden naplót és panelt, a Beállítások újratölti fűnyírónkénti szakaszait (Figyelmeztetések és hibák, Automatikus töltés, Paraméterek, Térképek). A helyszín módosítása a fejlécben újralistázza a választókat, és minden lapot az adott helyszín egyik fűnyírójára állít.

## A naptár

A naptár minden fűnyíró zónáit felsorolja. Válasszon zónákat bármelyik fűnyírótól — mindegyik a sajátjait nyírja —, vagy ütemezze a "minden zónát" a helyszín minden fűnyírójára. Az ütemezés fűnyírónként tárolódik (mindegyiknek egy másolat, összekötve), így az Engedélyezés, Futtatás most, Kihagyás és Törlés minden fűnyíró másolatára hat. A többtérképes választások is fűnyírónként csoportosulnak.

## Kamerák

- **Kameraválasztó:** a térkép kamerájának van fűnyíró-legördülője — irányítsa bármelyik fűnyíróra.
- **Kamerarács:** a 📷 a térképen flottamódban egyszerre nyitja meg minden fűnyíró kameráját. Koppintson egy képre, hogy csak azt a kamerát lássa teljes képernyőn (a többi kép leáll); a ⊞ Rács visszahozza a rácsot és újraindítja őket. Minden csempének saját **Auto / WiFi / 4G** kapcsolata van (fűnyírónként egy beállítás, közös a Távirányító lappal és az Áttekintés kamerájával, a szerveren mentve), piros **✕** a kép eltávolításához, **Bekapcsolva tartás** kapcsoló (az a kamera élő marad, amíg az oldal a háttérben van; a többi leáll, és visszatéréskor újraindul), a lámpa gombja, a telemetriajelző és a fűnyíró saját feladatgombjai.
- **Otthonról távol** (az otthonon kívüli hivatkozáson, Nabu Casán) minden csempe azonnal a Toolkit reléjét
  használja, ahelyett hogy olyan közvetlen kapcsolattal próbálkozna, amely nem jut át az alagúton (v2.1.8) — a
  képek másodpercek alatt megérkeznek, nem fél perc múlva.
- **Telefonok:** a rács állóban egy, fekvőben két oszlop; a többihez lapozzon. A teljes képernyő **csak fekvőben** van: koppintson a ⛶-re állóban, és a kép oldalt jelenik meg, amíg el nem forgatja a telefont; forgassa vissza állóba, és a teljes képernyő véget ér.
- A 4G-képek a fűnyíró saját adatcsomagját használják. Az eszköztár oldalán nincs korlát — minden csempe maga dönt.

## Vágási paraméterek küldése

**Beállítások → Küldés** (vagy egy globális Mentés a vágási panelen kiválasztott zónák nélkül): a globális vágási paraméterek a kiválasztott fűnyíróknak mennek — kezdetben minden fűnyíró ki van választva. Az **Egyéni megtartása** békén hagyja minden fűnyíró egyéni zónáit; a **Zónák felülírása** eldobja a kiválasztott fűnyírók minden egyéni zónabeállítását. Minden fűnyíró írását visszaolvassa és megerősíti az eseménynaplójában. A zónabeállításokat sosem küldi el: minden fűnyírónak saját zónái vannak a saját térképén.

## Figyelmeztetések és hibák (fűnyírónként)

Az **Automatikus folytatás leállás után** most önállóan működik. Egy hiba leállítja a fűnyírót, az eszköztár kivárja a késleltetést, törli a hibát és Folytatást küld, legfeljebb **Kísérletek hibánként** alkalommal. A hibalistában **kapcsolhat ki egy hibát** (a fűnyíró ekkor Önre vár), vagy adhat neki saját kísérletszámot. A **Biztonsági auto-szünet engedélyezése** csak azt szabályozza, hogy az eszköztár maga leállítja-e a fűnyírót, ha nyírás közben hiba vagy ellenállás jelentkezik. Minden hiba név szerint naplózódik a kapcsolóktól függetlenül, azzal együtt, amit az eszköztár tett.
