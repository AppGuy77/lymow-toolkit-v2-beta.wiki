🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# KKK

## Põhitõed

**Mis see on?**
Tasuta kaaslane-töölaud Lymow One'ile. Käivitad selle oma arvutis; see logib sisse sinu Lymow kontoga ja
juhib sinu päris niidukit — lisaks annab see ajakava, niitmisajaloo kalendri, värskuse kaardi, RTK ja
raadioühenduse soojuskaardid ning automaatsed kaitsed.

**Kas selle on teinud Lymow?**
Ei. See on sõltumatu kogukonnaprojekt — **Lymow ei ole sellega seotud, ei ole seda heaks kiitnud ega toeta
seda**. Ära küsi selle kohta Lymow toelt.

**Kas see maksab midagi?**
Ei. See on tasuta ja avatud lähtekoodiga (GNU AGPL v3).

**Kas see asendab ametliku rakenduse?**
Ei — see täiendab seda. Kaardistamine (tsoonide joonistamine, jagamine, ühendamine) toimub endiselt
ametlikus rakenduses. Kõik muu on siin üldiselt mugavam.

**Kas see tühistab mu garantii?**
See suhtleb sinu niidukiga täpselt samamoodi nagu ametlik rakendus, kasutades sinu enda kontot. Aga sina
vastutad garantiitingimuste ja kohalike seaduste järgimise eest. Vaata
**[Ohutus ja vastutusest loobumine](Safety-and-Disclaimer-et)**.

---

### Kas ma saan Toolkiti kasutada oma keeles?

Jah. Seaded → **Keel** pakub 17 keelt ja sisselogimiskuval on sama valija.
Valik salvestatakse serverisse, nii et iga seade, mis Toolkiti avab, järgib seda. Sinu keeles olemasolevad
wiki-lehed on 📚 nupu alt lingitud sinu keeles; veel tõlkimata lehed avanevad inglise keeles. Vaata
[Seaded](Settings-Tab#-language-).

## Käitamine

**Kas mu arvuti peab kogu aeg sees olema?**
**Jah, kõige automaatse jaoks.** Ajakava, kaitsed, soojuskaardid ja ajaloo salvestamine töötavad kõik sinu
arvutist. **Brauseri vahekaart ei pea lahti olema** — aga programm peab töötama.

**Milline arvuti sobib selle käitamiseks kõige paremini?**
Midagi, mis on alati sees ja vaikne: Raspberry Pi, NAS või Home Assistant. Lauaarvuti sobib hästi, kui
sa seda unerežiimi ei pane.

**Kas see peab olema niidukiga samas võrgus?**
**Ei** — kõik käib pilve kaudu. **Ainus** erand on tasuta Wi-Fi-kaamera tee. Kui paigaldad selle mujale,
kasutab kaamera alati **4G/mobiilset andmesidet**. Vaata **[Kaugjuhtimise vahekaart](Remote-Tab-et)**.

**Kas ma saan seda korraga kahes arvutis käitada?**
Mitte päriselt — Lymow pilv lubab **ühe ühenduse konto kohta**, nii et kaks eksemplari (või üks eksemplar
pluss ametlik rakendus) viskavad teineteist kordamööda võrgust välja. Vali üks.

**Kas see töötab mitme niidukiga?**
Jah. Vali niiduk päisest. Iga niiduki kaarti hoitakse rangelt eraldi, nii et käsk ei saa kunagi valele
niidukile minna.

**Milliseid piirkondi toetatakse?**
USA, Euroopa, Sydney ja Hongkong — vali see, kuhu sinu Lymow konto kuulub.

---

## Ohutus ja juhtimine

**Kas see saab niita, kui ma olen ära?**
Jah — selleks ajakava ongi. Aga palun loe lehte
**[Ohutus ja vastutusest loobumine](Safety-and-Disclaimer-et)**: teradega robot, mis töötab järelevalveta, on
sinu otsus ja sinu vastutus.

**Mis juhtub, kui internet kaob keset niitmist?**
Niiduk niidab edasi — see on autonoomne. Peatub Toolkiti *järelevalve*: kaitsed ei saa seda peatada ja
sina ei näe seda. Kui ühendus taastub, ühendub Toolkit uuesti ja korjab ajaloo üles.

**Kas terad pöörlevad, kui kaamera kaugjuhtimise ajal katkeb?**
Ei. Käsitsi terade pöörlemine Kaugjuhtimise vahekaardil on lubatud ainult **sel ajal, kui saabub otsekaamera
pilt**, ja seda tagab Toolkit ise. Kaob video, seiskuvad terad. Tavalist autonoomset niitmist see ei mõjuta.

**Kas see saab niiduki peatada, kui GPS läheb halvaks?**
Jah — see on **RTK täpsuse kaitse**, ja eraldi **ühenduse kaitse** juhuks, kui raadioühendus tugijaamaga
katkeb. Vaata **[Kaitsed](Safety-Guards-and-Auto-Recovery-et)**.

---

## Funktsioonid

**Miks näidatakse terade kiirust kui Eco/Standard/Power/Turbo, mitte pööretena?**
Sest just seda niiduk tegelikult vastu võtab — neli taset. Varasemad versioonid pakkusid pöörete arvu,
mille niiduk piiras maksimumini, mis tähendas, et tera töötas **kogu aeg Turbo peal**. Nimede näitamine on
aus. *Mõõdetud* pöörded on **[Täpsemate andmete](Advanced-Data-Tab-et)** diagnostikas.

**Miks ma ei saa niitmiskiirust niitmise ajal muuta?**
Selleks pole pilvekäsku — ametlikus rakenduses töötab see juhtnupp ainult Bluetoothi kaudu. Niitmiskiirus
rakendub niitmise **alguses**. Toolkit ei näita liugurit, mis ei teeks midagi.

**Miks öeldakse „täpsus“ (precision), mitte „õigsus“ (accuracy)?**
Sest need on eri asjad ja niiduki teatatud number on neist esimene. **Täpsus** näitab, kui kitsalt niiduk
usub oma asukohta teadvat — see ±0,02 m number. **Õigsus** näitab, kui lähedal see asukoht tegelikult
masina päris asukohale on. Saab olla äärmiselt täpne ja täiesti vale: enesekindel fikseering, mis on
meetri jagu paigast ära, on täpne ja ebaõige. Toolkit näeb ainult niiduki enda täpsushinnangut, seega
nii ta seda ka nimetab.

**Kas ma saan kaitseid oma aia eri osades erinevalt seadistada?**
Jah — mõlemat, tsooni ja koridori kaupa. Täpsuse piirid võivad lagedal olla lõdvemad ja tee ääres rangemad;
ühenduse kaitsele saab öelda, et see nõrku ühendusi eiraks või üldse ei peataks, kinnitatud LoRa surnud
tsoonis, kus niiduk kaamera abil hästi hakkama saab. Kus tsoonid kattuvad, võidab kõige rangem seade.
Vaata **[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**.

**Mu laadimisjaam on garaažis ja niiduk ei sõida välja. Mida seadistada?**
Suurenda **Jäta laadimisjaama lähedal vahele** — see on olemas nii täpsuskaitsele kui ühendusekaitsele, kuni
15 m. Selle raadiuse sees jäävad kaitsed vait ja see on õige: Lymowi enda dokkimine ja väljasõit kasutavad kaamerat,
mitte satelliidifiksi.

**Avasin seadete akna lihtsalt vaatamiseks ja nüüd on mu seaded muutunud.**
Kasuta nupu Valmis asemel nuppu **Tühista** — see on igas seadete aknas ja paneb kõik täpselt sinna tagasi,
nagu sa selle leidsid, kaasa arvatud kaardi värvid ja kihtide lülitid. (Need aknad rakendavad muudatusi
reaalajas, et kaardi eelvaade lohistamise ajal uueneks — seepärast Tühista olemas ongi.)

**Miks jääb tsoon Värskuses punaseks, kuigi ma niitsin seda?**
Värskus arvestab ainult tsoone, mille kohta **lõpetatud** niitmine tegelikult teatas, et neid niideti. See
ei arva kunagi. Katkestatud niitmine ei lähe arvesse.

**Miks on satelliidipilt minu tsoonide suhtes nihkes?**
Satelliidipildid on tavaliselt mõne meetri võrra nihkes. Kasuta **🔓 Lukusta / joonda pilt**, et lohistada
*pilt* õigesse kohta — **sinu tsoonid ei liigu kunagi**. Joondus on üks seadistus asukoha kohta, mida jagavad
kõik sealsed niidukid, iga brauser ja kaamera minikaardid.

**Kas ma saan ühe niitmisega niita kahe erineva kaardi tsoone?**
Jah — **Kasuta mitut kaarti**. Mõlemal kaardil peab olema sama laadimisjaam ja RTK tugijaam. Ametlik
rakendus ei suuda seda üldse.

**Kas ma saan tsooni ilma Bluetoothita ümber nimetada?**
Jah, pilve kaudu, ja Toolkit loeb kaardi tagasi, et kinnitada, et see rakendus. Uus nimi on näha ka
ametlikus rakenduses.

**Kas see toetab ainult perimeetri või ainult sisemuse niitmist?**
Niitmise järjekord pakub valikuid **Sisemus enne**, **Perimeeter enne** ja **Ainult sisemus**. Vaata
**[Lõikeseaded](Cutting-Settings-Explained-et)**.

**Kas ma saan oma andmed eksportida?**
Jah — RTK logid saab eksportida CSV/TXT-failina, Sündmuste logis on nupp **📋 Kopeeri** ja kaardi
varukoopiad saab lauaarvuti brauserist `.zip`-failina alla laadida.

---

### Miks mu Wi-Fi-kaamera lülitub alati 4G peale?

Peaaegu alati on põhjus sinu **ruuteri multicast-seadetes**. Wi-Fi-pilt läheb otse sinu telefonist/arvutist
niidukisse ja need kaks leiavad teineteist multicasti abil — kui ruuter selle blokeerib, ei kohtu nad kunagi
ja kaamera langeb tagasi 4G peale (mis käib hoopis pilve kaudu).

Lülita **mõlemad** SISSE: **multicast routing** (tavaliselt LAN → IPTV) ja **IGMP Snooping**
(tavaliselt Wireless → Professional). IGMP Snoopingu väljalülitamine rikub Wi-Fi-kaamera.

Selle põhjuse tunned ära sellest, et **ka ametliku Lymow rakenduse Wi-Fi-kaamera ei tööta** — see vajab
sedasama. Üksikasjad ja teadaolevalt toimiv näide: **[Tõrkeotsing](Troubleshooting-et)**.

Alates v2.1.8 proovib Toolkit esmalt oma releed („WiFi Toolkiti kaudu“: Toolkit toob kaamerapildi
sinu koduvõrgu kaudu ja annab selle sulle edasi), nii et ka multicasti blokeeriva ruuteriga saab
tavaliselt ikkagi WiFi-pildi — 4G on ainult viimane abinõu.

## Privaatsus ja turvalisus

**Kuhu mu sisselogimisandmed lähevad?**
Lymow pilve, täpselt nagu ametliku rakenduse puhul. Neid hoitakse **sinu** arvutis. Keegi teine neid ei saa.

**Kas mu andmeid saadetakse kuhugi?**
Ei mingit kolmanda osapoole analüütikat, ei mingit telemeetriat projektile. Sinu kaart, ajalugu ja seaded
jäävad Toolkiti andmekausta sinu arvutis.

**Kas kauglink on turvaline?**
See avab sinu töölaua internetti, kaitstuna sinu töölaua parooliga. Kasuta tugevat ja unikaalset parooli
või jää LAN/VPN-ligipääsu juurde. See on väljas, kuni sa selle ise sisse lülitad. Vaata
**[Juurdepääs eemalt](Remote-Access-and-Phone-et)**.

**Miks Windows Defender märgib .exe-faili ohtlikuks?**
Allkirjastamata paigaldaja valehäire. Kasuta **`.msi`**-faili. Üksikasjad lehel
**[Paigaldamine Windowsile](Install-Windows-et)**.

---

## Uuendused ja tugi

**Kuidas uuendada?**
Laadi [uusim väljalase](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) uuesti alla
ja paigalda vana peale. Sinu andmed jäävad alles. Vaata **[Uuendamine](Updating-et)**.

**Kuidas ma tean, mis muutus?**
**[Väljalasete ajalugu](Release-History)** — kirjutatud lihtsas keeles.

**Kust ma abi saan?**
Küsimusteks [Facebooki grupp](https://www.facebook.com/share/g/1Jc7YfPStf/), vigadeks
[probleemid](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) ja turvaprobleemideks
[privaatne teavitus](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new).
Vaata **[Vigadest teatamine](Reporting-Bugs-and-Security-et)**.

**Kas ma saan panustada või funktsiooni soovida?**
Jah — ava
[funktsioonisoov](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
Eriti väärtuslik on päriselust tulev tagasiside **rikkest taastumise** kohta: milline veakood ja mis juhtus.
