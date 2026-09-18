🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Home Assistanti rakenduse (lisandmooduli) paigaldamine

Täielik Toolkiti töölaud, mis töötab Home Assistanti rakendusena. See on talle suurepärane kodu:
Home Assistant on alati sees, nii et ajakava, kaitsed ja ajaloo salvestamine
töötavad ööpäev läbi.

> **Sul on vaja Home Assistant OS-i või Supervised-versiooni.** Rakendusi (lisandmooduleid) ei ole **HA Containeris**
> ega **HA Core'is** — nende puhul kasuta hoopis **[Dockeri](Install-Docker-et)** paketti. See on sama
> rakendus.

> ### 📛 „Lisandmoodulid“ (Add-ons) kannavad nüüd nime „Rakendused“ (Apps)
> Home Assistant **2026.2** (veebruar 2026) nimetas **lisandmoodulid** kogu liideses ümber **rakendusteks**.
> Nende tööpõhimõttes ei muutunud midagi — ainult sildid. See leht kasutab uusi
> nimesid, vanad on sulgudes. Kui sinu Home Assistant on vanem kui 2026.2, otsi
> **lisandmooduleid** ja **lisandmoodulite poodi** kõikjal, kus allpool on juttu **rakendustest** ja **rakenduste poest**.


> **🧪 v2 Beeta:** lisa lisandmoodulite poes beetahoidla `https://github.com/AppGuy77/lymow-toolkit-v2-beta` ja
> paigalda **Lymow Toolkit v2 Beta**. Home Assistant käsitleb seda teise lisandmoodulina oma andmetega: logi selles uuesti sisse
> ja **peata v1 lisandmoodul beeta töötamise ajaks** (mõlemad kasutavad hostivõrku pordil 8787). Tagasi minemiseks
> peata beeta lisandmoodul ja käivita v1 oma — selle andmeid ei ole puudutatud.

## 1. Lisa hoidla

1. Mine Home Assistantis **Seaded → Rakendused** ja vali **Paigalda rakendus**.
   *(Enne 2026.2: **Seaded → Lisandmoodulid → Lisandmoodulite pood**.)*
2. Ava **⋮** menüü (üleval paremal) → **Hoidlad**.
3. Kleebi see URL ja klõpsa **Lisa**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Otsetee:** [**ava rakenduste pood oma Home Assistantis**](https://my.home-assistant.io/redirect/supervisor_store/)
— see link leiab sinu eksemplari aadressi ise üles, nii et aadressi pole vaja sisestada. See
töötab ka siis, kui Home Assistant asju ümber paigutab — täpselt nii juhtus
versioonis 2026.2. Seejärel jätka ülaltoodud 2. sammust.

## 2. Paigalda

Leia poe nimekirjast **Lymow Toolkit** — kui seda kohe ei kuvata, värskenda lehte —
ja klõpsa **Paigalda**.

Rakendus **laaditakse sinu masina jaoks valmis kujul alla** (alates v2.1.7 seda seadmes enam ei ehitata), nii et
esimene paigaldus võtab hea ühendusega minuti-paar. Home Assistant eemaldab igal uuendusel eelmise versiooni
tõmmise. Toetatud arhitektuurid: `amd64`, `aarch64`, `armv7`.

## 3. Käivita ja ava

Klõpsa **Käivita**, seejärel **Ava veebiliides** ja logi sisse oma Lymow kontoga.

**„Logi sisse Google'iga“** ja **„Logi sisse Apple'iga“** töötavad siin ilma lisaseadistuseta — need avavad otse töölaual
samas masinas töötava brauseri (rakendus sisaldab selleks Chromiumi), sa logid seal Google'i või Apple'i sisse
ja ülejäänu lõpeb iseenesest. Ei mingit kopeerimist ega kleepimist. Apple'i puhul kasuta oma Apple'i konto e-posti ja
parooli ning 6-kohalist koodi. Edasi vaata **[Esimene käivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

> **Nõrga jõudlusega Home Assistanti süsteemis** (vanem Raspberry Pi, väike virtuaalmasin) võib Google'i või Apple'i sisselogimine
> olla **aeglane või vaevaline** — see käivitab masinas päris brauseri ning vähene mälu või aeglane ketas
> võivad selle kohmakaks muuta. Arvuti, Mac või kiirem masin saab sellega kergesti hakkama. Kui Google'i sisselogimine
> väikeses masinas ei avane, **logi hoopis sisse e-posti ja parooliga** — see ei vaja seda
> brauserit üldse.

> **Esmakordne seadistus pärast uuendamist versioonile v1.50.0** (väljalase, mis lisas külgriba paneeli): kui
> paneel või sinu niiduki olemid näivad kohe pärast uuendust valed, ava Toolkiti **Home
> Assistanti** seadistus, vali **Kustuta andmed** ja seejärel uuesti **Seadista Home Assistant** — ning **korda seda
> vajadusel paar korda**, kuni kõik tuleb puhtalt üles. See on ühekordne paikaloksumine pärast ingressi
> muudatust, mitte sinu niiduki rike.

## Kasulik teada

- **Kaks sissepääsu, mõlemad töötavad.** Alates **v1.50.0** ilmub Toolkit Home Assistanti külgribale
  (ingress): klõpsa sellel ja see avaneb HA sees, kasutades sinu Home Assistanti sisselogimist — ei porti, ei teist
  parooli, ja see töötab ka Nabu Casa kaugjuurdepääsu kaudu. Allolev otseaadress töötab edasi
täpselt nagu varem ja sul läheb seda ikka vaja ühe asja jaoks: telefoni QR-link (telefon, mis seda
  skannib, ei ole Home Assistanti sees). Vana eraldi kaameraolem on alates v1.50.2 kasutuselt kõrvaldatud — otsekaamera
  elab Toolkiti paneelis ja uuendus eemaldab vana olemi sinu eest.

- **Port 8787.** Rakendus töötab Home Assistanti hosti enda võrgus, nii et kõik sinu
  kohtvõrgus pääseb otse aadressile `http://<home-assistant-ip>:8787` — just see paneb telefonist ligipääsu
  kohe tööle. Porti saad muuta rakenduse vahekaardil **Seadistus**. WiFi-kaamera pilt
  Windowsi arvutile, mis sirvib tavalisel `http://` lehel, liigub samas võrgus üle
  pordi **8788** (UDP + TCP); Home Assistant OS-is pole midagi avada vaja.
- **Jäta see käima.** *Käivita alglaadimisel* on vaikimisi sees. Ajastatud niitmised ja rikete
  automaatne taastumine töötavad rakendusest, nii et kui see on peatatud, siis neid ei toimu.
- **Sinu andmed säilivad.** Sisselogimine, seaded ja kaardi varukoopiad elavad rakenduse püsivas
  andmekaustas ning elavad üle iga uuenduse ja taasehituse.
- **Soovid ka olemeid?** See rakendus on Toolkiti töölaud. Toolkit saab sinu niiduki *ka*
  Home Assistanti seadmena avaldada, umbes 70 olemi ja nupuga, ning ehitada
  sulle selle jaoks töölaua — vaata **[Sinu niiduk Home Assistantis](Home-Assistant-Entities-et)**. See
  töötab nii siis, kui Toolkit jookseb selle rakendusena, kui ka mis tahes muus masinas.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** on teine tee
  olemiteni; kõik need toimivad kõrvuti, ühe allpool toodud hoiatusega.

> ### ⚠️ Üks ühendus Lymow konto kohta
> Lymow pilv lubab **ühe ühenduse konto kohta**. Kui ametlik telefonirakendus, teine
> Toolkiti paigaldus (näiteks NAS *ja* see rakendus) või mõni muu integratsioon on samal
> ajal sisse logitud, viskavad need üksteist kordamööda võrgust välja. Toolkit tuvastab selle ja ütleb seda
> päises otse välja („another app is using this account“), selle asemel et ühenduse pärast
> võidelda — kuid lahendus on käitada **ühte** Toolkitit ja sulgeda ametlik rakendus, kui sa seda
> ei kasuta. Vaata **[Tõrkeotsing](Troubleshooting-et)**.

## Automaatsed uuendused

Kui uus versioon on väljas, näitab Home Assistant lisandmooduli lehel nuppu **Uuenda** ja
Toolkit näitab oma päises ⚠️.

Et uuendada ilma midagi vajutamata, lülita lisandmooduli lehel sisse **Automaatne uuendamine**. Selle kõrval olev **Watchdog**
taaskäivitab lisandmooduli, kui see peaks kunagi seiskuma — jälgitava niiduki puhul tasub see sisse lülitada.

Lisandmoodulite uuendused kuuluvad Supervisorile, kes juba oskab neid turvaliselt teha, seega Toolkit
ei püüa end siin ise uuendada.

## Uuendamine

Kui Toolkiti uus versioon välja tuleb, näitab Home Assistant rakenduse lehel nuppu
**Uuenda**. Klõpsa sellel — sinu sisselogimine, seaded ja varukoopiad säilivad.

## Eemaldamine

Rakenduse leht → **Eemalda**. See eemaldab rakenduse ja selle andmed. Et ka hoidla jälgimine
lõpetada: **⋮ → Hoidlad** → eemalda URL.

## Probleeme?

- **Toolkit ei ilmu poodi** → värskenda lehte, seejärel laadi brauser uuesti. Kontrolli,
  et hoidla URL lisati täpselt nii, nagu ülal.
- **Paigaldus või uuendus ebaõnnestub allalaadimisel** → tavaline põhjus on aeglane või katkenud ühendus.
  Proovi uuesti ja vaata tegelikku viga rakenduse logist.
- **Uuenduste otsimine ei näita midagi ja Home Assistanti enda lehed Salvestusruum või Logid ei avane**
  → Home Assistanti ketas on tõenäoliselt täis: alla 2 GB vaba ruumi keeldub Home Assistant lisandmoodulite
  uuendustest. Ava Toolkit ja vaata **Täpsemad andmed → Toolkiti arvuti**, kus on selle ketta vaba ruum.
  Versioonid enne v2.1.7 jätsid iga uuenduse järel ühe tõmmise alles; vabasta need ühekordselt Home Assistanti
  konsoolist (`login`, seejärel `docker image prune -a -f`) ja taaskäivita Home Assistant.
- **Veebiliides ei avane** → veendu, et rakendus on **käivitatud**, seejärel vaata selle vahekaarti **Logi**.

Rohkem leiad lehelt **[Tõrkeotsing](Troubleshooting-et)**.
