🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Esimene käivitus ja sisselogimine

On **kaks eraldi sisselogimist** ja nende segiajamine on esimese käivituse kõige levinum segadus:

1. **Töölaua parool** — selle mõtled sa esimesel käivitusel ise välja. See kaitseb Toolkiti enda
   veebilehte, sest see leht on sinu võrgust kättesaadav.
2. **Sinu Lymow konto** — sama e-post ja parool (või Google'i või Apple'i konto), mida kasutad
   ametlikus Lymow rakenduses. See on see, mis lubab Toolkitil sinu niidukit näha ja juhtida.

## 1. samm — ava töölaud

| Kuhu sa selle paigaldasid | Aadress |
|---|---|
| Windows | `http://localhost:8787` (või töölaua otsetee) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` või link, mille `install.sh` välja trükkis |
| Docker | `http://localhost:8787` |
| Home Assistant | **Ava veebiliides** lisandmooduli lehel |

Telefonist või teisest arvutist kasuta aadressi `http://<that-computer's-IP>:8787` (selle arvuti IP-aadress).

## 2. samm — määra töölaua parool

Esimesel käivitusel palutakse sul parool luua. Vali **tugev** parool — see on ainus
asi, mis seisab sinu niiduki ja kõigi teiste vahel, kes selle aadressini ulatuvad, ja see kaitseb
ka kodust eemal kasutatavat linki, kui sa selle hiljem sisse lülitad.

Pärast seda jääd sa selles brauseris sisselogituks; sa ei pea seda pidevalt sisestama.

**Kuidas seda hoitakse.** Sinu parooli ei salvestata kunagi tekstina. See lastakse läbi 600 000 ringi
PBKDF2-HMAC-SHA256 juhusliku soolaga ja alles hoitakse ainult tulemus — sinu enda masinas, failis,
mida paigaldaja kunagi kaasa ei saada. Vanemalt versioonilt uuendades töötab sinu senine parool edasi; see
turvatakse automaatselt uuesti järgmisel sisselogimisel.

**Vale parooli lukustus.** Viis ebaõnnestunud katset lukustab selle seadme 15 minutiks ja sisselogimiskuva
loendab, mitu katset sul alles on. See on tahtlikult **seadmepõhine**: kui keegi hakkab sinu kodust eemal
kasutatavat linki ära arvama, lukustatakse tema välja, samal ajal kui sina saad kodust tavapäraselt
sisse logida. Lukustus elab üle Toolkiti taaskäivituse, nii et seda ei saa välja- ja sisselülitamisega tühistada.

**Unustasid ära?** Kasuta sisselogimiskuval linki *Unustasid parooli?* — vaata [Tõrkeotsing](Troubleshooting-et).
See kustutab töölaua parooli ja logib Toolkiti sinu Lymow kontost välja, nii et võõras ei pääse
sinu niidukini pelgalt uue parooliga.

## 3. samm — logi sisse oma Lymow kontoga

Vali oma **piirkond** ja logi sisse. Piirkond peab olema sama, milles sinu Lymow konto
loodi:

- **USA**
- **Euroopa**
- **Sydney**
- **Hongkong**

> **Niidukit ei kuvata?** Üheksal juhul kümnest on tegu vale piirkonnaga. Kasuta päises nuppu **Logi välja**
> ja logi teise piirkonnaga uuesti sisse.

### E-post ja parool

Töötab kõikjal ilma lisasammudeta. Lihtsaim valik, eriti ilma ekraanita serveris.

### Logi sisse Google'iga

Toetatud Windowsis, macOS-is, Linuxis, Dockeris ja Home Assistanti lisandmoodulis. Kuidas see lõpule
viiakse, sõltub sellest, kus sa istud:

- **Arvuti juures, kus Toolkit töötab** — avaneb sisselogimisaken, sa valid oma Google'i
  konto ja ülejäänu lõpeb iseenesest. Aken võib **ise sulguda** hetkel, mil Google
  juhtimise tagasi annab; see on normaalne. Mine tagasi Toolkiti vahekaardile ja oledki sisse logitud.
- **Vaadates telefonist või teisest arvutist** — sisselogimisbrauser töötab **Toolkiti
  arvutis** ja voogedastatakse töölauale. Kaks asja, mida oodata:
  - Sinu telefoni **paroolihaldur ei täida välju automaatselt**, sest brauser ei ole sinu
    telefonis. Hoia oma Google'i parool valmis, et see üks kord sisestada.
  - Kõik muu lõpeb iseenesest — midagi pole vaja kopeerida ega kleepida.

### Logi sisse Apple'iga *(v2.5)*

Lymow rakenduse kontodele, mis on Apple'i kontod. See töötab kõikjal, kus töötab Google'iga sisselogimine — Windowsis,
macOS-is, Linuxis, Dockeris ja Home Assistanti lisandmoodulis — ja viiakse lõpule samamoodi:

- **Arvuti juures, kus Toolkit töötab** — Apple'i sisselogimisleht avaneb sinu enda brauseris. Sisesta
  oma Apple'i konto e-post ja parool, seejärel 6-kohaline kood, mille Apple näitab sinu iPhone'is, iPadis või
  Macis. Ka Apple'i enda valik **Logi sisse iPhone'iga** on siin saadaval.
- **Vaadates telefonist või teisest arvutist** — sisselogimisleht töötab **Toolkiti
  arvutis** ja voogedastatakse töölauale. Logi sisse oma Apple'i konto e-posti ja parooliga
  ning 6-kohalise koodiga; **valikut Logi sisse iPhone'iga seal ei pakuta**, sest see valik eeldab, et
  brauser on seade sinu iPhone'i kõrval, ja see ei ole. Ka sinu telefoni paroolihaldur
  välju automaatselt ei täida — hoia parool valmis, et see üks kord sisestada.

### Jää sisselogituks *(v1.49)*

Sinu Lymow sisselogimisel on Lymow enda pilve määratud eluiga — umbes kuu — ja miski
Toolkitis ei saa seda pikendada. Kui see läbi saab, ütleb Toolkit **„Your token has expired, please
re-login.“** ja näitab uuesti seda kuva, sinu e-post ja piirkond juba täidetud. Sinu niiduk,
selle kaart, sinu tsoonid ja iga seade jäävad puutumata ning salvestatud kodust eemal kasutatav link töötab
edasi, nii et saad sisse logida kust tahes.

Et seda üldse ei juhtuks, märgi enne sisselogimist **Jää sisselogituks**. Toolkit logib end sealtpeale
ise uuesti sisse. Selleks salvestab ta sinu Lymow parooli sellesse arvutisse, seega küsib ta enne
sinu kinnitust ja ütleb, mis seda seal kaitseb:

- **Windows ja macOS** annavad selle operatsioonisüsteemi enda kaitse alla.
- **Kõik muu, sealhulgas iga Raspberry Pi**, seob selle selle masina riistvaraga — kopeeritud
  SD-kaart, kopeeritud kaust või varukoopia ei ava teises masinas midagi.

Vaikimisi on see väljas. Salvestatud parooli eemaldamiseks eemalda märge järgmisel sisselogimisel või kasuta
nuppu **Logi välja**. **Google'i ja Apple'i kontod ei saa seda kasutada** — parooli, mida salvestada, ei ole, nii et Google ja
Apple küsivad uuesti umbes kord kuus.

Kõike, mida keegi täieliku juurdepääsuga sellele arvutile lugeda saab, saab ta lugeda ka selle töötamise ajal; see
kehtib iga rakenduse kohta, mis end ise sisse logib, sealhulgas ametliku Lymow rakenduse kohta. See kaitse takistab sinu
failide koopia kasutamist kusagil mujal.

Platvormipõhised üksikasjad on igas paigaldusjuhendis: **[Windows](Install-Windows-et)** ·
**[macOS](Install-macOS-et)** · **[Linux](Install-Linux-et)** · **[Docker](Install-Docker-et)** ·
**[Home Assistant](Install-Home-Assistant-et)**.

## 4. samm — vali oma niiduk

Kui sinu kontol on ainult **üks** niiduk, ühendub Toolkit sellega automaatselt. Kui neid on rohkem,
vali see päises — ja järgmisel korral avaneb **niiduk, mida viimati kasutasid**.

> **Mitme niiduki ohutus:** kui vahetad niidukit, näitab Toolkit teadet *„Loading this mower's
> current map…“*, kuni selle niiduki enda reaalajas kaart on kohale jõudnud. See on tahtlik — see teeb
> võimatuks saata käsku vale niiduki kaardi vastu, mis võiks panna roboti oma
> asukoha kaotama.

## 5. samm — lase tal soojeneda

**Kalender** ja **Värskuse** kaart loevad sinu *tegelikku* niitmisajalugu Lymow pilvest, lehekülg
haaval, pluss iga niitmise üksikasjad. Toolkit hakkab mõlemat soojendama kohe, kui
ühendud, nii et need on tavaliselt valmis selleks ajaks, kui sa need avad — kuid esimesel avamisel või
aeglase ühendusega oota lühikest laadimisringi. Pärast seda on need vahemälus ja Toolkiti
töös hoidmine hoiab need soojas.

## 6. samm — seadista päriskasutuseks

Mõistlik esimene ring:

1. **[Seaded](Settings-Tab-et)** → määra oma ühikud (Briti/Meetermõõdustik), seejärel **Ajavöönd** (eraldi
   jaotis) — määra see vööndile, kus **niiduk** asub. See juhib iga aega, mida Toolkit näitab, ja
   iga aega, mille järgi ta tegutseb: logid, niitmiskalender, ajakavad, öövalgusti ja automaatsed uuendused.
2. **[Seaded](Settings-Tab-et)** → lülita sisse **[kaitsed](Safety-Guards-and-Auto-Recovery-et)**,
   mida soovid. See on funktsioon, mille pärast enamik inimesi Toolkiti paigaldab.
3. **[Ülevaade](Overview-Tab-et)** → ava **Niitmise seaded** ja vaata üle oma
   **[lõikeseaded](Cutting-Settings-Explained-et)**.
4. **[Kalender](Calendar-and-Scheduling-et)** → seadista ajakava.
5. **[Kaugjuurdepääs ja sinu telefon](Remote-Access-and-Phone-et)** → skanni QR-kood ja lisa see
   oma avakuvale.

## Üks reegel, mida meeles pidada

**Toolkit töötab ainult siis, kui ta on käimas.** Ajakava, turvaline automaatpaus ja vigadest
taastumine, soojuskaardid ja ajaloo salvestamine toimuvad kõik *sinu arvutis*, mitte niidukis.
Brauseri vahekaart **ei pea** olema avatud — kuid programm peab töötama. Windowsis
ja Linuxis seadistavad paigaldajad selle alati töötava taustateenusena; macOS-is
jätad `./lymow` käima; Dockeri ja Home Assistanti puhul hoolitseb selle eest konteiner.

## Jäid kinni?

**[Tõrkeotsing](Troubleshooting-et)** katab juhtumid: leht ei avane, vale piirkond, niidukit pole
nimekirjas ja teade „another app is using this account“.


## Kaheastmeline autentimine esimesel käivitusel

Kuval **Loo rakenduse parool** on lüliti **Luba kaheastmeline autentimine** (v1.51.0). Lülita see sisse ja sinu autentimisrakenduse QR-seadistus käivitub kohe pärast parooli määramist — täielik juhend koos taastekoodidega on lehel **[Kaheastmeline autentimine](Two-Factor-Authentication-et)**.
