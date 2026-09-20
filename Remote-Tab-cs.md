🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Karta Ovládání

Sledujte obraz z kamery sekačky a řiďte ji sami.

> ⚠️ **Nože.** Ruční roztočení nožů roztočí skutečné nože. Držte lidi, zvířata i ruce v bezpečné
> vzdálenosti a nikdy to nedělejte se sekačkou obrácenou vzhůru nohama nebo zvednutou. Viz
> **[Bezpečnost a vyloučení odpovědnosti](Safety-and-Disclaimer-cs)**.

## Živá kamera a řízení 🧰

Sledujte živou kameru a řiďte pomocí joysticku na obrazovce. **Šipky se odemknou, teprve až je
kamera skutečně živá**, takže vždy vidíte, kam sekačku posíláte. Otočte telefon — nebo na počítači
klikněte na tlačítko **⛶** na obraze — pro zobrazení na celou obrazovku s minimapou polohy. Na
telefonech je to **skutečné celoobrazovkové zobrazení** vašeho telefonu (lišty prohlížeče zmizí;
iPhone si možná vyžádá jedno klepnutí). Pokud telefon celoobrazovkový režim opustí — klávesnice,
oznámení, náhodné přejetí prstem — vycentrované tlačítko **⛶** na obraze vás rovnou vrátí zpět.
Stisknutí **✕ Exit** vás nechá venku, dokud znovu neotočíte telefon nebo sami neklepnete na **⛶**.

**Rychlost jízdy** se dá nastavit přímo tam na kartě Ovládání.

> **Poznámka k „rychlosti jízdy při sekání“:** *sekací* rychlost sekačky se nastavuje na začátku
> sekání, ne živě. Neexistuje žádný cloudový příkaz, který by změnil, jak rychle jede během sekání —
> ten je v oficiální aplikaci pouze přes Bluetooth — takže Toolkit nepředstírá, že ho nabízí. Rychlost
> jízdy na kartě Ovládání řídí ruční jízdu a rychlost sekání najdete v
> **[Nastavení sekání](Cutting-Settings-Explained-cs)**.

## Wi-Fi vs 4G — a váš účet za data

Kamera streamuje, ať už je sekačka na vaší domácí **Wi-Fi**, nebo venku na **4G/mobilní síti**.

- **Nejprve použije Wi-Fi** (žádná mobilní data) a na 4G přejde sama, přičemž se přepne zpět
  na Wi-Fi ve chvíli, kdy je tam sekačka opět dostupná.
- Stav **vám vždy řekne, na kterém spojení jste**, takže víte, kdy utrácíte mobilní data.
- **Mimo domov — a také když se přímé spojení nepodaří navázat — přichází obraz „přes Toolkit“** (v2.1.8):
  Toolkit si vyzvedne obraz z kamery sekačky přes vaši domácí síť a přepošle vám ho svým vlastním přihlášeným
  spojením — přes odkaz pro přístup mimo domov, přes Home Assistant i přes Nabu Casa. Zabezpečené stránky ho
  dekódují softwarově, iPhony ho přehrávají jako Apple HLS a počítač s Windows na běžné stránce `http://`
  (Home Assistant v síti LAN, `http://<address>:8787`) ho přehrává přes WebRTC skrz port **8788** (UDP + TCP)
  počítače s Toolkitem, který instalátor pro Windows otevírá. Když relé obraz zobrazit nemůže, stav přesně řekne proč.
- Ovládací prvek **Spojení kamery** (**Auto / Wi-Fi / 4G**) vám umožní si to vynutit. Nechte ho na
  **Auto**, nebo zvolte **4G**, pokud vaše sekačka běží vždy jen na mobilní síti. Je na obou pohledech kamery,
  v celoobrazovkovém režimu i u každé kamery v mřížce — jedno nastavení pro každou sekačku, uložené na serveru,
  takže je stejné na každém zařízení, ze kterého se přihlásíte, a vždy se vrátí k vaší poslední volbě. Sekačka,
  kterou jste nikdy nenastavili, používá Auto.
- **Úrovně signálu jsou vaše** (v2.1.5). Ve výchozím stavu se obraz znovu připojí, jakmile WiFi sekačky hlásí -70 dBm nebo lepší, a Auto opustí WiFi, když obraz ztratí asi polovinu snímků. Pokud vaše sekačka v části zahrady pracuje se slabším signálem, otevřete **Nastavení → Kamera** a posuňte posuvníky: úroveň znovupřipojení WiFi (-95 až -65 dBm), volitelný minimální signál 4G před každým pokusem 4G, pravidlo, podle kterého Auto opouští WiFi (ztracené snímky za sekundu, nebo úroveň signálu WiFi), a úroveň, při které se Auto vrací. Nastavuje se pro každou sekačku a ukládá v Toolkitu, takže každé zařízení, ze kterého se přihlásíte, používá stejné úrovně a aktualizace je zachová. Živý řádek při výběru ukazuje aktuální signál sekačky.

> ### 📍 Kde Toolkit nainstalujete, záleží — ale jen kvůli kameře
> Všechno ostatní běží přes cloud, takže Toolkit může být na **libovolném počítači, který je stále
> zapnutý a má internet**. Jedinou výjimkou je **bezplatná cesta kamery přes Wi-Fi**, která funguje
> jen tehdy, když je Toolkit ve **stejné síti jako sekačka**. Nainstalujte ho jinam a kamera
> bude **vždy používat 4G — to jsou mobilní data na SIM kartě vaší sekačky**. Pro většinu lidí je
> nejlepší provozovat ho doma vedle sekačky: bezplatná kamera přes Wi-Fi doma, 4G jen tehdy, když
> se sekačka zatoulá mimo dosah Wi-Fi.

### Když se kamera nespustí

- **Kamera přes Wi-Fi vždycky přejde na 4G? Zkontrolujte nejprve nastavení multicastu na routeru.**
  Obraz přes Wi-Fi je přímé spojení mezi vaším telefonem/PC a sekačkou a najdou se navzájem pomocí
  multicastu. Zapněte **multicast routing** (LAN → IPTV) *a* **IGMP Snooping** (Wireless →
  Professional). Když je kterékoli z nich vypnuté, kamera přes Wi-Fi se nikdy nepřipojí — ani
  v Toolkitu, *ani* v oficiální aplikaci Lymow — zatímco 4G dál funguje. Ověřený funkční příklad
  najdete v **[Řešení potíží](Troubleshooting-cs)**.
- Sekačka musí být **probuzená**. Kamera, která hlásí „starting…“ a nikdy nedorazí, je nejčastěji
  sekačka, která spí nebo je v nabíjecí stanici s nenapájenou kamerou — probuďte ji a zkuste to se
  sekačkou mimo stanici.
- Spouštění přes 4G je sledováno: pokud žádné video nedorazí, **jednou** to automaticky zkusí znovu
  a pak vám jasně řekne, že se to nepodařilo spustit, místo aby se to nekonečně točilo.
- Přenos, který vypadne uprostřed streamu, hlásí **„connection lost“**, místo aby to vypadalo, že
  se pořád spouští.

Více v **[Řešení potíží](Troubleshooting-cs)**.

## Pořád vidíte, co sekačka dělá 🧰

Sekačka hlásí vždy jen **jeden** stav, takže ve chvíli, kdy převezmete dálkové ovládání, hlásí
„Remote control“ a nic jiného — to dřív skrývalo, jestli se nabíjí, nebo jestli je pozastavené
sekání a čeká na vás.

Toolkit teď během řízení ukazuje **skutečný** stav:

- **Nabíjí se** nebo **Nabito**, když stojí v nabíjecí stanici a odebírá energii.
- **Vrací se do stanice**, když míří domů se dobít.
- **Sekání pozastaveno**, když je pod tím nedokončené sekání — přičemž **Pokračovat** je stále dostupné.
- **Čeká**, když se opravdu nic jiného neděje.

Nezpracovaný stavový kód se stále zobrazuje pod tím, takže se před vámi nic neskrývá.

Vedle baterie také sedí **⚡ blesk nabíjení**, kdekoli se baterie zobrazuje. Sekačka hlásí nabíjení
odděleně od svého stavu, takže blesk zůstává správný při dálkovém ovládání, cestou do nabíjecí stanice
i v půlce sekání — nedokáže ho zakrýt žádný režim, ve kterém právě jste.

---

## Ruční roztočení nožů 🧰

Roztočte nože na požádání zvolenou rychlostí — **Eco, Standard, Power, Turbo** — což se hodí
k otestování, že je motor nožů v pořádku.

> ### 🛟 Vestavěné bezpečnostní pravidlo
> **Na kartě Ovládání se nože točí, jen dokud přichází živý obraz z kamery.** Pokud se
> video zastaví — vypadlé spojení, zavřená stránka, porucha kamery — nože se zastaví. Tohle
> vynucuje sám Toolkit, ne prohlížeč, takže zavření notebooku nebo ztráta Wi-Fi
> nemůže nechat nože točit se na stroji, který nikdo nesleduje.
>
> To platí jen pro **ruční** roztočení nožů. Běžné autonomní sekání to nijak neovlivňuje.

**Rychlost nožů je stupeň, ne hodnota v RPM.** Sekačka přijímá čtyři stupně — Eco, Standard,
Power, Turbo — takže Toolkit ukazuje názvy, ne vymyšlené hodnoty RPM. (*Naměřené* otáčky, kterými
se nůž skutečně točí, jsou vidět v diagnostice **[Pokročilá data](Advanced-Data-Tab-cs)**.)

**Co vidíte, to nože dělají.** Zobrazení rychlosti nožů ukazuje skutečný stav sekačky, ne to, co je
zrovna vybrané v rozbalovací nabídce — zvolit Turbo a nestisknout Použít neznamená tvrzení, že nože
jedou na Turbo. Tam, kde rychlost během ručního běhu nožů opravdu nelze zjistit, Toolkit nože
**zastaví**, místo aby vám ukazoval neznámou hodnotu.

### Ovládací prvky na celoobrazovkové kameře (jen karta Ovládání)

Ruční řízení už neznamená opustit obraz. V celoobrazovkovém zobrazení této karty získáte:

- **Tlačítka rychlosti nožů** dole vpravo, vedle joysticku — Eco, Std, Pwr, Turbo a **Off**.
  Pokud se nože už točí, klepnutím na rychlost ji rovnou změníte. Pokud jsou vypnuté, klepnutím na
  některou je **spustíte**, takže se to nejdřív zeptá a stále to vyžaduje živou kameru.
- **Rychlost jízdy** a **výška sekání** podél spodního okraje. Rychlost jízdy se použije okamžitě
  (na sekačku se nic nepošle, dokud opravdu nezačnete řídit); výška sekání se odešle, když posuvník
  pustíte.
- **Tlačítka úloh** — **Pokračovat / Pozastavit**, **Do stanice** a **Zrušit úlohu** — takže můžete sekačku zastavit, poslat do stanice nebo v ní pokračovat, aniž byste opustili video. Pokud se sekačka zastavila kvůli poruše, banner vám řekne proč a tlačítko Do stanice se změní na **⚠ Vymazat poruchu**. Stejná tlačítka najdete i u vyskakovací kamery na kartě Přehled, která už není jen ke sledování.

**Dálkové ovládání za vás vymaže poruchu.** Sekačka zastavená kvůli chybě se při pohybu joystickem nerozjede, dokud chybu nevymažete. Od **v1.53.0** se při otevření kamery pro ruční řízení sekačky automaticky vymaže porucha, která ji zastavila, takže se rozjede hned, jakmile s ní zamíříte — dostanete zprávu, že se tak stalo.

Od verze **v1.50.2** posuvník výšky sekání **sleduje stav sekačky** — ukazuje výšku pro sekání,
průchod nebo zaparkování, kterou sekačka skutečně používá, a nastaví se na sekačce, když se spustí
vzdálená kamera. Volitelný přepínač **Zapamatovat moje nastavení Ovládání** místo toho použije výšku, kterou
jste tu naposledy použili. Žací ústrojí se nikdy nepohne, dokud aktivně probíhá sekání.

**Off** zastaví nože a vystoupí z dálkového ovládání — kamera dál streamuje a joystick zůstává živý,
takže jeho pohybem se rovnou vrátíte zpět.

### Uklizení ovládacích prvků z cesty *(v1.49)*

Po několika sekundách bez dotyku se přepínače mapy a lišta Jízda/Ústrojí **ztlumí**, takže nevidíte
nic než kameru. **Použití joysticku je okamžitě zruší** — to je chvíle, kdy nejvíc potřebujete vidět,
kam jedete. Klepnutí na obraz je rovnou vrátí zpět a **Ponechat ovládání viditelné** (s přepínači mapy)
vypne ztlumování nadobro.

**Tlačítka nožů, Exit a řádek živého stavu se nikdy neztlumí.** Ovládací prvek pro zastavení na stroji
s točícími se noži zůstává tam, kam dosáhnete.

Tam, kde video nevyplní obrazovku, sedí přepínače mapy v černém pruhu vedle něj, ne přes trávu, a lišta
Jízda/Ústrojí sedí úplně u spodního okraje, kde už výhled blokuje samotné žací ústrojí sekačky.

**Max. rychlost jízdy** je u ostatních nastavení sekačky a je to rychlost, kterou sekačka jede, když
zatlačíte na joystick. Není to rychlost sekání — ta se nastavuje pro každou zónu v
**[Nastavení sekání](Cutting-Settings-Explained-cs)**.

## Připojení ✅

Také v oficiální aplikaci, takže tohle jsou skutečná nastavení sekačky:

- **Záložní spojení 4G / mobilní síť** — zapněte nebo vypněte mobilní spojení sekačky.
- **Světlo** — kulaté tlačítko 💡 na kameře zapíná nebo vypíná světla. Ukazuje to, co hlásí
  **samotná sekačka**: vaše klepnutí platí, dokud ho pozdější hlášení samotné sekačky nepotvrdí, a pokud
  sekačka příkaz zahodí, Toolkit ho odešle znovu, až třikrát, než zobrazí stav sekačky a uvede to
  v protokolu událostí. Rychlá klepnutí skončí tam, kde je nechalo vaše poslední klepnutí, a tlačítko
  pulzuje, dokud je příkaz na cestě. Čárkované tlačítko znamená, že sekačka své světlo zatím nenahlásila
  a právě je o to požádána. **Když se sekačka nabíjí v nabíjecí stanici, nechává si své světlo vypnuté**, takže
  klepnutí tehdy odpoví „Světla zůstávají během nabíjení vypnutá“ místo odeslání příkazu; ve stavu Čeká se, při
  sekání a při dálkovém ovládání světlo funguje. Při každé cestě zpět do nabíjecí stanice si sekačka
  sama rozsvítí; to Toolkit nikdy nevypíná — sekačka to světlo potřebuje, aby stanici viděla. *(v2.6-beta)*

Stejné tlačítko je i vedle stavu sekačky v **[Přehledu](Overview-Tab-cs)**. Světla podle časovače
najdete v **Jízda v noci se světly** v **[Nastavení](Settings-Tab-cs)** — tento plán je uložený
přímo v sekačce.
