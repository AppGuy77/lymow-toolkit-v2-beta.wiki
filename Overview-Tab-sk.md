🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Karta Prehľad

Vaša hlavná obrazovka: živý stav, mapa a ovládacie prvky, ktoré kosačku naozaj rozhýbu.

> **Dve značky používané v celej tejto wiki**
> ✅ **Aj v oficiálnej aplikácii** — mení skutočné nastavenie na kosačke alebo vo vašom účte, takže
> to vidí aj oficiálna aplikácia Lymow.
> 🧰 **Iba Toolkit** — oficiálna aplikácia to nedokáže. Stále to pôsobí na vašu skutočnú kosačku, ale
> len kým Toolkit beží.

## Stavový riadok 🧰

Kompaktný riadok naprieč hornou časťou, ktorý sa prekrýva aj cez celoobrazovkovú kameru a mapu:

- **Špendlík presnosti RTK** — zelená = Fixed (centimetrová presnosť), oranžová = Float (približná), červená = bez fixu — s aktuálnou hodnotou, napr. ±0,02 m. Farba je verdikt Toolkitu z dvoch údajov, príznaku polohovania kosačky a čerstvého vlastného stavu RTK prijímača; keď sa nezhodnú, popis špendlíka hovorí, ktorý rozhodol.
- Ukazovateľ a percento **batérie**.
- Slovo **stavu** — Kosí, Pozastavené, Vracia sa do stanice, Nabíja sa, Chyba a tak ďalej.
- Ikony **Wi-Fi** a **4G** — ktoré spojenie kosačka práve používa.

Stavové karty pod mapou zobrazujú tie isté veci v plnom rozsahu. Karta **Stav** nesie okrúhle
tlačidlo svetla 💡, to isté ako na kamere (svieti = zapnuté, tmavé = vypnuté, čiarkované = kosačka
ešte nenahlásila stav svetla); ťuknutím naň svetlo prepnete a v **[karte Ovládanie](Remote-Tab-sk)** si
prečítate, ako si to Toolkit overuje u kosačky. **WiFi / 4G** je jedna karta: najprv riadok WiFi,
pod ním riadok 4G.
- **Priebeh v %** aktuálneho kosenia.
- **📡 rýchlosť spojenia** — živý počet bitov za sekundu na rádiovom spojení RTK.

Ak spojenie s cloudom Lymow nie je v poriadku, hlavička to úprimne oznámi —
„znovu sa pripája…“ alebo „tento účet používa iná aplikácia“, keď jediné pripojenie,
ktoré má váš účet povolené, obsadilo niečo iné (pozrite **[Riešenie problémov](Troubleshooting-sk)**).

## Mapa 🧰

Vaše skutočné zóny RTK vykreslené nad satelitnými alebo uličnými snímkami.

- **Satelitná** a **Uličná mapa** sa prepínajú nezávisle. **Vypnite obe** a pozadie sa úplne
  skryje — zobrazia sa len vaše zóny — plne offline a oveľa prehľadnejšie pri pomalom
  pripojení. Rovnaká voľba platí aj pre mini-mapu v zobrazeniach kamery.
- **🔓 Zamknúť / zarovnať snímky** — satelitné snímky bývajú posunuté o pár metrov. Odomknite,
  **potiahnite snímku**, kým nesedí na vaše skutočné zóny, a potom ju znova zamknite. **Vaše zóny
  sa nikdy nehýbu — len obrázok na pozadí**. Zarovnanie je **jedno nastavenie na lokalitu**:
  všetky kosačky na tom pozemku, každý prehliadač, minimapy kamier aj odkaz pre telefón používajú to isté (kosačka
  nepriradená k žiadnej lokalite zdieľa jedno zarovnanie pre celý účet).
- Kosačka, stanica a základňa RTK sa vykresľujú v **skutočnej reálnej veľkosti** (kosačka je
  56 cm široká) a pri približovaní zostávajú správne veľké. Kosačka medzi aktualizáciami GPS
  plynule kĺže, namiesto toho, aby poskakovala.
- **📷 Ikona kamery** (vpravo hore) otvorí živé zobrazenie bez toho, aby ste opustili mapu. Kamera už nie je len na sledovanie: priamo na obraze sú **Pokračovať / Pozastaviť**, **Do stanice** (ktoré sa pri chybe zmení na **⚠ Vymazať chybu**) a **Zrušiť úlohu**, takže môžete konať podľa toho, čo vidíte — vymazať chybu, poslať do stanice, zrušiť — bez zatvorenia kamery. Banner vám oznámi, ak sa kosačka zastavila pre chybu. Prepínač **Ponechať kameru zapnutú** (v okne aj v jeho celoobrazovkovom režime) udrží živé zobrazenie v chode, keď kliknete do iného okna alebo ho minimalizujete, namiesto toho, aby sa kvôli úspore dát zastavilo — týka sa len tejto kamery, nikdy diaľkového ovládania, a na 4G naďalej používa mobilné dáta, kým je okno skryté.
- **🎯 Vycentrovať na kosačku** (hneď pod ikonou kamery) presunie mapu na kosačku a priblíži sa
  k nej — pre prípad, keď ste odišli pohľadom na celý pozemok, alebo ste priblížení v zóne
  a nemôžete stroj nájsť. V režime flotily, keď je na jednej mape niekoľko kosačiek, otvorí výber, aby ste vybrali, na ktorú kosačku vycentrovať; kosačka, ktorá zatiaľ nenahlásila živú polohu, sa zobrazí, ale sivo. Posúva len mapu: kosačky sa to nedotkne a vaše prekrytia aj zarovnanie
  snímok zostanú tak, ako boli. Iba **približuje**, takže ťuknutie, keď ste už blízko, len znova
  vycentruje bez toho, aby vás vytrhlo naspäť, a potom nič ďalej nesleduje.

### Prekrytia mapy

### Výber kosačky

Rozbaľovacia ponuka hore vyberá, ktorú kosačku Toolkit ovláda — riadi sa ňou každá karta. Slovo
za názvom je dostupnosť danej kosačky. Od verzie **v1.48.2** sa počas používania Toolkitu
prekontroláva a kým ste pripojení, pochádza z údajov, ktoré od kosačky naozaj prichádzajú;
predtým sa načítalo raz pri spustení a nikdy viac, takže kosačka, ktorá práve vtedy spala, mohla
ukazovať **(offline)** po celý čas behu Toolkitu, aj keď boli jej živé údaje na obrazovke. Ak sa
stav nedá potvrdiť, zobrazí sa samotný názov, a nie slovo, za ktorým sa nedá stáť.

Riadok prepínačov ovláda, čo sa vykreslí navrch. Každý si pamätá, či ste ho nechali zapnutý.

| Prekrytie | Čo zobrazuje |
|---|---|
| **Pokosené** | Skutočne pokosená plocha, tak ako ju hlási samotná kosačka — vrátane vynechaných miest |
| **🛰 Teplotná mapa presnosti** | Aký dobrý je fix GPS/RTK na jednotlivých miestach pozemku |
| **📡 Teplotná mapa spojenia** | Aké zdravé je rádiové spojenie základňa RTK ↔ kosačka na každom mieste |
| **🌱 Čerstvosť** | Každá zóna zafarbená podľa toho, ako dávno bola naposledy úplne pokosená |
| **📍 Označiť pri chybe** | Umiestni značku tam, kde kosačka narazila na vami zvolený kód poruchy — v rámci celej flotily |

**Teplotná mapa presnosti** a **Teplotná mapa spojenia** majú vlastnú stránku:
**[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**. **Čerstvosť** je opísaná v časti
**[Kalendár a plánovanie](Calendar-and-Scheduling-sk)**.

### Prekrytie Pokosené podrobne

Práve toto vám ukáže **vynechané pruhy a prekrytie**.

- Vykresľuje **plochu, ktorú kosačka hlási ako pokosenú** — nie odhad a nie tenkú stopu
  vzorkovaných bodov. Používa vlastný záznam kosačky o pokosenej ploche, to isté, čo kreslí
  aplikácia Lymow, a to zahŕňa aj **nepokosené miesta ponechané vnútri zóny**, ktoré presvitajú,
  takže presne vidíte, čo bolo vynechané.
- **Drží krok, kým kosenie ešte beží**, takže môžete sledovať, ako sa trávnik vypĺňa, namiesto
  čakania na koniec kosenia.
- Len tam, kde kosačka naozaj kosí (vo vašich zónach), **modrá** tam, kde prechádza cez prechod,
  a **nikdy** vnútri zakázaných oblastí ani cez otvorený terén.
- **Náter zobrazuje len to, čo vaša kosačka nahlásila ako pokosené.** Do verzie v1.48.1 sa zóna
  vyplnila naplno v okamihu, keď kosačka povedala, že ju dokončila — čo pokrylo aj terén, ku
  ktorému sa kosačka nikdy nedostala: okolo prekážok, vynechané pruhy, rohy, do ktorých sa
  nedostala. Od verzie **v1.48.2** je toto vyplnenie celej zóny preč, takže dokončená zóna môže
  ukazovať skutočné medzery. Je to zámerné: medzera na mape je medzera na trávniku. Platí to
  pre bežné aj krížové kosenie rovnako.
- Zobrazuje **aktuálnu reláciu kosenia** a prežíva pozastavenia aj dobíjania uprostred kosenia.
- **Od verzie v1.47 nové kosenie vymaže náter len pre tie zóny, ktoré dané kosenie skutočne
  pokosí** — či už prišlo z Toolkitu, z oficiálnej aplikácie alebo z plánu. Pokoste prednú časť
  a zadná zostane presne tak, ako ste ju nechali. Pred verziou v1.47 ľubovoľné kosenie vymazalo
  celú mapu danej kosačky.
- **Krížový prejazd krížového kosenia sa vykresľuje vlastnou farbou** (predvolene oranžovou),
  navrch prvého prejazdu, takže pruh, ku ktorému sa ešte nedostal, sa pod ním stále zobrazuje
  ako pokosený a vyniká. Farba a jej priehľadnosť sa nastavujú vedľa začiarkavacieho políčka
  **Krížové kosenie** — pozrite [Nastavenia kosenia](Cutting-Settings-Explained-sk). Obe farby
  zostávajú na mape aj po kosení, vrátane po zrušení a návrate do stanice.
- **Farebná vzorka** vedľa prepínača je živý štvorček ukazujúci zvolenú farbu náteru; kliknutím
  naň ju zmeníte. Vaša voľba sa uloží naprieč prehliadačmi.
- **Tlačidlo 🗑️** vymaže náter ručne. Toto vymazanie je **trvalé** — neobjaví sa neskôr znova
  a prežije reštarty — až kým znova nepokosíte.
- Vypnutie prepínača náter **len skryje**. Zaznamenávanie pokračuje na pozadí.
- Ukladá sa **pre každú kosačku** a prežíva posúvanie, približovanie, opätovné pripojenia,
  reštarty aplikácie aj prepínanie kosačiek.

**Kosenia spustené z oficiálnej aplikácie Lymow.** Keď sa kosenie spustí z oficiálnej aplikácie —
alebo plánom nastaveným v nej — kosačka Toolkitu nikdy nepovie, ktoré zóny dané kosenie pokryje;
zóny hlási len tak, ako ich dokončuje. Kosenia spustené z Toolkitu to neovplyvňuje. V praxi: ak sa
kosenie spustené z aplikácie zruší v polovici, Toolkit nedokáže určiť, ku ktorej zóne čiastočný
náter patrí, takže sa pri spustení ďalšieho kosenia vymaže, namiesto toho, aby sa zachoval. Zóny,
ktoré sa dokončia, sa tak či tak zaznamenajú správne.

### Označiť pri chybe podrobne 🧰

Prepínač **📍 Označiť pri chybe** umiestni farebnú, ťuknuteľnú **značku na mapu presne na miesto, kde kosačka narazila na poruchu** — môžete tak ísť rovno na problémové miesto na trávniku namiesto hádania, kde k chybe došlo.

- Otvorte jeho **⚙️** a vyberte **kódy chýb alebo upozornení**, ktoré vás zaujímajú (napríklad *E44 — Nárazník zaseknutý*). Zoznam je ten istý katalóg porúch, ktorý kosačka hlási, takže sa nikdy neodchýli. Stlačením **＋** pridáte kód, **✕** ho odstránite, potom **Uložiť**.
- Kódy a farba značky sú **globálne — platia pre každú kosačku**. Toto je Režim flotily: poruchy každej kosačky sa zobrazujú **naživo** na jednej zdieľanej mape a každá značka je **označená kosačkou**, ktorá ju vyvolala (prejdite kurzorom nad značku alebo na ňu ťuknite, aby ste videli, ktorá to je), takže prekrývajúce sa značky nie sú nikdy nejednoznačné.
- Označujú sa iba poruchy, ktoré nastanú **po zapnutí prekrytia** — staršie poruchy sa spätne nedopĺňajú. Vypnutie a opätovné zapnutie spustí počítanie odznova.
- Ak kosačka v okamihu vzniku poruchy **nemá aktívny satelitný fix** — je nečinná, v doku alebo práve keď sa zastavila —, značka použije **poslednú známu polohu** danej kosačky a je označená ako **približná** (prerušovaný obrys a `~` na štítku). Nikdy si polohu nevymýšľa.
- Každá označená porucha sa zapíše aj do **Denníka udalostí** s jej zemepisnou šírkou a dĺžkou, takže sa značky **po opätovnom načítaní znovu zobrazia**.
- Jedna **farba značky** pre všetky poruchy, nastavená v ⚙️ ako ostatné farby mapy, a uložená naprieč prehliadačmi. Ťuknite na značku a zobrazí sa kosačka, kód, čas a presná poloha.

### Mapa si pamätá, kde ste ju nechali *(v1.47)*

Vaše posunutie a priblíženie sa ukladajú **pre každú kosačku**, takže otvorenie Toolkitu vás
vráti tam, kde ste boli, namiesto vyskočenia na celý dvor. **Tlačidlo 🔄️** priamo pod tlačidlom
celoobrazovkového režimu obnoví pohľad znova na celý dvor.

### Náhľad uhla kosenia ✔️

Keď naraz vyberiete viac zón, náhľady uhla kosenia a krížového kosenia vykreslia **vlastný uhol
každej zóny**, namiesto vnútenia jedného spoločného uhla všetkým — takže viaczónový náhľad
šachovnice je naozaj presný.

### Výber zón na kosenie ✅

Zóny vyberáte ťuknutím na mapu.

- **Žiadne umelé obmedzenia.** Toolkit vám umožní vybrať a pokosiť **ktorúkoľvek** zónu —
  vrátane zón naprieč viacerými mapami a zón, ktoré ste práve zlúčili v oficiálnej aplikácii
  a ešte nemajú názov. Nezošedie ani neblokuje zóny ako „nedosiahnuteľné“. Zóna je kositeľná
  vždy, keď ju má **kosačka** povolenú, čo je rovnaké pravidlo, aké používa oficiálna aplikácia.
  Ak sa kosačka naozaj niekam nedostane, *ona* nahlási „Zóna nie je dosiahnuteľná“ — toto
  rozhodnutie patrí firmvéru Lymow, nie Toolkitu.
- **Premenovanie zóny — bez Bluetooth.** Vyberte jednu zónu a stlačte **Premenovať…**. Nový
  názov ide do kosačky cez cloud (rovnaký kanál, aký používa oficiálna aplikácia) a Toolkit
  **načíta mapu spätne**, aby pred oznámením dokončenia potvrdil, že sa uplatnil. Hodí sa na
  pomenovanie práve zlúčenej zóny. Premenovanie sa zobrazí aj v oficiálnej aplikácii.

Viac: **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-sk)**.

## Plávajúci ovládací panel 🧰 — týmto sa hýbe skutočná kosačka

Tri veľké tlačidlá pripnuté k spodnej časti obrazovky, takže zostávajú na mieste aj počas posúvania:

- **Kosiť / Pozastaviť / Pokračovať** — jedno tlačidlo, ktoré sleduje stav kosačky. Ak sa
  kosenie **prerušilo v polovici** — vrátila sa nabíjať alebo ju domov poslal jej vlastný návrat
  pri chybe — zobrazí sa **Pokračovať**, nie Spustiť kosenie, pretože úloha nie je dokončená.
  (Spustiť kosenie by tam začalo úplne nové kosenie a zvyšok pokosenia by zahodilo.) Kým kosačka
  **ide do stanice**, jedinou možnosťou je **Pozastaviť**.
- **🏠 Do stanice** — pošle kosačku domov a ponúkne *dobiť a pokračovať* alebo *do stanice
  a zrušiť*. Automaticky sa zmení na **⚠ Vymazať chybu**, keď má kosačka chybu, takže ju môžete
  vymazať z toho istého miesta.
- **Zrušiť úlohu** — zastaví kosenie tam, kde je, bez návratu do stanice. Zostáva dostupné pre
  nedokončené kosenie stojace v stanici, takže ho môžete zahodiť namiesto pokračovania.

Nedokončené kosenie sa zobrazí aj ako **Kosenie pozastavené** s údajom, ako ďaleko sa dostalo,
namiesto výsledku predchádzajúceho kosenia.

**Upozornenia na tejto stránke sú len pre chyby** — chyby a varovania od kosačky a pokusy
Toolkitu ich vymazať a pokračovať z nich. Bežné udalosti (kosenie spustené, zaparkované v stanici,
zapísané nastavenia) idú do **[Denníka udalostí](Advanced-Data-Tab-sk)** bez toho, aby vás vyrušovali.

Každá akcia, na ktorej záleží (Spustiť, Zrušiť, Do stanice), si najprv vyžiada rýchle potvrdenie
a potvrdenia sa zobrazujú v **strede obrazovky**, takže sa nemôžu za ničím skryť.

## Nastavenia kosenia ✂️

Tlačidlo **Nastavenia kosenia** na mape otvorí všetko o tom, *ako* kosí — výška, rýchlosť,
rozostup, rýchlosť nožov, vzor, uhol, poradie kosenia, obvodové kolá, správanie pri prekážkach —
so živým náhľadom pruhov kosenia počas ťahania posúvačov. Jedno tlačidlo **Uložiť všetky
nastavenia** zachová všetko a kosačka ich použije od nasledujúceho kosenia.

Existuje jedno pravidlo, ktoré rozhoduje o tom, či sa nastavenie uloží pre konkrétne zóny alebo
pre všetko, a oplatí sa mu porozumieť skôr, než čokoľvek zmeníte:

👉 **[Nastavenia kosenia vysvetlené](Cutting-Settings-Explained-sk)**

## Viacnásobné kosenie (dobiehanie) ⧉ 🧰

Pre vysokú alebo prerastenú trávu: pokoste vybrané zóny **niekoľkokrát v jednom behu**, každý
prejazd vo **vlastnej výške kosenia**, takže trávu znížite postupne, namiesto toho, aby ste ju
zoškrabali.

- Pod ovládacími prvkami mapy zapnite **⧉ Viacnásobné kosenie (dobiehanie)**.
- Potiahnite **Počet prejazdov** (1–9) — objaví sa toľko pruhov výšky kosenia, jeden na každý prejazd.
- Voliteľne začiarknite **Každý prejazd kosiť pod iným uhlom** pre čistejšie krížom šrafované
  dokončenie.
- **Obvod (okraj)** riadi, kedy sa pokosí okraj: **Každý prejazd** (predvolené), **Iba prvý
  prejazd** alebo **Iba posledný prejazd**.
- Každý prejazd môže niesť aj vlastný **rozostup dráh**, **rýchlosť kosenia**, **rýchlosť nožov**
  a **vzor** — nielen výšku. Každý prejazd sa nastaví na kosačke a potvrdí sa pred začiatkom
  kosenia, a ak sa prejazd nedá nastaviť, beh sa **zastaví a povie vám, ktoré nastavenie
  zlyhalo**, namiesto toho, aby ho kosil s nastaveniami predchádzajúceho prejazdu.
- Stlačte **Spustiť kosenie**. Beží **na vašom počítači** — stránku môžete zavrieť. Karta
  priebehu zobrazuje **Prejazd X/N** a celkové percento.
- **Medzi prejazdmi neide domov.** Kosačka sa bežne vráti do stanice v okamihu, keď kosenie
  skončí; medzi prejazdmi táto cesta nič nepokosí, takže Toolkit nadviaže ďalší prejazd tam, kde
  kosačka stojí. Ak je batéria naozaj slabá, smie sa ako obvykle ísť nabiť.
- Vaša uložená výška kosenia a uhol sa **automaticky vrátia späť**, keď beh skončí alebo sa zruší.

## Použiť viac máp 🧩 🧰

Preložte zóny inej uloženej mapy cez aktuálnu, ťuknite na zóny naprieč **oboma** mapami v poradí,
v akom chcete, a pokoste ich všetky v jednom behu. Obe mapy musia používať rovnakú stanicu
a základňu RTK, aby sa zarovnali. Oficiálna aplikácia nedokáže kosiť naprieč mapami vôbec.
Pozrite **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-sk)**.

## Bezpečnosť pri viacerých kosačkách 🔒 🧰

Ak máte viac ako jednu kosačku, mapa každej kosačky sa udržiava oddelene. Prepnutie kosačiek
zobrazí **„Načítava sa aktuálna mapa tejto kosačky…“**, kým nedorazí vlastná živá mapa danej
kosačky, takže sa príkaz nikdy nemôže odoslať proti mape inej kosačky — čo by mohlo spôsobiť, že
robot stratí svoju polohu.

## Dokončenie, história a upozornenia 🧰

- **Presné dokončenie.** Keď kosenie skončí, Toolkit prečíta **vlastnú záverečnú správu o úlohe**
  od kosačky — takže dostanete presné percento dokončenia a to, či kosenie **Dokončené** alebo
  bolo **Zrušené**, nie odhad. Každé dokončené kosenie (percento, plocha, čas behu) sa uloží do
  vašej histórie.
- **Upozornenia** v okamihu, keď kosačka začne kosiť, pozastaví sa, pokračuje, mieri späť do
  stanice alebo začne nabíjať — plus vlastné výstrahy kosačky, ako zistený dážď → návrat do
  stanice, problém s nabíjaním a dostupný nový firmvér.

## Živá diagnostika 🧰

Pod mapou: **stav motora a nožov** (prehriatie, zaseknutie/odpor, nadprúd, uviaznutie,
zdvihnutie/naklonenie) v zrozumiteľnej reči, plus údaje **RTK/GPS** a **siete/mobilnej siete**.
Celá sada je v **[Rozšírených údajoch](Advanced-Data-Tab-sk)**.
