🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Kaugjuurdepääs ja sinu telefon

Kaks eri asja, mida sageli segamini aetakse:

1. **Oma Wi-Fi-s** — jõuad Toolkitini aadressil `http://<computer-IP>:8787`. Töötab kohe,
   midagi ei lahku sinu võrgust.
2. **Kodust eemal** — tasuta turvaline link, mis töötab kõikjalt, **ilma konto loomiseta,
   ruuteri seadistamiseta ja pordisuunamiseta**.

## Oma kodusel Wi-Fi-l

Leia Toolkitit käitava arvuti aadress:

| OS | Kuidas |
|---|---|
| Windows | `ipconfig` PowerShellis → **IPv4 Address** |
| macOS |  → System Settings → Wi-Fi → Details |
| Linux | `hostname -I` või `ip addr` |
| Home Assistant | sinu Home Assistanti masina IP |

Seejärel telefonis (sama Wi-Fi): `http://<that-IP>:8787`.

Kui ühendus ei õnnestu, on peaaegu alati süüdi hosti **tulemüür** — vaata
**[Tõrkeotsing](Troubleshooting-et)**.

## Kodust eemal — püsiv link

Jaotises **[Seaded](Settings-Tab-et)** → telefon ja kaugjuurdepääs annab Toolkit sulle lingi, mis
töötab kõikjalt üle interneti.

- **Püsiv.** Aadress **jääb samaks** pärast niiduki või Toolkiti taaskäivitust. (Vanemates
  versioonides muutus aadress igal taaskäivitusel, mistõttu salvestatud QR-koodid lakkasid
  töötamast. See on parandatud.)
- **Kontrollitud enne kuvamist.** Toolkit kontrollib, et link tegelikult ühendub, enne kui
  näitab QR-koodi — nii et sa ei skanni kunagi surnud linki.
- **Ei kontot, ei ruuteri muudatusi.** Sinu arvuti helistab *välja*; midagi ei suunata pordina.
- **Endiselt sinu juhtpaneeli parooli taga.** Link ei eemalda autentimist.

## Kodust eemal juurdepääsu väljalülitamine

Mõni eelistab, et Toolkit oleks kättesaadav **ainult** omaenda võrgust — näiteks kui kasutad koju
jõudmiseks juba VPN-i. Selle jaoks on lüliti, otse juhtpaneeli ülaservas oleva ribas asuva **QR**
nupu kõrval, nimega **Juurdepääs eemalt**. Vaikimisi on see **sees**.

**Mida „väljas“ tegelikult teeb.** See ei peida lihtsalt linki — see **paneb kodust eemal tunneli
kinni**. Aadress `mower-xxxx.lymowtk.cc` lakkab töötamast kõigile, sealhulgas sulle, ja midagi sinu
omast pole internetist kättesaadav. Telefoni QR annab siis sinu koduaadressi
(`http://your-ip:8787`) ja ei midagi muud.

**VPN töötab ikka.** Lüliti väljas olles pääsed Toolkitini ikka VPN-i kaudu, sest VPN paneb sinu
telefoni sinu koduvõrku — koduaadress lihtsalt töötab, ilma lisaseadistuseta.

**Sa ei saa seda välja lülitada, kui oled eemal.** Kui vaatad juhtpaneeli *läbi* eemallingi, on
lüliti hallitatud, nii et sa ei saa kogemata omaenda ühendust katkestada. Tee seda kodus või
oma VPN-i kaudu.

**Tagasi sisselülitamine töötab kõikjalt** — eemallink tuleb mõne sekundi jooksul iseenesest tagasi.

**Mida lüliti kõrval olev märk tähendab.** ✅ eemal-link töötab. ⌛ **Käivitub** — ühendust luuakse. Punane ❌ tuleb lühikese põhjusega: **Relee lükkas võtme tagasi — registreeritakse uuesti** paraneb ise umbes 30 sekundiga. **Aadressi kasutab selle konto teine Toolkit** tähendab, et samasse Lymow kontosse sisse logitud teine Toolkit — näiteks Home Assistanti lisandmoodul ja PC — hoiab sinu aadressi juba enda käes; korraga saab seda hoida vaid üks, ja see siin kontrollib iga 30 sekundi järel uuesti ning võtab üle, kui teine kaob. **Aadress võetakse selle Toolkiti vanalt koopialt tagasi** tähendab, et eelmise versiooni poolt sellesse arvutisse maha jäetud tunnel hoidis aadressi endiselt kinni ja uus versioon võtab selle tagasi, mis võtab mõne sekundi. **Relee keeldus sellest aadressist — registreeritakse uuesti** tähendab, et aadressi taga pole kedagi ja relee ei tunne veel selle Toolkiti võtit selle jaoks; see registreerib end ise uuesti. **Relee pole kättesaadav** tähendab, et see arvuti ei saa praegu releeserveriga ühendust. **Teenus ei tööta** tähendab, et eemal-juurdepääs on väljas või selle abiprogramm ei tööta selles arvutis.

**See jäetakse meelde.** Seade püsib üle taaskäivituste, alglaadimiste ja uuenduste. Kui lülitad selle
välja, jääb see väljas, kuni lülitad tagasi sisse.

## Lisa see telefoni avakuvale

1. Ava Toolkit oma telefonis — skanni Seadetes olev **QR-kood** või sisesta aadress.
2. Kasuta brauseri funktsiooni **Lisa avakuvale**:
   - **iPhone/iPad (Safari):** jagamisnupp → *Add to Home Screen*
   - **Android (Chrome):** ⋮ menüü → *Add to Home screen* / *Install app*
3. Nüüd käitub see nagu rakenduse ikoon — täisekraan, ilma brauseri raamistuseta.

Skanni QR üks kord ja salvesta see. See töötab edasi.

## 🔒 Turvalisus — palun loe see osa läbi

Kodust eemal link teeb sinu juhtpaneeli kättesaadavaks **internetist**. Seda kaitseb ikka sinu
juhtpaneeli parool, kuid see parool on nüüd ainus asi interneti ja teradega masina vahel.

- **Kasuta tugevat, unikaalset juhtpaneeli parooli.** Mitte sellist, mida kasutad mujal.
- **Ainult LAN või VPN on turvalisem.** Kui sul pole kodust eemal juurdepääsu tegelikult vaja, ära
  eemallinki sisse lülita. Kui oled VPN-iga oma koduvõrku sisenemisega rahul, on see kõige
  turvalisem valik.
- **Lülita see välja, kui seda vaja pole.** Kasuta QR-nupu kõrval olevat **Juurdepääs eemalt** lülitit
  (vaata [ülal](#turning-away-from-home-access-off)) — väljas paneb tunneli täielikult kinni ja VPN
  saab su ikka sisse.
- **Valed paroolid on sageduspiiratud.** Viis ebaõnnestunud sisselogimist lukustab selle seadme 15
  minutiks välja. See on seadmepõhine, nii et keegi sinu eemallinki ära arvata püüdev ei saa *sind*
  välja lukustada.
- **Igaüks, kellel on link ja sinu parool, saab sinu niidukit juhtida.** Suhtu sellesse vastavalt.

Ei ole jagatud kontot ega kolmanda osapoole teenust, mis sinu Lymow sisselogimisandmeid hoiaks —
link lihtsalt tunneldab *sinu* Toolkitini —, kuid oht on päris, seega tee parool arvestatavaks.

### Väljalülitamine

Lülita eemallink välja jaotises **[Seaded](Settings-Tab-et)**. Linuxis ja macOS-is saad abiprogrammi
paigaldamise ka paigaldamise ajal täielikult vahele jätta:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

LAN-juurdepääs jääb kummalgi juhul puutumata.

## Kas mul on seda ajakava jaoks vaja?

**Ei.** Ajakavad käivituvad Toolkitit käitavast arvutist, olenemata sellest, kas näed juhtpaneeli
või mitte. Kaugjuurdepääs on puhtalt selleks, et *sina* saaksid seda mujalt vaadata ja nuppe
vajutada.

## Tõrkeotsing

**QR-kood või link ei ilmu.**
See tuleb esile, kui oled oma Lymow kontosse sisse logitud, ja alles pärast seda, kui Toolkit on
lingi ühenduvust kontrollinud. Anna sellele käivitumise järel hetk aega.

Kui telefoniekraan näitab järjekindlalt ainult sinu **kodu-WiFi aadressi** (`http://192.168.x.x:8787`),
loe, mida see allpool ütleb — alates versioonist **v1.46.3** ütleb see sulle, kas eemaljuurdepääsu
abiprogramm veel laeb või miks eemaljuurdepääs käivituda ei saa.

See abiprogramm on Windowsi, Dockeri ja Home Assistanti puhul kaasas ning **Linuxi ja macOS-i**
puhul allalaaditav. Kui see allalaadimine paigaldamise ajal ei lõppenud, ei saanud eemaljuurdepääs
kunagi käivituda — versioonides enne v1.46.3 ilma igasuguse teateta. **Uuenda versioonile v1.46.3 või
uuemale**: Toolkit paigaldab abiprogrammi ise käivitumisel ja iga kord, kui lülitad eemaljuurdepääsu
tagasi sisse. Käsitsi pole midagi paigaldada.

Otse kontrollimiseks, Toolkiti masinas:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` tähendab, et abiprogramm on korras ja probleem on mujal; `missing`, `broken` või `failed` on
abiprogramm ise. Paigaldaja kirjutab ka selle, mida ta tegi, faili `vendor/cloudflared/install.log`
sinu Toolkiti kaustas.

**See töötas, nüüd ei tööta.**
Kontrolli, et Toolkit ikka töötab ja masinal on internet. Kui sinu internetiühendus katkes, taastub
link iseenesest, kui see tagasi tuleb.

**Ma pigem ei kasutaks seda üldse.**
Vaata ülal „Väljalülitamine“ — LAN-juurdepääs töötab endiselt hästi.

Rohkem jaotises **[Tõrkeotsing](Troubleshooting-et)**.
