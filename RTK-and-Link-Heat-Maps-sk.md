🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# Teplotné mapy RTK a spojenia

Dve nezávislé teplotné vrstvy na mape, každá s vlastnými nastaveniami ⚙️. Zobrazte jednu, obe alebo žiadnu. Sú 🧰 iba v Toolkite, budujú sa z **každého kosenia, ktoré vykonáte**, a nepridávajú **žiadne ďalšie využitie cloudu** — dáta už aj tak tečú.

Odpovedajú na dve rôzne otázky a vedieť, ktorá je ktorá, ušetrí veľa hádania.

## Najprv dve veci, ktoré sa môžu pokaziť

Vaša kosačka sa lokalizuje pomocou **RTK GPS**: dostáva satelitné signály *a zároveň* prúd korekcií z vašej **základňovej stanice RTK**, posielaný cez **rádiové spojenie LoRa**. Fungovať musia obe.

| Vrstva | Otázka, na ktorú odpovedá | Typická príčina zlého miesta |
|---|---|---|
| 🛰 **Teplotná mapa presnosti** | *Vidí tu kosačka na oblohu dostatočne dobre?* | Stromy, budovy, ploty, signál odrážajúci sa od stien |
| 📡 **Teplotná mapa spojenia** | *Počuje tu kosačka ešte základňovú stanicu?* | Vzdialenosť, terén, stena alebo svah medzi základňou a kosačkou |

**Kosačka, ktorá zablúdi mimo hraníc, má zvyčajne problém so spojením, nie s presnosťou.** Keď rádiové spojenie vypadne, korekcie prestanú prichádzať a poloha sa začne odchyľovať.

## 🛰 Teplotná mapa presnosti

Farebná mriežka zobrazujúca, aký dobrý je **satelitný (RTK) fix polohy** na vašom pozemku — presný / zhoršený / slabý.

Použite ju na:

- **Umiestnenie základne RTK.** Presuňte ju, pokoste, porovnajte. Toto je najrýchlejší spôsob, ako nájsť naozaj lepšie miesto namiesto hádania.
- **Nájdenie problémových kútov** — toho jedného záhona pod stromami, kde je vždy nepokojná.
- **Rozhodnutie, kde limity uvoľniť alebo sprísniť** (nižšie).

## 📡 Teplotná mapa spojenia

Aké zdravé je **rádiové spojenie základňa ↔ kosačka** na každom mieste. Toto je tá, ktorá nájde **zóny bez komunikácie** a skutočné **limity dosahu a terénu** vašej zostavy.

Ak je vzdialený kút tu trvalo červený, žiadne ladenie GPS nepomôže — kosačka tam svoju základňu nepočuje. Presuňte základňu vyššie alebo viac do stredu, alebo sa zmierte s tým, že ten kút si vyžaduje iný prístup.

## Ako ich čítať

- Obe kladú **väčšiu váhu na nedávne prejazdy**, takže **trvalá** mŕtva zóna jasne vynikne, kým jednorazový výkyv vybledne. Je to zámerné — zabráni to tomu, aby jedno zlé popoludnie natrvalo poškvrnilo mapu.
- **Prejdite kurzorom kdekoľvek** a prečítate si presné čísla pre dané miesto.
- **Vyberte si vlastné farby** pre každé pásmo z palety — žiadne zadávanie hexadecimálnych kódov.
- Vykresľujú sa iba **tam, kde kosačka skutočne jazdila**. Prázdne oblasti znamenajú, že zatiaľ nie sú žiadne dáta, nie dobré dáta.

## 📡 Automatický denník výpadkov 🧰

Ak vaša kosačka **náhodne stratí spojenie RTK a prejde do režimu offline** — a potom sa po minútach vráti, niekedy po tom, čo zablúdila mimo hraníc — toto to za vás zachytí.

Toolkit **sám zaznamenáva každý výpadok a obnovenie**, spolu s:

- **časovou značkou**
- **miestom**, kde k tomu došlo
- **hodnotami spojenia** v danom čase

Zriedkavý, náhodný výpadok sa tak zachytí **bez toho, aby ste sedeli a sledovali diagnostickú obrazovku a čakali naň**. Prečítate si to v časti **Teplotná mapa spojenia ⚙️**.

Toto je tá najužitočnejšia vec, ktorú priložiť pri hlásení problému „kosačka mi stále vypadáva do offline“.

## 🛰 Limity presnosti RTK pre jednotlivé zóny 🧰

Môžete nastaviť, **aký presný musí byť fix GPS, kým Toolkit kosačku pozastaví** — a nastaviť to **samostatne pre každú zónu alebo prechod**.

Prečo na tom záleží: jeden globálny prah vás núti do nemožnej voľby, ak je váš pozemok rôznorodý. Prísny dosť pre pruh vedľa cesty znamená, že kosačka sa na otvorenom poli neustále zastavuje; voľný dosť pre pole znamená žiadnu skutočnú ochranu tam, kde na nej záleží.

Takže:

- **Voľnejší** v otvorených priestoroch, kde je chvíľková odchýlka neškodná.
- **Prísnejší** blízko cesty, zrázu, jazierka alebo záhona.
- Tam, kde sa zóny **prekrývajú**, platí **najprísnejší** limit.
- Existuje **okruh okolo stanice, kde sa kontrola preskočí**, pretože fix je priamo pri stanici zvyčajne slabý — bez tejto tolerančnej zóny by ochrana kosačke zabránila vôbec niekedy vyraziť.

**Ako nastaviť limit:** **najprv** vyberte zóny alebo prechody na mape, potom otvorte ⚙️, nastavte hodnotu a stlačte **Uložiť limit na vybrané**. Uložené položky zobrazujú odznak 📍, keď na ne na mape prejdete kurzorom. **Zrušiť prepísanie na vybraných** ich vráti na globálny limit. Keď nie je nič vybrané, hodnota, ktorú nastavíte, *je* globálny limit.

### Nastavovanie čísel

Limit a okruh okolo stanice používajú **tlačidlá ▼ ▲ s poľom, do ktorého môžete písať**, nie posuvník. Podržaním tlačidla sa pohybujete rýchlo; veľkosť kroku je jemnejšia, čím je číslo menšie, takže na 0,05 m sa trafíte rovnako ľahko ako na 87 m — čo by posuvník pokrývajúci celý rozsah nikdy nedokázal, najmä prstom.

**Oba idú až do 100 m.** Pre trávnik to znie absurdne a pre trávnik to absurdné aj je. Existuje to pre stanice vnútri garáže, stodoly alebo schované za domom, kde kosačka môže hlásiť *desiatky metrov* neistoty, kým necúva von na otvorené priestranstvo. Nastaviť taký vysoký limit v podstate znamená povedať „tu nechráň“ — čo je presne správne na mieste, kde sa kosačka aj tak orientuje podľa kamery.

> **Ak ste niekde nastavili voľný limit a aj tak sa pozastavuje**, uistite sa, že máte verziu v1.39 alebo
> novšiu. Predtým veľmi zlé meranie spôsobilo, že Toolkit zvažoval naraz väčšinu vášho pozemku
> a potom uplatnil najprísnejší limit, aký kdekoľvek našiel — takže voľný limit, ktorý ste nastavili pre to konkrétne
> miesto, sa nikdy nemohol prejaviť. Vyhráva limit pre miesto, kde sa kosačka práve teraz naozaj nachádza.

## 📡 Pozastavovanie podľa spojenia (LoRa) pre jednotlivé zóny 🧰

Rovnaká myšlienka, uplatnená na **rádiové spojenie** — a pre väčšinu ľudí je toto tá užitočnejšia.

Mŕtve miesta LoRa sledujú **terén**, nie váš trávnik. Za kôlňou, dolu svahom, za kamenným múrom: spojenie tam vypadne zakaždým a na mnohých z týchto miest kosačka naďalej výborne sleduje polohu podľa kamery. Zastaviť tam kosenie nie je bezpečnosť, je to len prerušenie. No o dve zóny ďalej, vedľa cesty, je prerušené spojenie naozaj dôvodom zastaviť.

Takže každú zónu a prechod možno nastaviť na jedno z troch správaní:

| Správanie | Čo sa tam stane |
|---|---|
| **Pozastaviť bežne** (predvolené) | Používa vaše globálne nastavenie ochrany spojenia |
| **Iba pri úplnom výpadku** | Skutočný výpadok stále pozastaví; len *slabé* spojenie sa **tu** ignoruje |
| **Tu nikdy nepozastaviť** | Ochrana spojenia je pre toto miesto úplne vypnutá |

- Vyberte zóny/prechody na mape, otvorte 📡 **Teplotná mapa spojenia ⚙️**, zvoľte správanie a stlačte **Uložiť správanie na vybrané**. Uložené miesta zobrazujú pri prejdení kurzorom odznak 📡.
- Tam, kde by kosačka mohla byť naraz vo viacerých, platí **najprísnejšia** voľba — výnimka nikdy neprebije prísnejšieho suseda.
- Nastavenie pre jednotlivú zónu môže byť vždy len *voľnejšie* než vaše globálne, nikdy nie prísnejšie.
- **Preskočiť blízko stanice** funguje aj tu, z rovnakého dôvodu ako ochrana presnosti: stanica v budove je trvalé mŕtve miesto a pozastavenie tam nechá kosačku uviaznutú na jedinom mieste, z ktorého musí vedieť vyjsť.

> **Začnite úzko.** Vyňmite to konkrétne mŕtve miesto, ktoré ste potvrdili na teplotnej mape spojenia — nie
> celú polovicu pozemku. Ochrana existuje preto, že kosačka, ktorá stratí korekcie, môže zablúdiť mimo
> hraníc, a každá výnimka je miesto, kde sa to stať nemôže.

Ochrany, ktoré na základe všetkého tohto konajú — pozastavujú a obnovujú kosenie — sú na stránke **[Bezpečnostné ochrany a automatické obnovenie](Safety-Guards-and-Auto-Recovery-sk)**.

## Praktický postup

1. **Koste normálne týždeň či dva.** Nechajte obe teplotné mapy zaplniť sa.
2. **Najprv sa pozrite na teplotnú mapu spojenia.** Akákoľvek trvalo zlá oblasť je problém s umiestnením základne alebo s terénom — vyriešte to skôr, než začnete ladiť čokoľvek iné.
3. **Potom sa pozrite na teplotnú mapu presnosti.** Trvalo slabé miesta pod stromami alebo vedľa domu sú fyzika; naplánujte to okolo nich.
4. **Nastavte limity presnosti pre jednotlivé zóny** — prísne tam, kde je chyba drahá, voľné tam, kde nie je.
5. **Vyňmite potvrdené mŕtve miesta LoRa** — tie, ktoré teplotná mapa spojenia zakaždým ukazuje červené a kde viete, že kosačka pokračuje v poriadku. Najprv použite *Iba pri úplnom výpadku*; po *Tu nikdy nepozastaviť* siahnite len tam, kde ani úplný výpadok nespôsobuje problémy.
6. **Zapnite ochrany** v okne ⚙️ každej tepelnej mapy, aby kosačka naozaj pozastavila namiesto kosenia naslepo. Každá
   ochrana funguje sama o sebe — v Nastaveniach nemusí byť nič zapnuté a okno naživo ukazuje, čo ochrana vidí a čo by
   urobila.
7. **Skontrolujte denník výpadkov** po každom incidente „zase to spadlo do offline“.

## Súvisiace

- Živé čísla a záznamník RTK: **[Rozšírené údaje](Advanced-Data-Tab-sk)**
- Čo pozastavuje a obnovuje kosenie: **[Bezpečnostné ochrany](Safety-Guards-and-Auto-Recovery-sk)**


## 🛰 Oblasti Float a bez fixu *(v1.46)*

Dve ďalšie farby vedľa troch farieb presnosti, zapínané spoločne pomocou **Zobraziť oblasti Float / bez fixu**. Odpovedajú na inú otázku než farby presnosti: nie *aký tesný bol fix*, ale *bol vôbec nejaký použiteľný fix*.

- **Fix Float** — kosačka tam dosiahla len čiastočný fix, zhruba 40 cm namiesto centimetrov. Zvyčajne stromy, stena alebo strecha, ktoré jej obmedzujú výhľad na oblohu.
- **Bez fixu** — žiadne RTK riešenie: buď vôbec nič zo satelitov, alebo len bežné GPS,
  presné na metre — na kosenie až po hranicu rovnako nepoužiteľné.

**Miesta bez fixu sa pred verziou v1.46 nikdy nezaznamenávali.** Nemajú žiadne meranie presnosti, ktoré by sa dalo uložiť, takže ich mapa jednoducho vypustila — čo znamenalo, že tá jedna vec, ktorú sa najviac oplatilo vidieť, bola tou jedinou chýbajúcou. Teraz sa zaznamenávajú a **neovplyvňujú** priemerné ani najhoršie hodnoty presnosti zobrazené v nastaveniach teplotnej mapy, pretože presnosť nikdy nemerali.

Tieto dve farby sa vykresľujú **navrch** farieb presnosti, takže miesto bez fixu nikdy nie je skryté pod niektorou z nich. Fungujú aj samostatne: vypnite teplotnú mapu presnosti a tieto nechajte zapnuté, a zobrazia sa iba oblasti Float a bez fixu.
