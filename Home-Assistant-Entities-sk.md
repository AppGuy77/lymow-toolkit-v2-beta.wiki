🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Vaša kosačka v Home Assistant

Názov „Home Assistant" tu zdieľajú dve rôzne veci a oplatí sa vedieť, ktorú
chcete:

| | Čo to je |
|---|---|
| **[Aplikácia (doplnok)](Install-Home-Assistant-sk)** | Celý panel Toolkitu bežiaci na vašom počítači s Home Assistant. |
| **Táto stránka** | Publikuje vašu kosačku **do** Home Assistant ako zariadenie s entitami, na ktoré môžete stavať automatizácie. |

Fungujú spolu a každú z nich môžete používať aj samostatne. Táto stránka je o tej druhej.

---

## Čo získate

Zariadenie s približne **70 entitami**: batéria, stav a chyby, RTK fix, presnosť, satelity
a vek korekcií, WiFi alebo 4G so silou signálu, výška kosenia, rýchlosť nožov a jazdy, plocha
relácie, čas a priebeh, celoživotné súčty, inventár máp, firmvér a sériové čísla.

**RTK fix** je verdikt Toolkitu, nie surový príznak: príznak polohovania kosačky, zvýšený čerstvým vlastným údajom RTK prijímača, keď hlási Fixed alebo Float — tá istá hodnota, ktorú posudzuje strážca presnosti (v2.2.2). Surový príznak je ďalej k dispozícii ako **Position quality**.

Dve najužitočnejšie sú **Current zone** a **Current channel**. Kosačka nehlási ani jednu — Toolkit
ich odvodí z jej polohy oproti vašej mape. Tam, kde sa zóny prekrývajú, je Current zone tá zóna, ktorá sa práve kosí — zóna, ktorú bežiace kosenie vybralo a ešte nedokončilo — nie ktorýkoľvek polygón, v ktorom sa kosačka práve nachádza. Zapnutie **In dock channel** je čistý spúšťač pre garážovú
bránu, oveľa lepší než odhadovanie zo samotného stavu.

Zapnutie **ovládania** (predvolene vypnuté) pridá: Dock, Dock & cancel task, Cancel task, Clear error,
Self-check, prepínač WiFi/4G, prepínač svetiel, ovládanie výšky kosenia a tlačidlá jazdy. **Obnovenie do
továrenských nastavení nie je nikdy sprístupnené.**

> Od v1.50.2 už neexistuje samostatná entita kamery ani prepínač kamery — živá kamera žije v
> karte diaľkového ovládania na paneli (vlastná karta Ovládanie v Toolkite, vložená nižšie). Ak ste mali starú
> entitu kamery, aktualizácia ju za vás odstráni.

---

## Potrebujete MQTT broker

Home Assistant komunikuje so zariadeniami ako toto cez MQTT, takže potrebujete broker. Zvyčajnou voľbou je
aplikácia **Mosquitto broker**, ktorá sa inštaluje z obchodu Home Assistant rovnako ako ktorákoľvek iná aplikácia.
Zapíšte si používateľské meno a heslo, ktoré jej zadáte.

---

## Nastavenie

**Nastavenia → Home Assistant** v Toolkite.

1. Zapnite **Publikovať do Home Assistant**.
2. Vyplňte adresu, port, používateľské meno a heslo svojho brokera.
3. Voliteľne zaškrtnite **Povoliť Home Assistantu ovládať kosačku**. Nechajte vypnuté, ak chcete iba
   údaje — pri vypnutí sa tlačidlá a prepínače vôbec nepublikujú.
4. Stlačte **Uložiť**.

Už len toto vám sprístupní zariadenie a jeho entity: Home Assistant ich objaví sám a
netreba písať žiadny YAML.

### Nechajte zvyšok na Toolkit

V hornej časti toho istého panela je **Nastaviť Home Assistant**. Vložte prístupový token, stlačte tlačidlo
a Toolkit:

- **nainštaluje a spustí Mosquitto broker** a vytvorí preň prihlásenie — krok „Potrebujete
  MQTT broker" vyššie vôbec nepotrebujete
- pridá do Home Assistant **integráciu MQTT**
- zaradí kosačku do oblasti **Lawn**
- vytvorí kosačke **panel (dashboard)**

**Najprv skontroluje, čo už máte** a vypíše to, potom spraví iba to, čo chýba — takže opätovné stlačenie
na funkčnej inštalácii trvá pár sekúnd. Každý krok zobrazuje **zostávajúci čas** a práca beží
priamo na Toolkite: môžete stránku opustiť, prepnúť karty alebo znova načítať a pokračuje ďalej. Na
Raspberry Pi trvá prvý beh pár minút, takmer celý inštaláciou brokera.

**Získanie tokenu:** v Home Assistant kliknite na svoje používateľské meno v spodnej časti bočného panela, otvorte
kartu **Security**, prejdite na **Long-lived access tokens** a kliknite na **Create Token**. Skopírujte ho
a vložte do Toolkitu. Ukladá sa iba na vašom počítači.

**Adresu** môžete nechať prázdnu — použije sa `homeassistant.local` na porte `8123`. Ak sa tento názov na vašej
sieti nedá preložiť, napíšte namiesto neho IP adresu. Nemusíte zisťovať, či sa používa HTTPS —
Toolkit skúsi oboje a ponechá to, ktoré odpovie.

Tlačidlo môžete stlačiť znova, kedykoľvek chcete. **Aktualizuje** to, čo tam už je, namiesto vytvárania
kópií, takže je bezpečné spustiť ho znova po aktualizácii — a ak máte viac kosačiek, každá dostane
svoj vlastný panel, pomenovaný podľa kosačky.

---

## Panel, ktorý vytvorí

Senzory, ovládanie a — hore — **samotná karta Ovládanie z Toolkitu**: živá kamera s
joystickom navrchu, telemetria dôležitá počas jazdy, svetlá a rovnaké ovládanie
výšky kosenia a nožov, aké máte v Toolkite. Do stanice a Zrušiť fungujú počas jazdy
a **Stop** vystúpi z diaľkového ovládania namiesto toho, aby kosačku v ňom nechal.

> ### ⚠️ Nože a kamera
> Ako v Toolkite je diaľková jazda odomknutá iba počas toho, kým prichádza obraz zo živej kamery,
> a nože sa samy zastavia, ak sa obraz zastaví. Pozri
> **[Bezpečnosť a vyhlásenie](Safety-and-Disclaimer-sk)**.

### Ak sa k Home Assistant pripájate cez HTTPS

Prehliadač nezobrazí stránku `http` vnútri stránky `https` — obísť sa to nedá a niet
nastavenia, ktoré by to zmenilo. Keď je teda váš Home Assistant publikovaný cez `https` (názov DDNS,
reverzná proxy, Nabu Casa), karta diaľkového ovládania použije váš **odkaz mimo domova**, ktorý je
`https`. Toolkit si to zistí sám tak, že sa Home Assistant spýta, ako je dostupný.

Ak je **Prístup mimo domova** vypnutý, niet žiadnej `https` adresy, ktorú by bolo možné použiť, takže sa karta vynechá
a správa o nastavení vám povie prečo. Všetko ostatné — senzory, tlačidlá, výška kosenia —
funguje ďalej. Zapnite Prístup mimo domova späť a karta sa sama vráti.

---

## Upozornenia do telefónu

Keď je zapnuté **Publikovať do Home Assistant**, Toolkit posiela každý pohyb kosačky ako push upozornenie do aplikácie Home Assistant vo vašom telefóne: začala kosiť, prišla do zóny vybranej na kosenie a začala ju kosiť (zóny, ktorými cestou len prechádza, sa neoznamujú), zóna hotová, míľniky priebehu, kosenie dokončené so súhrnmi, vracia sa do stanice, späť v stanici, plne nabitá, pozastavené, chyby s názvom poruchy, zaseknutá, zdvihnutá, offline — plus to, čo urobil sám Toolkit (plánovaný štart, automatické pokračovanie, pauza kvôli RTK alebo strážcovi spojenia, návrat do stanice pri slabej batérii, bezpečnostné zastavenie). Každá správa uvádza kosačku, takže pri flotile čítate „Johnny 5: späť v stanici, nabíja sa (62%)“.

Idú cez samotný Home Assistant do každého telefónu s aplikáciou Home Assistant Companion (v doplnku nie je potrebný žiadny prístupový token). V **Nastavenia → Home Assistant → Upozornenia do telefónu** vyberiete telefóny, zapnete alebo vypnete štyri skupiny udalostí, nastavíte míľniky priebehu a hodnotu plného nabitia a stlačíte **Odoslať skúšobné upozornenie**, aby ste presne videli, čo Home Assistant odpovedal.

**Každé upozornenie má vlastný prepínač** (v2.2.0). **Vybrať upozornenia…** otvorí úplný zoznam 66 správ, ktoré Toolkit dokáže odoslať — jeden riadok pre každú správu, nielen štyri skupiny — každú s prepínačom zapnuté/vypnuté, s presným textom, ktorý sa zobrazí v telefóne, a s tlačidlom **Test**, ktoré tú jednu správu hneď odošle do vašich telefónov. Pre každú skupinu Všetko zapnúť / Všetko vypnúť, ďalej Predvolené a vyhľadávacie pole; počet vedľa tlačidla ukazuje, koľko ich je zapnutých. Je to jeden zoznam pre celý účet, uložený v Toolkite, takže každý prehliadač vidí to isté. Správa sa odošle len vtedy, keď sú zapnuté Push upozornenia, je zapnutá jej skupina a je zapnutý aj jej vlastný prepínač; entita udalosti sa aj tak spúšťa pri každej udalosti. Správy, ich akčné tlačidlá aj ukážkové texty prichádzajú v jazyku nastavenom v Nastaveniach. Tlačidlá **Pozastaviť, Pokračovať, Do stanice, Zrušiť úlohu a Vymazať chybu** sú priamo v upozornení a používajú rovnakú cestu príkazov ako tlačidlá na paneli, takže vyžadujú **Povoliť Home Assistantu ovládať kosačku**. Každá udalosť tiež spustí pre každú kosačku **entitu udalosti** Home Assistantu pre vaše vlastné automatizácie a hlásenia z reproduktorov.

Posielajú sa aj vlastné správy kosačky — zistený dážď, abnormálne nabíjanie, zámok geofence, nový firmvér, jej vlastný naplánovaný štart, v stanici kvôli chybe — každá s vlastným riadkom v zozname, v skupine, kam patrí.

Upozornenia nezávisia od protokolu udalostí: odosielajú sa, aj keď je „Zaznamenávať udalosti“ vypnuté.

---

## Začať odznova — Vymazať údaje

Vedľa Nastaviť je **Vymazať údaje**. Odstráni všetko, čo Toolkit vložil do Home Assistant — integráciu
MQTT, panel tejto kosačky (a jej starú entitu kamery, ak ju ešte máte), oblasť Lawn, prihlásenie, ktoré vytvoril,
a doplnok Mosquitto — potom vymaže nastavenia brokera, adresu a token uložené na vašom počítači. Najprv sa
spýta a presne vypíše, čo odstráni.

Vašej kosačky, jej máp ani histórie sa to nikdy nedotkne a ničoho iného v Home Assistant sa to
nedotkne. Ak chcete odstrániť aj panel, pripojte pred použitím kosačku — tie
sú pomenované podľa konkrétnej kosačky, takže ich dokáže nájsť len vtedy, keď je nejaká pripojená.

## Problémy?

**„Home Assistant already has an MQTT integration…"** — Home Assistant povoľuje iba jednu integráciu
MQTT a žiadna z entít vašej kosačky neprišla cez tú, ktorú má, takže smeruje na
iný broker. Odstráňte ju v **Settings → Devices & Services → MQTT** a stlačte Nastaviť znova.
Ak ste práve zapli tok, najprv počkajte pár sekúnd a skúste znova.

**V Home Assistant sa nič neobjaví** — skontrolujte, či je **Publikovať do Home Assistant** zapnuté a či panel
hovorí, že je pripojený. Zvyčajnými vinníkmi sú adresa brokera, používateľské meno a heslo.

**Tlačidlá a prepínače chýbajú** — **Povoliť Home Assistantu ovládať kosačku** je vypnuté.
Pri vypnutí sa vôbec nepublikujú, takže v Home Assistant niet čo nájsť.

**„Home Assistant rejected the token"** — tokeny sa dajú zrušiť a niektoré obnovy neprežijú.
Vytvorte nový a vložte ho znova.

**„Not connected. Check the address, port, username and password."** — zvyčajne bolo prihlásenie brokera
v Home Assistant vymazané. Stlačte **Nastaviť Home Assistant** znova: všimne si, že prihlásenie už
nefunguje, vytvorí nové a znova sa pripojí. Vlastného brokera sa to nikdy nedotkne.

Viac v **[Riešení problémov](Troubleshooting-sk)**.
