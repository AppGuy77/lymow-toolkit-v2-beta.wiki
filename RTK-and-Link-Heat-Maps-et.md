🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# RTK ja ühenduse soojuskaardid

Kaks sõltumatut soojuskatet kaardil, kummalgi oma ⚙️ seaded. Näita üht, mõlemat või
kumbagi. Need on 🧰 ainult Toolkitis, need luuakse **igast sinu niitmisest** ja need ei lisa
**mingit täiendavat pilvekasutust** — andmed juba liiguvad.

Need vastavad kahele erinevale küsimusele ja teades, kumb on kumb, säästad palju arvamist.

## Kõigepealt kaks asja, mis võivad valesti minna

Sinu niiduk määrab oma asukoha **RTK GPS-iga**: see saab satelliidisignaale *ja* korrektsioonivoo
sinu **RTK tugijaamast**, mis saadetakse üle **LoRa raadioühenduse**. Mõlemad peavad töötama.

| Kate | Küsimus, millele vastab | Halva laigu tüüpiline põhjus |
|---|---|---|
| 🛰 **Täpsuse soojuskaart** | *Kas niiduk näeb siin taevast piisavalt hästi?* | Puud, hooned, aiad, seintelt põrkuv signaal |
| 📡 **Ühenduse soojuskaart** | *Kas niiduk kuuleb siin veel tugijaama?* | Kaugus, maastik, sein või nõlv tugijaama ja niiduki vahel |

**Piiridest välja hulkuv niiduk on tavaliselt ühenduse-, mitte täpsusprobleem.** Kui
raadioühendus katkeb, lakkavad korrektsioonid saabumast ja asukoht triivib.

## 🛰 Täpsuse soojuskaart

Värviline ruudustik, mis näitab, kui hea on **satelliidi (RTK) asukohafikseering** kogu sinu
kinnistul — terav / halvenenud / kehv.

Kasuta seda, et:

- **Paigutada RTK tugijaam.** Liiguta seda, niida, võrdle. See on kiireim viis leida tõeliselt
  parem koht, mitte oletada.
- **Leida probleemsed nurgad** — see üks peenar puude all, kus asi läheb alati närviliseks.
- **Otsustada, kus piire lõdvendada või rangemaks muuta** (allpool).

## 📡 Ühenduse soojuskaart

Kui terve on **tugijaama ↔ niiduki raadioühendus** igas kohas. See on see, mis leiab
**side surnud tsoonid** ja sinu seadistuse tegelikud **leviulatuse ja maastiku piirid**.

Kui kauge nurk on siin pidevalt punane, ei aita mingi GPS-i häälestamine — niiduk ei kuule
seal oma tugijaama. Tõsta tugijaam kõrgemale või kesksemale kohale või lepi sellega, et see nurk
vajab teistsugust lähenemist.

## Kuidas neid lugeda

- Mõlemad annavad **hiljutistele läbimistele suurema kaalu**, nii et **püsiv** surnud tsoon
  paistab selgelt silma, samas kui ühekordne tõrge kaob. See on tahtlik — see hoiab ära ühe halva
  pärastlõuna jäädava jälje kaardil.
- **Hõljuta kursorit kus tahes**, et lugeda selle koha täpsed numbrid.
- **Vali oma värvid** igale vahemikule paletist — hex-koode pole vaja trükkida.
- Need värvivad ainult **seal, kus niiduk on tegelikult sõitnud**. Tühjad alad tähendavad, et
  andmeid pole veel, mitte et andmed on head.

## 📡 Automaatne katkestuste logi 🧰

Kui sinu niiduk **kaotab juhuslikult RTK ühenduse ja läheb võrguühenduseta** — ning tuleb siis
minutite pärast tagasi, vahel pärast piiridest välja hulkumist —, siis see püüab selle sinu jaoks kinni.

Toolkit salvestab **iga katkestuse ja taastumise ise** ning märgib juurde:

- **ajatempli**
- **asukoha**, kus see juhtus
- tolleaegsed **ühenduse väärtused**

Nii jääb harv, juhuslik katkestus **kinni ilma, et sa peaksid istuma ja diagnostikaekraani
jälgides seda ootama**. Loe seda jaotises **Ühenduse soojuskaart ⚙️**.

See on kõige kasulikum asi, mille saad lisada, kui teatad probleemist „mu niiduk läheb kogu aeg
võrguühenduseta“.

## 🛰 Tsoonipõhised RTK täpsuse piirid 🧰

Saad määrata, **kui täpne peab GPS-fikseering olema, enne kui Toolkit niiduki pausile paneb** — ja
määrata selle **eraldi igale tsoonile või koridorile**.

Miks see oluline on: üksainus globaalne lävi sunnib võimatule valikule, kui sinu kinnistu on
kirju. Piisavalt range tee-äärse riba jaoks tähendab, et niiduk peatub lagedal väljal pidevalt;
piisavalt lõtv välja jaoks tähendab, et päris kaitset pole seal, kus see loeb.

Seega:

- **Lõdvem** avaratel aladel, kus hetkeline triiv on kahjutu.
- **Rangem** tee, järsaku, tiigi või lillepeenra lähedal.
- Kus tsoonid **kattuvad**, kehtib **kõige rangem** piir.
- Laadimisjaama ümber on **raadius, kus kontroll jäetakse vahele**, sest fikseering on otse
  laadimisjaama juures tavaliselt kehv — ilma selle armualata takistaks kaitse niidukit üldse
  välja sõitmast.

**Kuidas seda seada:** vali **kõigepealt** kaardil tsoonid või koridorid, ava seejärel ⚙️, sea
väärtus ja vajuta **Salvesta piirang valitutele**. Salvestatud kirjed näitavad kaardil hõljutamisel
📍 märgist. **Eemalda valitute ülekirjutus** paneb need tagasi globaalsele piirile. Kui midagi pole
valitud, *ongi* seatav väärtus globaalne piir.

### Numbrite seadmine

Piir ja laadimisjaama raadius kasutavad **▼ ▲ nuppe koos lahtriga, kuhu saab trükkida**, mitte
liugurit. Hoia nuppu all, et kiiresti liikuda; samm muutub väiksema numbri juures peenemaks, nii et
0,05 m tabamine on sama lihtne kui 87 m — mida kogu vahemikku hõlmav liugur ei suudaks kunagi teha,
eriti pöidlaga.

**Mõlemad ulatuvad kuni 100 m-ni.** Muru jaoks kõlab see absurdselt ja muru jaoks see ongi. See on
olemas laadimisjaamade jaoks garaažis, kuuris või maja taha peidetuna, kus niiduk võib teatada
*kümnete meetrite* ebatäpsusest, kuni ta lagedale välja tagurdab. Nii kõrge piiri seadmine tähendab
sisuliselt „ära siin valva“ — mis on täpselt õige kohas, kus niiduk niikuinii kaamera järgi navigeerib.

> **Kui oled kuskil seadnud lõdva piiri ja see ikka peatub**, veendu, et sul on v1.39 või
> uuem. Enne seda pani väga kehv näit Toolkiti arvestama korraga suurema osa sinu kinnistust
> ja rakendama seejärel kõige rangema piiri, mille kuskilt leidis — nii et lõtv piir, mille sa täpselt selle
> koha jaoks seadsid, ei saanud kunagi kehtida. Nüüd võidab selle koha piir, kus niiduk tegelikult on.

## 📡 Tsoonipõhine ühenduse (LoRa) pausimine 🧰

Sama mõte, rakendatuna **raadioühendusele** — ja enamiku inimeste jaoks on see kasulikum.

LoRa surnud kohad järgivad **maastikku**, mitte sinu muru. Kuuri taga, nõlvast allpool, kivimüüri
taga: ühendus katkeb seal iga kord ja paljudes neist kohtadest jälgib niiduk oma kaamera järgi
endiselt suurepäraselt oma asukohta. Niitmise peatamine seal pole ohutus, vaid lihtsalt katkestus.
Aga paar tsooni edasi, tee ääres, on katkenud ühendus tõesti põhjus peatuda.

Nii saab iga tsooni ja koridori seada ühele kolmest käitumisest:

| Käitumine | Mis seal juhtub |
|---|---|
| **Paus nagu tavaliselt** (vaikimisi) | Kasutab sinu globaalset ühenduse kaitse seadet |
| **Ainult täieliku katkestuse korral** | Päris katkestus paneb ikka pausile; kõigest *nõrka* ühendust **siin** eiratakse |
| **Ära siin kunagi peata** | Ühenduse kaitse on selles kohas täielikult väljas |

- Vali kaardil tsoonid/koridorid, ava 📡 **Ühenduse soojuskaart ⚙️**, vali käitumine, vajuta
  **Salvesta käitumine valitutele**. Salvestatud kohad näitavad hõljutamisel 📡 märgist.
- Kus niiduk võib olla korraga rohkem kui ühes, kehtib **kõige rangem** valik — erand ei
  tühista kunagi rangemat naabrit.
- Tsoonipõhine seade saab olla ainult *lõdvem* kui sinu globaalne, mitte kunagi rangem.
- **Laadimisjaama lähedal vahelejätmine** töötab ka siin, samal põhjusel kui täpsuse kaitse:
  hoones asuv laadimisjaam on püsiv surnud koht ja seal pausimine jätaks niiduki lõksu just sinna
  ainsasse kohta, kust ta peab välja sõitma suutma.

> **Alusta kitsalt.** Vabasta konkreetne surnud koht, mille oled ühenduse soojuskaardil kinnitanud — mitte
> tervet poolt kinnistust. Kaitse on olemas seepärast, et korrektsioonid kaotanud niiduk võib triivida
> piiridest välja, ja iga erand on koht, kus seda ära hoida ei saa.

Kaitsed, mis kõige selle põhjal tegutsevad — niitmise pausimine ja jätkamine —, on lehel
**[Kaitsed ja automaatne taastumine](Safety-Guards-and-Auto-Recovery-et)**.

## Praktiline töövoog

1. **Niida nädal-paar tavapäraselt.** Lase mõlemal soojuskaardil täituda.
2. **Vaata kõigepealt ühenduse soojuskaarti.** Iga pidevalt halb ala on tugijaama paigutuse või
   maastiku probleem — lahenda see enne muu häälestamist.
3. **Seejärel vaata täpsuse soojuskaarti.** Püsivad kehvad laigud puude all või maja kõrval on
   füüsika; arvesta nendega.
4. **Sea tsoonipõhised täpsuse piirid** — range seal, kus viga läheb kalliks maksma, lõtv seal, kus ei lähe.
5. **Vabasta kinnitatud LoRa surnud kohad** — need, mida ühenduse soojuskaart näitab iga kord
   punasena ja kus tead, et niiduk saab hästi hakkama. Kasuta esmalt valikut *Ainult täieliku
   katkestuse korral*; kasuta *Ära siin kunagi peata* ainult seal, kus isegi täielik katkestus ei
   tekita muret.
6. **Lülita kaitsed sisse** kummagi soojuskaardi ⚙️-aknas, et niiduk päriselt peatuks, mitte ei niidaks pimesi. Iga
   kaitse töötab iseseisvalt — Seadetes ei pea midagi sees olema ja aken näitab otse, mida kaitse näeb ja teeks.
7. **Kontrolli katkestuste logi** pärast iga „läks jälle võrguühenduseta“ juhtumit.

## Seotud

- Reaalajas numbrid ja RTK salvesti: **[Täpsemad andmed](Advanced-Data-Tab-et)**
- Mis niitmist pausib ja jätkab: **[Kaitsed](Safety-Guards-and-Auto-Recovery-et)**


## 🛰 Ujuva ja puuduva fikseeringu alad *(v1.46)*

Kaks lisavärvi kolme täpsusvärvi kõrval, mis lülituvad sisse koos valikuga **Näita ujuva /
puuduva fikseeringu alasid**. Need vastavad täpsusvärvidest erinevale küsimusele: mitte *kui täpne
fikseering oli*, vaid *kas kasutatavat fikseeringut üldse oli*.

- **Ujuv fikseering** — niiduk saavutas seal ainult osalise fikseeringu, umbes 40 cm sentimeetrite
  asemel. Tavaliselt puud, sein või katus, mis kärbivad ta vaadet taevale.
- **Fiks puudub** — RTK-lahendust pole: kas satelliitidelt ei tule üldse midagi või on ainult tavaline GPS,
  meetri täpsusega — piirini niitmiseks sama kasutu.

**Puuduva fikseeringu kohti ei salvestatud enne v1.46 kunagi.** Neil pole täpsusnäitu, mida
salvestada, nii et kaart lihtsalt loobus neist — mis tähendas, et kõige tähtsam nähtav asi oligi see
üks puuduv. Nüüd need salvestatakse ja need **ei** mõjuta soojuskaardi seadetes näidatavaid keskmise
ja halvima täpsuse arve, sest need ei mõõtnud kunagi täpsust.

Need kaks värvi värvivad **täpsusvärvide peale**, nii et puuduva fikseeringu laik ei jää kunagi ühe
alla peitu. Need töötavad ka omaette: lülita täpsuse soojuskaart välja ja jäta need sisse, siis
näidatakse ainult ujuva ja puuduva fikseeringu alasid.
