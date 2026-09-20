🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Karta Ovládanie

Sledujte dianie cez kameru kosačky a riaďte ju sami.

> ⚠️ **Nože.** Ručné roztočenie nožov roztáča skutočné nože. Dbajte, aby boli ľudia, zvieratá aj ruky v bezpečnej vzdialenosti, a
> nikdy to nerobte, keď je kosačka prevrátená alebo zdvihnutá. Pozrite
> **[Bezpečnosť a vyhlásenie](Safety-and-Disclaimer-sk)**.

## Živá kamera a jazda 🧰

Sledujte živú kameru a jazdite pomocou joysticku na obrazovke. **Šípky sa odomknú až vtedy, keď kamera skutočne beží naživo**, takže vždy vidíte, kam kosačku posielate. Otočte telefón — alebo na počítači kliknite na obrázku na tlačidlo **⛶** — pre zobrazenie na celú obrazovku s minimapou polohy. Na telefónoch je to **skutočné zobrazenie na celú obrazovku** vášho telefónu (lišty prehliadača zmiznú; iPhone si môže vyžiadať jedno klepnutie). Ak telefón celú obrazovku opustí — klávesnica, upozornenie, náhodné potiahnutie — vycentrované tlačidlo **⛶** na obrázku vás okamžite vráti späť. Stlačením **✕ Skončiť** zostanete mimo, kým znova neotočíte telefón alebo sami neklepnete na **⛶**.

**Rýchlosť jazdy** sa dá nastaviť priamo tu na karte Ovládanie.

> **Poznámka k „rýchlosti pohybu“:** *rýchlosť kosenia* kosačky sa nastavuje na začiatku kosenia, nie
> naživo. Neexistuje žiadny cloudový príkaz na zmenu rýchlosti jazdy počas kosenia — ten je
> v oficiálnej aplikácii dostupný iba cez Bluetooth — takže Toolkit nepredstiera, že ho ponúka. Rýchlosť jazdy na karte
> Ovládanie riadi ručnú jazdu a rýchlosť kosenia nájdete v
> **[Nastavenia kosenia](Cutting-Settings-Explained-sk)**.

## Wi-Fi vs 4G — a vaše účty za dáta

Kamera prenáša obraz, či už je kosačka na vašej domácej **Wi-Fi**, alebo vonku na **4G/mobilnej sieti**.

- **Najprv využíva Wi-Fi** (žiadne mobilné dáta) a sama prejde na 4G, pričom sa vráti na Wi-Fi vo chvíli, keď je tam kosačka opäť dostupná.
- Stav vám **vždy povie, ktoré práve používate**, takže viete, kedy míňate mobilné dáta.
- **Mimo domova, alebo keď sa priame spojenie nepodarí nadviazať, obraz prichádza „cez Toolkit“** (v2.1.8):
  Toolkit načíta kameru kosačky cez vašu domácu sieť a prenesie vám ju cez vlastné prihlásené spojenie —
  cez odkaz mimo domova, Home Assistant aj Nabu Casa. Zabezpečené stránky ho dekódujú softvérovo, iPhony
  ho prehrávajú ako Apple HLS a počítač s Windowsom na obyčajnej stránke `http://` (Home Assistant v LAN,
  `http://<address>:8787`) ho prehráva cez WebRTC pomocou portu **8788** (UDP + TCP) počítača s Toolkitom,
  ktorý otvorí inštalátor pre Windows. Keď relé obraz zobraziť nedokáže, stav presne uvedie prečo.
- Ovládací prvok **Spojenie kamery** (**Auto / Wi-Fi / 4G**) vám umožní vynútiť si spôsob spojenia. Nechajte ho
  na **Auto**, alebo zvoľte **4G**, ak vaša kosačka beží výhradne na mobilnej sieti. Je na oboch zobrazeniach
  kamery, na celej obrazovke aj pri každej kamere v mriežke — jedno nastavenie pre každú kosačku, uložené na
  serveri, takže je rovnaké na každom zariadení, z ktorého sa prihlásite, a vždy sa vráti k vašej poslednej
  voľbe. Kosačka, ktorú ste nikdy nenastavili, používa Auto.
- **Úrovne signálu sú vaše** (v2.1.5). Predvolene sa obraz znova pripojí, keď WiFi kosačky hlási -70 dBm alebo lepšie, a Auto opustí WiFi, keď obraz stratí asi polovicu snímok. Ak vaša kosačka v časti záhrady pracuje so slabším signálom, otvorte **Nastavenia → Kamera** a posuňte posúvače: úroveň znovupripojenia WiFi (-95 až -65 dBm), voliteľný minimálny signál 4G pred každým pokusom 4G, pravidlo, podľa ktorého Auto opúšťa WiFi (stratené snímky za sekundu, alebo úroveň signálu WiFi), a úroveň, pri ktorej sa Auto vracia. Nastavuje sa pre každú kosačku a ukladá v Toolkite, takže každé zariadenie, z ktorého sa prihlásite, používa rovnaké úrovne a aktualizácia ich zachová. Živý riadok pri výbere ukazuje aktuálny signál kosačky.

> ### 📍 Na tom, kde Toolkit nainštalujete, záleží — len pri kamere
> Všetko ostatné beží cez cloud, takže Toolkit môže bežať na **ľubovoľnom stále zapnutom počítači
> s internetom**. Jedinou výnimkou je **bezplatná cesta kamery cez Wi-Fi**, ktorá funguje len vtedy, keď
> je Toolkit v **rovnakej sieti ako kosačka**. Nainštalujte ho inam a kamera
> bude **vždy používať 4G — teda mobilné dáta na SIM karte vašej kosačky**. Pre väčšinu ľudí je
> najlepšie spustiť ho doma vedľa kosačky: doma bezplatná kamera cez Wi-Fi a 4G len vtedy, keď sa kosačka
> dostane mimo dosahu Wi-Fi.

### Ak sa kamera nedá spustiť

- **Kamera cez Wi-Fi vždy prejde na 4G? Najprv skontrolujte nastavenia multicastu na svojom smerovači.** Obraz cez Wi-Fi je priame spojenie medzi vaším telefónom/PC a kosačkou a nachádzajú sa navzájom pomocou multicastu. Zapnite **multicast routing** (LAN → IPTV) *a zároveň* **IGMP Snooping** (Wireless → Professional). Ak je čo i len jedno z nich vypnuté, kamera cez Wi-Fi sa nikdy nepripojí — v Toolkite *ani* v oficiálnej aplikácii Lymow — pričom 4G funguje ďalej. Overený funkčný príklad nájdete v časti **[Riešenie problémov](Troubleshooting-sk)**.
- Kosačka musí byť **prebudená**. Kamera, ktorá hlási „spúšťa sa…“ a nikdy nenabehne, býva najčastejšie kosačka, ktorá spí alebo je v stanici s nenapájanou kamerou — prebuďte ju a skúste to s kosačkou mimo stanice.
- Spúšťanie cez 4G je sledované: ak neprichádza žiadne video, automaticky to skúsi **ešte raz** a potom vám jasne oznámi, že sa nepodarilo spustiť, namiesto nekonečného točenia.
- Prenos, ktorý vypadne uprostred, hlási **„spojenie prerušené“** namiesto toho, aby vyzeral, akoby sa stále spúšťal.

Viac v časti **[Riešenie problémov](Troubleshooting-sk)**.

## Aj tak vidíte, čo kosačka robí 🧰

Kosačka hlási vždy len **jeden** stav naraz, takže vo chvíli, keď prevezmete diaľkové ovládanie, hlási „Diaľkové ovládanie“ a nič iné — to kedysi zakrývalo, či sa nabíja alebo či nejaké kosenie čaká pozastavené na vás.

Toolkit teraz počas jazdy zobrazuje **skutočný** stav:

- **Nabíja sa** alebo **Nabitá**, keď stojí v stanici a odoberá energiu.
- **Vracia sa do stanice**, keď mieri domov nabiť sa.
- **Kosenie pozastavené**, keď je pod tým nedokončené kosenie — pričom **Pokračovať** je stále k dispozícii.
- **Čaká sa**, keď sa naozaj nič iné nedeje.

Nespracovaný stavový kód sa stále zobrazuje pod tým, takže sa pred vami nič neskrýva.

**⚡ blesk nabíjania** sa nachádza aj vedľa batérie všade tam, kde sa batéria zobrazuje. Kosačka hlási nabíjanie oddelene od svojho stavu, takže blesk zostáva správny pri diaľkovom ovládaní, cestou do stanice aj uprostred kosenia — nemôže ho zakryť žiadny režim, v ktorom sa práve nachádzate.

---

## Ručné roztočenie nožov 🧰

Roztočte nože na požiadanie zvolenou rýchlosťou — **Eco, Standard, Power, Turbo** — čo sa hodí na overenie, že motor nožov je v poriadku.

> ### 🛟 Zabudované bezpečnostné pravidlo
> **Na karte Ovládanie sa nože točia iba vtedy, keď prichádza živý obraz z kamery.** Ak sa
> video zastaví — prerušené spojenie, zatvorená stránka, porucha kamery — nože sa zastavia. Toto
> vynucuje samotný Toolkit, nie prehliadač, takže zatvorenie notebooku alebo strata Wi-Fi
> nemôže nechať nože točiť sa na stroji, ktorý nikto nesleduje.
>
> Toto platí iba pre **ručné** roztočenie nožov. Bežné autonómne kosenie zostáva nedotknuté.

**Rýchlosť nožov je úroveň, nie číslo otáčok (RPM).** Kosačka prijíma štyri úrovne — Eco, Standard, Power, Turbo — takže Toolkit zobrazuje názvy namiesto vymyslených hodnôt RPM. (*Namerané* otáčky (RPM), ktorými sa nôž skutočne točí, vidíte v diagnostike **[Rozšírené údaje](Advanced-Data-Tab-sk)**.)

**To, čo vidíte, je to, čo nože robia.** Zobrazenie rýchlosti nožov ukazuje skutočný stav kosačky, nie to, čo je práve zvolené v rozbaľovacom zozname — zvoliť Turbo a nestlačiť Použiť neznamená tvrdiť, že nože bežia na Turbo. Tam, kde rýchlosť naozaj nemožno zistiť počas ručného behu nožov, ich Toolkit **zastaví**, namiesto toho, aby vám ukazoval neznámu hodnotu.

### Ovládacie prvky na kamere na celej obrazovke (iba karta Ovládanie)

Ručné riadenie už neznamená opustiť obraz. V celoobrazovkovom zobrazení tejto karty získate:

- **Tlačidlá rýchlosti nožov** po pravej strane vedľa joysticku — Eco, Std, Pwr, Turbo a **Vypnuté**. Ak sa nože už točia, klepnutím na rýchlosť ju hneď zmeníte. Ak sú vypnuté, klepnutím na niektorú ich **spustíte**, takže sa najprv spýta a stále vyžaduje živú kameru.
- **Rýchlosť jazdy** a **výška kosenia** pozdĺž spodného okraja. Rýchlosť jazdy sa použije okamžite (do kosačky sa nič neodošle, kým skutočne nezačnete riadiť); výška kosenia sa odošle, keď posuvník pustíte.
- **Tlačidlá úloh** — **Pokračovať / Pozastaviť**, **Do stanice** a **Zrušiť úlohu** — takže môžete kosačku zastaviť, poslať do stanice alebo v nej pokračovať bez opustenia videa. Ak sa kosačka zastavila pre chybu, banner vám povie prečo a tlačidlo Do stanice sa zmení na **⚠ Vymazať chybu**. Tie isté tlačidlá sú aj pri vyskakovacej kamere na karte Prehľad, ktorá už nie je len na sledovanie.

**Diaľkové ovládanie za vás vymaže chybu.** Kosačka zastavená pre chybu sa pri pohybe joystickom nerozbehne, kým chybu nevymažete. Od **v1.53.0** sa pri otvorení kamery na ručné riadenie kosačky automaticky vymaže chyba, ktorá ju zastavila, takže sa rozbehne hneď, ako ju nasmerujete — dostanete správu, že sa tak stalo.

Od **v1.50.2** posuvník výšky kosenia **sleduje stav kosačky** — zobrazuje výšku pri kosení, v prechode alebo v stanici, ktorú kosačka skutočne používa, a nastaví sa na kosačke pri spustení diaľkovej kamery. Voliteľný prepínač **Zapamätať nastavenia Ovládania** namiesto toho použije výšku, ktorú ste tu naposledy použili. Počas aktívne bežiaceho kosenia sa kosiaci mechanizmus nikdy nehýbe.

**Vypnuté** zastaví nože a vystúpi z diaľkového ovládania — kamera prenáša ďalej a joystick zostáva aktívny, takže jeho pohnutím sa okamžite vrátite späť.

### Ako dostať ovládacie prvky z cesty *(v1.49)*

Po niekoľkých sekundách bez dotyku sa prepínače mapy a lišta Jazda/Mechanizmus **stratia**, takže nevidíte nič okrem kamery. **Použitie joysticku ich okamžite skryje** — vtedy najviac potrebujete vidieť, kam idete. Klepnutie na obrázok ich hneď vráti späť a **Ponechať ovládacie prvky viditeľné** (spolu s prepínačmi mapy) miznutie natrvalo vypne.

**Tlačidlá nožov, Skončiť a riadok so živým stavom sa nikdy nestrácajú.** Ovládač zastavenia na stroji s točiacimi sa nožmi zostáva tam, kde naň dosiahnete.

Tam, kde video nevyplní celú obrazovku, sedia prepínače mapy v čiernom pruhu vedľa neho namiesto nad trávou a lišta Jazda/Mechanizmus sedí úplne na spodnom okraji, kde už výhľad zakrýva samotný kosiaci mechanizmus kosačky.

**Max. rýchlosť jazdy** patrí k ostatným nastaveniam kosačky a je to rýchlosť, ktorou kosačka jazdí, keď potlačíte joystick. Nie je to rýchlosť kosenia — tá sa nastavuje pre každú zónu v časti **[Nastavenia kosenia](Cutting-Settings-Explained-sk)**.

## Pripojenie ✅

Aj v oficiálnej aplikácii, takže toto sú skutočné nastavenia kosačky:

- **Záložné spojenie 4G / mobilná sieť** — zapnite alebo vypnite mobilné spojenie kosačky.
- **Svetlo** — okrúhle tlačidlo 💡 na kamere zapína alebo vypína svetlá. Zobrazuje to, čo hlási
  **samotná kosačka**: vaše ťuknutie sa drží, kým ho nepotvrdí neskoršie vlastné hlásenie kosačky, a ak
  kosačka príkaz zahodí, Toolkit ho odošle znova, až trikrát, a až potom zobrazí stav kosačky
  a oznámi to v denníku udalostí. Rýchle ťuknutia skončia tam, kde ich nechalo vaše posledné ťuknutie, a tlačidlo
  pulzuje, kým je príkaz na ceste. Čiarkované tlačidlo znamená, že kosačka ešte nenahlásila stav svetla
  a Toolkit sa jej naň pýta. **Kým sa kosačka nabíja v stanici, svoje svetlo si sama drží vypnuté**, takže
  ťuknutie vtedy odpovie „Svetlá zostávajú počas nabíjania vypnuté“ namiesto odoslania príkazu; v stave Čaká sa, počas
  kosenia a pri diaľkovom ovládaní svetlo funguje. Kosačka si pri každej ceste späť do stanice svieti
  sama; Toolkit to nikdy nevypína — kosačka to potrebuje, aby stanicu videla. *(v2.6-beta)*

To isté tlačidlo je vedľa stavu kosačky na karte **[Prehľad](Overview-Tab-sk)**. Svetlá na časovači
nájdete v položke **Jazda v noci so svetlami** v časti **[Nastavenia](Settings-Tab-sk)** — tento plán je
uložený v samotnej kosačke.
