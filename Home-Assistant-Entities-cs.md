🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Vaše sekačka v Home Assistant

Název „Home Assistant“ tu sdílejí dvě různé věci a vyplatí se vědět, kterou z nich chcete:

| | Co to je |
|---|---|
| **[Aplikace (doplněk)](Install-Home-Assistant-cs)** | Celý dashboard Toolkitu běžící na vašem stroji s Home Assistant. |
| **Tato stránka** | Publikuje vaši sekačku **do** Home Assistant jako zařízení s entitami, na kterých můžete stavět automatizace. |

Fungují spolu a každou můžete provozovat i samostatně. Tato stránka je o té druhé.

---

## Co získáte

Zařízení s přibližně **70 entitami**: baterie, stav a chyby, fix RTK, přesnost, satelity a stáří
korekce, WiFi nebo 4G se sílou signálu, výška sekání, rychlost nožů a pojezdu, plocha, čas a průběh
aktuálního sekání, celkové součty, seznam map, firmware a sériová čísla.

**RTK fix** je verdikt Toolkitu, ne surový příznak: příznak polohování sekačky, zvýšený čerstvým vlastním údajem RTK přijímače, když hlásí Fixed nebo Float — stejná hodnota, kterou posuzuje hlídač přesnosti (v2.2.2). Surový příznak je dál k dispozici jako **Position quality**.

Dvě nejužitečnější jsou **Aktuální zóna** a **Aktuální průchod**. Sekačka nehlásí ani jednu — Toolkit
je odvozuje z její polohy vůči vaší mapě. Tam, kde se zóny překrývají, je Aktuální zóna ta, která se právě seká — zóna, kterou běžící sečení vybralo a ještě nedokončilo — ne kterýkoli polygon, v němž se sekačka zrovna nachází. Zapnutí entity **V průchodu ke stanici** je čistý spouštěč
pro garážová vrata, mnohem lepší než odhadovat jen ze stavu.

Zapnutí **ovládání** (ve výchozím stavu vypnuto) přidá: Do stanice, Do stanice a zrušit úlohu,
Zrušit úlohu, Vymazat chybu, Vlastní kontrola, přepínač WiFi/4G, přepínač Světla, ovládání výšky
sekání a tlačítka jízdy. **Tovární nastavení se nikdy nezpřístupní.**

> Od v1.50.2 už neexistuje samostatná entita kamery ani přepínač Kamera — živá kamera je v
> kartě dálkového ovládání na panelu (vlastní karta Ovládání v Toolkitu, vložená níže). Pokud jste měli starou
> entitu kamery, aktualizace ji za vás odstraní.

---

## Potřebujete MQTT broker

Home Assistant komunikuje s takovými zařízeními přes MQTT, takže potřebujete broker. Obvyklou volbou
je aplikace **Mosquitto broker**, instalovaná z obchodu Home Assistant stejně jako kterákoli jiná
aplikace. Poznamenejte si uživatelské jméno a heslo, které jí nastavíte.

---

## Nastavení

**Nastavení → Home Assistant** v Toolkitu.

1. Zapněte **Publikovat do Home Assistantu**.
2. Vyplňte adresu, port, uživatelské jméno a heslo svého brokeru.
3. Volitelně zaškrtněte **Povolit Home Assistantu ovládat sekačku**. Nechte vypnuté, pokud chcete
   jen hodnoty — s vypnutým se tlačítka a přepínače vůbec nepublikují.
4. Stiskněte **Uložit**.

Už to samo vám dá zařízení a jeho entity: Home Assistant je objeví sám a není třeba psát žádné YAML.

### Nechte zbytek na Toolkitu

V horní části téhož panelu je **Nastavit Home Assistant**. Vložte přístupový token, stiskněte
tlačítko a Toolkit:

- **nainstaluje a spustí Mosquitto broker** a vytvoří k němu přihlášení — krok „Potřebujete MQTT
  broker“ výše vůbec nepotřebujete
- přidá do Home Assistant **integraci MQTT**
- zařadí sekačku do oblasti **Trávník**
- vytvoří sekačce **panel**

**Nejprve zkontroluje, co už máte**, a vypíše to, poté udělá jen to, co chybí — takže opětovné
stisknutí u funkční instalace zabere pár sekund. Každý krok ukazuje **zbývající čas** a práce běží
přímo na Toolkitu: můžete stránku opustit, přepnout karty nebo ji znovu načíst a bude pokračovat. Na
Raspberry Pi trvá první spuštění pár minut, téměř celé je to instalace brokeru.

**Získání tokenu:** v Home Assistant klikněte na své uživatelské jméno dole v postranním panelu,
otevřete kartu **Zabezpečení**, sjeďte k **Tokeny s dlouhou platností** a klikněte na **Vytvořit
token**. Zkopírujte ho a vložte do Toolkitu. Ukládá se pouze na vašem stroji.

**Adresu** můžete nechat prázdnou — použije `homeassistant.local` na portu `8123`. Pokud se tento
název ve vaší síti nepřeloží, zadejte místo něj IP adresu. Nemusíte řešit, zda používá HTTPS —
Toolkit zkusí obojí a ponechá to, co odpoví.

Tlačítko stiskněte znovu, kdykoli chcete. Spíš **aktualizuje** to, co už tam je, než aby vytvářelo
kopie, takže je bezpečné ho spustit znovu po aktualizaci — a pokud máte několik sekaček, každá
dostane vlastní panel pojmenovaný podle sekačky.

---

## Panel, který vytvoří

Senzory, ovládací prvky a — nahoře — přímo **karta Ovládání z Toolkitu**: živá kamera s joystickem
na ní, telemetrie, na které při řízení záleží, světla a stejné ovládání výšky sekání a nožů, jaké
máte v Toolkitu. Do stanice a Zrušit fungují i během řízení a **Stop** vás z dálkového ovládání
vyvede, místo aby v něm sekačku nechal.

> ### ⚠️ Nože a kamera
> Stejně jako v Toolkitu se dálkové řízení odemkne jen tehdy, když přichází obraz živé kamery,
> a pokud se obraz zastaví, nože se samy zastaví. Viz
> **[Bezpečnost a vyloučení odpovědnosti](Safety-and-Disclaimer-cs)**.

### Pokud Home Assistant otevíráte přes HTTPS

Prohlížeč nezobrazí stránku `http` uvnitř stránky `https` — nedá se to obejít a žádné nastavení to
nezmění. Takže když je váš Home Assistant publikovaný přes `https` (název DDNS, reverzní proxy, Nabu
Casa), karta dálkového ovládání použije váš **odkaz pro přístup mimo domov**, který je `https`.
Toolkit si to zjistí sám tím, že se Home Assistant zeptá, jak je dostupný.

Pokud je **Vzdálený přístup** vypnutý, není k dispozici žádná adresa `https`, takže se karta vynechá
a zpráva o nastavení vám řekne proč. Všechno ostatní — senzory, tlačítka, výška sekání — funguje dál.
Zapněte Vzdálený přístup zpět a karta se sama vrátí.

---

## Oznámení do telefonu

Když je zapnuto **Publikovat do Home Assistantu**, Toolkit posílá každý pohyb sekačky jako push oznámení do aplikace Home Assistant ve vašem telefonu: začala sekat, dojela do zóny vybrané pro sečení a začala ji sekat (zóny, kterými cestou jen projíždí, se neoznamují), zóna hotová, milníky průběhu, sečení dokončeno se souhrny, vrací se do stanice, zpět ve stanici, plně nabito, pozastaveno, chyby s názvem poruchy, zaseknutá, zvednutá, offline — plus to, co udělal sám Toolkit (plánovaný start, automatické pokračování, pauza kvůli RTK nebo hlídání spojení, návrat do stanice při slabé baterii, bezpečnostní zastavení). Každá zpráva uvádí sekačku, takže u flotily čtete „Johnny 5: zpět ve stanici, nabíjí se (62%)“.

Jdou přes samotný Home Assistant do každého telefonu s aplikací Home Assistant Companion (v doplňku
není potřeba žádný přístupový token). V **Nastavení → Home Assistant → Oznámení do telefonu** vyberete
telefony, zapnete nebo vypnete čtyři skupiny událostí, nastavíte milníky průběhu a hodnotu plného nabití
a stisknete **Odeslat zkušební oznámení**, abyste přesně viděli, co Home Assistant odpověděl.

**Každé oznámení má vlastní přepínač** (v2.2.0). **Vybrat oznámení…** otevře úplný seznam 66 zpráv, které
Toolkit umí odeslat — jeden řádek na každou zprávu, nejen čtyři skupiny — každou s vlastním přepínačem,
s přesným zněním, které telefon zobrazí, a s tlačítkem **Test**, které tuto jednu zprávu hned odešle do
vašich telefonů. U každé skupiny Zapnout vše / Vypnout vše, dále Výchozí a vyhledávací pole; počet vedle
tlačítka ukazuje, kolik jich je zapnutých. Je to jeden seznam pro celý účet, uložený v Toolkitu, takže
každý prohlížeč vidí totéž. Zpráva se odešle, jen když jsou zapnutá Push oznámení, je zapnutá její skupina
a je zapnutý její vlastní přepínač; entita události se spouští při každé události dál. Zprávy, jejich akční
tlačítka i ukázkové texty přicházejí v jazyce, který máte nastavený v Nastavení. Tlačítka **Pozastavit,
Pokračovat, Do stanice, Zrušit úlohu a Vymazat chybu** jsou přímo v oznámení a používají stejnou cestu
příkazů jako tlačítka na panelu, takže vyžadují **Povolit Home Assistantu ovládat sekačku**. Každá událost
také spustí pro každou sekačku **entitu události** Home Assistantu pro vaše vlastní automatizace a hlášení
z reproduktorů.

Posílají se i vlastní zprávy sekačky — detekován déšť, abnormální nabíjení, zámek geofence, nový firmware, její vlastní naplánovaný start, ve stanici kvůli chybě — každá s vlastním řádkem v seznamu, ve skupině, kam patří.

Oznámení nezávisí na protokolu událostí: odesílají se, i když je „Protokolovat události“ vypnuto.

---

## Začít znovu — Vymazat data

Vedle Nastavit je **Vymazat data**. Odstraní vše, co Toolkit do Home Assistant vložil — integraci
MQTT, panel této sekačky (a její starou entitu kamery, pokud ji ještě máte), oblast Trávník, přihlášení,
které vytvořil, a doplněk Mosquitto — poté vymaže nastavení brokeru, adresu a token uložené na vašem
stroji. Nejprve se zeptá a přesně vypíše, co odstraní.

Vaší sekačky, jejích map a historie se to nikdy nedotkne a ničeho dalšího v Home Assistant se to
nedotkne. Pokud chcete odstranit i panel, sekačku před použitím připojte — panely jsou pojmenované
podle konkrétní sekačky, takže je Toolkit najde, jen když je nějaká připojená.

## Potíže?

**„Home Assistant už má integraci MQTT…“** — Home Assistant povoluje jen jednu integraci MQTT a
žádná z entit vaší sekačky nedorazila přes tu, kterou má, takže míří na jiný broker. Odeberte ji v
**Nastavení → Zařízení a služby → MQTT** a stiskněte znovu Nastavit. Pokud jste přenos právě
zapnuli, nejprve pár sekund počkejte a zkuste to znovu.

**V Home Assistant se nic neobjeví** — zkontrolujte, že je **Publikovat do Home Assistantu** zapnuté
a panel hlásí, že je připojeno. Obvyklými viníky jsou adresa brokeru, uživatelské jméno a heslo.

**Chybí tlačítka a přepínače** — **Povolit Home Assistantu ovládat sekačku** je vypnuté. S vypnutým
se vůbec nepublikují, takže v Home Assistant není co najít.

**„Home Assistant token odmítl“** — tokeny lze odvolat a některé obnovy nepřežijí. Vytvořte nový a
vložte ho znovu.

**„Nepřipojeno. Zkontrolujte adresu, port, uživatelské jméno a heslo.“** — obvykle bylo přihlášení k
brokeru v Home Assistant smazáno. Stiskněte znovu **Nastavit Home Assistant**: všimne si, že
přihlášení už nefunguje, vytvoří nové a znovu se připojí. Vašeho vlastního brokeru se to nikdy
nedotkne.

Více v **[Řešení potíží](Troubleshooting-cs)**.
