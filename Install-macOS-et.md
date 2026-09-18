🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Paigaldamine macOS-ile

Töötab nii **Apple Siliconi** (M-seeria / A-seeria) kui ka **Inteli** Macidel.

## 1. Laadi alla ja paki lahti

Laadi **[uusimast väljalaskest](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
alla **`lymow-mac-vX.Y.Z.tar.gz`** ja paki see lahti (topeltklõpsuga või käsuga `tar xzf`). Saad
kausta `lymow-mac`.

## 2. Paigalda

Ava **Terminal**, mine käsuga `cd` sellesse kausta ja käivita:

```bash
sudo bash install.sh
```

### Miks see vajab `sudo`-t

Keegi ei peaks administraatori õigusi ilma põhjuseta välja jagama, seega siin on täpne põhjus.

macOS-il on privaatsusfunktsioon **Local Network access** (kohaliku võrgu juurdepääs), mis takistab rakendustel
sinu enda võrgus teiste seadmetega suhtlemast, kuni sa seda ei luba. Sinu niiduki otsekaamera on täpselt
selline asi: otseühendus sellest Macist niidukiga sinu WiFi-võrgus.

macOS *küsib* seda luba ainult teatud tüüpi ühenduste puhul ja kaamera ei kuulu nende hulka.
Tavalise taustarakendusena paigaldatuna keelab süsteem Toolkiti ühenduse niidukiga juba enne, kui
see Macist lahkub — teatega **"No route to host"** — ja System Settingsis pole midagi, mida sisse
lülitada. Kaamera ei hakka siis kunagi tööle, kuigi võrk töötab laitmatult.

`sudo`-ga paigaldatud taustateenustele see piirang ei kehti. See ongi kogu põhjus.

`sudo`-t kasutatakse **ainult** taustateenuse (kaustas `/Library/LaunchDaemons`) ja
töölauarakenduse paigaldamiseks. Midagi ei saadeta kuhugi, ühtki muud tarkvara süsteemi ei paigaldata ja
`sudo bash uninstall.sh` eemaldab selle kõik.

### See võib ennast ümber kolida ja see on tahtlik

Kui pakkisid selle lahti kausta **Downloads**, **Desktop** või **Documents**, kopeerib paigaldaja end
kausta `/usr/local/lymow-toolkit` ja jätkab sealt. macOS ei luba taustateenustel neid kaustu
lugeda — isegi root-õigustes — nii et sinna paigaldatud Toolkit ei saaks kunagi käivituda. Ta ütleb
sulle, kui ta kolib. Pärast seda asub päris paigaldus seal ja lahtipakitud koopia võib
kustutada.

Paigaldaja laadib alla ka väikese kaameraabilise **go2rtc** (vajalik WiFi otsekaamera jaoks) ja toetatud
**Pythoni**, kui sinu Macil seda pole. Midagi muud süsteemi ei paigaldata.

## 3. Ava see

Toolkit **juba töötab** — see käivitub koos arvutiga ja taaskäivitab end ise, kui peaks seiskuma, täpselt
nagu Windowsi ja Linuxi versioonid.

Tee töölaual topeltklõps ikoonil **Lymow Toolkit**. See avab **http://127.0.0.1:8787** ja käivitab
enne teenuse, kui see on seiskunud. Seejärel järgi juhendit
**[Esmakäivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

Samas WiFi-võrgus olevast **iPhone'ist/iPadist** kasuta linki `http://<your-Mac's-IP>:8787`, mille
`install.sh` välja trükkis, ja seejärel rakenduse QR-koodi → **Lisa avakuvale**, et hoida seda
rakenduse nupuna. (IP leiad:  → System Settings → Wi-Fi → Details.) Kui macOS küsib, kas lubada
sissetulevad ühendused, klõpsa **Allow**.

## Seiskamine

Kasuta Toolkitis nuppu **Lülita välja**, mis asub nupu Logi välja kõrval. See küsib enne kinnitust, sest kui
Toolkit on väljas, ei jälgi niidukit miski — ei ole teavitusi, automaatset jätkamist ega turvalist automaatpausi.

Käivita see uuesti töölaual olevast rakendusest **Lymow Toolkit**. Ka Maci taaskäivitamine käivitab selle
uuesti; väljalülitamine ei keela seda.

## Google'i või Apple'iga sisselogimine

E-posti ja parooliga sisselogimine lihtsalt töötab. **"Logi sisse Google'iga"** ja **"Logi sisse Apple'iga"** vajavad brauserit, mis
püüab kinni sisselogimise vastuse, ja `install.sh` seadistab selle sinu eest:

- See ehitab väikese abirakenduse — **"Lymow Sign-In.app"**, mis luuakse paigalduse ajal otse sinu
  Macis — mis püüab vastuse kinni. Esimesel korral küsib brauser luba avada
  **"Lymow Sign-In"**: luba see ja märgi **Always allow**, et ta enam kunagi ei küsiks.
  `install.sh` trükib `[2b] macOS — Google/Apple sign-in handler registered`.
- Töölaua avamine **telefonist või teisest arvutist** töötab samuti: Toolkit
  märkab, et sa ei ole Macis endas, ja näitab sisselogimisbrauserit hoopis otse
  töölaua sees.

Täpsemalt: **[Esmakäivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

## Valikuline: klõpsatav rakenduse ikoon

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Ava `.dmg` ja lohista rakendus kausta Applications.

## Töös hoidmine

Alates versioonist **v1.44.0** töötab macOS-il taustateenus, samamoodi nagu Windowsis ja Linuxis. See käivitub
koos arvutiga, taaskäivitab end seiskumisel ise ega vaja avatud Terminali akent. See on oluline,
sest **ajastatud niitmised ja kaitsed töötavad ainult siis, kui Toolkit töötab**.

Enne versiooni v1.44.0 töötas see ainult seni, kuni Terminali aken oli lahti, ega tulnud pärast
taaskäivitust kunagi tagasi, nii et jälgimine katkes hoiatuseta. Kui kasutad vanemat versiooni, parandab
uuendamine selle.

Jälgimiseks peab Mac siiski ärkvel püsima. Kui sinu oma läheb unerežiimi, kaalu selle käitamist hoopis
alati sisselülitatud masinal: Raspberry Pi, NAS või Home Assistant. Vaata
**[Paigaldamine Dockeriga](Install-Docker-et)** ja
**[HA rakenduse (lisandmooduli) paigaldamine](Install-Home-Assistant-et)**.

Pane tähele, et Toolkit ei pea enam olema niidukiga samas võrgus — kõik peale tasuta WiFi
kaamera tee käib läbi pilve. Vaata **[Kaugjuhtimise vahekaart](Remote-Tab-et)**, mida see kaamera
andmekasutuse jaoks tähendab.

## Nõuded

Ainult macOS ja internetiühendus. Toolkit vajab **Python 3.10 või uuemat** ja kaameraabilist **go2rtc**;
`install.sh` leiab need üles, kui need sul olemas on, ja laadib alla, kui ei ole — midagi ei paigaldata
süsteemi ja sul ei paluta kunagi ise midagi hankima minna.

(Apple tarnib Python 3.9, mis on liiga vana. Paigaldaja märkab seda ja laadib toetatud versiooni
omaenda kausta, süsteemi puutumata.)

Kodust eemal kasutatav link vajab väikest abiprogrammi, mis laaditakse alla samamoodi — taustal,
ja tehtu kirjutatakse faili `vendor/cloudflared/install.log`. Kui see allalaadimine ei lõpe, paigaldab
Toolkit selle järgmisel käivitumisel ise (v1.46.3 ja uuemad), nii et eemalt juurdepääsu pärast ei pea
kunagi uuesti paigaldama. Vaata **[Kaugjuurdepääs ja telefon](Remote-Access-and-Phone-et)**.

Eelistad konteinerit? Kasuta hoopis **[Dockeri](Install-Docker-et)** allalaadimist.

## Uuendamine

Alates v1.44.0 ütleb Toolkit sulle, kui uus versioon on väljas, ja oskab selle sinu eest paigaldada —
**Seaded → Uuendused** või ⚠️ päises. Käsitsi uuendamiseks laadi alla uuem
`lymow-mac` väljalase ja käivita uuesti `sudo bash install.sh`; see kasutab sinu sisselogimist ja varukoopiaid edasi.
Vaata **[Uuendamine](Updating-et)**.

## Eemaldamine

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Käivita see päris paigalduskaustast — `/usr/local/lymow-toolkit`, kui paigaldaja end sinna
kolis. See eemaldab lisaks failidele ka taustateenuse ja töölauarakenduse.

Vaata **[Eemaldamine](Uninstalling-et)**.
