🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Tõrkeotsing

Alusta siit. Enamik probleeme kuulub ühte neist rühmadest.

---

## Kaart näeb vale välja või minu niiduk puudub sellelt

**Enne versiooni v1.49.1** võis Toolkit juhul, kui niiduki enda kaart polnud veel kohale jõudnud, joonistada
**varem salvestatud varukoopia** — mõnikord kuudevanuse — ilma et miski oleks seda sellisena märgistanud. Enam ta seda ei tee:
varukoopiaid kasutatakse ainult taastamiseks. Kui kaarti ei saa näidata, ütleb Toolkit nüüd, miks
(niiduk magab, ühendus taastub, teine rakendus hoiab sinu konto pilveühendust või sisselogimine on aegunud),
ja kui ta näitab sinu Lymow kontost pärit koopiat, ütleb ta, kui vana see koopia on.

**Puuduv niiduki ikoon** muidu õigel kaardil oli eraldi viga, mis parandati samuti versioonis v1.49.1:
niiduk, mis seisis oma kaardi alguspunktis, teatas oma asukoha viisil, mille kaart kõrvale heitis. Kui ikoon
puudub ka pärast uuendamist, ütleb kaart nüüd, et asukohta pole teatatud — mõned
niidukid teatavad selle ainult niitmise ajal.

## „Refresh Token has expired” / Toolkit näib ühendatud, aga midagi ei tööta

Sinu Lymow sisselogimine sai otsa. Lymow pilv annab igale sisselogimisele umbes kuuajase eluea ja
miski siin ei saa seda pikendada.

**Alates versioonist v1.49** ütleb Toolkit seda ise ja näitab sisselogimiskuva, kus sinu e-post ja
piirkond on juba täidetud — logi sisse ja valmis. Märgi samal ajal ära **Jää sisselogituks** ja ta
ei küsi enam uuesti ([kuidas see on kaitstud](First-Run-and-Sign-In-et)).

**Versioonis v1.48.2 ja varasemates** polnud tal võimalust sulle sellest teatada: niidukite loend ebaõnnestus, nupud ei teinud midagi
ja lahenduseks oli **Logi välja** (üleval paremal) ning uuesti sisse logida — ainus toiming, mis salvestatud
sisselogimise kustutas.

Niidukit ennast see kuidagi ei mõjuta ja sinu salvestatud kodust eemal kasutatav link töötab edasi, nii et saad sisse
logida ükskõik kust.

## 🌐 Ma ei saa töölauda üldse avada

**1. Kas see üldse töötab?**

| Platvorm | Kontroll |
|---|---|
| Windows | `Get-Service LymowToolkit` PowerShellis — või kasuta **Lymow Tray** ikooni |
| Linux | `sudo systemctl status lymow` |
| macOS | kas `./lymow` terminaliaken on ikka veel lahti? |
| Docker | `docker compose ps` ja `docker compose logs --tail 50` |
| Home Assistant | lisandmooduli lehel peab olema kirjas **Started** |

**2. Kas hostarvuti ise pääseb sellele ligi?**

```bash
curl -v http://localhost:8787
```

- **Töötab kohapeal, ei tööta teistest seadmetest** → tulemüür või vale IP → vaata allolevat jaotist.
- **Ei tööta ka kohapeal** → vaata logisid:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / lisandmooduli **Log** vahekaart
  - Otsi rida `Uvicorn running on http://0.0.0.0:8787` — kui see rida puudub, ei käivitunud
    Toolkit üldse, ja selle kohal olev viga ütleb, miks.

**3. Kasutad Dockerit ja see töötab aadressil `localhost`, aga telefonist keeldutakse ühendusest?**
Peaaegu kindlasti kasutad valet compose-faili. Linux/NAS/Pi kasutavad faili `docker-compose.yml`;
macOS/Windows Docker Desktop kasutab faili `docker-compose.desktop.yml`. Vaata
**[Paigaldamine Dockeriga](Install-Docker-et)**.

---

## 📱 Töötab arvutis, aga mitte telefonist

1. **Õige aadress?** Kasuta arvuti **kohtvõrgu IP-d**, mitte `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · System Settings → Wi-Fi → Details (macOS).
2. **Sama Wi-Fi?** Telefonid armastavad vaikselt üle minna mobiilsidele või külalisvõrku, mis on
   ülejäänud kohtvõrgust eraldatud.
3. **Tulemüür** — tavaline süüdlane:
   - **Linux:** `sudo ufw status verbose`; kui 8787 pole lubatud:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** kinnita Dockeri/Windowsi küsimus või käivita administraatori PowerShellis:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (`.msi` paigaldaja lisab need reeglid sinu eest — kui sa need eemaldasid, paneb see need tagasi.
     8788 kannab WiFi-kaamera pilti sinu võrgu teistes arvutites olevatele brauseritele.)
   - **macOS:** System Settings → Network → Firewall → luba sissetulevad ühendused.

---

## 🔑 Sisselogimise probleemid

**Minu niidukit ei ole loendis.**
Üheksal juhul kümnest on tegu **vale piirkonnaga**. Vajuta päises **Logi välja** ja logi seejärel uuesti
sisse, valides **US**, **Euroopa**, **Sydney** või **Hong Kong** — olenevalt sellest, kus sinu Lymow konto
loodi.

**Logi sisse Google'iga või Apple'iga ei jõua lõpuni.**
- Vaatad **telefonist või teisest arvutist**? Sisselogimise brauser töötab **Toolkiti
  arvutis**, seega sinu telefoni paroolihaldur ei saa seda automaatselt täita — sisesta parool ühe korra käsitsi.
- **Apple telefonist või teisest arvutist:** kasuta oma Apple'i konto e-posti ja parooli ning
  6-kohalist koodi. Apple'i valikut **Logi sisse iPhone'iga** pakutakse ainult siis, kui logid sisse
  Toolkiti arvuti juures endas.
- Sisselogimisakna **iseeneslik sulgumine** on normaalne. Mine tagasi Toolkiti vahekaardile; tavaliselt
  oled juba sisse logitud.
- **Monitorita Linuxi serveris** kasutab sisselogimine masinas olevat Chromiumi. Kui seda ei õnnestunud paigaldada,
  kasuta selle asemel **e-posti/parooli** — see ei vaja midagi sellest.
- Vaata **[Esmakäivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

**Unustasin oma töölaua parooli.**
Kasuta lukustuskuval nuppu **Unustasid parooli?**. See kustutab parooli, et saaksid uue määrata, ja turvalisuse
huvides logib Toolkiti ka sinu Lymow kontost välja — nii ei pääse keegi ainult uue parooliga sinu niidukini.
Pärast logid Lymow kontosse uuesti sisse; sinu kaardid, varukoopiad ja seaded jäävad alles.

Kuni sa pole Lymow kontosse uuesti sisse loginud, on ajastatud niitmised ja kaitsed peatatud.

---

## 🔌 „Another app is using this account” / ühendus katkeb pidevalt

**Lymow pilv lubab ühe konto kohta ühe ühenduse.** Kui ametlik telefonirakendus, teine
Toolkiti paigaldus (näiteks NAS *ja* Home Assistanti lisandmoodul) või mõni muu integratsioon on samal ajal
sisse logitud, viskavad nad üksteist kordamööda võrgust välja.

Toolkit tuvastab selle ja tuleb sellega rahulikult toime — ütleb seda päises, annab järele,
selle asemel et ühenduse pärast võidelda, ja kirjutab iga katkestuse **Sündmuste logisse**. Käsud,
nagu valgusti lülitamine, elavad lühikese katkestuse üle, selle asemel et ebaõnnestuda.

**Lahendus:** käita **ühte** Toolkiti eksemplari ja sulge ametlik Lymow rakendus, kui sa seda parajasti
ei kasuta.

Päis eristab ka olekut **„ühendus taastub…”** tervest ootel ühendusest, nii et saad
vahet teha tõelisel probleemil ja lihtsalt vaiksel hetkel.

---

## 🎯 Tsoon niidab vale mustri või seadetega

Enne versiooni v1.50.3 võis niitmise alustamine vaikselt kustutada osa tsooni niidukisse salvestatud seadetest
(niiduk asendab tsooni seaded tervikuna, aga Toolkit kirjutas ainult osa neist) — kohandatud nurgaga
tsoon niitis hoopis globaalse mustriga. v1.50.3 parandab kirjutamise, kuid juba tühjendatud tsoon
jääb tühjaks, kuni see uuesti kirjutatakse: **ava selle tsooni seaded ja
vajuta üks kord Salvesta**. Sündmuste logi näitab seejärel „Zone settings sent” ja „Zone settings confirmed on
the mower” koos kõigega, mida tsoon tegelikult kasutab.

## 📷 Kaamera ei käivitu

1. **Kas niiduk on ärkvel?** Laadimisjaamas magav niiduk ei saa kaamerat toita. Ärata ta üles ja proovi
   nii, et niiduk on **laadimisjaamast väljas**.
2. **Wi-Fi vs 4G.** Tasuta Wi-Fi kaamerakanal töötab ainult siis, kui **Toolkit on niidukiga samas
   võrgus**. Mujale paigaldatuna kasutab kaamera alati **4G-d — mobiilset andmesidet**.
   Olekurida ütleb, kumba sa parajasti kasutad.

2b. **SINU RUUTER PEAB LUBAMA MULTICASTI.** See on kõige levinum põhjus, miks „Wi-Fi kaamera
   ei ühendu kunagi, läheb alati üle 4G-le” — ja see näeb täpselt välja nagu katkine kaamera, nii
   Toolkitis **kui ka** ametlikus Lymow rakenduses. Wi-Fi kaamera on **otseühendus sinu
   telefoni/arvuti ja niiduki vahel** ning need kaks leiavad teineteist **multicasti** (mDNS) abil. Kui sinu ruuter
   blokeerib või kärbib multicasti traadita seadmete vahel, ei saa nad kunagi kokku ja pilt ei
   käivitu. Kontrolli ruuteris neid seadeid (nimed erinevad tootjati):

   | Seade | Väärtus |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Töötav näide (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **IGMP Snoopingu VÄLJA lülitamine rikub Wi-Fi
   kaamera** — see peab olema SEES koos multicast routinguga.

   Veendu ka, et niiduk ja sinu telefon/arvuti on **samas võrgus** — mitte külalis- või IoT-võrgus,
   mille enamik ruutereid kõigest muust sihilikult eraldab.

   Sinu niiduki ega Toolkitiga pole sel juhul midagi valesti: **4G töötab edasi**, sest
   see käib läbi pilve, mitte üle sinu enda võrgu.

2c. **NÕRK Wi-Fi signaal on hoopis teine probleem.** Kui Toolkit ütleb *„Wi-Fi signal too weak for
   video”* näiduga **-75 dBm** või alla selle, ei aita ükski ruuteri seade — niiduki enda
   Wi-Fi on seal, kus ta seisab, videovoo edastamiseks liiga nõrk. Vii niiduk lähemale, lisa
   muru lähedale pääsupunkt / leviala laiendaja või kasuta kaamera jaoks 4G-d. (Telemeetria ja käsud on
   tillukesed ja elavad nõrga ühenduse üle veel kaua pärast seda, kui video seiskub.)
3. **Sundimine.** Juhtelement **Kaamera ühendus** (Auto / Wi-Fi / 4G) laseb sul ise valida. Kui sinu
   niiduk töötab alati ainult mobiilsidel, vali **4G**. Valik kehtib niiduki kohta ja on ühine Kaugjuhtimise
   vahekaardil, Ülevaate kaameras ja ruudustikus, igal seadmel, millega sisse logid.
3b. **Keeldutud pilt ütleb, miks.** Kui Toolkit WiFi-pilti ei näita, nimetab olek põhjuse — näiteks et niiduk
   pole veel oma aadressi teatanud ja pilve kirje tema kohta on teise niiduki aadress — ning proovib ise uuesti
   niipea, kui niiduk vastab. Üldine soovitus „sama võrk / multicast“ ilmub ainult siis, kui üldse midagi ei vastanud.
3c. **„Toolkiti kaudu“ on relee** (v2.1.8). Kodust eemal, Home Assistanti või Nabu Casa kaudu või siis, kui
   otseühendust ei tekkinud, toob Toolkit kaamerapildi sinu koduvõrgu kaudu ja edastab selle sulle.
   Kui olek ütleb *„WiFi Toolkiti kaudu keelduti: …“*, on sellele järgnevad sõnad Toolkiti enda põhjus —
   näiteks et andmeketas on täis (Toolkit nimetab oma vaba ruumi). Kui iPhone näitab **„Puuduta
   otsepildi käivitamiseks“**, blokeeris automaatse esituse telefon ise (Low Power Mode ehk energiasäästurežiim):
   puuduta seda. Windowsi arvuti tavalisel `http://` lehel esitab relee WebRTC kaudu Toolkiti arvuti pordi
   8788 kaudu; *„ei saanud ühendust Toolkiti arvuti videopordiga“* tähendab, et see port on Toolkiti arvuti
   tulemüüris blokeeritud (Windowsi paigaldaja avab selle; Docker Desktop vajab compose-failist `8788` pordisuunamisi).
4. **4G-l proovib ta ise ühe korra uuesti** ja ütleb seejärel selgelt, et käivitamine ei õnnestunud, selle asemel et
   lõputult keerelda. Poole pealt katkev voog ütleb **„connection lost”**.
5. **macOS-is ja Linuxis ei töötanud Wi-Fi kaamera enne versiooni v1.44.0 üldse.** Vajalik komponent
   (ffmpeg) polnud paigaldatud, seega läks see igal seansil vaikselt üle **4G-le — mobiilsele andmesidele**.
   Uuendamine parandab selle — ja alates versioonist v1.50.2 ei kasutata ffmpegi üldse: Wi-Fi kaamera töötab
   palju väiksema abiprogrammi (go2rtc) peal, mille paigaldaja sinu eest seadistab ja ütleb, kui see ei õnnestu.
6. **macOS-is paigalda käsuga `sudo`.** Ilma selleta töötab Toolkit tavalise taustarakendusena
   ja macOS ei lase sellistel sinu enda võrgu seadmeteni jõuda — kaamera ebaõnnestub veaga
   **„No route to host”**, kuigi niiduk on kättesaadav. Vaata
   **[Paigaldamine macOS-ile](Install-macOS-et)**.

Alates versioonist v1.44.0 ütleb Toolkit, *miks* kaamera ebaõnnestus, selle asemel et alati Wi-Fi-d süüdistada — puuduv
komponent, kättesaamatu niiduk ja tagasilükatud voog on nüüd eristatavad.

Vaata **[Kaugjuhtimise vahekaart](Remote-Tab-et)**.

---

## 🌍 QR-kood näitab ainult minu kohalikku IP-aadressi

Telefonikuva näitab `http://192.168.x.x:8787` ja kodust eemal kasutatav link ei ilmu kunagi.

Eemalt kasutatav link vajab väikest abiprogrammi. See on Windowsis, Dockeris ja Home Assistantis kaasas
ning laaditakse alla, kui paigaldad **Linuxile või macOS-ile** — seega kui see allalaadimine ei lõppenud, ei saanud
juurdepääs eemalt kunagi käivituda. Enne **v1.46.3** ei öelnud miski seda, mistõttu see paistiski nii, nagu
oleks link lihtsalt aeglane.

**Uuenda versioonile v1.46.3 või uuemale.** Toolkit paigaldab abiprogrammi ise käivitumisel ja iga kord, kui
lülitad juurdepääsu eemalt uuesti sisse, kontrollib enne kasutamist, et see töötab, ja telefonikuva ütleb nüüd,
kas see laadib alla või miks see ei saa käivituda. Käsitsi pole vaja midagi paigaldada.

Veel kaks asja, mida tasub kontrollida: lingi loomiseks pead olema **oma Lymow kontosse sisse logitud**
ja lüliti **Juurdepääs eemalt** (QR-nupu kõrval) peab olema sees. Täpsemalt
**[Juurdepääs eemalt ja telefon](Remote-Access-and-Phone-et)**.

---

## 🔁 Eemal-juurdepääsu märk vaheldub pidevalt olekute Käivitub ja Teenus ei tööta vahel

Lüliti **Eemal-juurdepääs** kõrval olev märk vaheldub iga paari sekundi tagant ⌛ Käivitub ja ❌ Teenus ei tööta vahel — ja ometi avaneb mower-xxxx aadress sinu telefonis endiselt.

Enne versiooni **v2.5.1-beta** hoidis relee ühe Lymow konto kohta vaid ühte võtit. Kui samasse kontosse oli sisse logitud kaks Toolkitit — Home Assistanti lisandmoodul ja PC, või uus PC, kui vana veel töötas —, viskas kumbki teise umbes iga 30 sekundi tagant releelt maha, ja sinu aadress töötas edasi sellest Toolkitist, mis seda just hoidis. Vilkuv Toolkit oli see, mida tagasi lükati.

**Uuenda versioonile v2.5.1-beta või uuemale.** Mõlemad Toolkitid jäävad nüüd registreerituks ja märk ütleb, mis tegelikult toimub: **Relee lükkas võtme tagasi — registreeritakse uuesti** paraneb ise umbes 30 sekundiga; **Aadressi kasutab selle konto teine Toolkit** tähendab, et teine Toolkit hoiab sinu aadressi (korraga saab seda hoida vaid üks, ja see siin kontrollib iga 30 sekundi järel uuesti); **Relee pole kättesaadav** tähendab, et see arvuti ei saa praegu releeserveriga ühendust. Kui sa tahtsid kasutada vaid ühte Toolkitit, logi sellest, mida sa enam ei kasuta, välja — või eemalda see. Kõik üksikasjad lehel **[Kaugjuurdepääs ja telefon](Remote-Access-and-Phone-et)**.

---

## 🗓️ Ajastatud niitmine ei käivitunud

Tõenäosuse järjekorras:

1. **Toolkit ei töötanud** — arvuti oli välja lülitatud, unerežiimis, teenus peatatud, konteiner maas.
   Ajakavad käivituvad *sinu arvutist*. See on põhjus number üks.
2. **Ajavöönd** — **Seaded → Ajavöönd** (alates v1.45.0 eraldi jaotis); ajakavad käivituvad
   selle kohaliku aja järgi, mitte brauseri ega Toolkitit majutava masina ajavööndi järgi.
3. **Niiduk ei saanud alustada** — rikkega laadimisjaamas, tühi aku või vihm, kui „Niida vihmaga” on
   välja lülitatud.
4. **Sama päeva ahelülesanne** ootas veel eelmise niitmise lõppu.
5. **Ühenduse konkurents** — vaata ülalolevat jaotist.

**Sündmuste logi** vahekaardil **[Täpsemad andmed](Advanced-Data-Tab-et)** ütleb, milline neist see oli.

---

## 🌱 Värskus / Kalender näeb vale välja või on aeglane

**Esimesel avamisel võtab see aega.** See loeb sinu **tegelikku** niitmisajalugu Lymow
pilvest, lehekülg lehekülje haaval. See hakkab soojenema kohe, kui ühendud, ja hoiab tulemust pärast vahemälus. Kui jätad
Toolkiti tööle, püsib see soe.

**Tsoon, mille ma niitsin, on ikka punane.** Värskus arvestab ainult tsoone, mille kohta **lõpetatud** niitmine
tegelikult niitmisest teatas — see ei paku kunagi. Katkestatud niitmine või niitmine, mis tsoonide loendit ei teatanud,
ei värvi midagi. See on tahtlik: liiga optimistlik roheline on halvem kui vananenud punane.

**Kõik on roheline / kõik on punane.** Kontrolli oma päevade piirmäärasid jaotises
**[Seaded](Settings-Tab-et)** ja proovi lülitada **Täpsem** (mis võtab arvesse kõik konto
niidukid). Kui see on ikka selgelt vale, tasub sellest
[teatada](Reporting-Bugs-and-Security-et).

---

## 🖌️ Niidetud ala värv näeb vale välja

- **Peaaegu midagi pole värvitud, kuigi edenemine näitab 50–60%?** See oli viga, mis parandati
  versioonis **v1.45.1** — [uuenda](Updating-et). Enne seda joonistas Toolkit niiduki aruande peenikese
  punktijäljena, mitte aladena, mida see kirjeldab, nii et täitusid ainult kitsad ribad ja
  lage muru paistis puutumata.
- **Värv paistab palju peenem kui varem?** See on tahtlik, alates versioonist **v1.45.2**. Varem joonistati
  seda umbes neli korda liiga laialt — ligikaudu 1,7 m laiune riba niiduki jaoks, mis lõikab 16 tolli — mis
  varjas vahed ära. Nüüd joonistatakse seda niiduki tegeliku lõikelaiusega, nii et vahelejäänud ribad ja kattumised
  paistavad ausalt. Täidetud niidetud ala ise pole muutunud; see tuleb otse niidukist.
- **Kõik roheline, välja arvatud mõned laigud tsooni sees?** Need laigud on õiged — niiduk
  teatab kohad, mille ta pidi vahele jätma (takistused, maapind, kuhu ta ei pääsenud), ja Toolkit näitab
  neid, selle asemel et teeselda, nagu oleks tsoon ühtlaselt niidetud.
- **Lõpetatud tsoon näitab nüüd vahesid seal, kus see varem läks ühtlaselt roheliseks?** See on tahtlik, alates
  versioonist **v1.48.2**. Tsooni lõpetamine täitis varem kogu selle kuju, mis värvis üle ka maapinna, kuhu
  niiduk tegelikult kunagi ei jõudnud. Kaart näitab nüüd ainult seda, mida niiduk teatas niitnud olevat, nii et
  lõpetatud tsoon võib paista laiguline — ja kus see nii paistab, on ka muru laiguline.
- See näitab **käimasolevat niitmisseanssi** ja **kustub automaatselt, kui uus niitmine algab** —
  olgu see käivitatud Toolkitist, ametlikust rakendusest või ajakavast.
- **🗑️ nupp** kustutab selle jäädavalt, kuni sa uuesti niidad; see kustutus jääb kehtima ka pärast taaskäivitust.
- Lüliti **Niidetud** väljalülitamine ainult **peidab** selle — salvestamine jätkub.
- Värvitakse ainult seal, kus niiduk tegelikult niidab, seega koridorid on sinised ja keelualad
  jäävad tühjaks. See on õige, mitte viga.

---

## ⏸️ Niiduk jääb pidevalt pausile (või ei jää kunagi)

**Ta jääb ühes kohas pidevalt pausile.** See koht ütleb sulle midagi tõelist — vaata selle kohta
**[Ühenduse soojuskaart ja Täpsuse soojuskaart](RTK-and-Link-Heat-Maps-et)**. Kui niiduk seal kaameraga
tõesti hästi hakkama saab, määra sellele tsoonile või koridorile **Ainult täieliku katkestuse korral** või **Ära siin kunagi
peata** (ühenduse kaitse) või anna talle lõdvem täpsuse piirmäär. Määra see *selle koha* jaoks, mitte globaalselt.

**Ta jääb pausile kohe niitmise alguses, isegi kui „Jäta laadimisjaama lähedal vahele” on määratud.** Parandatud versioonis v1.41. Kaks
eraldi viga: seadet ei rakendatud laadimisjaamas kunagi ja täpsuse kaitse väärtust ei salvestatud kunagi, nii et see
lähtestus igal taasühendumisel ja taaskäivitusel nulliks. Uuenda ja kontrolli seejärel, et väärtus on pärast taaskäivitust
ikka alles.

**Ta ei lahku laadimisjaamast.** Kui laadimisjaam asub garaažis, kuuris või tihedalt vastu maja, on nii
fikseering kui ka raadioühendus just seal kehvad. Suurenda väärtust **Jäta laadimisjaama lähedal vahele** — see on mõlemal kaitsel
olemas, kuni 100 m.

**See jäi mõni sekund pärast laadimisjaamast lahkumist pausile, ekraanil „Ainult GPS“, ja ametlik rakendus ütles Fikseeritud.** Enne versiooni v2.2.2 hindas täpsusvalvur ainult niiduki positsioneerimislippu ja see lipp näitab pärast iga lahkumist 5–30 sekundit Ainult GPS-i, samal ajal kui RTK-vastuvõtja jääb sentimeetritäpsusega fikseerituks. Alates v2.2.2 tuleb otsus mõlemast näidust, seega uuenda. Kui see kordub, ava RTK-logid: rida, kus **Fiks. kval.** on 1 ja **RTK** 2, on see auk, mille eest vastuvõtja vastutas; rida, kus **Fikseering** on 0 või 1 ja **RTK** 0, on tõeline fikseeringu kadu selles kohas.

**Määrasin lõdva piirmäära ja ta jääb ikka pausile.** Versioonides enne v1.39 pani väga kehv näit
Toolkiti korraga arvestama suuremat osa kinnistust ja rakendama kõige rangemat piirmäära, mille ta kusagilt leidis, nii et
just selle koha jaoks määratud lõdvem piirmäär ei saanud kunagi jõustuda. Uuenda. Kontrolli ka, et ükski selle kohaga *kattuv*
ala pole rangema seadega — kõige rangem võidab alati.

**Ta ei jää kunagi pausile.** Veendu, et kaitse pealüliti on ⚙️ aknas sees ja et Toolkit
tõesti töötab — kaitsed töötavad ainult siis, kui see töötab.

**Juhuslikud pausid, mõlemad RTK valvurid väljas, ametlikust rakendusest ei midagi, Jätka töötab alati.** See oli takistuse reegel. Niiduk teatab „kinni – vabastab end“ iga kord, kui ta tagurdab ja pöörab, et millestki mööda pääseda, ja iga versioon enne v2.2.3 pani ta pausile hetkel, mil see olek ilmus — katkestades manöövri, mille niiduk oleks ise lõpetanud — ja kui automaatne jätkamine oli välja lülitatud, seisis ta seejärel pausil ilma veakoodita (seega ilma rakenduse teavituseta). Halva RTK-ga kohad teevad asja hullemaks: seal kaldub niiduk rohkem kõrvale ja libiseb rohkem. Alates v2.2.3 annab reegel niidukile kõigepealt **30 sekundit** end ise vabastada, nagu teeb ametlik rakendus. Uuendage ja avage seejärel sündmuste logi: iga rida **Niitmine pausil** ütleb nüüd, **kes pausile pani** — Toolkit (ja milline reegel, valvur või nupp) või „Toolkit ei käskinud“, mis tähendab, et niiduk pani end ise pausile või tegi seda teine rakendus. See rida on esimene, mida iga ootamatu pausi puhul lugeda.

## 🎮 Kaugjuhtimine lõpetas mu niitmise

Parandatud versioonis v1.41. Käsitsi juhtimisest lahkumine tühistas varem niitmise ja kaotas selle edenemise. Nüüd
paneb see niitmise hoopis **pausile**, nii et vajutad **Jätka** ja see läheb edasi.

Alates v2.2.3 toimub see paus ainult siis, kui niiduk oli tõesti kaugjuhtimise all. Home Assistanti toimingud peata, dokki ja tühista viivad niiduki kindluse mõttes samuti kaugjuhtimisrežiimist välja, ja enne v2.2.3 pani see samm pausile niiduki, mis lihtsalt niitis. Sündmuste logi ütleb kas **Kaugjuhtimisest väljutud — niitmine pausil** või **Kaugjuhtimisest väljutud — niitmist ei pandud pausile**.

## 🔒 „Update check failed — certificate verify failed”

Parandatud versioonis **v1.48.2**. Kui oled varasemal versioonil, pead ühe korra käsitsi uuendama (võta
paigaldaja [uusimast väljalaskest](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
pärast seda töötavad rakendusesisesed uuendused tavapäraselt.

Toolkit sai sisse logida, näidata sinu niidukit ja töötada laitmatult, kuid uuenduste kontrollimine või paigaldamine
ebaõnnestus sertifikaadiveaga — ja tema enda teade vihjas kasutult, et süüdi on viirusetõrje või
proksi. Tavaliselt polnud kumbki. Toolkiti eri osad kontrollisid internetisertifikaate
eri loendite vastu ja uuendustega tegelev osa kasutas loendit, mis on mõnel paigaldusel tühi.
Iga ühendus kasutab nüüd sama kontrollitud loendit, **mis lisatakse sellele, mida sinu arvuti juba
usaldab**, nii et miski, mis varem töötas, ei lakka töötamast.

Kui sinu töökoht või viirusetõrje tõesti kontrollib turvalisi ühendusi, pole selle sertifikaat
üheski standardloendis. Salvesta see sertifikaat faili ja määra **`LYMOW_CA_BUNDLE`** selle teele:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` ja taaskäivita seejärel
  Lymow teenus.
- **Linux/macOS:** lisa `LYMOW_CA_BUNDLE=/path/to/root.pem` teenuse keskkonda ja taaskäivita see.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem`, kusjuures fail on sinu haagitud `./data` kaustas.

Kui faili ei saa lugeda, ütleb Toolkit seda, selle asemel et seda vaikselt eirata.

---

## ⚙️ Seade ei jää püsima

- **Kaardi seaded nõuavad ootel niidukit.** Niitmisnurk, radade vahe, niitmise järjekord, servaringid ja
  muu selline kirjutatakse kaardile ning niiduk ei tohi samal ajal niita.
- **Kontrolli tsoonipõhist reeglit.** Midagi pole valitud = **globaalne**. Tsoonid valitud = ainult väärtused,
  mis globaalsest erinevad, saavad **nende tsoonide** kohandatud seadeteks. Kui seade näib
  „tagasi minevat”, vaatad võib-olla teist ulatust kui see, mille salvestasid, või valis globaalne salvestus
  **Kirjuta tsoonid üle**. Vaata **[Lõikeseaded](Cutting-Settings-Explained-et)**.
- **Tsoonipõhised seaded salvestatakse niidukisse**, seega need püsivad olenemata sellest, kas Toolkit
  töötab või mitte. **Kaardi seadistuse skann** (Seaded → Täpsem) loetleb iga tsooni kohta, mida see ise
  salvestab ja millega see niitma hakkab.
- Iga kaardikirjutus **loetakse tagasi ja kinnitatakse**. Kui see ei rakendunud, ütleb Toolkit seda,
  selle asemel et edu väita.

---

## 🪟 Windows Defender märgistas paigaldaja

Allkirjastamata **`.exe`** võib põhjustada valepositiivse tulemuse (sageli `Trojan:Script/Wacatac.H!ml`). See on
teadaolev masinõppe iseärasus, mis mõjutab allkirjastamata paigaldajaid kogu tööstusharus. **Kasuta `.msi`-faili**
— just seepärast on see vaikevalik. Vaata **[Paigaldamine Windowsile](Install-Windows-et)**.

---

## Versioon näitab 0.0.0

Midagi läks paigaldamisel või konteineri ehitamisel valesti. Paigalda uuesti
[uusimast väljalaskest](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) ja kui
probleem püsib, [teata sellest](Reporting-Bugs-and-Security-et).

---

## Ikka hädas?

1. Võta oma **versioon** (päisest) ja **📋 Kopeeri** **Sündmuste logi** vahekaardilt
   **[Täpsemad andmed](Advanced-Data-Tab-et)**.
2. Küsi [Facebooki grupis](https://www.facebook.com/share/g/1Jc7YfPStf/) või ava
   [teema](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Ära kleebi** oma konto sisselogimisandmeid ega toorest kaardi-/GPS-andmeid kuhugi avalikku kohta.
