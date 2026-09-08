🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt)

# 📜 Karta Pokročilá data

Vše pokročilé na jednom místě, v rozbalovacích sekcích. Nic zde není pro každodenní sekání potřeba —
ale právě sem se podíváte, když se něco pokazí, a právě z toho vznikne dobré hlášení chyby.

## Historie sekání a celkové součty 🧰

Vaše dokončená sekání a průběžné součty: posekaná plocha, strávený čas, počet dokončených sekání.

**Stáhněte si to.** Sekce Historie sekání má **Rozsah exportu** — Dnes, Tento týden, Posledních 30 dní, Vše, nebo vlastní od/do — s **📋 Copy · ⬇ CSV · ⬇ TXT**. Soubor je uspořádán do tří částí: vaše **celkové součty**, **každé sekání** v daném rozsahu (datum, zóny, plocha, %, čas a spotřebovaná baterie) a **rozpis podle zón**. Nastavení podle zón odpovídá vašemu **aktuálnímu** nastavení mapy, protože sekačka ukládá, které zóny každé sekání posekalo, a jeho plochu/čas/%, ale ne nastavení, které tehdy použila. Velký export **Vše** načítá celou historii z cloudu, takže může chvíli trvat — tlačítka zobrazí ukazatel průběhu a zůstanou neaktivní, dokud není soubor připraven, takže stačí jedno klepnutí.

## Živá diagnostika 🧰

- **Motor a nože** — problémy s pojezdem a noži, které sekačka hlásí, srozumitelně vysvětlené:
  přehřátí, zaseknutí/odpor, nadproud, uvíznutí, nadzvednutí/naklonění. Je tu i teplota motoru a
  odebíraný proud; vysoký proud znamená, že motor s něčím zápasí.
- **Počítač s Toolkitem** — volné místo na disku, kde jsou data Toolkitu, živě. Pod 2 GB zčervená: v Home
  Assistantu je to hranice, pod kterou se přestanou nabízet aktualizace doplňků a databáze může selhat.
  Tento panel se otevře, i když se vlastní stránka Úložiště v Home Assistantu neotevře.
  Hlásí také, když je disk **pouze pro čtení** (Linux to udělá po chybě disku — disk může selhávat): nic se pak
  nedá uložit a příkazy sekačce se stále odesílají, ale hlásí, že nebyla uložena žádná záloha.
- **RTK / GPS** — kvalita fixu (Bez fixu / Float / RTK fixed) jako verdikt Toolkitu z příznaku polohování sekačky a z čerstvého vlastního údaje RTK přijímače (poznámka říká, který rozhodl, když se neshodnou), vodorovná přesnost v metrech, sledované satelity podle pásma, odstup signálu od šumu a stáří korekčních dat ze základny (nižší je čerstvější a lepší).
- **Síť / mobilní síť** — na jakém spojení sekačka je, název a signál Wi-Fi, signál LTE, stav SIM.
- **„Vše“** — každá hodnota, kterou sekačka posílá, v surové podobě. Užitečné, když vás někdo
  požádá o kontrolu něčeho konkrétního.

Najeďte na **?** vedle libovolné hodnoty a zobrazí se srozumitelné vysvětlení, co znamená.

## 🔋 Baterie a nabíjení *(v1.46, přepracováno ve v1.49)*

Baterie dělá tři různé věci a až do v1.49 z nich tento protokol viděl jen jednu. Věděl, jestli se
sekačka nabíjí, takže **všechno ostatní se zaznamenalo jako stání ve stanici** — včetně dokončených
sekání. Jízda, která za dvě hodiny spotřebovala 63 % baterie, se objevila jako *„Ve stanici, nenabíjí
se — 99 % → 36 %“* a táhla s sebou i údaj o vybíjení při odstavení.

Sekání, dobíjení a stání ve stanici jsou teď tři samostatné věci.

**Sekání** — jedna cesta od nabíjecí stanice, od jejího opuštění po návrat, včetně cesty domů a
jakéhokoli dálkového řízení. Ukazuje, co tato cesta stála: spotřeba baterie za hodinu a **kolik
trávníku za to bylo**, ve vašich vlastních jednotkách. To poslední číslo je ta hodnota, kterou se
vyplatí sledovat v průběhu sezóny — klesající plocha posekaná na procento baterie je způsob, jak se
tupé nože, hustý porost nebo stárnoucí akumulátor projeví dřív, než vás překvapí.

**Dobití** — jedno doplnění, od procenta, se kterým sekačka zadokovala, až do plna, na jediném
řádku. Zadokovaná Lymow se nenabije do plna a neskončí: klesne o pár procent, sama se dobije a tak
pořád dokola, často mnohokrát za den. Skutečné doplnění je rozprostřeno přes mnoho takových cyklů,
takže se poskládají zpět dohromady — i s mezerami, protože ten čas je součástí toho, jak dlouho to
trvalo. Malé dobití již plného akumulátoru se jako dobití nepočítá.

**Ve stanici** — pomalé vybíjení při odstavení, měřené jen z času skutečně stráveného odstavením.

Pod nimi se přesně jako dřív uchovává úplná historie připojení a odpojení, protože právě díky ní je
nabíjecí porucha čitelná: každá porucha, kterou sekačka v tu chvíli nahlásila, se zobrazí na svém
řádku, což z *„zase chyba 51“* udělá *„chyba 51 poté, co se čtyřicet minut nabíjela“*.

Otevírá se srozumitelným shrnutím posledního dne, například:

> Sekání spotřebovalo asi 27 % baterie za hodinu během 2 jízd. Dobíjení zabralo asi 1,2 hodiny, aby
> vrátilo 63 %. Odstavená ve stanici ztrácí asi 3 % za hodinu. Během nabíjení byla dvakrát nahlášena porucha:
> Nabíjení nezjištěno.

Řádky zaznamenané **před v1.49** zůstávají tak, jak jsou, a nezapočítávají se do žádného z údajů —
nedokážou říct, kterou z těch dvou věcí byly, a odhadování by vrátilo sekání zpět do čísla za stanici.
Vypnutím a opětovným zapnutím **Zaznamenávat nabíjení** začne čistý protokol.

Jeden řádek na každou **změnu** stavu nabíjení, nikdy jeden na každé čtení, takže sekačka odstavená
týden nezaplní soubor. Zaznamenávání je ve výchozím stavu zapnuté: čte data, která sekačka už tak
posílá, takže nepřidává žádné cloudové využití. K zastavení nových řádků slouží přepínač a k vymazání
historie 🗑.

## Protokol událostí 🧰

Historie s časovými značkami všeho podstatného:

- Každá **bezpečnostní pauza, automatické pokračování a opakovaný pokus** — s místem a hodnotami,
  které je spustily.
- Každá **chyba a varování, které sekačka hlásí, srozumitelně vysvětlené** — „Nadproud nožů“,
  „Sekačka uvízla“, „Slabý signál RTK“ a tak dále.
- **Události spojení** — výpadky spojení, obnovení a spory o účet („tento účet používá jiná
  aplikace“).

**Ukládá se na disk**, takže přežije restart, aktualizaci i prosté zavření prohlížeče — protokol,
který si ráno přečtete, v sobě má i včerejší noc.

Proud chyb a varování můžete zapnout nebo vypnout; **bezpečnostní akce se zaznamenávají vždy**.
Přechodné kódy, které se objevují při spouštění (jako „Časový limit spuštění polohové služby“), se
zaznamenávají úsporně, aby seznam nezahltily.

**📋 Kopírovat** vezme celý protokol jedním klepnutím — je to ta jediná nejužitečnější věc, kterou
lze přiložit k [hlášení chyby](Reporting-Bugs-and-Security-cs).

## Záznamy RTK 🧰

Pro dohledávání problémů s rádiem LoRa nebo navigací GPS.

- Živý údaj o **bitech za sekundu** a **přesnosti** v záhlaví.
- Volitelný **rekordér**, který zaznamenává data GPS a LoRa dohromady, **jeden řádek na každý
  kontrolní signál**. Zaznamenává i **bez otevřeného prohlížeče**.
- Od **v1.48.2** se během zapnutého zaznamenávání Toolkit ptá sekačky **zhruba každé 2 sekundy**
  místo obvyklých 30, když se nikdo nedívá — tak rychle, jak sekačka odpoví. To je důležité: dřív
  protokol ukazoval, jak často se ptá *Toolkit*, ne jak často *vaše sekačka* hlásí, takže sekačka,
  která hlásí rychle, vypadala stejně jako ta, která hlásí pomalu. **Dokud je zapnuté, spotřebovává
  znatelně víc dat — až dokončíte záznam, vypněte ho.**
- Můžete ho seřadit, filtrovat podle GPS nebo LoRa, **📋 zkopírovat** nebo **exportovat do CSV či
  TXT** — stažený soubor odpovídá kartě, na které právě jste.
- Každý řádek začíná sloupcem **Sekačka** — který stroj ho vytvořil, takže záznamy z několika strojů
  zůstávají rozlišitelné — a za ním následuje **Stav**: co sekačka v tu chvíli dělala (Seká,
  Pozastaveno, Dokování, Nabíjí se, Dálkové ovládání a tak dále). Stav je kontext, který zbytek řádku
  potřebuje. Slabý fix, když sekačka stojí ve stanici pod okapem, je normální; stejná čísla při stavu
  **Seká** jsou porucha, kterou hledáte. Oba sloupce jsou i ve staženém CSV a TXT, se stavem vypsaným
  slovy.
- Pak čas vzorku a údaje: kvalita fixu jako vlastní příznak sekačky (**Kval. fixu**) a jako verdikt Toolkitu (**Fix** — příznak zvýšený čerstvým údajem z RTK přijímače, hodnota, kterou posuzuje hlídač přesnosti) vedle sebe, přesnost, stáří korekcí, propustnost LoRa na kanál, stav základny a chybovost, **satelity celkem a počty podle pásma (L1/L2/L5)**, **odstup signálu od šumu podle pásma**, **rádiové rušení (CW)** a **zisk přijímače (PAG)** na kanál a poloha.
- Záznamy, které jste pořídili **před v1.41.1**, také ukazují oba sloupce — stav se zaznamenával
  vždy, jen se nezobrazoval. Nic není třeba zaznamenávat znovu.

> Nejste si jistí, co který sloupec znamená? **📖 slovníček** (vedle čísla verze v záhlaví) definuje
> každý z nich, rozepisuje každou zkratku a vysvětluje všech 113 chybových a varovných kódů sekačky.

Pokud vaše sekačka náhodně ztrácí spojení RTK a bloudí, zapněte rekordér a nechte ho běžet — pak
exportujte úsek kolem incidentu. Podívejte se také na automatický **protokol výpadků** v
**[Teplotní mapy RTK a spojení](RTK-and-Link-Heat-Maps-cs)**, který výpadky zachytává sám, aniž byste se
na to dívali.

## Historie telemetrie a skenery polí 🧰

Průběžná historie dat sekačky plus výzkumné nástroje, které prohledávají živá data na nová nebo
neznámá pole — takto Toolkit roste, jak se mění firmware sekačky. **📋 Kopírovat** vezme celý výstup
skenu.

Jsou to pozorovací nástroje pouze pro čtení. Lze je bezpečně spustit a na sekačce nic nemění.

## Co přiložit k hlášení chyby

1. Vaše **verze** (zobrazená v záhlaví).
2. Kopie **Protokolu událostí** pokrývající dobu, kdy se to pokazilo.
3. Co jste čekali oproti tomu, co se stalo, a čas, kdy se to stalo.
4. Pokud jde o RTK/spojení: **export záznamu RTK**.

> ⚠️ **Než je někam veřejně vložíte:** tyto exporty mohou obsahovat vaše **souřadnice GPS**,
> což je poloha vašeho pozemku. Nevkládejte surová mapová nebo polohová data do veřejného
> issue. Viz **[Hlášení chyb a bezpečnostních problémů](Reporting-Bugs-and-Security-cs)**.
