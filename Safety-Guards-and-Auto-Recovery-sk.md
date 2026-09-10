🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Bezpečnostné ochrany a automatické obnovenie

🧰 **Iba Toolkit.** Beží na pozadí, sleduje **stav** kosačky aj jej **kódy chýb a upozornení**
a automaticky zasiahne — pozastaví kosenie, keď sa podmienky zhoršia, a vymaže chyby a pokračuje,
keď ide o každodenné falošné poplachy.

Všetko sa nastavuje v **[Nastaveniach](Settings-Tab-sk)**. Každá možnosť má po prejdení myšou **?**
vysvetlenie v zrozumiteľnej reči a každú časť možno zapnúť alebo vypnúť samostatne.

> ### ⚠️ Prečítajte si to skôr, než sa na čokoľvek z toho spoľahnete
> - **Funguje to len kým Toolkit beží.** Práve preto je dôležitá vždy zapnutá služba na
>   pozadí. Toolkit vypnutý = žiadne ochrany.
> - **Nie je to náhrada za dohľad.** Nič z tohto nerobí kosačku bezpečnou na ponechanie
>   v blízkosti ľudí, zvierat alebo rúk. Pozrite **[Bezpečnosť a vyhlásenie](Safety-and-Disclaimer-sk)**.
> - **Posledné slovo má stále vlastný firmvér kosačky.** Odmietne sa pohnúť, kým pretrváva
>   skutočné nebezpečenstvo — napríklad keď je zdvihnutá alebo naklonená — bez ohľadu na to, čo
>   Toolkit žiada. A tak to má presne byť.

---

## Každá chyba má vlastné nastavenie reštartu

*(v1.46)* V časti **Nastavenia → Upozornenia a chyby** sú chyby a upozornenia, ktoré kosačka môže
nahlásiť, zoskupené podľa časti stroja, z ktorej pochádzajú — **Nože a kosenie, Pohon a kolesá,
Uviaznutie/preklz/prekážky, Dokovanie/nabíjanie/batéria, Navigácia a dráha, Snímače a kamera,
Vnútorné**. Otvorte kategóriu, aby ste videli, čo jednotlivé chyby znamenajú, a vyberte dve veci:
či Toolkit kvôli nim reštartuje kosenie a **koľkokrát**.

To znamená, že náraz do nárazníka sa môže zopakovať aj tucetkrát, kým mŕtva kamera sa nezopakuje
vôbec. Pred verziou v1.46 pokrýval každú chybu naraz jeden vypínač a jedno políčko „max. počet
pokusov o reštart“.

**Chyba, ktorá je VYPNUTÁ, sa neignoruje.** Kosačka aj tak zastaví, aj tak dostanete upozornenie
a aj tak sa to zapíše do Denníka udalostí. Toolkit ju len za vás nereštartuje — čo je presne to,
ako sa kosačka správa bez nainštalovaného Toolkitu.

### Predvolene zapnuté

Zaseknutia a zachytenia, kde reštart na mieste naozaj funguje: **Kosačka uviazla (#21, #66), Nože
zablokované (#45), Nárazník zaseknutý (#44), Preklz (#19, #84), Preklz v prechode (#83), Prekážka
v prechode (#74, #75), Prekážka na obvode (#76, #77), Kosačka sa vyslobodzuje (W#24), Preklz kolesa
(W#30), Nože zaseknuté (W#32), Nadprúd nožov (W#12)** a vlastný stav kosačky „uviazla —
vyslobodzuje sa“.

Všetko ostatné je **vypnuté**, kým to nezapnete.

### Chyby, ktoré vždy vyžadujú vás

**Zdvihnutá, zablokované zdvihnutie, nebezpečný pád, nadmerné naklonenie a mimo hraníc.** Kým je
niektorá z týchto aktívna, Toolkit neposiela kosačke **vôbec nič** — chybu nevymaže a kosačku
nereštartuje. Firmvér zastavil z nejakého dôvodu a zdvihnutá kosačka, ktorá sa reštartuje, znamená
nože točiace sa tam, kde sú ruky. Nie sú uvedené v kategóriách, pretože nie je čo nastavovať.

### Ako reštart funguje

Toolkit **vymaže chybu**, počká váš odpočet **Čakať pred reštartom**, odošle **Pokračovať**
a opakuje to až do vlastného počtu danej chyby, kým to nevzdá a neupozorní vás. Upozornenia
pomenúvajú konkrétnu chybu — napr. *„Strata signálu kamery (#32)“*.

Reštart nedokáže odstrániť skutočnú chybu nasilu. Ak je príčina stále prítomná, kosačka jednoducho
znova zastaví — a práve na to slúži počet opakovaní.

**Pokračovanie sa potvrdzuje, nepredpokladá** (v1.45.0). Odoslať príkaz a nahlásiť úspech nie je
to isté ako pohyb kosačky — pred verziou v1.45.0 Toolkit robil to prvé a po zdvihnutom kosiacom
mechanizme sa naozaj znova rozbehla len asi jedna kosačka zo štyroch. Teraz sleduje vlastný stav
kosačky a **posiela príkaz znova, kým kosačka naozaj nepracuje**, a potom zaznamená výsledok do
denníka udalostí: **`resume_confirmed`** s počtom pokusov, ktoré si to vyžiadalo, alebo
**`resume_not_confirmed`** so stavom, v ktorom kosačka uviazla. Ak sa vaša kosačka nereštartuje,
práve túto druhú položku treba hľadať — a oplatí sa ju priložiť, ak to nahlasujete.

### Čo sa presunulo vo verzii v1.46

Tieto mali vlastné políčka a teraz sú nastavením v riadku vlastnej chyby. Vaše doterajšie voľby sa
preniesli.

| Bolo | Teraz |
|---|---|
| Zahrnúť upozornenia nožov do sledovania | Riadky W#11 / W#12 / W#13 / W#32 v časti **Nože a kosenie** |
| Automaticky vymazať zaseknutie nárazníka (E44) + Max. počet pokusov o vymazanie E44 | Riadok **Nárazník zaseknutý (#44)** v časti Prekážky a nárazník |
| Max. počet pokusov o reštart (jeden strop pre všetko) | Vlastný počet každej chyby |
| Pri slabej batérii (#31) návrat do stanice | Riadok **Slabá batéria (#31)** — vracia sa nabíjať, takže nemá počet opakovaní |

**Prehriatie motora (#2)** a **Prehriatie nožov (W#11)** sa pred verziou v1.46 opakovali ako
čokoľvek iné a teraz čakajú na vás, kým ich nezapnete.

### Obnovenie po chybe RTK

Vlastné RTK a polohovacie **chyby** firmvéru sú teraz bežné riadky v zozname porúch pod **RTK a polohovanie**, reštartované, pokiaľ ich nevylúčite — na karte Mapa už nie je samostatný prepínač. Čo je na nich zvláštne, sa nemení: zlý fix je **stav, nie udalosť**, takže jeho vymazanie, keď je fix stále zlý, ho len znova vyvolá. Toolkit preto pred každým pokusom čaká, kým sa fix vráti a **zostane**, a zadržaný pokus nič nestojí. To je niečo iné než strážcovia presnosti a spojenia nižšie — tí sledujú nameranú kvalitu a čakajú, kým sa **obnoví**, bez počítania.

## 🛟 Zdvihnutie mechanizmu na vyslobodenie

Kosačka zaborená v hustej tráve zvyčajne hlási **zablokovanie nožov**; kosačka uviaznutá na teréne
hlási **uviaznutie** alebo **preklz kolesa**. V oboch prípadoch zvyčajne stačí na vyslobodenie
zdvihnúť kosiaci mechanizmus.

So zapnutou možnosťou sa obnovenie zmení na: **vymazať chybu → zdvihnúť mechanizmus na najvyššie
nastavenie → pokračovať**. Potom sa vráti na vašu bežnú výšku, len čo kosačka kosila **čisto** po
vami nastavený čas — každá nová chyba tento čas reštartuje, takže sa mechanizmus nikdy nespustí
rovno späť do miesta, ktoré ho zablokovalo.

| Nastavenie | |
|---|---|
| **Zdvihnúť mechanizmus pri uviaznutí** | Zap./vyp. — **predvolene vypnuté**, keďže mení výšku kosenia na vašom trávniku |
| **Pokusy o zdvihnutie mechanizmu** | 1–5, predvolene **2** |
| **Návrat na bežnú výšku po** | Sekundy čistého kosenia, predvolene **90** |

- Používa sa **len** pri chybách zablokovania / uviaznutia / preklzu. Chyba nárazníka, batérie, GPS
  alebo kamery mechanizmus nikdy nezdvihne — vyššie nastavený mechanizmus žiadnu z nich neopraví.
- **Obmedzené zámerne.** Keď sa vaše pokusy vyčerpajú, Toolkit sa zastaví, kosačku nechá pozastavenú
  a upozorní vás. Nôž, ktorý je naozaj zablokovaný, alebo kosačka naozaj uviaznutá aj pri maximálnej
  výške, sa nesmú opakovať donekonečna.
- Výška sa **vždy vráti späť** — vrátane prípadu, keď sa kosenie skončí, keď ho zrušíte alebo keď sa
  Toolkit reštartuje uprostred záchrany. Nikdy nezostane zdvihnutá.
- Každé zdvihnutie a návrat sa zapíšu do **Denníka udalostí** s výškami a číslom pokusu.

## Odpor nožov — zablokovanie, uviaznutie, nadprúd, prehriatie

Zachytí zápasiaci alebo zastavený nôž **aj keď kosačka stále hlási, že „Kosí“**. Kosačku pozastaví
a obnoví ju s rovnakými nastaveniami ako vyššie.

Práve toto zachráni motor nožov pred uvarením v mokrej, hustej tráve.

## Zaseknutie nárazníka (chyba 44 / „E44“)

Najbežnejší **falošný poplach** na týchto strojoch. Keď je zapnuté, Toolkit ho **vymaže a pokračuje**
a opakuje to každých pár sekúnd — nastavíte si počet pokusov, alebo neobmedzene.

Od verzie v1.45.0 najprv vyčká **Čakať pred reštartom (sekundy)**, ako každá iná chyba. Predtým sa
vymazal okamžite bez ohľadu na to, čo ste tam nastavili, čo pôsobilo, akoby nastavenie nefungovalo.

## Uviaznutie / odpor („Vyslobodzuje sa“)

„Zaseknutá – uvoľňuje sa“ je **vlastný manéver** kosačky: do niečoho narazila, cúvne, otočí sa a skúsi to znova — zvyčajne je voľná do niekoľkých sekúnd. **Zastaviť kosačku, keď narazí na odpor** jej najprv dá **30 sekúnd**, aby sa uvoľnila sama, ako to robí oficiálna aplikácia, a pozastaví ju len vtedy, keď je potom stále zaseknutá. Každá verzia pred v2.2.3 ju pozastavila v okamihu, keď sa tento stav objavil. Kód zablokovania noža (zaseknutý nôž) sa stále rieši okamžite. Či sa potom reštartuje, rozhoduje riadok „Kosačka zaseknutá – snaží sa uvoľniť“ v časti Zaseknutie, preklz a prekážky.

Protokol udalostí zaznamená okamih, keď to začne: **Kosačka narazila na odpor — necháva sa uvoľniť sama**. Ak to vidíte niekoľkokrát denne na jednom mieste, je tam prekážka alebo hrana, o ktorú sa kosačka stále zachytáva.

## 🛰 Ochrana presnosti RTK

Pozastaví kosenie, keď sa **zhorší kvalita polohy** — zlý výhľad na oblohu, uplávaný fix — a pokračuje,
keď sa zotaví, aby nekosila, kým si nie je istá, kde je.

Ochrana funguje sama o sebe: v Nastaveniach nemusí byť nič zapnuté. Spúšťače si volíte vy:

- posúvač **„horšie ako“ presnosť**
- **pauza pri fixe Float** (údaj Float z kosačky, zhruba 40 cm)
- **pauza pri Bez fixu** (vôbec žiadny satelitný fix, alebo len prosté GPS s presnosťou na metre). Posudzuje sa z dvoch údajov: z príznaku polohovania kosačky a z vlastného stavu RTK prijímača, na ktorý sa strážca pýta každých pár sekúnd — čerstvý údaj Fixed alebo Float z prijímača sa počíta ako fix, pretože samotný príznak ukazuje Len GPS 5 až 30 sekúnd po každom odchode z nabíjacej stanice, kým prijímač zostáva na Fixed s centimetrovou presnosťou (v2.2.2)

Dve doplnkové pravidlá sú sivé, kým nie je zapnutá samotná ochrana — voľbu nikdy nemožno zapnúť bez prepínača,
ktorý potrebuje, a ťuknutie na sivú voľbu tento prepínač pomenuje. Okno naživo ukazuje, čo ochrana vidí a čo by
urobila, každá pauza je potvrdená vlastným stavom Pozastavené kosačky a pauza, ktorú ochrana zadržala (vnútri polomeru
výnimky pri stanici, pri dokovaní) alebo nemohla potvrdiť, sa zapíše do protokolu udalostí.

Prahy možno nastaviť **pre jednotlivé zóny alebo prechody** — prísne vedľa cesty, voľne na otvorenom
poli — s **tolerančným polomerom okolo stanice**, kde sa kontrola preskočí (fix je hneď pri stanici
zvyčajne slabý a bez tolerancie by kosačka nikdy nemohla odísť). Pozrite
**[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**.

Každé pozastavenie a pokračovanie sa **zaznamená s miestom a presnosťou** v danom čase.

## 📡 Ochrana spojenia RTK

**Samostatná, nezávislá** ochrana, ktorá pozastaví kosenie v okamihu, keď **vypadne rádiové spojenie
medzi základňou RTK a kosačkou**.

Toto je porucha, pri ktorej kosačka prestane prijímať korekcie a **uplýva mimo hraníc**, a je to iný
problém než slabý satelitný fix — preto je to iná ochrana.

- **Pozastaví na mieste**, počká a **automaticky pokračuje**, len čo je spojenie stabilne späť.
- Zámerne sa **nevráti automaticky do stanice**, pretože dokovanie tiež potrebuje spojenie.
- Voliteľné: *pozastaviť aj vtedy, keď je spojenie len slabé*, nielen úplne vypadnuté.
- **Pre jednotlivé zóny a prechody:** hluché miesta LoRa kopírujú terén a v mnohých z nich sa kosačka
  dobre orientuje kamerou — takže každú zónu alebo prechod možno nastaviť na **pozastaviť ako obvykle**,
  **iba pri úplnom výpadku** (slabé spojenie tam ignorovať) alebo **tu nikdy nepozastavovať**. Tam, kde
  sa prekrývajú, vyhráva najprísnejšie a nastavenie pre zónu môže byť vždy len voľnejšie než vaše
  globálne.
- **Preskočiť pri stanici:** stanica v garáži alebo stodole je trvalé hluché miesto; ochrane môžete
  povedať, aby kosačku nechala na pokoji v nastavenej vzdialenosti od nej, takže neuviazne na jedinom
  mieste, z ktorého musí byť schopná odísť.

Oboje sa nastavuje v 📡 **Teplotná mapa spojenia ⚙️** na mape — pozrite
**[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**.

Používajte ju popri ochrane presnosti, buď samostatne, alebo ani jednu — spolupracujú, takže sa
nikdy nehádajú o to, kedy pokračovať. Každé pozastavenie a pokračovanie sa zaznamená s miestom
a hodnotami spojenia.

## Slabá batéria (#31) → návrat do stanice

Chyba slabej batérie pošle kosačku **nabiť a potom automaticky pokračovať**, namiesto toho, aby ju
nechala uviaznutú niekde na dvore.

---

## 🏠 Vlastný „návrat do stanice pri chybe“ kosačky

Vaša kosačka má **vlastné** nastavenie, ktoré ju pošle domov v okamihu, keď narazí na akúkoľvek
chybu. Je to rovnaké nastavenie ako v oficiálnej aplikácii Lymow a Toolkit ho teraz zobrazuje
a nastavuje (**Nastavenia → Bezpečnosť**), takže tieto dve sa nikdy nemôžu rozísť.

**Má prednosť pred automatickým pokračovaním a vždy vyhráva.** Kosačka koná v priebehu sekúnd od
chyby, kým automatické pokračovanie zámerne čaká (predvolene 15 sekúnd), než vymaže chybu
a pokračuje. Takže so zapnutým týmto je obvyklým výsledkom kosačka nájdená **nabíjajúca sa v stanici
s nedokončeným kosením**, a nie kosačka, ktorá sa sama znova rozbehla.

- Nechajte ho **zapnutý**, ak by ste radšej, aby sa kosačka v ťažkostiach bezpečne zaparkovala doma.
- **Vypnite** ho, ak chcete, aby ju automatické pokračovanie znova rozbehlo tam, kde zastala.

Keďže obe nemôžu fungovať naraz, **zapnutie možnosti Povoliť bezpečnostné automatické pozastavenie
toto na kosačke vypne** — naozaj to odošle a prepínač zobrazí uzamknutý vo vypnutej polohe s dôvodom.
Pred verziou v1.45.0 Toolkit tvrdil, že to urobil, ale v skutočnosti nič neodoslal, takže kosačka sa
naďalej sama vozila domov, hoci obrazovka hovorila opak.

Tak či onak, Toolkit zaznamená toto odovzdanie do denníka udalostí.

**Či potom kosačku znova pošle von, je vaše rozhodnutie, nie Toolkitu.** Od verzie v1.46.2 sa
nedokončené kosenie po nabití obnoví len vtedy, keď je zapnutá možnosť **Povoliť automatické dobitie
a pokračovanie** (**Nastavenia → Automatické dobitie**, uložené na kosačke) — a vyjde na **vašej**
úrovni „Pokračovať po nabití na“. S vypnutým týmto nastavením zostane kosenie zaparkované, kým ho
sami neobnovíte.

**Dokovanie je pokyn.** Ak pošlete kosačku domov tlačidlom Do stanice, zostane doma aj so zapnutým
automatickým dobitím a pokračovaním. Von ju znova pošle len **Pokračovať** alebo spustenie nového
kosenia. Pred verziou v1.46.2 mohol Toolkit vyviezť kosačku von sám, len čo sa nabila — vrátane
prípadu, keď ste ju zadokovali zámerne, aby ste ju dostali z dažďa.

## 📡 Slabý signál RTK (#15)

Slabý signál RTK je **stav, nie jednorazová udalosť**. Vymazanie chyby, kým je signál stále slabý,
ju jednoducho vyvolá znova, takže od verzie v1.46.2 obnovenie **čaká, kým sa fix vráti a zostane**,
než ju vymaže. Pokusy zadržané počas čakania sa **nepočítajú do vášho limitu opakovaní**, takže
kosačka, ktorá pod stromom na pár minút stratí fix, nie je odpísaná po troch pokusoch.

Jej vypínač a počet opakovaní sú spolu s ostatnými ovládacími prvkami RTK v **Teplotnej mape
presnosti** na mape — nie v zozname Upozornenia a chyby.

## Čo sa zaznamenáva

Každé bezpečnostné pozastavenie, automatické pokračovanie a opakovanie ide do **Denníka udalostí**
v **[Rozšírených údajoch](Advanced-Data-Tab-sk)**, s časovou značkou, miestom a hodnotami, ktoré to
spustili. Bezpečnostné akcie sa zaznamenávajú **vždy**, aj keď ste všeobecný tok chýb/upozornení
vypli.

**Denník sa uchováva na disku.** Prežije reštarty, aktualizácie aj zatvorenie prehliadača — takže
„čo Toolkit robil o 3:00 ráno?“ je otázka, na ktorú naozaj viete nasledujúce ráno odpovedať.

**📋 Kopírovať** v tomto denníku je to, čo priložiť k hláseniu chyby.

## Odporúčaná úvodná konfigurácia

| Ochrana | Odporúčané |
|---|---|
| Automatické vymazanie zaseknutia nárazníka (E44) | **Zapnuté** — takmer vždy je to falošný poplach |
| Reštarty porúch | Všetko sa teraz predvolene reštartuje — vypnite poruchy, na ktoré sa radšej pozriete sami, a udržujte globálne **Pokusy** mierne (hrsť, nie desiatky) |
| Odpor nožov | **Zapnuté** |
| Ochrana presnosti RTK | **Zapnuté**, globálne voľne, prísne v zónach pri cestách alebo zrázoch |
| Ochrana spojenia RTK | **Zapnuté**, ak sa vám niekedy stalo, že kosačka počas kosenia prešla do offline — potom vyňmite konkrétne hluché miesta, ktoré ste potvrdili na Teplotnej mape spojenia |
| Slabá batéria → stanica | **Zapnuté** |
| Zdvihnúť mechanizmus pri uviaznutí | **Zapnuté**, ak kosíte vysoký alebo nerovný terén — 2 pokusy, návrat po 90 s |

Začnite konzervatívne a po týždni sa pozrite do **Denníka udalostí**. Ak niektorá ochrana pozastavuje
neustále, problémom nie je ochrana — hovorí vám niečo skutočné o danom mieste.

---

## ⚠️ Pomôžte to zlepšiť

Obnovenie po chybách potrebuje **spätnú väzbu z reálneho sveta** — chybových kódov je vonku viac,
než ich kedy jeden trávnik dokáže vyprodukovať. Ak vaša kosačka vyhodí kód a Toolkit ho zvládne
dobre, alebo zle, dajte to prosím vedieť:

- **Aký kód** to bol (Denník udalostí ho pomenúva)
- **Čo sa stalo** — zotavila sa, zacyklila sa, alebo to vzdala?
- **Čo ste očakávali**

Napíšte to do [skupiny na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) alebo otvorte
[issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). Práve takto sa
logika obnovenia naozaj zlepšuje.
