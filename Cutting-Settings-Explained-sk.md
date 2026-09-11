🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Nastavenia kosenia — vysvetlené

Otvorte **Nastavenia kosenia** z mapy na **[karte Prehľad](Overview-Tab-sk)**. Všetko sú
posuvníky (jednoduché na telefóne), so **živým náhľadom uhla kosenia**, ktorý počas ťahania kreslí kosené pruhy
na vaše zóny.

Jedno tlačidlo **Uložiť všetky nastavenia** uloží celý panel a vaše voľby sa **zapamätajú** —
neskočia späť na staré hodnoty a prežijú aj čerstvý prehliadač.

> **Nič tu nemení kosenie, ktoré už beží.** *(v1.47.1)* Kosačka si tieto
> nastavenia uloží a použije ich od **nasledujúceho** kosenia — takto stroj funguje, nie je to obmedzenie
> Toolkitu. Ak chcete vyskúšať iné nastavenie na tráve, ktorú kosíte práve teraz: kosenie zastavte, uložte a
> spustite ho znova. Staršie verzie mali tlačidlo **Použiť na kosačku**, ktoré naznačovalo opak; bolo
> odstránené spolu s rozdelením na „živé“ a „mapové“ nastavenia.

---

## 🔑 Jedno pravidlo, ktoré rozhoduje, kam nastavenie pôjde

> **Nič nevybrané → nastavenia sú GLOBÁLNE, pre všetky zóny.**
> **Zóny vybrané na mape → iba hodnoty, ktoré sa LÍŠIA od globálnych, sa stanú vlastnými
> nastaveniami týchto zón.** Všetko ostatné sa naďalej riadi globálnymi.

To isté pravidlo používa aj oficiálna aplikácia. Vzťahuje sa na výšku, rýchlosť, uhol, vzor, krížové kosenie,
rozostup, obvod a nastavenia prekážok.

**Uloženie globálnych nastavení, kým sú niektoré zóny prispôsobené, sa spýta, čo urobiť** *(v1.51.7)*:
**Ponechať vlastné** — každá zóna si ponechá iba hodnoty, ktoré si prispôsobila; každé iné nastavenie v každej
zóne sa riadi novým globálnym. **Prepísať zóny** — vlastné nastavenia zón sa v kosačke vymažú, takže
všetky zóny použijú globálne, a okno s výsledkom ukáže, čo si kosačka naozaj ponechala.

**Toolkit a oficiálna aplikácia zdieľajú jednu sadu nastavení.** Obe čítajú a zapisujú tú istú
globálnu konfiguráciu a konfigurácie jednotlivých zón v kosačke a posledné uloženie vyhráva, pre každú zónu. Globálne uložené
v Toolkite sa zobrazí v aplikácii; globálne zmenené v aplikácii Toolkit prevezme pri nasledujúcom
odoslaní mapy z kosačky.

Zóny s odlišnými nastaveniami **kosia spolu v jednom behu** — každá zóna nesie svoje vlastné nastavenia
v kosačke, takže beh netreba deliť.

Nastavenia jednotlivých zón sú ✅ **uložené v kosačke**: rozostup dráh, vzor, uhol krížového kosenia, poradie
kosenia, obvodové kolá a smer, kolá zakázaných zón, detekcia prekážok, sledovanie okraja, vonkajšie
vybíjanie, výška kosenia, rýchlosť kosenia a rýchlosť nožov — všetko sa uloží do zóny, ktorú ste vybrali. Zóny, ktoré ste
neprispôsobili, sa riadia vašimi globálnymi nastaveniami a menia sa s nimi. **Sken konfigurácie mapy**
(Nastavenia → Rozšírené) pre každú zónu vypíše, čo si ukladá sama a s čím bude kosiť.

---

## Nastavenia kosenia ✅

Toto sú skutočné nastavenia kosačky, takže ich vidí aj oficiálna aplikácia Lymow. Všetky sa použijú od
vášho nasledujúceho kosenia.

| Nastavenie | Poznámky |
|---|---|
| **Výška kosenia** | Výška mechanizmu. |
| **Rýchlosť kosenia** | Ako rýchlo jazdí počas kosenia. |
| **Rozostup dráh** | **25 / 30 / 35 cm** — hodnoty, ktoré kosačka akceptuje. |
| **Rýchlosť nožov** | **Eco · Standard · Power · Turbo**, zobrazené ako štyri tlačidlá s vaším nastavením zvýrazneným *(v1.47.1)* — pozri nižšie. |

**Jazda prechodmi** sídli na spodku panela pod vlastným nadpisom: **výška mechanizmu v prechode**,
**detekcia prekážok v prechode** (predvolene **Inteligentná**) a **zdvihnúť všesmerové kolieska**. Tieto nastavujú
samotné prechody, takže platia pre celý stroj — použijú sa bez ohľadu na to, či máte vybrané zóny.
Ukladá ich Toolkit a **znova sa použijú pri každom spustení kosenia**, takže sa nemôžu potichu vrátiť na
predvolené hodnoty kosačky.

### Rýchlosť nožov je úroveň, nie otáčky

Kosačka akceptuje **štyri úrovne nožov** — **Eco**, **Standard**, **Power** a **Turbo**. Od
verzie v1.47.1 sú to štyri tlačidlá naprieč panelom s tým, na ktoré ste nastavení, zvýrazneným, takže svoju
rýchlosť nožov vidíte bez toho, aby ste čokoľvek otvárali.

Toolkit zámerne zobrazuje iba názvy. Staršie verzie ponúkali číslo otáčok (3000 – 6000),
ktoré kosačka orezala na svoje maximum — čo znamenalo, že nôž bežal **stále na Turbo**
bez ohľadu na to, čo ste nastavili. To je opravené; ak ste otáčky nastavili v starej verzii, prevedú sa
na zodpovedajúcu úroveň.

(**Namerané** otáčky, na ktorých sa nôž naozaj otáča, sú samostatný, skutočný údaj — sú v
diagnostike **[Rozšírené údaje](Advanced-Data-Tab-sk)**.)

### Rýchlosť nožov pre jednotlivé zóny ✅

Úroveň nožov môžete nastaviť **pre každú zónu** a uloží sa v kosačke spolu s ostatnými nastaveniami
tejto zóny, pripravená na nasledujúce kosenie tejto zóny.

---

## Nastavenia mapy ✅ *(uložené do mapy, keď nie sú vybrané žiadne zóny)*

Tieto sa zapisujú do samotnej mapy, rovnako obozretne, ako to robí oficiálna aplikácia:

> **Kosačka musí byť nečinná** a **zapíše sa iba to, čo ste zmenili** (načítať-zlúčiť-zapísať) — takže
> uloženie jedného nastavenia nemôže náhodou vynulovať ostatné.

| Nastavenie | Možnosti |
|---|---|
| **Uhol kosenia** | **Optimalizovaný**, alebo pevný uhol 0 – 180° |
| **Uhol krížového kosenia** | Uhol kríženia, ktorý používa Šachovnica |
| **Farba maľby krížového kosenia** | Farba, ktorou mapa vykresľuje krížový prejazd (v1.47) |
| **Priehľadnosť krížového kosenia** | Ako priehľadná je táto farba, aby ste mohli porovnať oba prejazdy (v1.47) |
| **Rozostup dráh** | **25 / 30 / 35 cm** (hodnoty, ktoré kosačka akceptuje) |
| **Poradie kosenia** | **Najprv vnútro**, **Najprv okraj**, alebo **Iba vnútro** |
| **Obvodové kolá** | Koľko okrajových kôl |
| **Smer obvodu** | **V smere hodinových ručičiek**, **Proti smeru hodinových ručičiek**, alebo **Náhodne** |
| **Kolá okolo zakázaných zón** | Kolá okolo zakázaných oblastí |
| **Vyhýbanie sa prekážkam** | Zapnuté/vypnuté |
| **Detekcia prekážok na obvode** | Zapnuté/vypnuté |
| **Sledovanie okraja** | **Presné** alebo **Posun** |
| **Vybíjanie mimo stanice** | Zapnuté/vypnuté |

**Každé z týchto sa po zápise v kosačke potvrdí** — vrátane nastavení nastavených na
ich hodnotu „vypnuté“ alebo nulu. Na tom záleží: tie sa kedysi cestou do kosačky potichu zahadzovali,
takže voľba „Najprv okraj“ (alebo vypnutie niečoho) sa zdala uložená, ale nikdy sa
reálne neuplatnila. Ak sa zápis nepotvrdí, Toolkit vám to povie namiesto toho, aby tvrdil úspech.

---

## 🎨 Vzor kosenia ✅

| Vzor | Čo robí |
|---|---|
| **Cikcak** | Štandardné tam a späť. |
| **Šachovnica** | Krížové kosenie / šachovnicový vzor — dva krížiace sa prejazdy pod vami zvoleným uhlom kríženia. |
| **Adaptívny cikcak** | Cikcak, ktorý sa prispôsobuje tvaru zóny. |

Šachovnicový vzor sa odosiela s presnou kombináciou nastavení, ktorú kosačka potrebuje, aby oba
krížiace sa prejazdy položila správne — overené na skutočnom stroji. Ak vám Šachovnica predtým nikdy
nefungovala, toto je dôvod.

### Zobrazenie toho, čo krížový prejazd pokryl *(v1.47)*

Krížové kosenie kosí tú istú zónu **dvakrát, v dvoch smeroch**. Oba sa kedysi maľovali rovnakou
zelenou, takže sa nedalo zistiť, či druhý prejazd nevynechal pruh.

Krížový prejazd sa teraz maľuje **vlastnou farbou** — predvolene oranžovou — navrch prvého.
Všade tam, kam sa ešte nedostal, sa pod ním stále zobrazuje pokosené, takže vynechané miesto vynikne, kým
sa s ním ešte oplatí niečo urobiť.

Farba aj **jej priehľadnosť** sídlia hneď vedľa políčka **Krížové kosenie**, tu aj
v paneli viacnásobného kosenia. Je to jedno nastavenie: zmeňte ho na jednom mieste a druhé sa prispôsobí. Znížte
priehľadnosť, aby ste cez druhý prejazd videli prvý a porovnali ich.

Obe farby zostanú na mape aj po kosení — po dokončenom kosení, po zrušenom aj po návrate
do stanice. Spustenie nového kosenia vymaže maľbu **iba pre zóny, ktoré toto kosenie naozaj pokosí**;
všetko ostatné zostane tak, ako ste to nechali. Tlačidlo 🗑️ stále vymaže všetko pre danú kosačku.

> **Opravené vo v1.47.1:** na v1.47.0 sa táto farba mohla objaviť pri kosení, ktoré **nebolo** krížové —
> mapa maľovala zelenou, ako kosačka kosila, a potom časť za strojom prefarbila na oranžovú.
> Bežnú hranicu prejazdu (z vnútra na obvodové kolá alebo prechod na nasledujúcu
> zónu) považovala za začiatok krížového prejazdu. Krížová farba sa teraz používa len tam, kde je zóna
> naozaj nastavená na krížové kosenie. Ak z toho máte oranžovú, po aktualizácii sa sama vymaže — vaše
> pokrytie to neovplyvní.

---

## ⧉ Viacnásobné (dobiehacie) kosenie 🧰

Pre vysokú alebo prerastenú trávu — pokoste tie isté zóny v jednom behu niekoľkokrát a znižujte trávu
postupne, namiesto toho, aby ste ju oholili. Úplné podrobnosti na stránke **[karta Prehľad](Overview-Tab-sk)**.

**Každý prejazd nesie svoje tri vlastné nastavenia:**

| Na prejazd | |
|---|---|
| **Výška kosenia** | ako nízko tento prejazd ide |
| **Rýchlosť kosenia** | pomalšie kosí lepšie v hustej tráve a je šetrnejšie k motoru noža |
| **Rýchlosť nožov** | Eco / Standard / Power / Turbo pre tento prejazd |
| **Rozostup dráh** | ako ďaleko od seba tento prejazd kladie svoje dráhy (25/30/35 cm) — jazdite širšie na začiatku, aby ste odstránili hlavnú masu, a hustejšie pri dokončení |

Takže dvojprejazdový beh sa môže prvým prejazdom plaziť na Turbo a 4" a potom dokončiť rýchlejšie a tichšie
na 2". Vaše bežné nastavenia sa po skončení behu automaticky vrátia.

**Zóny väčšie ako jedno nabitie fungujú.** Ak sa batéria minie uprostred prejazdu, kosačka zadokuje,
dobije sa a tento prejazd dokončí sama (jej správanie Automatické dobitie a pokračovanie) — beh sa podrží
a nasledujúci prejazd sa odošle až vtedy, keď aktuálny prejazd naozaj skončí. Prehľad počas čakania zobrazuje
„Prejazd 1 z 2 podržaný — dobíja sa“. Ak je Automatické dobitie a pokračovanie na kosačke vypnuté,
beh čaká pri stanici, kým nedokončený prejazd nevyužijete sami.

### Krížové kosenie prejazdu

Nastavte ho **priamo v paneli viacnásobného kosenia**, pod Obvodom (okrajom) — zaškrtnite **Pridať krížový
(šachovnicový) prejazd** a zvoľte:

- **Iba posledný prejazd** — obvyklá voľba. Bežné prejazdy znižujú trávu; dokončovací prejazd je
  krížový na vašej konečnej výške.
- **Iba prvý prejazd**
- **Každý prejazd**

Uhol kríženia sa nastavuje rovno tam. Krížový prejazd sa automaticky prepne na **Optimalizovaný** uhol
kosenia, pretože šachovnicový vzor to na tejto kosačke potrebuje — pevný uhol spôsobí, že pokosí
jeden prejazd a zadokuje. Váš bežný vzor sa po skončení behu obnoví.

**Uhol kosenia bežného prejazdu** umožňuje nekrížovým prejazdom použiť pevný uhol aj počas
krížového kosenia a **Každý prejazd kosiť pod iným uhlom** rozprestrie prejazdy *od* vášho uhla (nie
od 0°). Toto políčko je nedostupné iba vtedy, keď nie je od čoho otáčať — Optimalizovaný uhol bez
krížového prejazdu.

## 🔄 Upravovať posun uhla kosenia — nikdy neklaďte tie isté pruhy dvakrát 🧰

Vedľa **Viacnásobného kosenia** na karte Mapa je **Upravovať posun uhla kosenia**. Zapnite ho a kosačka
**po každom dokončenom kosení mierne posunie uhol kosenia**, takže nikdy nekosí dvakrát po sebe rovnakým
smerom — výsledok sa vyrovná a vyjazdené koľaje sú menej pravdepodobné.

Funguje **pre každú zónu, presne ako každé iné nastavenie kosenia**: **vyberte zóny** na mape, ak ho
chcete nastaviť len pre tie zóny, alebo **nevyberajte nič** a nastavte **predvolenú hodnotu pre všetky
ostatné zóny**. Zóna, ktorú ste si prispôsobili, má vždy prednosť pred predvoleným nastavením.

- **Otočiť každé kosenie o** — o koľko stupňov sa každé kosenie posunie (**1–179°**). Uhol sa pri 180° preklápa.
- Zóna nastavená na **Optimalizovaný** sa otáča od smeru, ktorý by kosačka zvolila, takže sa menia
  aj zóny s automatickým uhlom.
- Zóny so vzorom **Šachovnica** a **Adaptívny cikcak** zostávajú bezo zmeny — tieto vzory si volia
  smer samy.
- **Vynulovať otáčanie** vráti každú dotknutú zónu na jej pôvodný uhol; otáčanie potom pokračuje odtiaľ.

Spúšťa sa **namiesto** dobiehacieho viacnásobného kosenia, nie súbežne s ním.
**[Plánovač](Calendar-and-Scheduling-sk)** má rovnakú myšlienku pre opakované kosenia: **Otáčať uhol
kosenia každý beh** teraz umožňuje zvoliť otočenie pre každý beh (1–179°) namiesto pevných 30°.

## Praktické recepty

**„Tráva sa mi rozrástla.“**
Viacnásobné kosenie, 3 prejazdy, výšky klesajúce nadol (napr. vysoká → stredná → vaša bežná výška), zaškrtnite
*Každý prejazd kosiť pod iným uhlom*, Obvod = *Iba posledný prejazd*.

**„Chcem pruhy, ktoré do trávnika nevyšliapu vzor.“**
Na karte Mapa zapnite **Upravovať posun uhla kosenia** a zvoľte, o koľko stupňov posunúť každé kosenie;
alebo pri naplánovaných koseniach použite v **[plánovači](Calendar-and-Scheduling-sk)** voľbu **Otáčať uhol
kosenia každý beh** s otočením, ktoré chcete.

**„Jedna zóna je hrubá a jedna je výkladná skriňa.“**
Vyberte hrubú zónu → nastavte vyššiu výšku kosenia, nôž Power, širší rozostup → Uložiť. Nevyberte
nič → nastavte svoje bežné nastavenia ako globálnu predvoľbu → Uložiť (na výzvu zvoľte **Ponechať vlastné**).
Obe zóny sa pokosia v jednom behu, každá s vlastnými nastaveniami.

**„Pri okraji to oholí.“**
Skúste **Sledovanie okraja: Posun** a menej obvodových kôl a skontrolujte výšku kosenia práve
v tejto zóne.

**„Šachovnicový vzhľad sa neukazuje.“**
Vzor = **Šachovnica** a nastavte **uhol krížového kosenia** zreteľne odlišný od hlavného uhla
kosenia (najlepšie vyzerá 45 – 90° rozdiel).


## V náhľadoch sa zobrazuje vzor, ktorý ste nikdy nevybrali?

Kosačka si drží svoje nastavenia, kým ich niečo neprepíše — takže krížové kosenie, ktoré ste nastavili dávno
(v Toolkite alebo v oficiálnej aplikácii), môže byť v kosačke stále ULOŽENÉ, aj keď ho nič
v Toolkite nevyberá. Od verzie v1.51.1 náhľady a políčko vzoru tento uložený
stav zobrazujú pravdivo. Vymažete ho takto: zrušte výber všetkých zón, otvorte Parametre kosenia, zvoľte **Cikcak**,
**Uložiť** — kosačka sa prepíše a každý náhľad sa natrvalo vyčistí.
