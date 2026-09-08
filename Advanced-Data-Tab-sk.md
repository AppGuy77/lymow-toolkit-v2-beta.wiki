🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt)

# 📜 Karta Rozšírené údaje

Všetko pokročilé na jednom mieste, v rozbaľovacích sekciách. Nič z toho nie je potrebné pre
bežné kosenie — ale práve sem sa pozriete, keď sa niečo pokazí, a práve toto tvorí
dobré hlásenie chyby.

## História kosenia a celkové súčty za celú dobu 🧰

Vaše dokončené kosenia a priebežné súčty: pokosená plocha, strávený čas, dokončené kosenia.

**Stiahnite si to.** Sekcia História kosenia má **Rozsah exportu** — Dnes, Tento týždeň, Posledných 30 dní, Všetko, alebo vlastný od/do — s **📋 Copy · ⬇ CSV · ⬇ TXT**. Súbor je usporiadaný do troch častí: vaše **celkové súčty za celú dobu**, **každé kosenie** v danom rozsahu (dátum, zóny, plocha, %, čas a spotrebovaná batéria) a **rozpis podľa zón**. Nastavenia podľa zón zodpovedajú vášmu **aktuálnemu** nastaveniu mapy, pretože kosačka ukladá, ktoré zóny každé kosenie pokosilo, a jeho plochu/čas/%, ale nie nastavenia, ktoré vtedy použila. Veľký export **Všetko** načíta celú históriu z cloudu, takže to môže chvíľu trvať — tlačidlá zobrazia ukazovateľ priebehu a zostanú neaktívne, kým nie je súbor pripravený, takže stačí jedno ťuknutie.

## Živá diagnostika 🧰

- **Motor a nože** — problémy s pohonom a nožmi, ktoré kosačka hlási, jednoducho a zrozumiteľne:
  prehriatie, zaseknutie/odpor, nadprúd, uviaznutie, zdvihnutie/naklonenie. Nájdete tu aj teplotu motora a
  odoberaný prúd; vysoký prúd znamená, že motor s niečím zápasí.
- **Počítač s Toolkitom** — voľné miesto na disku, kde sú dáta Toolkitu, naživo. Pod 2 GB sčervenie: v Home
  Assistante je to hranica, pod ktorou sa už neponúkajú aktualizácie doplnkov a databáza môže zlyhať. Tento panel
  sa otvorí, aj keď sa vlastná stránka Úložisko v Home Assistante neotvorí.
  Hlási aj to, keď je disk **iba na čítanie** (Linux to urobí po chybe disku – disk môže zlyhávať): nič sa potom
  nedá uložiť a príkazy kosačke sa stále odosielajú, ale hlásia, že sa neuložila žiadna záloha.
- **RTK / GPS** — kvalita fixu (Bez fixu / Float / RTK fixed) ako verdikt Toolkitu z príznaku polohovania kosačky a z čerstvého vlastného údaja RTK prijímača (poznámka hovorí, ktorý rozhodol, keď sa nezhodnú), vodorovná presnosť v metroch, sledované satelity podľa pásma, odstup signálu od šumu a vek korekčných dát zo základne (nižší je čerstvejší a lepší).
- **Sieť / mobilná sieť** — na akom spojení kosačka je, názov a signál Wi-Fi, signál LTE, stav
  SIM.
- **„Všetko“** — každá hodnota, ktorú kosačka posiela, v surovej podobe. Užitočné, keď vás niekto
  požiada skontrolovať niečo konkrétne.

Prejdite kurzorom na **?** vedľa ktorejkoľvek hodnoty a zobrazí sa jednoduché vysvetlenie, čo znamená.

## 🔋 Batéria a nabíjanie *(v1.46, prepracované vo v1.49)*

Batéria robí tri rôzne veci a až do v1.49 tento denník videl len jednu z nich. Vedel, či sa kosačka
nabíja, takže **všetko ostatné sa zaznamenávalo ako státie na stanici** — vrátane
dokončených kosení. Beh, ktorý za dve hodiny spotreboval 63 % batérie, sa zobrazil ako *„Na
stanici, nenabíja sa — 99 % → 36 %“* a ťahal so sebou aj údaj o vybíjaní pri zaparkovaní.

Kosenie, dobíjanie a státie na stanici sú teraz tri samostatné veci.

**Kosenie** — jedna cesta preč od stanice, od jej opustenia až po návrat, vrátane cesty domov
a akéhokoľvek diaľkového riadenia. Ukazuje, čo tá cesta stála: spotreba batérie za hodinu a **koľko
trávnika za to získala**, vo vašich vlastných jednotkách. Práve toto posledné číslo sa oplatí sledovať
počas sezóny — klesajúca plocha pokosená na každé percento batérie je spôsob, akým sa tupé nože,
hustý porast alebo starnúca batéria prejavia skôr, než vás prekvapia.

**Dobíjanie** — jedno doplnenie, od percenta, pri ktorom kosačka zadokovala, až po plné nabitie, na
jednom riadku. Zadokovaná Lymow sa nenabije naplno a neskončí: klesne o pár percent, sama sa dobije,
a tak znova a znova, často desiatky ráz za deň. Skutočné doplnenie je rozprestreté cez mnoho takýchto
cyklov, preto sa opäť poskladajú dokopy — vrátane medzier, pretože aj tento čas je súčasťou toho, ako
dlho to trvalo. Malé dobitie už plnej batérie sa ako dobíjanie nepočíta.

**Na stanici** — pomalé vybíjanie počas zaparkovania, merané iba z času skutočne stráveného zaparkovaním.

Pod nimi sa presne ako predtým uchováva úplná história pripojení a odpojení, pretože práve to robí
poruchu nabíjania čitateľnou: každá porucha, ktorú kosačka v danom okamihu nahlásila, sa zobrazí na
svojom riadku, čo z *„zase chyba 51“* urobí *„chyba 51 po tom, čo sa štyridsať minút nabíjala“*.

Otvára sa jednoduchým zhrnutím posledného dňa, napríklad:

> Kosenie spotrebovalo približne 27 % batérie za hodinu počas 2 behov. Dobíjanie trvalo približne 1,2 hodiny, aby vrátilo
> späť 63 %. Zaparkovaná na stanici stráca približne 3 % za hodinu. Počas nabíjania bola dvakrát nahlásená porucha:
> Nabíjanie nezistené.

Riadky zaznamenané **pred v1.49** sú ponechané tak, ako sú, a nepočítajú sa do žiadneho z údajov —
nedokážu povedať, ktorým z tých dvoch boli, a hádanie by vrátilo kosenie späť do čísla za stanicu.
Vypnutie a opätovné zapnutie prepínača **Zaznamenávať nabíjanie** začne čistý denník.

Jeden riadok na každú **zmenu** stavu nabíjania, nikdy nie jeden na každé načítanie, takže kosačka
zaparkovaná týždeň nezaplní súbor. Zaznamenávanie je predvolene zapnuté: číta dáta, ktoré kosačka aj
tak posiela, takže nepridáva žiadne cloudové dáta. Je tu prepínač na zastavenie nových riadkov a 🗑 na
vymazanie histórie.

## Denník udalostí 🧰

História všetkého podstatného s časovými značkami:

- Každé **bezpečnostné pozastavenie, automatické pokračovanie a opakovaný pokus** — s miestom a
  hodnotami, ktoré ho spustili.
- Každá **chyba a varovanie, ktoré kosačka hlási, preložené do zrozumiteľnej reči** — „Nadprúd motora
  nožov“, „Kosačka uviazla“, „Slabý signál RTK“ a tak ďalej.
- **Udalosti spojenia** — výpadky spojenia, opätovné pripojenia a súperenie o účet („túto účet
  používa iná aplikácia“).

**Uchováva sa na disku**, takže prežije reštart, aktualizáciu alebo jednoducho zatvorenie
prehliadača — denník, ktorý si prečítate ráno, má v sebe stále aj minulú noc.

Prúd chýb/varovaní môžete zapnúť alebo vypnúť; **bezpečnostné akcie sa zaznamenávajú vždy**.
Prechodné kódy, ktoré preblikávajú pri štarte (napríklad „Location service init timeout“), sa
zaznamenávajú striedmo, aby nezaplavili zoznam.

**📋 Kopírovať** uchopí celý denník jedným ťuknutím — je to tá najužitočnejšia vec, ktorú môžete
priložiť k [hláseniu chyby](Reporting-Bugs-and-Security-sk).

## Denníky RTK 🧰

Na hľadanie problémov s rádiom LoRa alebo s navigáciou GPS.

- Živý údaj o **bitoch za sekundu** a **presnosti** v hlavičke.
- Voliteľný **záznamník**, ktorý zaznamenáva dáta GPS a LoRa spolu, **jeden riadok na každý
  heartbeat**. Zaznamenáva ďalej **aj bez otvoreného prehliadača**.
- Od verzie **v1.48.2** sa počas zapnutého zaznamenávania Toolkit pýta kosačky **približne každé 2
  sekundy** namiesto zvyčajných 30, keď sa nikto nepozerá — tak rýchlo, ako kosačka odpovie. To je
  dôležité: predtým denník ukazoval, ako často sa pýtal *Toolkit*, a nie ako často hlásila *vaša
  kosačka*, takže kosačka hlásiaca rýchlo vyzerala rovnako ako kosačka hlásiaca pomaly. **Kým je
  zapnuté, spotrebúva citeľne viac dát — po dokončení záznamu ho vypnite.**
- Zoraďte ho, filtrujte podľa GPS alebo LoRa, **📋 skopírujte** ho alebo **exportujte do CSV či TXT** —
  stiahnutý súbor zodpovedá karte, na ktorej práve ste.
- Každý riadok sa začína stĺpcom **Mower** (Kosačka) — ktorý stroj ho vytvoril, aby denníky z
  viacerých strojov zostali rozlíšiteľné — nasledovaný stĺpcom **Status** (Stav): čo kosačka v danom
  okamihu robila (Kosí, Pozastavené, Dokuje, Nabíja sa, Diaľkové ovládanie a podobne). Stav je
  kontext, ktorý zvyšok riadka potrebuje. Slabý fix, kým kosačka stojí na stanici pod odkvapom, je
  normálny; tie isté čísla počas **kosenia** sú poruchou, ktorú hľadáte. Oba stĺpce sú aj v stiahnutých
  súboroch CSV a TXT, so stavom vypísaným slovami.
- Potom čas vzorky a údaje: kvalita fixu ako vlastný príznak kosačky (**Kval. fixu**) a ako verdikt Toolkitu (**Fix** — príznak zvýšený čerstvým údajom z RTK prijímača, hodnota, ktorú posudzuje strážca presnosti) vedľa seba, presnosť, vek korekcií, priepustnosť LoRa na kanál, stav základne a chybovosť, **satelity spolu a počty podľa pásma (L1/L2/L5)**, **odstup signálu od šumu podľa pásma**, **rádiové rušenie (CW)** a **zisk prijímača (PAG)** na kanál a poloha.
- Denníky, ktoré ste zaznamenali **pred v1.41.1**, zobrazujú oba stĺpce takisto — stav sa
  zaznamenával vždy, len sa nezobrazoval. Nič netreba nahrávať nanovo.

> Nie ste si istí, čo znamená niektorý stĺpec? **📖 Slovník pojmov** (vedľa verzie v hlavičke) definuje každý
> z nich, rozpisuje každú skratku a vysvetľuje všetkých 113 chybových a varovných kódov kosačky.

Ak vaša kosačka náhodne stráca spojenie RTK a blúdi, zapnite záznamník a nechajte ho bežať —
potom exportujte časové okno okolo incidentu. Pozrite si aj automatický **denník výpadkov** v časti
**[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**, ktorý zachytáva výpadky sám bez toho, aby
ste sa museli pozerať.

## História telemetrie a skenery polí 🧰

Priebežná história dát kosačky plus výskumné nástroje, ktoré prehľadávajú živé dáta pre nové alebo
neznáme polia — takto Toolkit ďalej rastie, ako sa mení firmvér kosačky.
**📋 Kopírovať** uchopí celý výstup skenu.

Sú to iba pozorovacie nástroje na čítanie. Ich spustenie je bezpečné a na kosačke nič nemenia.

## Čo priložiť k hláseniu chyby

1. Vašu **verziu** (zobrazenú v hlavičke).
2. Kópiu **denníka udalostí** pokrývajúcu čas, keď sa to pokazilo.
3. Čo ste očakávali a čo sa stalo, a čas, kedy sa to stalo.
4. Ak sa to týka RTK/spojenia: **export denníka RTK**.

> ⚠️ **Skôr než niečo vložíte na verejné miesto:** tieto exporty môžu obsahovať vaše **súradnice GPS**,
> ktoré sú polohou vašej nehnuteľnosti. Nevkladajte surové mapové alebo polohové dáta do verejného
> hlásenia. Pozrite si **[Hlásenie chýb a bezpečnostných problémov](Reporting-Bugs-and-Security-sk)**.
