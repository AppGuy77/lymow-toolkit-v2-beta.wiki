🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Hibaelhárítás

Itt érdemes kezdeni. A legtöbb probléma az alábbi kategóriák egyikébe esik.

---

## A térkép rosszul néz ki, vagy hiányzik róla a fűnyíró

**A v1.49.1 előtt**, ha a fűnyíró saját térképe még nem érkezett meg, a Toolkit egy **korábban mentett
mentést** rajzolhatott ki – néha hónapokkal korábbit –, anélkül hogy bármi jelezte volna ezt. Ez már nem így van:
a mentések csak visszaállításra szolgálnak. Ha a térkép nem jeleníthető meg, a Toolkit most megmondja, miért
(alszik, újracsatlakozik, egy másik alkalmazás tartja a fiók felhőkapcsolatát, vagy lejárt a bejelentkezés), és
ha a Lymow-fiókban tárolt másolatot mutatja, kiírja, milyen régi az a másolat.

**A hiányzó fűnyíróikon** egy egyébként helyes térképen külön hiba volt, amelyet szintén a v1.49.1 javított: a
térkép origójában parkoló fűnyíró úgy jelentette a pozícióját, hogy a térkép eldobta. Ha az ikon frissítés után
is hiányzik, a térkép most kiírja, hogy nem érkezett pozíció – egyes fűnyírók csak nyírás közben jelentenek.

## „Refresh Token has expired” / a Toolkit csatlakozottnak tűnik, de semmi nem működik

Lejárt a Lymow-bejelentkezés. A Lymow felhője minden bejelentkezésnek körülbelül egy hónapos élettartamot ad, és
itt semmi nem hosszabbíthatja meg.

**A v1.49-től** a Toolkit ezt kiírja, és magától megjeleníti a bejelentkezési képernyőt az e-mail-címmel és a
régióval kitöltve – jelentkezzen be, és kész. Ha már ott van, jelölje be a **Maradjon bejelentkezve**
lehetőséget, és többé nem kérdez ([hogyan van ez védve](First-Run-and-Sign-In-hu)).

**A v1.48.2 és korábbi verziókban** nem volt módja jelezni: a fűnyírólista hibázott, a gombok nem csináltak
semmit, és a megoldás a **Kijelentkezés** (jobb felül) és az újbóli bejelentkezés volt – az egyetlen művelet, amely
törölte a mentett bejelentkezést.

A fűnyírón semmit nem érint, és a mentett otthonon kívüli hivatkozás tovább működik, így bárhonnan be lehet
jelentkezni.

## 🌐 Egyáltalán nem tudom megnyitni az irányítópultot

**1. Tényleg fut?**

| Platform | Ellenőrzés |
|---|---|
| Windows | `Get-Service LymowToolkit` PowerShellben – vagy használja a **Lymow Tray** ikont |
| Linux | `sudo systemctl status lymow` |
| macOS | nyitva van még a `./lymow` Terminál-ablak? |
| Docker | `docker compose ps` és `docker compose logs --tail 50` |
| Home Assistant | a bővítmény oldalán **Started** állapotnak kell szerepelnie |

**2. Maga a gazdagép eléri?**

```bash
curl -v http://localhost:8787
```

- **Helyben működik, más eszközökről nem** → tűzfal vagy rossz IP → lásd az alábbi szakaszt.
- **Helyben sem működik** → nézze meg a naplókat:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / a bővítmény **Log** lapja
  - Keresse az `Uvicorn running on http://0.0.0.0:8787` sort – ha hiányzik, sosem indult el, és a felette
    lévő hiba megmondja, miért.

**3. Dockert használ, és a `localhost` címen működik, de telefonról elutasítja?**
Szinte biztosan rossz compose-fájlt használ. Linux/NAS/Pi a `docker-compose.yml` fájlt használja;
macOS/Windows Docker Desktop a `docker-compose.desktop.yml` fájlt. Lásd:
**[Telepítés Dockerrel](Install-Docker-hu)**.

---

## 📱 A számítógépen működik, telefonról nem

1. **Jó a cím?** A számítógép **helyi hálózati IP-címét** használja, ne a `localhost`-ot:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Rendszerbeállítások → Wi-Fi → Részletek (macOS).
2. **Ugyanaz a WiFi?** A telefonok előszeretettel váltanak észrevétlenül mobilhálózatra vagy egy
   vendéghálózatra, amely el van szigetelve a helyi hálózat többi részétől.
3. **Tűzfal** – a szokásos bűnös:
   - **Linux:** `sudo ufw status verbose`; ha a 8787 nincs engedélyezve:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** fogadja el a Docker/Windows kérdését, vagy rendszergazdai PowerShellben:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (Az `.msi` telepítő ezeket a szabályokat felveszi – ha eltávolította, ez visszateszi őket.
     A 8788 a WiFi-kamera képét viszi a hálózat többi PC-jén futó böngészőkhöz.)
   - **macOS:** Rendszerbeállítások → Hálózat → Tűzfal → bejövő kapcsolatok engedélyezése.

---

## 🔑 Bejelentkezési problémák

**A fűnyíróm nem jelenik meg a listában.**
Tízből kilencszer **rossz a régió**. Használja a fejléc **Kijelentkezés** gombját, majd jelentkezzen be újra az
**USA**, **Európa**, **Sydney** vagy **Hongkong** régiót választva – amelyikben a Lymow-fiók létrejött.

**A Google- vagy Apple-bejelentkezés nem fejeződik be.**
- **Telefonról vagy másik számítógépről** nézi? A bejelentkezési böngésző a **Toolkit gépén** fut, ezért a
  telefon jelszókezelője nem tudja automatikusan kitölteni – írja be a jelszót egyszer.
- **Apple telefonról vagy másik számítógépről:** az Apple-fiók e-mail-címét és jelszavát, valamint a 6 jegyű
  kódot használja. Az Apple **Bejelentkezés iPhone-nal** lehetősége csak akkor jelenik meg, ha magán a Toolkit
  számítógépén jelentkezik be.
- A bejelentkezési ablak **magától bezárul** – ez normális. Térjen vissza a Toolkit lapjára; általában már be
  van jelentkezve.
- **Fej nélküli Linux-szerveren** a bejelentkezés egy gépen futó Chromiumot használ. Ha nem lehetett telepíteni,
  használja inkább az **e-mail/jelszavas** bejelentkezést – ahhoz semmi ilyesmi nem kell.
- Lásd: **[Első indítás és bejelentkezés](First-Run-and-Sign-In-hu)**.

**Elfelejtettem az irányítópult-jelszavamat.**
Használja az **Elfelejtette a jelszót?** hivatkozást a zárolási képernyőn. Törli a jelszót, hogy újat lehessen
beállítani, és a biztonság kedvéért a Toolkitet a Lymow-fiókból is kijelentkezteti – így senki nem érheti el a
fűnyírót pusztán egy új jelszóval. Utána újra be kell jelentkezni a Lymow-ba; a térképek, a mentések és a
beállítások megmaradnak.

Amíg újra be nem jelentkezik a Lymow-ba, az ütemezett nyírások és a biztonsági védelmek le vannak állítva.

---

## 🔌 „Egy másik alkalmazás használja ezt a fiókot” / folyton szétkapcsol

**A Lymow-felhő fiókonként egy kapcsolatot enged.** Ha a hivatalos telefonos alkalmazás, egy második
Toolkit-telepítés (mondjuk egy NAS *és* egy Home Assistant-bővítmény) vagy egy másik integráció egyszerre van
bejelentkezve, felváltva lökik ki egymást.

A Toolkit ezt észleli, és elegánsan kezeli – jelzi a fejlécben, visszafogja magát ahelyett, hogy harcolna a
kapcsolatért, és minden kiesést rögzít az **Eseménynaplóban**. Az olyan parancsok, mint a fény kapcsolása,
átvészelik a rövid kiesést, ahelyett hogy hibáznának.

**A megoldás:** **egy** Toolkit-példány fusson, és zárja be a hivatalos Lymow-alkalmazást, amikor nem használja
aktívan.

A fejléc az **„újracsatlakozás…”** állapotot is megkülönbözteti az egészséges tétlen kapcsolattól, így
elkülöníthető a valódi probléma a csendes állapottól.

---

## 🎯 Egy zóna rossz mintával vagy beállításokkal nyír

A v1.50.3 előtt a nyírás indítása észrevétlenül törölhette egy zóna tárolt beállításainak egy részét a fűnyírón
(a fűnyíró a zóna beállításait egyben cseréli, a Toolkit pedig csak egy részhalmazt írt) – egy egyéni szögű zóna
ilyenkor a globális mintával nyírt. A v1.50.3 javítja az írásokat, de egy már törölt zóna törölt marad, amíg
újra nem írják: **nyissa meg annak a zónának a beállításait, és nyomja meg egyszer a Mentés gombot**. Az
eseménynapló ezután a „Zónabeállítások elküldve” és „A fűnyíró megerősítette a zónabeállításokat” sorokat mutatja
mindennel, amit a zóna ténylegesen használni fog.

## 📷 A kamera nem indul el

1. **Ébren van a fűnyíró?** A töltőállomáson alvó fűnyíró nem tudja bekapcsolni a kamerát. Ébressze fel, és
   próbálja a fűnyíróval **a töltőállomáson kívül**.
2. **WiFi vagy 4G.** Az ingyenes WiFi-kamera útvonala csak akkor működik, ha a **Toolkit a fűnyíróval azonos
   hálózaton van**. Máshová telepítve a kamera mindig **4G-t – mobiladatot** használ. Az állapotsor megmondja,
   melyiken van.

2b. **A ROUTERNEK ENGEDÉLYEZNIE KELL A MULTICASTOT.** Ez messze a leggyakoribb oka annak, hogy „a WiFi-kamera
   sosem csatlakozik, mindig 4G-re esik vissza” – és pontosan úgy néz ki, mint egy elromlott kamera, a Toolkitben
   **és** a hivatalos Lymow-alkalmazásban is. A WiFi-kamera **közvetlen kapcsolat a telefon/PC és a fűnyíró
   között**, és a kettő **multicasttal** (mDNS) találja meg egymást. Ha a router blokkolja vagy metszi a
   multicastot a vezeték nélküli eszközök között, sosem találkozhatnak, így a kép sosem indul el. Ellenőrizze
   ezeket a routeren (a nevek gyártónként eltérnek):

   | Beállítás | Állítsa erre |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Egy működő példa (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Az IGMP Snooping KIKAPCSOLÁSA elrontja a WiFi-kamerát** –
   BE kell lennie kapcsolva, a multicast routinggal együtt.

   Arról is győződjön meg, hogy a fűnyíró és a telefon/PC **ugyanazon a hálózaton** van – nem vendég- vagy
   IoT-hálózaton, amelyet a legtöbb router szándékosan elszigetel minden mástól.

   Ilyenkor semmi baj nincs a fűnyíróval vagy a Toolkittel: **a 4G tovább működik**, mert az a felhőn keresztül
   megy ki, nem a saját hálózaton át.

2c. **A GYENGE WiFi-jel más probléma.** Ha a Toolkit azt írja, hogy *„A WiFi-jel túl gyenge a videóhoz”*
   **-75 dBm** vagy az alatti értékkel, semmilyen routerbeállítás nem segít – a fűnyíró saját WiFi-je túl gyenge
   ahhoz, hogy onnan, ahol áll, videófolyamot vigyen. Vigye közelebb a fűnyírót, tegyen egy hozzáférési pontot /
   jelerősítőt a gyep közelébe, vagy használjon 4G-t a kamerához. (A telemetria és a parancsok aprók, és jóval a
   videó leállása után is átvészelik a gyenge kapcsolatot.)
3. **Kikényszerítés.** A **Kamerakapcsolat** vezérlővel (Auto / Wi-Fi / 4G) választhat. Ha a fűnyírója
   mindig csak mobilhálózaton fut, állítsa **4G**-re. A választás fűnyírónként érvényes, és közös a Távirányító
   lapon, az Áttekintés kameráján és a rácsban, minden eszközön, amelyről bejelentkezik.
3b. **Az elutasított kép megmondja, miért.** Ha a Toolkit nem mutat WiFi-képet, az állapot megnevezi az okot —
   például hogy a fűnyíró még nem jelentette a saját címét, és a felhőbeli bejegyzés hozzá egy másik fűnyíró
   címe — és magától újrapróbálja, amint a fűnyíró válaszol. Az általános „ugyanaz a hálózat / multicast”
   tanács csak akkor jelenik meg, ha egyáltalán semmi nem válaszolt.
3c. **A „Toolkiten keresztül” a relé** (v2.1.8). Otthonról távol, Home Assistanton vagy Nabu Casán keresztül,
   vagy ha a közvetlen kapcsolat nem jött létre, a Toolkit lekéri a kamerát az otthoni hálózaton, és továbbítja
   Önnek. Ha az állapot azt írja, hogy *„A WiFi a Toolkiten keresztül elutasítva: …”*, az utána álló szavak a
   Toolkit saját indoka — például hogy megtelt az adatmeghajtó (a Toolkit megnevezi a szabad helyet). Ha az
   iPhone-on a **„Koppintson az élő kép indításához”** felirat jelenik meg, akkor maga a telefon tiltotta le az
   automatikus lejátszást (Alacsony fogyasztású mód): koppintson rá. Egy sima `http://` oldalon böngésző Windows
   PC a relét WebRTC-n keresztül, a Toolkit számítógépének 8788-as portján játssza le; a *„nem érte el a Toolkit
   számítógépének videoportját”* azt jelenti, hogy azt a portot a Toolkit számítógépének tűzfala blokkolja
   (a Windows telepítő megnyitja; a Docker Desktopnak a compose-fájlbeli `8788`-as leképezések kellenek).
4. **Egyszer magától újrapróbálja** 4G-n, majd nyíltan kiírja, hogy nem tudott elindulni, ahelyett hogy a
   végtelenségig pörögne. A közben megszakadó adás **„a kapcsolat megszakadt”** üzenetet ír.
5. **macOS-en vagy Linuxon a v1.44.0 előtt a WiFi-kamera egyáltalán nem működött.** Egy szükséges összetevő
   (ffmpeg) nem volt telepítve, ezért minden munkamenetben észrevétlenül **4G-re – mobiladatra** esett vissza.
   A frissítés megoldja – és a v1.50.2-től az ffmpeg egyáltalán nincs használatban: a WiFi-kamera egy jóval
   kisebb segédprogramon (go2rtc) fut, amelyet a telepítő beállít, és szól, ha nem tudja.
6. **macOS-en `sudo`-val telepítsen.** Anélkül a Toolkit közönséges háttéralkalmazásként fut, és a macOS
   megakadályozza, hogy az ilyenek elérjék a saját hálózat eszközeit – a kamera **„No route to host”** hibával
   hibázik, pedig a fűnyíró elérhető. Lásd: **[Telepítés macOS-re](Install-macOS-hu)**.

A v1.44.0-tól a Toolkit megmondja, *miért* hibázott a kamera, ahelyett hogy mindig a WiFi-t hibáztatná – a hiányzó
összetevő, az elérhetetlen fűnyíró és az elutasított adatfolyam most mind másként jelenik meg.

Lásd: **[Távirányító lap](Remote-Tab-hu)**.

---

## 🌍 A QR-kód csak a helyi IP-címemet mutatja

A telefonképernyő a `http://192.168.x.x:8787` címet mutatja, és az otthonon kívüli hivatkozás sosem jelenik meg.

A távoli hivatkozáshoz egy kis segédprogram kell. Windowson, Dockerben és Home Assistantban benne van, **Linuxon
és macOS-en** pedig a telepítéskor töltődik le – így ha az a letöltés nem fejeződött be, a távoli elérés sosem
indulhatott el. A **v1.46.3** előtt semmi nem jelezte ezt, ezért tűnt úgy, mintha a hivatkozás egyszerűen lassú
lenne.

**Frissítsen v1.46.3-ra vagy újabbra.** A Toolkit indításkor és a távoli elérés minden visszakapcsolásakor maga
telepíti a segédprogramot, használat előtt ellenőrzi, hogy működik-e, a telefonképernyő pedig most kiírja, hogy
éppen tölt-e, vagy miért nem tud elindulni. Nincs mit kézzel telepíteni.

Két további ellenőrizendő dolog: a hivatkozás létrehozásához **be kell jelentkezve lenni a Lymow-fiókba**, és a
**Távoli elérés** kapcsolónak (a QR gomb mellett) bekapcsolva kell lennie. Teljes részletek:
**[Távoli elérés és telefon](Remote-Access-and-Phone-hu)**.

---

## 🔁 Az Otthonon kívüli hozzáférés jele folyton az Indítás és A szolgáltatás nem fut között váltakozik

Az **Otthonon kívüli hozzáférés** kapcsoló melletti jel néhány másodpercenként az ⌛ Indítás és a ❌ A szolgáltatás nem fut között váltakozik — a mower-xxxx cím mégis megnyílik a telefonján.

A **v2.5.1-beta** előtt a relé Lymow-fiókonként csak egy kulcsot tárolt. Ha két Toolkit volt bejelentkezve ugyanabba a fiókba — egy Home Assistant-bővítmény és egy PC, vagy egy új PC, miközben a régi még futott —, mindegyik körülbelül 30 másodpercenként ledobta a másikat a reléről, és a címe abból a Toolkitből működött tovább, amelyik abban a pillanatban birtokolta. A villogó Toolkit az elutasított volt.

**Frissítsen v2.5.1-beta-re vagy újabbra.** Most mindkét Toolkit regisztrálva marad, és a jel megmondja, mi történik valójában: „**A relé elutasította a kulcsot — újraregisztrálás**” körülbelül 30 másodpercen belül magától rendbe jön; „**A címet e fiók egy másik Toolkitje használja**” azt jelenti, hogy a másik Toolkit birtokolja a címét (egyszerre csak egy teheti, és ez 30 másodpercenként újra ellenőrzi); „**A relé nem érhető el**” azt jelenti, hogy ez a számítógép most nem éri el a relészervert. Ha csak egy Toolkitet szeretett volna futtatni, jelentkezzen ki abból, amelyet már nem használ — vagy távolítsa el. Minden részlet a **[Távoli hozzáférés és telefon](Remote-Access-and-Phone-hu)** oldalon.

---

## 🗓️ Nem futott le egy ütemezett nyírás

Valószínűségi sorrendben:

1. **Nem futott a Toolkit** – a számítógép ki volt kapcsolva, aludt, a szolgáltatás le volt állítva, a konténer
   nem futott. Az ütemezések *a számítógépről* indulnak. Ez az első számú ok.
2. **Időzóna** – **Beállítások → Időzóna** (a v1.45.0 óta külön szakasz); az ütemezések abban a helyi időben
   indulnak, nem a böngésző vagy a Toolkitet futtató gép időzónájában.
3. **A fűnyíró nem tudott elindulni** – hibával a töltőállomáson, alacsony akkumulátor, vagy eső kikapcsolt
   „nyírás esőben” mellett.
4. **Egy láncolt, aznapi feladat** még az előző nyírás befejezésére várt.
5. **Kapcsolatütközés** – lásd a fenti szakaszt.

A **[Részletes adatok](Advanced-Data-Tab-hu)** **Eseménynaplója** megmondja, melyik volt.

---

## 🌱 A Frissesség / Naptár rosszul néz ki vagy lassú

**Első megnyitáskor eltart egy ideig.** A **valódi** nyírási előzményeket olvassa a Lymow-felhőből, oldalanként.
A csatlakozás pillanatában elkezd bemelegedni, és utána gyorsítótáraz. A futva hagyott Toolkit melegen tartja.

**Egy lenyírt zóna még mindig piros.** A Frissesség csak azokat a zónákat írja jóvá, amelyekről egy
**befejezett** nyírás ténylegesen jelentette, hogy lenyírta – sosem találgat. Egy megszakított nyírás, vagy egy
olyan, amely nem jelentett zónalistát, semmit nem színez. Ez szándékos: a túl optimista zöld rosszabb, mint az
elavult piros.

**Minden zöld / minden piros.** Ellenőrizze a napküszöböket a **[Beállításokban](Settings-Tab-hu)**, és próbálja ki
a **Haladó** kapcsolót (amely a fiók minden fűnyíróját beleveszi). Ha még mindig egyértelműen rossz, azt érdemes
[bejelenteni](Reporting-Bugs-and-Security-hu).

---

## 🖌️ A lenyírt terület festése rosszul néz ki

- **Szinte semmi nincs befestve, pedig az előrehaladás 50-60%-ot mutat?** Ez hiba volt, a **v1.45.1**-ben
  javítva – [frissítsen](Updating-hu). Előtte a Toolkit a fűnyíró jelentését vékony pontsorként rajzolta ki, nem
  az általa leírt területekként, így csak keskeny sávok töltődtek ki, és a nyílt gyep érintetlennek tűnt.
- **A festés sokkal vékonyabbnak tűnik, mint korábban?** Ez szándékos, a **v1.45.2**-től. Korábban körülbelül
  négyszer túl szélesre rajzolta – nagyjából 1,7 m széles sávot egy 40 cm-t vágó fűnyíróhoz –, ami eltakarta a
  hézagokat. Most a fűnyíró valódi vágásszélességével rajzol, így a kihagyott sávok és az átfedések őszintén
  látszanak. Maga a kitöltött lenyírt terület változatlan; közvetlenül a fűnyírótól jön.
- **Mindenhol zöld, kivéve néhány foltot egy zónán belül?** Azok a foltok helyesek – a fűnyíró jelenti azokat a
  részeket, amelyeket ki kellett hagynia (akadályok, elérhetetlen talaj), és a Toolkit megmutatja őket, ahelyett
  hogy úgy tenne, mintha a zóna egybefüggő lenne.
- **Egy befejezett zóna most hézagokat mutat, ahol korábban egybefüggő zöld lett?** Ez szándékos, a
  **v1.48.2**-től. Egy zóna befejezése korábban a teljes alakját kitöltötte, ami olyan talajt is befestett, ahová
  a fűnyíró sosem jutott el. A térkép most csak azt mutatja, amit a fűnyíró lenyírtként jelentett, így egy
  befejezett zóna foltosnak tűnhet – és ahol az, ott a gyep is foltos.
- Az **aktuális nyírási munkamenetet** mutatja, és **automatikusan törlődik, amikor új nyírás indul** – a
  Toolkitből, a hivatalos alkalmazásból vagy ütemezésből.
- A **🗑️ gomb** véglegesen törli a következő nyírásig; ez a törlés túléli az újraindításokat.
- A **Nyírási réteg** kapcsoló kikapcsolása csak **elrejti** – a rögzítés folytatódik.
- Festés csak ott történik, ahol a fűnyíró ténylegesen nyír, így az átjárók kéken látszanak, a tiltott
  területek pedig üresek maradnak. Ez helyes, nem hiba.

---

## ⏸️ A fűnyíró folyton szünetel (vagy sosem szünetel)

**Folyamatosan szünetel egy adott ponton.** Az a pont valami valósat jelez – nézze meg hozzá a
**[Kapcsolati és Pontossági hőtérképet](RTK-and-Link-Heat-Maps-hu)**. Ha a fűnyíró ott a kamerájával valóban jól
tájékozódik, állítsa azt a zónát vagy átjárót **Csak teljes kiesésnél** vagy **Itt soha ne szüneteljen**
értékre (kapcsolatvédelem), vagy adjon neki lazább pontossági határt. *Arra a pontra* állítsa, ne globálisan.

**A nyírás indulásának pillanatában szünetel, még beállított „Kihagyás a töltőállomás közelében” mellett is.**
A v1.41-ben javítva. Két külön hiba: a beállítás sosem lett alkalmazva a töltőállomásnál, és a pontosságvédelem
értéke sosem lett mentve, így minden újracsatlakozáskor és újraindításkor 0-ra állt vissza. Frissítsen, majd
ellenőrizze újra, hogy az érték újraindítás után is megvan-e.

**Nem hagyja el a töltőállomást.** Ha a töltőállomás garázsban, pajtában vagy szorosan a ház mellett áll, a fix
és a rádiókapcsolat is gyenge pont ott. Növelje a **Kihagyás a töltőállomás közelében** értékét – mindkét
védelemnek van ilyen, legfeljebb 100 m-ig.

**Néhány másodperccel a dokkoló elhagyása után szünetelt „Csak GPS” felirattal a képernyőn, a hivatalos alkalmazás pedig Fixet mutatott.** A v2.2.2 előtt a pontosságőr csak a fűnyíró helymeghatározási jelzőjét vette figyelembe, és ez a jelző minden indulás után 5–30 másodpercig Csak GPS-t mutat, miközben az RTK-vevő centiméteres pontossággal Fix marad. A v2.2.2-től az ítélet mindkét mérésből születik, ezért frissíts. Ha továbbra is előfordul, nyisd meg az RTK-naplókat: egy sor **Fix min.** 1 és **RTK** 2 értékkel ez a kihagyás, amelyért a vevő kezeskedett; egy sor **Fix** 0 vagy 1 és **RTK** 0 értékkel valódi fixvesztés azon a ponton.

**Laza határt állítottam be, és mégis szünetel.** A v1.39 előtti verziókban egy nagyon rossz mérés miatt a
Toolkit az ingatlan nagy részét egyszerre vette figyelembe, és a bárhol talált legszigorúbb határt alkalmazta,
így a pontosan arra a pontra beállított laza határ sosem léphetett érvénybe. Frissítsen. Azt is ellenőrizze,
hogy semmi, ami *átfedi* azt a pontot, nem szigorúbb-e – mindig a legszigorúbb nyer.

**Sosem szünetel.** Győződjön meg róla, hogy a védelem főkapcsolója be van kapcsolva a ⚙️ ablakban, és hogy a
Toolkit ténylegesen fut – a védelmek csak addig működnek, amíg fut.

**Véletlenszerű szünetek, mindkét RTK-őr kikapcsolva, semmi a hivatalos appból, a Folytatás mindig működik.** Ez az ellenállás-szabály volt. A fűnyíró „elakadt – szabadul” állapotot jelent, valahányszor tolat és fordul, hogy elkerüljön valamit, és a v2.2.3 előtti minden verzió abban a pillanatban szüneteltette, amint ez az állapot megjelent — megszakítva egy manővert, amelyet a fűnyíró magától befejezett volna —, és kikapcsolt automatikus folytatás mellett ezután hibakód nélkül állt szüneteltetve (tehát app-értesítés nélkül). A rossz RTK-jú helyek rontanak a helyzeten: ott a fűnyíró többet tér el és csúszik. A v2.2.3-tól a szabály először **30 másodpercet** ad a fűnyírónak, hogy magától kiszabaduljon, ahogy a hivatalos app is teszi. Frissítsen, majd nyissa meg az eseménynaplót: minden **Nyírás szüneteltetve** sor most megmondja, **ki szüneteltette** — a Toolkit (és melyik szabály, őr vagy gomb), vagy „nem a Toolkit utasította”, ami azt jelenti, hogy a fűnyíró magától állt meg, vagy egy másik alkalmazás tette. Minden váratlan szünetnél ez a sor az első, amit el kell olvasni.

## 🎮 A távirányítás befejezte a nyírásomat

A v1.41-ben javítva. A kézi vezérlés elhagyása korábban megszakította a nyírást, és eldobta az előrehaladását.
Most ehelyett **szünetelteti** a nyírást, így a **Folytatás** megnyomásával folytatódik.

A v2.2.3-tól ez a szünet csak akkor történik meg, ha a fűnyíró valóban távirányítás alatt volt. A Home Assistant leállítás, dokkolás és megszakítás műveletei a biztonság kedvéért szintén kiléptetik a fűnyírót a távirányítási módból, és a v2.2.3 előtt ez a lépés szüneteltetett egy egyszerűen csak nyíró fűnyírót. Az eseménynapló vagy azt írja: **Távirányítás elhagyva — nyírás szüneteltetve**, vagy azt: **Távirányítás elhagyva — a nyírás nem lett szüneteltetve**.

## 🔒 „Update check failed — certificate verify failed”

A **v1.48.2**-ben javítva. Korábbi verzión egyszer kézzel kell frissíteni (töltse le a telepítőt a
[legújabb kiadásból](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
utána az alkalmazáson belüli frissítés rendesen működik.

A Toolkit be tudott jelentkezni, mutatta a fűnyírót és tökéletesen futott, mégsem tudott frissítést keresni vagy
telepíteni – tanúsítványhibával –, és a saját üzenete haszontalanul vírusirtót vagy proxyt gyanúsított. Általában
egyik sem volt az ok. A Toolkit különböző részei különböző listák alapján ellenőrizték az internetes
tanúsítványokat, és a frissítéseket kezelő rész olyat használt, amely egyes telepítéseken üres. Most minden
kapcsolat ugyanazt az ellenőrzött listát használja, **hozzáadva ahhoz, amiben a számítógép már megbízik**, így
semmi nem áll le, ami eddig működött.

Ha a munkahely vagy a vírusirtó valóban vizsgálja a biztonságos kapcsolatokat, a tanúsítványa senki
szabványos listájában nincs benne. Mentse azt a tanúsítványt fájlba, és állítsa a **`LYMOW_CA_BUNDLE`**
változót az útvonalára:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"`, majd indítsa újra a
  Lymow-szolgáltatást.
- **Linux/macOS:** adja hozzá a `LYMOW_CA_BUNDLE=/path/to/root.pem` sort a szolgáltatás környezetéhez, és indítsa újra.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem`, a fájl a csatolt `./data` mappában legyen.

Ha a fájl nem olvasható, a Toolkit ezt kiírja, ahelyett hogy csendben figyelmen kívül hagyná.

---

## ⚙️ Egy beállítás nem marad meg

- **A térképbeállításokhoz tétlen fűnyíró kell.** A nyírási szög, a sávtávolság, a nyírási sorrend, a
  szegélykörök és társaik a térképbe íródnak, és a fűnyíró közben nem nyírhat.
- **Ellenőrizze a zónánkénti szabályt.** Semmi nincs kijelölve = **globális**. Zónák kijelölve = csak a
  globálistól eltérő értékek lesznek **azoknak a zónáknak** az egyéni beállításai. Ha egy beállítás látszólag
  „visszaáll”, lehet, hogy más hatókört néz, mint amelyikbe mentett, vagy egy globális mentésnél a **Zónák
  felülírása** lett választva. Lásd: **[Nyírási beállítások](Cutting-Settings-Explained-hu)**.
- **A zónánkénti beállítások a fűnyírón tárolódnak**, így attól függetlenül megmaradnak, hogy a Toolkit fut-e.
  A **Térképkonfiguráció vizsgálata** (Beállítások → Haladó) minden zónához felsorolja, mit tárol magától, és
  mivel fog nyírni.
- Minden térképírás **visszaolvasásra és megerősítésre** kerül. Ha nem lépett érvénybe, a Toolkit ezt kiírja,
  ahelyett hogy sikert jelentene.

---

## 🪟 A Windows Defender megjelölte a telepítőt

Az aláíratlan **`.exe`** téves riasztást válthat ki (gyakran `Trojan:Script/Wacatac.H!ml`). Ismert gépi
tanulási sajátosság, amely az egész iparágban érinti az aláíratlan telepítőket. **Használja az `.msi`-t** –
pontosan ezért ez az alapértelmezett. Lásd: **[Telepítés Windowsra](Install-Windows-hu)**.

---

## A verzió 0.0.0-t mutat

Valami hiba történt a telepítéssel vagy a konténer építésével. Telepítse újra a
[legújabb kiadásból](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), és ha
továbbra is fennáll, [jelentse](Reporting-Bugs-and-Security-hu).

---

## Még mindig elakadt?

1. Vegye elő a **verziót** (fejléc) és az **Eseménynapló** **📋 Másolás** gombjával készített másolatát a
   **[Részletes adatok](Advanced-Data-Tab-hu)** lapról.
2. Kérdezzen a [Facebook-csoportban](https://www.facebook.com/share/g/1Jc7YfPStf/), vagy nyisson egy
   [issue-t](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Ne illessze be** a fiók bejelentkezési adatait vagy a nyers térkép-/GPS-adatokat sehová nyilvánosan.
