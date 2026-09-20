🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Távirányító lap

Nézzen bele a fűnyíró kamerájába, és vezesse Ön maga.

> ⚠️ **Kések.** A kések kézi indítása valódi késeket forgat meg. Tartson távol embereket, háziállatokat és kezeket, és
> soha ne tegye ezt fejjel lefelé fordított vagy felemelt fűnyíróval. Lásd:
> **[Biztonság és felelősségkizárás](Safety-and-Disclaimer-hu)**.

## Élő kamera és vezetés 🧰

Nézze az élő kamerát, és vezessen a képernyőn megjelenő botkormánnyal. A **nyilak csak akkor oldódnak fel, amikor a kamera valóban él**, így mindig látja, hová küldi a gépet. Fordítsa el a telefonját – vagy számítógépen kattintson a képen lévő **⛶** gombra – a teljes képernyős nézethez, pozíció-minitérképpel. Telefonon ez a telefon **valódi teljes képernyője** (a böngésző sávjai eltűnnek; az iPhone kérhet egy koppintást). Ha a telefon kilép a teljes képernyőből – billentyűzet, értesítés, egy véletlen húzás miatt –, a képen középen megjelenő **⛶** gomb azonnal visszahozza. A **✕ Kilépés** megnyomása után addig marad kint, amíg újra el nem fordítja a telefont, vagy maga nem koppint a **⛶** gombra.

A **haladási sebesség** rögtön a Távirányító lapon állítható.

> **Megjegyzés a „nyírási sebességről”:** a fűnyíró *nyírási* sebessége a nyírás indításakor állítható be, nem
> menet közben. Nincs felhőparancs arra, hogy nyírás közben módosuljon a haladási gyorsaság – az
> a hivatalos alkalmazásban is csak Bluetoothon keresztül működik –, ezért a Toolkit sem tesz úgy, mintha kínálná. A Távirányító
> lap haladási sebessége a kézi vezetést szabályozza, a nyírási sebesség pedig itt található:
> **[Nyírási beállítások](Cutting-Settings-Explained-hu)**.

## Wi-Fi vagy 4G – és a mobiladat-számla

A kamera akkor is közvetít, ha a fűnyíró az otthoni **Wi-Fi**-n van, és akkor is, ha **4G/mobilhálózaton** kint.

- **Először a Wi-Fi-t használja** (nincs mobiladat), és magától vált át 4G-re, majd abban a pillanatban visszavált Wi-Fi-re, amint a fűnyíró ott újra elérhető.
- Az állapot **mindig megmutatja, éppen melyiken van**, így tudja, mikor költ mobiladatot.
- **Otthonról távol, vagy ha a közvetlen kapcsolat nem jön létre, a kép „a Toolkiten keresztül” érkezik**
  (v2.1.8): a Toolkit lekéri a fűnyíró kameráját az otthoni hálózaton, és a saját bejelentkezett kapcsolatán
  továbbítja Önnek — az otthonon kívüli hivatkozáson, a Home Assistanton és a Nabu Casán keresztül. A biztonságos
  oldalak szoftveresen dekódolják, az iPhone-ok Apple HLS-ként játsszák le, egy sima `http://` oldalon böngésző
  Windows PC (Home Assistant a helyi hálózaton, `http://<address>:8787`) pedig WebRTC-n keresztül, a Toolkit
  számítógépének **8788**-as portján (UDP + TCP), amelyet a Windows telepítő megnyit. Ha a relé nem tud képet
  mutatni, az állapot pontosan megmondja, miért.
- A **Kamerakapcsolat** vezérlővel (**Auto / Wi-Fi / 4G**) kikényszerítheti. Hagyja **Auto** állásban,
  vagy válassza a **4G**-t, ha a fűnyírója mindig csak mobilhálózaton fut. Mindkét kameranézetben, teljes
  képernyőn és a rács minden kameráján ott van — fűnyírónként egy beállítás, a szerveren mentve, így minden
  eszközön ugyanaz, amelyről bejelentkezik, és mindig a legutóbbi választásához tér vissza. A soha be nem
  állított fűnyíró Auto módot használ.
- **A jelszintek az Önéi** (v2.1.5). Alapértelmezés szerint a kép akkor csatlakozik újra, amikor a fűnyíró WiFi-je -70 dBm-et vagy jobbat mutat, és az Auto akkor hagyja el a WiFit, amikor a kép a képkockái körülbelül felét elveszíti. Ha a fűnyírója a kert egy részén gyengébb jellel dolgozik, nyissa meg a **Beállítások → Kamera** részt, és mozgassa a csúszkákat: a WiFi-újracsatlakozási szintet (-95 és -65 dBm között), az opcionális minimális 4G-jelet minden 4G-próbálkozás előtt, azt a szabályt, amellyel az Auto elhagyja a WiFit (elveszett képkocka/másodperc vagy WiFi-jelszint), és a szintet, amelynél az Auto visszatér. Fűnyírónként állítható és a Toolkitben tárolódik, így minden eszköz, ahonnan bejelentkezik, ugyanazokat a szinteket használja, és a frissítés megtartja őket. Egy élő sor választás közben a fűnyíró aktuális jelét mutatja.

> ### 📍 Számít, hová telepíti a Toolkitet – de csak a kamera miatt
> Minden más a felhőn keresztül működik, így a Toolkit **bármely mindig bekapcsolt, internetkapcsolattal rendelkező
> számítógépen** lakhat. Az egyetlen kivétel az **ingyenes Wi-Fi-s kameraútvonal**, amely csak akkor működik, ha a
> Toolkit a fűnyíróval **azonos hálózaton** van. Máshová telepítve a kamera
> **mindig 4G-t fog használni – ez pedig mobiladat a fűnyíró SIM-kártyáján**. A legtöbben úgy járnak a legjobban, ha
> otthon, a fűnyíró mellett futtatják: ingyenes Wi-Fi-s kamera otthon, 4G csak akkor, amikor a fűnyíró
> kimegy a Wi-Fi hatóköréből.

### Ha a kamera nem indul el

- **A Wi-Fi-s kamera mindig 4G-re vált vissza? Először ellenőrizze a router multicast-beállításait.** A Wi-Fi-s kép közvetlen kapcsolat a telefon/PC és a fűnyíró között, és multicast segítségével találják meg egymást. Kapcsolja BE a **multicast routing** (LAN → IPTV) *és* az **IGMP Snooping** (Wireless → Professional) funkciót. Ha bármelyik ki van kapcsolva, a Wi-Fi-s kamera soha nem tud csatlakozni – sem a Toolkitben, sem a hivatalos Lymow-alkalmazásban –, miközben a 4G tovább működik. Egy bevált példáért lásd a **[Hibaelhárítás](Troubleshooting-hu)** oldalt.
- A fűnyírónak **ébren** kell lennie. Ha egy kamera azt jelzi, hogy „indítás…”, de sosem jön kép, az legtöbbször azt jelenti, hogy a fűnyíró alszik, vagy a töltőn áll kikapcsolt kamerával – ébressze fel, és próbálja meg a fűnyíróval a töltőn kívül.
- A 4G-s indulást figyeljük: ha nem érkezik videó, egyszer **automatikusan** újrapróbálja, majd egyértelműen közli, hogy nem tudott elindulni, ahelyett hogy a végtelenségig pörögne.
- Egy menet közben megszakadó adás **„kapcsolat megszakadt”** üzenetet ír ki, ahelyett hogy úgy tűnne, mintha még mindig indulna.

Bővebben a **[Hibaelhárítás](Troubleshooting-hu)** oldalon.

## Így is látja, mit csinál a fűnyíró 🧰

A fűnyíró egyszerre csak **egy** állapotot jelent, így abban a pillanatban, hogy átveszi a távirányítást, „Távirányítás” állapotot jelez, és semmi mást – ez korábban elrejtette, hogy éppen tölt-e, vagy hogy egy nyírás várakozik-e Önre felfüggesztve.

A Toolkit mostantól a **valódi** állapotot mutatja vezetés közben:

- **Töltés** vagy **Feltöltve**, amikor a töltőn állva áramot vesz fel.
- **Visszatérés a töltőállomásra**, amikor hazafelé tart feltöltődni.
- **Nyírás felfüggesztve**, amikor egy befejezetlen nyírás van alatta – a **Folytatás** továbbra is elérhető.
- **Várakozás**, amikor valóban semmi más nem történik.

A nyers állapotkód alul továbbra is látható, így semmi nincs elrejtve Ön elől.

Egy **⚡ töltésvillám** is megjelenik az akkumulátor mellett, bárhol is jelenjen meg az akkumulátor. A fűnyíró a töltést az állapotától külön jelenti, így a villám akkor is helyes marad távirányítás közben, a töltő felé menet és egy nyírás közepén – bármelyik módban is van, nem takarható el.

---

## Kések kézi indítása 🧰

Igény szerint forgassa meg a késeket egy választott sebességen – **Eco, Normál, Erős, Turbo** –, ami hasznos annak tesztelésére, hogy a késmotor egészséges-e.

> ### 🛟 Beépített biztonsági szabály
> **A Távirányító lapon a kések csak addig forognak, amíg élő kamerakép érkezik.** Ha a
> videó leáll – megszakadt kapcsolat, bezárt oldal, kamerahiba miatt –, a kések leállnak. Ezt
> maga a Toolkit érvényesíti, nem a böngésző, így a laptop lecsukása vagy a Wi-Fi elvesztése
> nem hagyhat forgó késeket egy olyan gépen, amelyet senki nem figyel.
>
> Ez csak a **kézi** késindításra vonatkozik. A szokásos önálló nyírást nem érinti.

**A késsebesség egy szint, nem RPM-érték.** A fűnyíró négy szintet fogad el – Eco, Normál, Erős, Turbo –, ezért a Toolkit neveket mutat kitalált RPM-értékek helyett. (A *mért* RPM, amelyen a kés valóban forog, a **[Részletes adatok](Advanced-Data-Tab-hu)** diagnosztikában látható.)

**Amit lát, azt csinálják a kések.** A késsebesség-kijelző a fűnyíró tényleges állapotát mutatja, nem azt, ami éppen a legördülő menüben ki van választva – a Turbo kiválasztása az Alkalmaz megnyomása nélkül nem állítja azt, hogy a kések Turbón vannak. Ahol a sebesség valóban nem ismerhető meg, miközben a kések kézi vezérléssel forognak, ott a Toolkit **leállítja őket**, ahelyett hogy egy ismeretlen értéket mutatna.

### A teljes képernyős kamera vezérlői (csak a Távirányító lapon)

A kézi vezetés már nem jelenti a kép elhagyását. Ennek a lapnak a teljes képernyős nézetében a következőket kapja:

- **Késsebesség-gombok** a jobb oldalon, a botkormány mellett – Eco, Normál, Erős, Turbo és **Ki**. Ha a kések már forognak, egy sebességre koppintva azonnal módosul. Ha ki vannak kapcsolva, egyre koppintva **elindulnak**, ezért előbb rákérdez, és továbbra is szükség van az élő kamerára.
- **Haladási sebesség** és **vágásmagasság** alul. A haladási sebesség azonnal érvénybe lép (a fűnyíróhoz semmi nem kerül elküldésre, amíg ténylegesen nem kormányoz); a vágásmagasság akkor kerül elküldésre, amikor elengedi a csúszkát.
- **Feladatgombok** — **Folytatás / Szünet**, **Töltőállomás** és **Feladat megszakítása** —, így megállíthatja, töltőre küldheti vagy folytathatja a fűnyírót a videó elhagyása nélkül. Ha a fűnyíró hiba miatt megállt, egy szalag megmondja, miért, és a Töltőállomás gomb **⚠ Hiba törlése** gombbá válik. Ugyanezek a gombok az Áttekintés lap felugró kameráján is megtalálhatók, amely már nem csak megtekintésre való.

**A távirányítás Ön helyett törli a hibát.** A hiba miatt megállt fűnyíró nem indul el a botkormány mozgatására, amíg a hibát nem törli. A **v1.53.0** verziótól a kamera megnyitása a fűnyíró kézi vezetéséhez automatikusan törli a hibát, amely megállította, így azonnal elindul, amint kormányoz — üzenetet kap arról, hogy ez megtörtént.

A **v1.50.2-től** a vágásmagasság-csúszka **követi a fűnyíró állapotát** – azt a nyírási, átjáró- vagy dokkolt magasságot mutatja, amelyet a fűnyíró ténylegesen használ, és a fűnyírón beállításra kerül, amikor a távoli kamera elindul. Egy opcionális **Távirányító-beállítások megjegyzése** kapcsoló ehelyett az itt utoljára alkalmazott magasságot használja. A vágóegység soha nem mozdul, amíg egy nyírás aktívan fut.

A **Ki** leállítja a késeket, és kilép a távirányításból – a kamera tovább közvetít, és a botkormány élő marad, így azt megmozdítva azonnal visszatér az irányításba.

### A vezérlők eltüntetése *(v1.49)*

Néhány érintés nélküli másodperc után a térképkapcsolók és a Haladás/Vágóegység sáv **elhalványulnak**, így nem lát mást, csak a kamerát. **A botkormány használata azonnal eltünteti őket** – ekkor van a legnagyobb szüksége arra, hogy lássa, merre halad. A képre koppintva azonnal visszajönnek, a **Vezérlők láthatóan tartása** (a térképkapcsolókkal együtt) pedig végleg kikapcsolja a halványulást.

A **késgombok, a Kilépés és az élő állapotsor soha nem halványulnak el.** Egy leállítóvezérlő egy forgó késekkel rendelkező gépen ott marad, ahol el tudja érni.

Ahol a videó nem tölti ki a képernyőt, a térképkapcsolók a mellette lévő fekete sávban ülnek, nem a fű felett, a Haladás/Vágóegység sáv pedig a legalsó szélen, ahol amúgy is a fűnyíró saját vágóegysége takarja el a kilátást.

A **Maximális haladási sebesség** a többi fűnyíró-beállítással együtt található, és az a sebesség, amellyel a fűnyíró halad, amikor megtolja a botkormányt. Ez nem a nyírási sebesség – azt zónánként a **[Nyírási beállítások](Cutting-Settings-Explained-hu)** oldalon lehet megadni.

## Kapcsolat ✅

A hivatalos alkalmazásban is megvan, tehát ezek valódi fűnyíró-beállítások:

- **4G / mobilhálózati tartalék kapcsolat** – kapcsolja be vagy ki a fűnyíró mobilhálózati kapcsolatát.
- **Lámpa** – a kamerán lévő kerek 💡 gomb be- vagy kikapcsolja a lámpákat. Azt mutatja, amit
  **maga a fűnyíró** jelent: a koppintása addig marad érvényben, amíg a fűnyíró saját későbbi jelentése meg nem
  erősíti, és ha a fűnyíró eldobja a parancsot, a Toolkit legfeljebb háromszor újraküldi, mielőtt a fűnyíró
  állapotát mutatná, és ezt az eseménynaplóban is jelzi. A gyors koppintások ott végződnek, ahol az utolsó
  koppintás hagyta, és a gomb pulzál, amíg egy parancs úton van. A szaggatott gomb azt jelenti, hogy a fűnyíró
  még nem jelentette a lámpája állapotát, és a Toolkit épp lekérdezi. **Amíg a fűnyíró a töltőállomáson tölt,
  a saját lámpáját kikapcsolva tartja**, ezért ilyenkor a koppintásra a parancs küldése helyett a „Töltés közben
  a lámpák kikapcsolva maradnak” válasz érkezik; Várakozás állapotban, nyírás közben és távirányítás alatt a
  lámpa működik. A fűnyíró a töltőállomásra való minden visszaúton magától világít; ezt a Toolkit soha nem
  kapcsolja ki – a fűnyírónak látnia kell a töltőállomást. *(v2.6-beta)*

Ugyanez a gomb az **[Áttekintés](Overview-Tab-hu)** lapon a fűnyíró állapota mellett is megtalálható. Az időzített
fényekhez lásd az **Éjszakai vezetés fényekkel** lehetőséget a **[Beállítások](Settings-Tab-hu)** lapon – ez az
ütemezés magán a fűnyírón tárolódik.
