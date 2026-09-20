🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Kaugjuhtimise vaheleht

Vaata läbi niiduki kaamera ja juhi seda ise.

> ⚠️ **Terad.** Terade käsitsi keerutamine paneb päris terad liikuma. Hoia inimesed, lemmikloomad ja käed eemal ning
> ära tee seda kunagi tagurpidi keeratud või tõstetud niidukiga. Vaata
> **[Ohutus ja vastutusest loobumine](Safety-and-Disclaimer-et)**.

## Otsekaamera ja sõitmine 🧰

Vaata otsekaamerat ja juhi ekraanil oleva juhtkangiga. **Nooled avanevad alles siis, kui kaamera
tõesti töötab**, nii et näed alati, kuhu niidukit saadad. Keera telefoni — või klõpsa arvutis
pildil nuppu **⛶** — et saada täisekraanivaade koos asukoha minikaardiga. Telefonis on see sinu
telefoni **päris täisekraan** (brauseri ribad kaovad; iPhone võib paluda ühte puudutust). Kui
telefon kaotab täisekraani — klaviatuur, teavitus, kogemata tehtud pühkimine — toob pildil olev
keskele paigutatud nupp **⛶** su otse tagasi. Nupu **✕ Välju** vajutamine hoiab väljas seni,
kuni keerad telefoni uuesti või vajutad ise nuppu **⛶**.

**Sõidukiirust** saab reguleerida kohe siinsamas kaugjuhtimise vahelehel.

> **Märkus „niitmiskiiruse“ kohta:** niiduki *niitmis*kiirus määratakse niitmise alguses, mitte
> reaalajas. Puudub pilvekäsk, mis muudaks selle sõidukiirust keset niitmist — see on
> ametlikus rakenduses ainult Bluetoothi kaudu — nii et Toolkit ei teeskle, et seda pakub. Kaugjuhtimise
> vahelehe sõidukiirus juhib käsitsi sõitmist, ja niitmiskiirus asub vahelehel
> **[Lõikeseaded](Cutting-Settings-Explained-et)**.

## Wi-Fi vs 4G — ja sinu andmeside arve

Kaamera edastab pilti olenemata sellest, kas niiduk on sinu kodusel **Wi-Fi**-l või väljas **4G/mobiilsides**.

- See **kasutab esmalt Wi-Fi-t** (mobiilset andmesidet ei kuluta) ja lülitub omal algatusel 4G-le,
  minnes tagasi Wi-Fi-le kohe, kui niiduk on seal taas kättesaadav.
- Olek **näitab alati, kumba sa parasjagu kasutad**, nii et tead, millal kulutad mobiilset
  andmesidet.
- **Kodust eemal või siis, kui otseühendust ei teki, tuleb pilt „Toolkiti kaudu“** (v2.1.8): Toolkit
  toob niiduki kaamerapildi sinu koduvõrgu kaudu ja edastab selle sulle oma sisselogitud ühenduse
  kaudu — läbi eemallingi, Home Assistanti ja Nabu Casa. Turvalised lehed dekodeerivad selle tarkvaraliselt,
  iPhone'id esitavad seda Apple'i HLS-ina ja Windowsi arvuti tavalisel `http://` lehel (Home Assistant
  kohtvõrgus, `http://<address>:8787`) esitab seda WebRTC kaudu Toolkiti arvuti pordi **8788** (UDP + TCP)
  kaudu, mille Windowsi paigaldaja avab. Kui relee pilti näidata ei suuda, ütleb olek täpselt, miks.
- Juhtelement **Kaamera ühendus** (**Auto / Wi-Fi / 4G**) laseb sul selle peale sundida. Jäta see **Auto** peale
  või vali **4G**, kui sinu niiduk töötab alati ainult mobiilsidel. See on mõlemas kaameravaates, täisekraanil ja
  ruudustiku igal kaameral — üks seadistus niiduki kohta, salvestatud serverisse, seega sama igal seadmel,
  millega sisse logid, ja alati sinu viimane valik. Niiduk, mida sa pole kunagi seadistanud, kasutab Auto-režiimi.
- **Signaalitasemed on teie omad** (v2.1.5). Vaikimisi ühendab pilt uuesti, kui niiduki WiFi näitab -70 dBm või paremat, ja Auto lahkub WiFist, kui pilt kaotab umbes pooled kaadrid. Kui teie niiduk töötab osas aiast nõrgema signaaliga, avage **Seaded → Kaamera** ja liigutage liugureid: WiFi taasühenduse tase (-95 kuni -65 dBm), valikuline 4G miinimumsignaal enne iga 4G-katset, reegel, millega Auto WiFist lahkub (kaotatud kaadrid sekundis või WiFi-signaalitase), ja tase, mille juures Auto tagasi tuleb. Seatud niiduki kaupa ja salvestatud Toolkitis, nii et iga seade, millest sisse logite, kasutab samu tasemeid ja uuendus säilitab need. Reaalajas rida näitab valimise ajal niiduki praegust signaali.

> ### 📍 See, kuhu Toolkiti paigaldad, on oluline — ainult kaamera jaoks
> Kõik muu käib läbi pilve, nii et Toolkit võib elada **mis tahes pidevalt töötavas arvutis
> internetiga**. Ainus erand on **tasuta Wi-Fi kaamera tee**, mis töötab ainult siis, kui
> Toolkit on **niidukiga samas võrgus**. Paigalda see mujale ja kaamera
> **kasutab alati 4G-d — see on mobiilne andmeside sinu niiduki SIM-il**. Enamikule inimestest on
> parim seda kodus niiduki kõrval töös hoida: kodus tasuta Wi-Fi kaamera, 4G ainult siis, kui niiduk
> rändab Wi-Fi levialast välja.

### Kui kaamera ei käivitu

- **Wi-Fi kaamera langeb alati tagasi 4G-le? Kontrolli esmalt oma ruuteri multicast-seadeid.**
  Wi-Fi pilt on otseühendus sinu telefoni/arvuti ja niiduki vahel ning nad leiavad teineteise
  multicasti abil. Lülita SISSE **multicast routing** (LAN → IPTV) *ja* **IGMP Snooping**
  (Wireless → Professional). Kui kumbki neist on väljas, ei saa Wi-Fi kaamera kunagi ühenduda —
  ei Toolkitis *ega* ametlikus Lymow rakenduses — samal ajal kui 4G töötab edasi. Vaata
  **[Tõrkeotsing](Troubleshooting-et)** teadaolevalt toimiva näite jaoks.
- Niiduk peab olema **ärkvel**. Kaamera, mis teatab „starting…“ ega jõua kunagi kohale, on kõige
  sagedamini niiduk, mis magab või on laadimisjaamas ja kaamera on vooluta — ärata see üles ja
  proovi laadimisjaamast eemal oleva niidukiga.
- 4G käivitust jälgitakse: kui videot ei tule, proovib see automaatselt **üks kord** uuesti ja
  ütleb siis selgelt, et ei suutnud käivituda, selle asemel et lõputult keerelda.
- Pilt, mis katkeb keset edastust, ütleb **„connection lost“** selle asemel, et näida, nagu see
  alles käivituks.

Rohkem vaata **[Tõrkeotsing](Troubleshooting-et)**.

## Sa näed ikkagi, mida niiduk teeb 🧰

Niiduk teatab korraga ainult **ühe** oleku, nii et hetkel, mil võtad kaugjuhtimise üle, teatab see
„Remote control“ ja mitte midagi muud — see varjas varem, kas ta laeb või kas mõni niitmine ootab
pooleliolevana sinu järele.

Toolkit näitab nüüd **päris** olekut, samal ajal kui sina sõidad:

- **Laeb** või **Laetud**, kui ta seisab laadimisjaamas ja tarbib voolu.
- **Naaseb laadimisjaama**, kui ta suundub koju laadima.
- **Niitmine ootel**, kui all on pooleliolev niitmine — ja **Jätka** on endiselt saadaval.
- **Ootab**, kui tõesti midagi muud käsil ei ole.

Toorolekukood on all endiselt näha, nii et midagi ei jää sinu eest varjatuks.

Aku juures, kõikjal kus aku on näha, on ka **⚡ laadimisvälk**. Niiduk teatab laadimisest oma olekust
eraldi, nii et välk jääb õigeks kaugjuhtimise ajal, laadimisjaama teel ja keset niitmist — seda ei
saa varjata olenemata sellest, mis režiimis sa parasjagu oled.

---

## Terade käsitsi keerutamine 🧰

Keeruta teri nõudmisel valitud kiirusel — **Eco, Standard, Power, Turbo** — mis on mugav teramootori
korrasoleku testimiseks.

> ### 🛟 Sisseehitatud ohutusreegel
> **Kaugjuhtimise vahelehel keerlevad terad ainult siis, kui kaamera otsepilt tuleb kohale.** Kui
> video peatub — katkenud ühendus, suletud leht, kaamera rike — terad peatuvad. Selle tagab
> Toolkit ise, mitte brauser, nii et sülearvuti sulgemine või Wi-Fi kaotamine
> ei saa jätta teri keerlema masinal, mida keegi ei jälgi.
>
> See kehtib ainult **käsitsi** terade keerutamise kohta. Tavalist iseseisvat niitmist see ei puuduta.

**Terade kiirus on tase, mitte RPM-number.** Niiduk aktsepteerib nelja taset — Eco, Standard,
Power, Turbo — nii et Toolkit näitab nimesid, mitte väljamõeldud RPM-väärtusi. (*Mõõdetud* RPM,
millega tera tegelikult keerleb, on näha **[Täpsemate andmete](Advanced-Data-Tab-et)** diagnostikas.)

**Mida sa näed, seda terad ka teevad.** Terade kiiruse näit näitab niiduki tegelikku olekut, mitte
seda, mis rippmenüüs parasjagu valitud on — Turbo valimine ilma nuppu Rakenda vajutamata ei väida,
et terad on Turbol. Kui kiirust tõesti ei ole võimalik teada, samal ajal kui terad käsitsi keerlevad,
**peatab** Toolkit need, selle asemel et näidata sulle tundmatut väärtust.

### Juhtnupud täisekraani kaameral (ainult kaugjuhtimise vaheleht)

Käsitsi sõitmine ei tähenda enam pildilt lahkumist. Selle vahelehe täisekraanivaates saad:

- **Terade kiiruse nupud** paremas servas, juhtkangi kõrval — Eco, Std, Pwr, Turbo ja **Väljas**.
  Kui terad juba keerlevad, muudab kiiruse puudutamine seda kohe. Kui need on väljas, **käivitab**
  ühe puudutamine need, nii et see küsib enne üle ja vajab endiselt otsekaamerat.
- **Sõidukiirus** ja **lõikekõrgus** all ääres. Sõidukiirus rakendub kohe (niidukile ei saadeta
  midagi enne, kui sa tegelikult juhtima hakkad); lõikekõrgus saadetakse siis, kui liuguri lahti lased.
- **Töönupud** — **Jätka / Paus**, **Laadimisjaama** ja **Tühista töö** — nii saad niiduki peatada, laadimisjaama saata või selle tööd jätkata videost lahkumata. Kui niiduk on tõrke tõttu peatunud, ütleb bänner sulle põhjuse ja nupp Laadimisjaama muutub nupuks **⚠ Kustuta rike**. Needsamad nupud on ka Ülevaate lehe hüpikkaameras, mis ei ole enam ainult vaatamiseks.

**Kaugjuhtimine kustutab rikke sinu eest.** Vea tõttu peatunud niiduk ei liigu juhtkangi lükkamisel enne, kui viga on kustutatud. Alates **v1.53.0** kustutab käsitsi sõitmiseks kaamera avamine automaatselt rikke, mis oli niiduki peatanud, nii et see liigub kohe, kui hakkad rooli keerama — sa saad selle kohta teate.

Alates **v1.50.2** **järgib lõikekõrguse liugur niiduki olekut** — see näitab niitmis-, koridori- või
laadimisjaama kõrgust, mida niiduk tegelikult kasutab, ja seatakse niidukile, kui kaugkaamera käivitub.
Valikuline lüliti **Jäta kaugjuhtimise seaded meelde** kasutab selle asemel kõrgust, mille siin viimati
rakendasid. Lõikepead ei liigutata kunagi, kui niitmine aktiivselt käib.

**Väljas** peatab terad ja astub kaugjuhtimisest välja — kaamera edastab edasi ja juhtkang jääb
elavaks, nii et selle liigutamine viib su kohe tagasi.

### Juhtnuppude eest ära saamine *(v1.49)*

Mõne sekundi pärast ilma puudutuseta lülitub kaart ümber ja Sõidu/Lõikepea riba **hääbub**, nii et
näed ainult kaamerat. **Juhtkangi kasutamine kustutab need kohe** — just siis on kõige rohkem vaja
näha, kuhu sõidad. Puudutus pildil toob need otse tagasi, ja **Hoia juhtnupud nähtaval** (koos kaardi
lülititega) lülitab hääbumise jäädavalt välja.

**Terade nupud, Välju ja otseolekurida ei hääbu kunagi.** Peatamisnupp keerlevate teradega masinal
jääb sinna, kust sa selleni ulatud.

Kui video ei täida ekraani, istuvad kaardi lülitid selle kõrval mustal ribal, mitte muru peal, ja
Sõidu/Lõikepea riba istub kõige alumises servas, kus niiduki enda lõikepea juba niigi vaadet varjab.

**Maksimaalne sõidukiirus** asub koos teiste niiduki seadetega ja on kiirus, millega niiduk sõidab,
kui sa juhtkangi lükkad. See ei ole niitmiskiirus — see määratakse tsoonipõhiselt vahelehel
**[Lõikeseaded](Cutting-Settings-Explained-et)**.

## Ühenduvus ✅

Ka ametlikus rakenduses, nii et need on päris niiduki seaded:

- **4G / mobiilne varuühendus** — lülita niiduki mobiilne ühendus sisse või välja.
- **Tuli** — ümmargune 💡 nupp kaameral lülitab tuled sisse või välja. See näitab seda, mida
  **niiduk ise** teatab: sinu puudutust hoitakse, kuni niiduki enda hilisem teade sellega nõustub, ja kui
  niiduk käsu maha jätab, saadab Toolkit selle uuesti, kuni kolm korda, enne kui näitab niiduki
  olekut ja ütleb seda sündmuste logis. Kiired puudutused lõpevad seal, kuhu sinu viimane puudutus jäi, ja nupp
  pulseerib, kuni käsk on teel. Katkendjoonega nupp tähendab, et niiduk pole oma tule olekut veel
  teatanud ja seda küsitakse. **Kui niiduk laeb laadimisjaamas, hoiab ta oma tule ise väljas**, nii et
  puudutus vastab siis käsu saatmise asemel „Laadimise ajal jäävad tuled välja“; olekus Ootab, niitmise
  ajal ja kaugjuhtimisel tuli töötab. Niiduk süütab tuled ise igal teekonnal tagasi
  laadimisjaama; Toolkit ei lülita seda kunagi välja — niiduk vajab seda laadimisjaama nägemiseks. *(v2.6-beta)*

Sama nupp asub niiduki oleku kõrval **[Ülevaate](Overview-Tab-et)** lehel. Ajastiga tulede
kohta vaata **Öösel sõida tuledega** vahelehel **[Seaded](Settings-Tab-et)** — see ajakava on
salvestatud niidukisse endasse.
