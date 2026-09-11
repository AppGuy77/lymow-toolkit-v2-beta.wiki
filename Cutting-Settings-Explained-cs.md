🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Nastavení sekání podrobně

Otevřete **Nastavení sekání** z mapy na **[kartě Přehled](Overview-Tab-cs)**. Vše ovládáte posuvníky
(pohodlné na telefonu), s **živým náhledem úhlu sekání**, který na vaše zóny při přetahování
vykresluje pruhy sekání.

Jedno tlačítko **Uložit všechna nastavení** uloží celý panel a vaše volby se **pamatují** —
nevracejí se ke starým hodnotám a přežijí i čistý prohlížeč.

> **Nic zde nemění sekání, které už běží.** *(v1.47.1)* Sekačka si tato nastavení
> uloží a použije je od **příštího** sekání — tak stroj funguje, není to omezení
> Toolkitu. Chcete-li vyzkoušet jiné nastavení na trávě, kterou sečete teď: zastavte sekání, uložte a
> spusťte ho znovu. Dřívější verze měly tlačítko **Apply to mower**, které naznačovalo opak; bylo
> odstraněno, spolu s rozdělením na „živá“ a „mapová“ nastavení.

---

## 🔑 Jedno pravidlo, které rozhoduje, kam nastavení půjde

> **Nic nevybráno → nastavení je GLOBÁLNÍ, pro všechny zóny.**
> **Zóny vybrané na mapě → jen ty hodnoty, které se LIŠÍ od globálních, se stanou vlastními
> nastaveními těchto zón.** Všechno ostatní se dál řídí globálním.

Je to stejné pravidlo, jaké používá oficiální aplikace. Týká se výšky, rychlosti, úhlu, vzoru,
křížového sekání, rozestupu, obvodu a nastavení překážek.

**Uložení globálních nastavení, když jsou některé zóny přizpůsobené, se zeptá, co dělat** *(v1.51.7)*:
**Zachovat vlastní** — každá zóna si ponechá jen hodnoty, které si přizpůsobila; každé jiné nastavení
u každé zóny se řídí novým globálním. **Přepsat zóny** — vlastní nastavení zón se v sekačce smažou,
takže všechny zóny používají globální, a výsledné okno ukáže, co si sekačka skutečně ponechala.

**Toolkit a oficiální aplikace sdílejí jednu sadu nastavení.** Obě čtou a zapisují stejnou globální
konfiguraci a konfigurace jednotlivých zón v sekačce, a poslední uložení vyhrává, u každé zóny.
Globální nastavení uložené v Toolkitu se ukáže v aplikaci; globální změněné v aplikaci Toolkit
zachytí, jakmile sekačka příště pošle svou mapu.

Zóny s různým nastavením se **sečou společně v jednom běhu** — každá zóna si své nastavení nese v
sekačce, takže se běh nemusí rozdělovat.

Nastavení jednotlivých zón se ✅ **ukládá v sekačce**: rozestup drah, vzor, úhel křížového sekání,
pořadí sekání, objezdy a směr obvodu, objezdy zakázaných zón, detekce překážek, sledování okraje,
vnější vyhazování, výška sekání, rychlost sekání a rychlost nožů — to vše se uloží k vybrané zóně.
Zóny, které jste nepřizpůsobili, se řídí vašimi globálními nastaveními a mění se s nimi.
**Skenování konfigurace mapy** (Nastavení → Pokročilé) u každé zóny vypíše, co si ukládá sama a čím
bude sekat.

---

## Nastavení sekání ✅

Toto jsou skutečná nastavení sekačky, takže je vidí i oficiální aplikace Lymow. Všechna se používají
od vašeho příštího sekání.

| Nastavení | Poznámky |
|---|---|
| **Výška sekání** | Výška žacího ústrojí. |
| **Rychlost sekání** | Jak rychle jede při sekání. |
| **Rozestup drah** | **25 / 30 / 35 cm** — hodnoty, které sekačka přijímá. |
| **Rychlost nožů** | **Eco · Standard · Power · Turbo**, zobrazené jako čtyři tlačítka se zvýrazněným vaším nastavením *(v1.47.1)* — viz níže. |

**Průjezd průchody** je dole v panelu pod vlastním nadpisem: **výška žacího ústrojí v průchodu**,
**detekce překážek v průchodu** (výchozí **Chytrý**) a **zvednutí všesměrových kol**. Tyto nastavují
samotné průchody, takže platí pro celý stroj — použijí se, ať máte vybrané zóny, nebo ne. Ukládá je
Toolkit a **znovu se použijí při každém spuštění sekání**, takže se nemohou potichu vrátit na výchozí
hodnoty sekačky.

### Rychlost nožů je úroveň, ne RPM

Sekačka přijímá **čtyři úrovně nožů** — **Eco**, **Standard**, **Power** a **Turbo**. Od v1.47.1 jsou
to čtyři tlačítka napříč panelem, se zvýrazněným tím, na které jste nastaveni, takže rychlost nožů
vidíte, aniž byste cokoli otevírali.

Toolkit záměrně ukazuje jen názvy. Dřívější verze nabízely číslo RPM (3000–6000), které sekačka
ořízla na své maximum — což znamenalo, že nože běžely **pořád na Turbo** bez ohledu na to, co jste
nastavili. To je opraveno; pokud jste ve staré verzi nastavili RPM, převede se na odpovídající úroveň.

(**Naměřené** RPM, na kterých se nůž skutečně točí, jsou samostatná, reálná hodnota — jsou v
diagnostice **[Pokročilá data](Advanced-Data-Tab-cs)**.)

### Rychlost nožů podle zóny ✅

Úroveň nožů můžete nastavit **pro každou zónu** a ukládá se v sekačce spolu s ostatními nastaveními
toho zóny, připravená pro příští sekání této zóny.

---

## Nastavení mapy ✅ *(uloží se do mapy, když nejsou vybrané žádné zóny)*

Tato se zapisují do samotné mapy, stejně opatrně, jak to dělá oficiální aplikace:

> **Sekačka musí být nečinná** a **zapíše se jen to, co jste změnili** (čtení-sloučení-zápis) — takže
> uložení jednoho nastavení nemůže omylem resetovat ostatní.

| Nastavení | Možnosti |
|---|---|
| **Úhel sekání** | **Optimalizovaný**, nebo pevný úhel 0–180° |
| **Úhel křížového sekání** | Křížový úhel používaný Šachovnicí |
| **Barva křížového sekání** | Barva, kterou mapa vykresluje křížový průjezd (v1.47) |
| **Průhlednost křížového sekání** | Jak průhledná ta barva je, abyste mohli oba průjezdy porovnat (v1.47) |
| **Rozestup drah** | **25 / 30 / 35 cm** (hodnoty, které sekačka přijímá) |
| **Pořadí sekání** | **Nejprve vnitřek**, **Nejprve obvod**, nebo **Pouze vnitřek** |
| **Objezdy obvodu** | Kolik okrajových objezdů |
| **Směr objezdu obvodu** | **Po směru hodin**, **Proti směru hodin**, nebo **Náhodný** |
| **Objezdy okolo zakázaných zón** | Objezdy kolem zakázaných zón |
| **Vyhýbání překážkám** | Zapnuto/vypnuto |
| **Detekce překážek na obvodu** | Zapnuto/vypnuto |
| **Sledování okraje** | **Přesně** nebo **Posun** |
| **Vybíjení mimo stanici** | Zapnuto/vypnuto |

**Každé z těchto se v sekačce po zápisu potvrdí** — včetně nastavení nastavených na „vypnuto“ nebo
nulovou hodnotu. To je důležité: ta se dříve cestou k sekačce potichu zahazovala, takže volba
„Nejprve obvod“ (nebo vypnutí něčeho) vypadala, že se uložila, ale nikdy se ve skutečnosti
nepoužila. Pokud se zápis nepotvrdí, Toolkit vám to řekne, místo aby tvrdil, že uspěl.

---

## 🎨 Vzor sekání ✅

| Vzor | Co dělá |
|---|---|
| **Cikcak** | Standardní tam a zpět. |
| **Šachovnice** | Křížové / šachovnicové — dva křížící se průjezdy, pod vámi zvoleným křížovým úhlem. |
| **Adaptivní cikcak** | Cikcak, který se přizpůsobí tvaru zóny. |

Šachovnicový vzor se odesílá s přesnou kombinací nastavení, kterou sekačka potřebuje, aby oba
křížící se průjezdy položila správně — ověřeno na skutečném stroji. Pokud vám Šachovnice dřív nikdy
nefungovala, tohle je proč.

### Zobrazení toho, co křížový průjezd pokryl *(v1.47)*

Křížové sekání seká stejnou zónu **dvakrát, ve dvou směrech**. Oba se dřív vykreslovaly stejně
zeleně, takže nebylo jak poznat, jestli druhý průjezd nevynechal pruh.

Křížový průjezd se teď vykresluje **vlastní barvou** — ve výchozím stavu oranžovou — přes ten první.
Kdekoli, kam ještě nedosáhl, se pod ním stále ukazuje jako posekáno, takže vynechané místo vynikne,
dokud s ním má ještě smysl něco dělat.

Jak barva, tak **jak průhledná je** sedí hned vedle zaškrtávátka **Křížové sekání**, zde i v panelu
vícenásobného sekání. Je to jedno nastavení: změňte ho na jednom místě a druhé ho následuje. Snižte
průhlednost, abyste přes druhý průjezd viděli ten první a porovnali je.

Obě barvy zůstanou na mapě i po sekání — po dokončeném sekání, po zrušeném i po návratu do stanice.
Spuštění nového sekání vymaže nátěr **jen pro zóny, které to sekání skutečně poseká**; všechno
ostatní zůstane, jak jste to nechali. Tlačítko 🗑️ stále vymaže vše pro danou sekačku.

> **Opraveno ve v1.47.1:** na v1.47.0 se tato barva mohla objevit u sekání, které **nebylo** křížové —
> mapa při sekání vykreslovala zeleně, pak za strojem část přebarvila oranžově. Zacházela
> s běžnou hranicí průjezdu (přechod z vnitřku na objezdy obvodu, nebo přesun na další
> zónu) jako se začátkem křížového průjezdu. Křížová barva se teď používá jen tam, kde je zóna
> skutečně nastavená na křížové sekání. Pokud z toho máte oranžovou, po aktualizaci se sama vymaže — vaše
> pokrytí to neovlivní.

---

## ⧉ Vícenásobné (dohánějící) sekání 🧰

Pro vysokou nebo přerostlou trávu — sečte stejné zóny v jednom běhu několikrát a snižujte trávu
postupně, místo abyste ji seřezali. Veškeré podrobnosti na stránce **[karty Přehled](Overview-Tab-cs)**.

**Každý průjezd nese svá vlastní tři nastavení:**

| Na průjezd | |
|---|---|
| **Výška sekání** | jak nízko ten průjezd jde |
| **Rychlost sekání** | pomalejší seká líp v husté trávě a je šetrnější k motoru nožů |
| **Rychlost nožů** | Eco / Standard / Power / Turbo pro ten průjezd |
| **Rozestup drah** | jak daleko od sebe ten průjezd klade své dráhy (25/30/35 cm) — jeďte zpočátku šířeji, ať uberete objem, a na dokončení hustěji |

Takže dvouprůjezdový běh se může prvním průjezdem plazit na Turbo a 4" a pak dokončit rychleji a
tišeji na 2". Vaše běžná nastavení se po skončení běhu automaticky vrátí zpět.

**Zóny větší než jedno nabití fungují.** Pokud baterie během průjezdu klesne, sekačka zadokuje,
dobije a ten průjezd si dokončí sama (její chování Automatické dobíjení a pokračování) — běh vydrží a
další průjezd se odešle až tehdy, když ten aktuální opravdu skončí. Přehled během čekání ukazuje
„Průjezd 1 z 2 pozastaven — dobíjí se“. Pokud je Automatické dobíjení a pokračování na sekačce
vypnuté, běh čeká u stanice, dokud nedokončený průjezd neobnovíte sami.

### Křížové sekání u průjezdu

Nastavte ho **přímo v panelu vícenásobného sekání**, pod položkou Obvod (okraj) — zaškrtněte **Přidat
křížový (šachovnicový) průjezd** a zvolte:

- **Pouze poslední průjezd** — obvyklá volba. Běžné průjezdy trávu snižují; dokončovací průjezd je
  křížové sekání na vaší konečné výšce.
- **Pouze první průjezd**
- **Každý průjezd**

Křížový úhel se nastavuje rovnou tam. Křížový průjezd se automaticky přepne na **Optimalizovaný** úhel
sekání, protože šachovnicový vzor ho na této sekačce potřebuje — pevný úhel způsobí, že seká jen
jeden průjezd a zadokuje. Váš běžný vzor se po skončení běhu obnoví.

**Úhel sekání běžného průjezdu** umožní nekřížovým průjezdům používat pevný úhel i během křížového
sekání a **Každý průjezd sekat pod jiným úhlem** rozvějíří průjezdy *z* vašeho úhlu (ne z 0°). Toto
políčko je nedostupné jen tehdy, když není z čeho otáčet — Optimalizovaný úhel bez křížového průjezdu.

## 🔄 Upravovat posun úhlu sekání — nikdy neklaďte stejné pruhy dvakrát 🧰

Vedle **Vícenásobného sekání** na kartě Mapa je **Upravovat posun úhlu sekání**. Zapněte ho a sekačka
**po každém dokončeném sekání trochu posune úhel sekání**, takže nikdy neseče dvakrát po sobě stejným
směrem — výsledek se vyrovná a vyjeté koleje jsou méně pravděpodobné.

Funguje **pro každou zónu, přesně jako každé jiné nastavení sekání**: **vyberte zóny** na mapě,
chcete-li ho nastavit jen pro tyto zóny, nebo **nevybírejte nic** a nastavte **výchozí hodnotu pro
všechny ostatní zóny**. Zóna, kterou jste si přizpůsobili, má vždy přednost před výchozím nastavením.

- **Otočit každé sekání o** — o kolik stupňů se každé sekání posune (**1–179°**). Úhel se při 180° překlápí.
- Zóna nastavená na **Optimalizovaný** se otáčí od směru, který by sekačka zvolila, takže se mění
  i zóny s automatickým úhlem.
- Zóny se vzorem **Šachovnice** a **Adaptivní cikcak** zůstávají beze změny — tyto vzory si volí
  směr samy.
- **Vynulovat otáčení** vrátí každou dotčenou zónu na její původní úhel; otáčení pak pokračuje odtud.

Spouští se **místo** dohánějícího vícenásobného sekání, ne souběžně s ním.
**[Plánovač](Calendar-and-Scheduling-cs)** má stejnou myšlenku pro opakovaná sekání: **Otáčet úhel sekání
každý běh** teď umožňuje zvolit otočení pro každý běh (1–179°) místo pevných 30°.

## Praktické recepty

**„Tráva mi přerostla.“**
Vícenásobné sekání, 3 průjezdy, výšky klesající po krocích (např. vysoko → středně → vaše běžná
výška), zaškrtněte *Každý průjezd sekat pod jiným úhlem*, Obvod = *Pouze poslední průjezd*.

**„Chci pruhy, které do trávníku nevyšlapou vzor.“**
Na kartě Mapa zapněte **Upravovat posun úhlu sekání** a zvolte, o kolik stupňů posunout každé sekání;
nebo pro naplánovaná sekání použijte v **[plánovači](Calendar-and-Scheduling-cs)** volbu **Otáčet úhel
sekání každý běh** s otočením, které chcete.

**„Jedna zóna je hrubá a jedna je chlouba.“**
Vyberte hrubou zónu → nastavte vyšší výšku sekání, nože Power, širší rozestup → Uložit. Nevybírejte
nic → nastavte svá běžná nastavení jako globální výchozí → Uložit (na dotaz zvolte **Zachovat
vlastní**). Obě zóny se sečou v jednom běhu, každá se svým vlastním nastavením.

**„Seřezává to poblíž okraje.“**
Zkuste **Sledování okraje: Posun** a méně objezdů obvodu a zkontrolujte výšku sekání konkrétně v té zóně.

**„Šachovnicový vzhled se neukazuje.“**
Vzor = **Šachovnice**, a nastavte **úhel křížového sekání** zřetelně odlišný od hlavního úhlu sekání
(nejlépe vypadá rozdíl 45–90°).


## V náhledech se ukazuje vzor, který jste nikdy nevybrali?

Sekačka si své nastavení drží, dokud ho něco nepřepíše — takže křížové sekání, které jste kdysi dávno
nastavili (v Toolkitu nebo v oficiální aplikaci), může být v sekačce stále ULOŽENÉ, i když ho nic v
Toolkitu nevybírá. Od v1.51.1 náhledy a políčko vzoru tento uložený stav ukazují poctivě. Jak ho
vymazat: zrušte výběr všech zón, otevřete Parametry sekání, zvolte **Cikcak**, **Uložit** — sekačka
se přepíše a každý náhled se natrvalo vyčistí.
