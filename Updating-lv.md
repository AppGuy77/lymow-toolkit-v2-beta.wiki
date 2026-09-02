🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Atjaunināšana

Kopš **v1.44.0** Toolkit paziņo, kad iznākusi jauna versija, un uz Windows, macOS un
Linux var to instalēt jūsu vietā. Docker un Home Assistant rāda paziņojumu un tiek atjaunināti
tāpat kā vienmēr.

**Jūsu dati vienmēr tiek saglabāti.** Pieteikšanās dati, kartes rezerves kopijas, iestatījumi, vēsture, karstuma kartes un
nopļautās platības krāsojums pārdzīvo katru atjauninājumu uz katras platformas. Jums nekad nav jāpierakstās no jauna vai
jāveido grafiki atkārtoti.

Skatiet **[Laidienu vēsture](Release-History)**, lai uzzinātu, kas mainījies katrā versijā.

## Beta kanāls

Beta būvējums atjauninās tikai uz jaunākām betām no šī repozitorija; stabilā rīkkopa nekad nepiedāvā betu. Lai pamestu betu, instalējiet stabilo rīkkopu no https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — dati saglabājas. Home Assistant: beta ir atsevišķs papildinājums (skatiet [Beta](Beta-lv)).

## Atjauninājuma paziņojums

Mirgojošs **⚠️** parādās blakus **📖** galvenē, kad ir pieejama jauna versija.
Noklikšķiniet, lai redzētu, kas mainījies, pēc tam **Atjaunināt tagad** (Windows, macOS, Linux).

Jūs redzēsiet, kā tas apstājas, instalējas un atgriežas — lapa pārlādējas pati, kad tas ir gatavs. Tas aizņem
apmēram minūti.

**Tas nekad neatjaunina, kamēr pļāvējs strādā.** Ja pļāvējs pļauj, ir pauzē, dodas uz staciju vai
atgriežas, atjauninājums gaida, līdz tas ir stacijā vai dīkstāvē. Automātisks atjauninājums, kas būtu noticis
pļaušanas laikā, tiek atlikts, nevis izlaists.

## Iestatījumi → Atjauninājumi

| Iestatījums | Ko tas dara |
|---|---|
| **Meklēt atjauninājumus** | Pārbaudīt tūlīt, negaidot nākamo plānoto pārbaudi |
| **Cik bieži** | Stundas, dienas, reizi nedēļā, reizi mēnesī — vai nekad |
| **Instalēt atjauninājumus automātiski** | Pēc noklusējuma izslēgts. Instalē jūsu izvēlētā laikā |
| **Instalēt plkst.** | Diennakts laiks automātiskajām instalācijām — izvēlieties tādu, kad pļāvējs parasti ir stacijā |
| **Atgriežamā versija** | Atgriezties pie agrākas versijas |

**„Instalēt plkst.” izmanto jūsu [Toolkit laika joslu](Settings-Tab-lv), nevis tās ierīces pulksteni, kurā tas
darbojas.** Pirms v1.45.0 tas izmantoja resursdatora pulksteni, tāpēc „3:00 AM” uz NAS vai servera ar UTC nozīmēja
ko pavisam citu. Vispirms iestatiet joslu.

Tiek piedāvāti tikai īsti laidieni. Testa būvējumi (`-inc` versijas) nekad netiek reklamēti.

## Atgriešanās pie iepriekšējās versijas

**Iestatījumi → Atjauninājumi → Atgriežamā versija** instalē agrāku versiju.

**Atgriezties var tikai pie v1.44.0 un jaunākām.** Agrākos laidienos nav atjauninātāja, tāpēc
atgriešanās pie tāda atstātu jūs bez iespējas atjaunināt citādi kā ar manuālu lejupielādi.
Izvēlne tos nepiedāvās.

Saraksts ir tukšs, kamēr nav versijas, pie kuras atgriezties — tas ir normāli svaigā instalācijā, un
lapa to pasaka, nevis slēpj opciju.

Iet atpakaļ ir riskantāk nekā uz priekšu: jaunāka versija prot nolasīt vecākus iestatījumus, bet
vecāka versija nekad nav redzējusi neko jaunāku. Atgriezieties tikai tad, ja jauna versija jums patiešām radījusi
problēmu.

## Windows

Lietojiet **Atjaunināt tagad** vai lejupielādējiet jaunāko **`.msi`** un palaidiet to. Tas instalējas tieši pa
virsu — jebkura versija pār jebkuru citu — un pats pēc sevis sakopj. Pakalpojums restartējas pats,
un teknes ikona atgriežas.

Nākat no vecas **`.exe`** instalācijas? Vispirms atinstalējiet to sadaļā Iestatījumi → Programmas, pēc tam instalējiet
`.msi`.

**Diska vieta.** Līdz v1.46.1 katra ierīce, kas jebkad bija atjauninājusies, paturēja pēdējo izmantoto instalētāju —
apmēram **143 MB**, kopā ar instalēšanas žurnālu — un nekas to nekad nedzēsa. Kopš v1.46.2 abi tiek
dzēsti, tiklīdz atjauninājums ir ielikts, un viss, kas jau palicis jūsu ierīcē, tiek sakopts
nākamajā startā. Neizdevies atjauninājums patur savu instalētāju un žurnālu nedēļu, lai neveiksmi joprojām varētu
diagnosticēt. Arī izmērs sadaļā **Pievienot vai noņemt programmas** tagad ir pareizs; agrāk tas tika rādīts
krietni lielāks nekā patiesībā instalēts.

## macOS

Lietojiet **Atjaunināt tagad**. Lai tā vietā atjauninātu manuāli, lejupielādējiet jaunāko `lymow-mac` laidienu un palaidiet:

```bash
sudo bash install.sh
```

Kopš v1.44.0 ir nepieciešams `sudo` — skatiet **[Instalēšana macOS](Install-macOS-lv)**, kāpēc.

## Linux / Ubuntu / Raspberry Pi

Lietojiet **Atjaunināt tagad** vai lejupielādējiet jaunāko `lymow-ubuntu` laidienu, izpakojiet to un palaidiet vēlreiz:

```bash
sudo bash install.sh
```

Tas ir idempotents — atkārtoti izmanto jūsu pieteikšanās datus un rezerves kopijas, atjaunina lietotni un restartē pakalpojumu.

## Docker

Toolkit rāda paziņojumu, bet konteiners nevar pats sevi aizstāt — tam būtu vajadzīga piekļuve
Docker ligzdai, kas uz resursdatora ir root. Atjauniniet to parastajā veidā:

```bash
docker compose pull
docker compose up -d
```

### Atjaunināšana no versijas, kas vecāka par v1.44.0 — izdariet to vienreiz

Vecākas instalācijas **būvē attēlu jūsu pašu ierīcē**, nevis velk iepriekš uzbūvētu, tāpēc
`docker compose pull` tām neko nedara, un katrs atjauninājums pārbūvē no nulles.

Aizstājiet savu `docker-compose.yml` ar to, kas ir jaunajā `lymow-docker` lejupielādē, vai nomainiet
būvējuma rindu pats:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Pēc tam `docker compose pull && docker compose up -d`. No šī brīža atjauninājumi ir vienkārša lejupielāde.
Jūsu `./data` — pieteikšanās dati, iestatījumi, kartes rezerves kopijas — paliek neskarti.

**Lai atjauninātu automātiski**, blakus tam darbiniet [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Jūsu mapi `./data` nekas no tā neaiztiek.

## Home Assistant

Home Assistant papildinājuma lapā rāda pogu **Update**, kad iznākusi jauna versija. Spiediet
to — tas ir viss process.

**Lai atjauninātu automātiski**, ieslēdziet **Auto update** tajā pašā papildinājuma lapā. **Watchdog**
blakus tam restartē papildinājumu, ja tas kādreiz apstājas — vērts ieslēgt, ja pļāvējs tiek uzraudzīts.

Papildinājumu atjaunināšana ir Supervisor ziņā, kas jau prot to darīt droši, tāpēc Toolkit
nemēģina to darīt pats.

## Kā uzzināt, kura versija man ir?

Tā redzama informācijas paneļa galvenē. Ja tā kādreiz rāda **0.0.0**, instalēšanā kaut kas nogāja
greizi — miniet to [kļūdas ziņojumā](Reporting-Bugs-and-Security-lv).

## Vai man vajadzētu atjaunināt?

Kopumā jā — lielākā daļa laidienu ir labojumi problēmām, ar kurām cilvēki saskārušies praksē, un
[izmaiņu žurnāls](Release-History) ir rakstīts vienkāršā valodā, lai redzētu, vai labojums attiecas uz
jums. Kļūdu ziņojumiem un drošības labojumiem tiek atbalstīta tikai jaunākā versija.
