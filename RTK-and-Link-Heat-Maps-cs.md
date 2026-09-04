🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# Teplotní mapy RTK a spojení

Dvě nezávislé teplotní vrstvy na mapě, každá s vlastním nastavením ⚙️. Můžete zobrazit jednu, obě,
nebo žádnou. Jsou 🧰 pouze v Toolkitu, sestavují se z **každého sekání, které provedete**, a nepřidávají
**žádné další využití cloudu** — ta data už stejně proudí.

Odpovídají na dvě různé otázky a vědět, která je která, ušetří spoustu hádání.

## Nejprve dvě věci, které se mohou pokazit

Vaše sekačka se v prostoru orientuje pomocí **RTK GPS**: přijímá signály ze satelitů *a* korekční
proud ze své **základnové stanice RTK**, který se posílá přes **rádiové spojení LoRa**. Fungovat musí obojí.

| Vrstva | Otázka, na kterou odpovídá | Typická příčina špatného místa |
|---|---|---|
| 🛰 **Teplotní mapa přesnosti** | *Vidí sekačka tady na oblohu dost dobře?* | Stromy, budovy, ploty, signál odražený od stěn |
| 📡 **Teplotní mapa spojení** | *Slyší sekačka tady ještě základnovou stanici?* | Vzdálenost, terén, stěna nebo svah mezi základnou a sekačkou |

**Sekačka, která zabloudí mimo hranice, má obvykle problém se spojením, ne s přesností.** Když
rádiové spojení vypadne, přestanou přicházet korekce a poloha se rozjede.

## 🛰 Teplotní mapa přesnosti

Barevná mřížka, která ukazuje, jak dobrý je **satelitní (RTK) polohový fix** po celém vašem pozemku —
ostrý / zhoršený / špatný.

Použijte ji k tomu, abyste:

- **Umístili svou základnu RTK.** Přesuňte ji, posekejte, porovnejte. Tohle je nejrychlejší způsob,
  jak najít opravdu lepší místo, místo abyste jen hádali.
- **Našli problémová místa** — tamten záhon pod stromy, kde je to vždycky nervózní.
- **Rozhodli, kde limity uvolnit nebo přitáhnout** (níže).

## 📡 Teplotní mapa spojení

Jak zdravé je **rádiové spojení základna ↔ sekačka** na každém místě. Tohle je ta vrstva, která najde
**zóny bez komunikace** a skutečné **limity dosahu a terénu** vaší sestavy.

Pokud je vzdálený roh tady trvale červený, žádné ladění GPS nepomůže — sekačka tam svou
základnu neslyší. Umístěte základnu výš nebo více do středu, nebo se smiřte s tím, že ten roh
vyžaduje jiný přístup.

## Jak je číst

- Obě přikládají **větší váhu nedávným průjezdům**, takže **trvalá** mrtvá zóna jasně vynikne,
  zatímco jednorázový výkyv vybledne. To je záměr — brání to tomu, aby jedno špatné odpoledne
  natrvalo pošpinilo mapu.
- **Najeďte kamkoli myší**, abyste si přečetli přesná čísla pro dané místo.
- **Vyberte si vlastní barvy** pro každé pásmo z palety — žádné psaní hex kódů.
- Vykreslují se jen **tam, kudy sekačka skutečně projela**. Prázdná místa znamenají, že tam zatím
  nejsou data, ne že jsou data dobrá.

## 📡 Automatický protokol výpadků 🧰

Pokud vaše sekačka **náhodně ztrácí spojení RTK a přejde do offline** — a pak se za pár minut vrátí,
někdy až po zabloudění mimo hranice — tohle to za vás zachytí.

Toolkit **sám zaznamenává každý výpadek a obnovení**, včetně:

- **časového razítka**
- **místa**, kde k tomu došlo
- **hodnot spojení** v danou chvíli

Takže se nepravidelný, náhodný výpadek zachytí, **aniž byste museli sedět a čekat u diagnostické
obrazovky, až nastane**. Přečtěte si ho v **Teplotní mapě spojení ⚙️**.

Tohle je ta úplně nejužitečnější věc, kterou lze přiložit při hlášení problému typu „sekačka mi pořád
přechází do offline“.

## 🛰 Limity přesnosti RTK pro jednotlivé zóny 🧰

Můžete nastavit, **jak přesný musí být GPS fix, než Toolkit sekačku pozastaví** — a nastavit to
**zvlášť pro každou zónu nebo průchod**.

Proč na tom záleží: jeden globální práh vás nutí k nemožné volbě, pokud je váš pozemek smíšený.
Dost přísný pro pruh u silnice znamená, že sekačka na otevřeném poli neustále zastavuje;
dost volný pro pole znamená žádnou skutečnou ochranu tam, kde na ní záleží.

Takže:

- **Volnější** na širých otevřených plochách, kde je chvilkové rozjetí neškodné.
- **Přísnější** poblíž silnice, sráz, rybníka nebo záhonu.
- Tam, kde se zóny **překrývají**, platí **nejpřísnější** limit.
- Kolem nabíjecí stanice je **poloměr, kde se kontrola přeskakuje**, protože fix je přímo u stanice
  obvykle špatný — bez této tolerantní zóny by pojistka sekačce bránila vůbec kdy vyjet.

**Jak ho nastavit:** **nejprve** vyberte na mapě zóny nebo průchody, pak otevřete ⚙️, nastavte
hodnotu a stiskněte **Uložit limit do vybraných**. Uložené položky ukazují odznak 📍, když na ně na
mapě najedete. **Zrušit přepsání u vybraných** je vrátí zpět na globální limit. Když není nic vybráno,
hodnota, kterou nastavíte, *je* globální limit.

### Nastavování čísel

Limit i poloměr stanice používají **tlačítka ▼ ▲ s políčkem, do kterého lze psát**, ne posuvník.
Podržte tlačítko pro rychlý pohyb; velikost kroku se u menších čísel zjemňuje, takže 0,05 m se trefí
stejně snadno jako 87 m — což by posuvník přes celý rozsah nikdy nedokázal, obzvlášť palcem.

**Obojí jde až do 100 m.** To zní pro trávník absurdně, a pro trávník to absurdní je. Existuje to pro
nabíjecí stanice uvnitř garáže, stodoly nebo schované za domem, kde může sekačka hlásit *desítky metrů*
nejistoty, dokud se necouvne ven na otevřené prostranství. Nastavit tak vysoký limit fakticky znamená
říct „tady nehlídej“ — což je přesně správné na místě, kde se sekačka stejně naviguje podle kamery.

> **Pokud jste někde nastavili volný limit a přesto to pozastavuje**, ujistěte se, že máte verzi v1.39
> nebo novější. Předtím vedla velmi špatná hodnota k tomu, že Toolkit bral v úvahu většinu vašeho pozemku
> najednou a pak uplatnil nejpřísnější limit, jaký kdekoli našel — takže volný limit, který jste pro to
> přesné místo nastavili, se nikdy nemohl projevit. Vyhrává limit pro místo, kde sekačka právě teď je.

## 📡 Pozastavování podle spojení (LoRa) pro jednotlivé zóny 🧰

Stejná myšlenka, uplatněná na **rádiové spojení** — a pro většinu lidí je tahle užitečnější.

Mrtvá místa LoRa se řídí **terénem**, ne vaším trávníkem. Za kůlnou, dole na svahu, za kamennou
zdí: spojení tam vypadne pokaždé, a na spoustě těchto míst sekačka dál perfektně sleduje polohu podle
kamery. Zastavit tam sekání není bezpečnost, je to jen přerušení. Ale o dvě zóny dál, u silnice, je
vypadlé spojení opravdu důvod k zastavení.

Takže každá zóna a průchod se dá nastavit na jedno ze tří chování:

| Chování | Co se tam stane |
|---|---|
| **Pozastavit jako obvykle** (výchozí) | Použije vaše globální nastavení pojistky spojení |
| **Jen při úplném výpadku** | Skutečný výpadek stále pozastaví; pouze *slabé* spojení se **zde** ignoruje |
| **Zde nikdy nepozastavovat** | Pojistka spojení je pro to místo úplně vypnutá |

- Vyberte zóny/průchody na mapě, otevřete 📡 **Teplotní mapu spojení ⚙️**, zvolte chování a stiskněte
  **Uložit chování do vybraných**. Uložená místa ukazují po najetí odznak 📡.
- Tam, kde by sekačka mohla být ve více zónách najednou, platí **nejpřísnější** volba — výjimka nikdy
  nepřebije přísnějšího souseda.
- Nastavení pro jednotlivou zónu může být jen *volnější* než vaše globální, nikdy přísnější.
- **Přeskočit poblíž nabíjecí stanice** funguje i tady, ze stejného důvodu jako u pojistky přesnosti:
  nabíjecí stanice v budově je trvalé mrtvé místo a pozastavení tam sekačku uvězní na jediném místě,
  odkud musí umět vyjet.

> **Začněte úzce.** Udělejte výjimku jen pro to konkrétní mrtvé místo, které jste si na teplotní mapě
> spojení potvrdili — ne pro celou půlku pozemku. Pojistka existuje proto, že sekačka, která ztratí
> korekce, může zabloudit mimo hranice, a každá výjimka je místo, kde se to stát nemůže.

Pojistky, které na tohle všechno reagují — pozastavují a obnovují sekání — najdete na stránce
**[Bezpečnostní pojistky a automatické obnovení](Safety-Guards-and-Auto-Recovery-cs)**.

## Praktický postup

1. **Sekejte týden nebo dva normálně.** Nechte obě teplotní mapy naplnit.
2. **Podívejte se nejdřív na Teplotní mapu spojení.** Každá trvale špatná oblast je problém s umístěním
   základny nebo s terénem — vyřešte to dřív, než začnete ladit cokoli jiného.
3. **Pak se podívejte na Teplotní mapu přesnosti.** Trvale špatná místa pod stromy nebo u domu jsou
   fyzika; naplánujte to tak, abyste se jim vyhnuli.
4. **Nastavte limity přesnosti pro jednotlivé zóny** — přísně tam, kde je chyba drahá, volně tam, kde není.
5. **Udělejte výjimku pro potvrzená mrtvá místa LoRa** — ta, která Teplotní mapa spojení ukazuje pokaždé
   červeně a o kterých víte, že tam sekačka jede dál bez problémů. Nejdřív použijte *Jen při úplném výpadku*;
   po *Zde nikdy nepozastavovat* sáhněte jen tam, kde ani úplný výpadek nedělá potíže.
6. **Zapněte ochrany** v okně ⚙️ každé tepelné mapy, aby sekačka skutečně pozastavila místo sečení naslepo. Každá
   ochrana funguje sama o sobě — v Nastavení nemusí být nic zapnuté a okno živě ukazuje, co ochrana vidí a co by
   udělala.
7. **Zkontrolujte protokol výpadků** po každém incidentu typu „zase to přešlo do offline“.

## Související

- Živá čísla a záznamník RTK: **[Pokročilá data](Advanced-Data-Tab-cs)**
- Co pozastavuje a obnovuje sekání: **[Bezpečnostní pojistky](Safety-Guards-and-Auto-Recovery-cs)**


## 🛰 Oblasti Float a bez fixu *(v1.46)*

Dvě další barvy vedle těch tří přesnostních, které se zapínají spolu s **Show Float / No-fix areas**.
Odpovídají na jinou otázku než přesnostní barvy: ne *jak těsný byl fix*, ale *jestli vůbec byl použitelný
fix k dispozici*.

- **Float fix** — sekačka tam zvládla jen částečný fix, zhruba 40 cm místo centimetrů. Obvykle stromy,
  stěna nebo střecha, které jí omezují výhled na oblohu.
- **Bez fixu** — žádné RTK řešení: buď vůbec nic ze satelitů, nebo jen běžné GPS,
  přesné na metry — pro sečení až k hranici stejně nepoužitelné.

**Místa bez fixu se před verzí v1.46 nikdy nezaznamenávala.** Nemají žádnou hodnotu přesnosti k uložení,
takže je mapa prostě zahodila — což znamenalo, že ta jediná věc, kterou by stálo nejvíc za to vidět, byla
tou jedinou, která chyběla. Nyní se zaznamenávají a **neovlivňují** hodnoty průměrné a nejhorší přesnosti
zobrazené v nastavení teplotní mapy, protože nikdy žádnou přesnost neměřila.

Ty dvě barvy se vykreslují **přes** přesnostní barvy, takže místo bez fixu není nikdy schované pod
nějakou pod ním. Fungují i samostatně: vypněte teplotní mapu přesnosti a tyto nechte zapnuté, a zobrazí
se jen oblasti Float a bez fixu.
