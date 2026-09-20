🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Kaardid, tsoonid ja varukoopiad

Sinu kaart — tsoonid, koridorid, keelualad, laadimisjaam ja RTK tugijaam — asub niidukis ja sinu
Lymow kontol. Toolkit loeb seda reaalajas, joonistab täpselt ning annab sulle varundamise ja
taastamise tööriistad, mida ametlikus rakenduses pole.

> **Toolkit ei loo ega muuda kaardi kuju.** Tsoonide joonistamine, jagamine ja ühendamine
> ning keelualade määramine käib endiselt ametlikus Lymow rakenduses (see on Bluetoothi kaudu
> tehtav kaardistamistöö). Toolkit lisab kõik selle, mis on kaardi *ümber*: nimetamise, varundamise,
> taastamise, ühelt niidukilt teisele kopeerimise ja mitme kaardi vahel niitmise.

## Tsoonide valimine ja niitmine ✅

Puuduta kaardil tsoone, et neid valida, ja kasuta seejärel hõljuvat nuppu **Niida**.

**Kunstlikke piiranguid ei ole.** Toolkit laseb sul valida ja niita **ükskõik millist** tsooni — kaasa
arvatud tsoonid mitmelt kaardilt ja tsoonid, mille just ametlikus rakenduses ühendasid ja millel pole
veel nime. Tsoone ei tehta kunagi halliks kui „kättesaamatuid“. Tsooni saab niita alati, kui **niiduk**
on selle lubanud — sama reegel, mida kasutab ametlik rakendus. Kui niiduk tõesti kuhugi ei pääse,
teatab *tema ise* „Zone not reachable“ — selle otsuse teeb Lymow püsivara,
mitte Toolkit.

**Sinu valik jääb püsima ka pärast rakenduse sulgemist.** Alates versioonist v1.46.2, kui valid tsoonid,
alustad niitmist ja seejärel sulged Toolkiti, toob selle uuesti avamine valitud tsoonid tagasi **koos
nende niitmisjärjekorra numbritega**, nii kaua kui niitmine kestab. Taastatakse ainult tsoonid, mis on
praegu laaditud kaardil olemas, ja ametlikust rakendusest alustatud niitmine taastub niiduki enda
tsoonide loendist. Kui niitmine on lõppenud, ei taastata midagi — lõpetatud töö ei värvi oma valikut
kunagi uuesti.

## Tsooni ümbernimetamine ✅ — Bluetoothi pole vaja

Vali **üks** tsoon ja vajuta **Nimeta ümber…**. Nimi saadetakse niidukile pilve kaudu — sama
kanalit kasutab ka ametlik rakendus — ning Toolkit **loeb seejärel kaardi tagasi** ja kinnitab,
et uus nimi tegelikult rakendus, enne kui ütleb sulle, et see õnnestus.

See on eriti kasulik äsja ühendatud tsooni puhul, millel pole veel nime, et saaksid selle hiljem
kergesti valida. Ümbernimetamine ilmub ka ametlikku rakendusse.

## 🧩 Kasuta mitut kaarti — niida mitme kaardi vahel 🧰

Niiduk hoiab **korraga ühte aktiivset kaarti**, mistõttu ametlik rakendus ei suuda üldse mitme
kaardi vahel niita. Toolkit saab sellest üle:

1. Lülita sisse **Kasuta mitut kaarti** ja aseta mõne teise salvestatud kaardi tsoonid praeguse peale.
2. Puuduta **mõlema** kaardi tsoone järjekorras, milles soovid neid niita.
3. Alusta niitmist — see kulgeb **ühe tööna**.

Kulisside taga rühmitab Toolkit tsoonid kaartide kaupa ja seab need järjekorda: laadimisjaam (kõigile
kaartidele ühine ohutu punkt), vaheta aktiivne kaart, niida see rühm ja edasi järgmise juurde.

> **Nõue:** mõlemal kaardil peab olema **sama laadimisjaam**. Neil võivad olla **erinevad RTK tugijaamad**
> *(v2.6-beta)*: iga salvestatud kaart jätab meelde tugijaama, millega see tehti, ja kui niitmine läheb üle kaardile,
> mis on tehtud teise tugijaamaga, seob Toolkit niiduki selle tugijaamaga, ootab niidukilt kinnitust
> ja seejärel RTK ühendust, enne kui niitma hakkab. Kui niiduk sidumisest keeldub, peatub niitmine ja
> ütleb, miks. Suure krundi mitme tugijaamaga saab niita ühe käiguga.

Kuna seda korraldab Toolkit, peab Toolkit jääma kogu niitmise ajaks tööle. Kui pead selle poole
pealt peatama, on olemas **katkestamise** juhtnupp.

## 💾 Kaardi varukoopiad ✅

Menüüs **[Seaded](Settings-Tab-et)** → Kaardid:

| Tegevus | Mida see teeb |
|---|---|
| **Varunda praegune kaart** | Salvestab koopia niiduki praegusest kaardist |
| **Nimeta varukoopia** | Anna sellele midagi tähenduslikku — „Kevad, enne ühendamist“ |
| **Taasta** | Lükkab salvestatud kaardi niidukisse tagasi — ja seob RTK tugijaama, millega see tehti, kui see erineb praegu seotud tugijaamast |
| **Kopeeri niidukite vahel** | Kanna kaart üle teisele niidukile, millel on sama RTK tugijaam |

Taastamisel saad valida ka selle, millist **koridori** varukoopia kasutab.

### Millal varundada

- **Enne kui ametlikus rakenduses uuesti kaardistad või tsoone ühendad.** Kaardistusvigu on valus
  tagasi võtta ja varukoopia on sekundite küsimus.
- **Enne püsivara uuendust.**
- **Enne Toolkiti eemaldamist**, kui soovid koopiad alles hoida (vaata
  **[Eemaldamine](Uninstalling-et)**).
- Aeg-ajalt, niisama. Sinu kaart tähendab päris tunde piiri mööda kõndimist.

### Taastamine

Taastamine asendab niiduki praeguse kaardi. Seda tehes peaks niiduk olema **ootel ja laadimisjaamas**.
Pärast taastamist lase Toolkitil kaart uuesti läbi lugeda — näed, kuidas tsoonid uuesti joonistuvad —
enne kui alustad niitmist.

Iga varukoopia loendis näitab **RTK tugijaama**, millega see tehti, ja seda, kas see on tugijaam, millega
niiduk on praegu seotud *(v2.6-beta)*. Teise tugijaamaga tehtud kaardi taastamine seob selle tugijaama
automaatselt — sama käsk, mille Lymow rakendus saadab tugijaama sidumisel; Toolkit ootab niiduki
kinnitust ja teatab sulle tulemuse. Kui niiduk keeldub, jääb ta oma praegusele tugijaamale.

> ⚠️ **Kaardi kopeerimine teisele niidukile töötab ainult siis, kui mõlemal niidukil on sama RTK tugijaam**,
> sest kaardi koordinaadid on selle tugijaama reaalse asukoha suhtes. Kopeeri kaart niidukile,
> mis on teisel tugijaamal, ja tsoonid satuvad maastikul valesse kohta.

## Kus sinu kaardiandmed asuvad ja miks need on tundlikud

Sinu kaart on **sinu kinnistu GPS-piir**. Toolkit hoiab seda sinu enda arvutis:

| Platvorm | Asukoht |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | paigalduskaustas |
| Docker | kaust `./data` `docker-compose.yml`-i kõrval |
| Home Assistant | lisandmooduli püsiandmete kaust |

> 🔒 **Ära kunagi kleebi töötlemata kaardi- või GPS-andmeid avalikku vearaportisse, foorumipostitusse ega Facebooki kommentaari.**
> See on sinu kodu asukoht. Vaata
> **[Vigadest ja turvaprobleemidest teatamine](Reporting-Bugs-and-Security-et)**.

## Satelliidipildi joondamine 🧰

Satelliidipilt on tavaliselt paar jalga paigast ära, mistõttu sinu tsoonid näevad valed välja isegi
siis, kui need on täiuslikud. Klõpsa kaardil **🔓 Lukusta / joonda pilt**, lohista **pilti**, kuni
see ühtib su päris tsoonidega, ja lukusta see siis uuesti.

**Sinu tsoonid ei liigu kunagi — liigub ainult taustapilt.** Joondus jäetakse iga niiduki kohta meelde.


### 🗺️ Teenimed satelliitkaardil *(v1.46)*

Kui **Satelliit** ja **Tänavakaart** on mõlemad sisse lülitatud, saad hübriidvaate: teed ja kohanimed
joonistatakse õhufoto peale, nii et näed muru ja saad ikka aru, milline tee on milline. Kui satelliit
on väljas, on taustaks Tänavakaart nagu varem. Kui mõlemad on väljas, saad lihtsa tausta, mis töötab
täielikult võrguühenduseta.

**🔓 pildi joondamine** ei liiguta silte kunagi — see nihutab *fotot*, et see su tsoonidega ühtiks,
ja sildid on juba õiges kohas.


## Mitme niiduki ohutus 🔒

Iga niiduki kaarti hoitakse rangelt eraldi. **Ühtegi kaardimuudatust ega niitmist ei saa saata enne, kui
selle niiduki enda reaalajakaart on kohale jõudnud** — nii ei saa käsk kunagi mõjuda teise niiduki
kaardile, mis võiks panna roboti oma asukohta kaotama.

Alates versioonist v1.46.2 ei seisa kaardiala selle ajal enam tühjana. Sinu **selle niiduki viimati
salvestatud kaart** joonistatakse kohe, sildiga *„Showing your last saved map — waiting for the mower's
current map before any changes…“*, ja see asendatakse hetkel, mil reaalajakaart kohale voogab. Kõik
kaarditegevused jäävad seni lukku, täpselt nagu varem — võid vaadata, kuid ei saa midagi muuta ega
alustada niitmist kaardil, mida niiduk pole kinnitanud.

Kui see vool katkeb, **küsib Toolkit nüüd ise uuesti** selle asemel, et jääda lõputult teatele
„Loading this mower's current map…“. See olukord oli kõige tavalisem kohe pärast uuendust ja vajas
katkestamiseks ametliku rakenduse avamist.
