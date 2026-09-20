🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Jūsu pļāvējs Home Assistant vidē

Šeit vienu nosaukumu «Home Assistant» dala divas dažādas lietas, un ir vērts zināt, kuru no tām
vēlaties:

| | Kas tas ir |
|---|---|
| **[Lietotne (papildinājums)](Install-Home-Assistant-lv)** | Viss Toolkit informācijas panelis, kas darbojas jūsu Home Assistant iekārtā. |
| **Šī lapa** | Publicē jūsu pļāvēju **Home Assistant vidē** kā ierīci ar entītijām, kurām varat veidot automatizācijas. |

Tie darbojas kopā, un katru var lietot atsevišķi. Šī lapa ir par otro.

---

## Ko jūs iegūstat

Ierīci ar aptuveni **70 entītijām**: akumulators, statuss un kļūdas, RTK pozīcija, precizitāte, satelīti
un korekciju vecums, WiFi vai 4G ar signāla stiprumu, pļaušanas augstums, asmeņu un braukšanas ātrums,
sesijas platība, laiks un progress, kopējie rādītāji, karšu inventārs, programmaparatūras un sērijas numuri.

**RTK fix** ir Toolkit spriedums, nevis neapstrādātais karodziņš: pļāvēja pozicionēšanas karodziņš, ko paceļ paša RTK uztvērēja svaigais rādījums, kad tas saka Fiksēts vai Float — tā pati vērtība, ko vērtē precizitātes uzraugs (v2.2.2). Neapstrādātais karodziņš joprojām ir pieejams kā **Position quality**.

Divas visnoderīgākās ir **Pašreizējā zona** un **Pašreizējais kanāls**. Pļāvējs neziņo nevienu no tām — Toolkit
tās aprēķina no tā pozīcijas attiecībā pret jūsu karti. Tur, kur zonas pārklājas, Pašreizējā zona ir tā, kas tiek pļauta — zona, kuru notiekošā pļaušana izvēlējās un vēl nav pabeigusi — nevis jebkurš daudzstūris, kurā pļāvējs nejauši atrodas. **Stacijas kanālā**, kad tas ieslēdzas, ir tīrs
garāžas durvju trigeris — daudz labāks nekā minēšana tikai pēc statusa.

**Vadības** ieslēgšana (pēc noklusējuma izslēgta) pievieno: Uz staciju, Uz staciju un atcelt uzdevumu,
Atcelt uzdevumu, Notīrīt kļūdu, Pašpārbaude, WiFi/4G slēdzi, Gaismu slēdzi, Pļaušanas augstuma vadību un
braukšanas pogas. **Rūpnīcas iestatījumu atjaunošana nekad netiek atklāta.**

> Sākot ar v1.50.2, atsevišķas kameras entītijas vai Kameras slēdža nav — tiešraides kamera atrodas
> informācijas paneļa tālvadības kartītē (paša Toolkit cilnē Tālvadība, iegulta zemāk). Ja jums bija vecā
> kameras entītija, atjaunināšana to jūsu vietā noņem.

---

## Jums vajadzīgs MQTT brokeris

Home Assistant sazinās ar šādām ierīcēm pa MQTT, tāpēc jums vajadzīgs brokeris. Ierastā izvēle ir
**Mosquitto broker** lietotne, kas tiek instalēta no Home Assistant veikala tāpat kā jebkura cita lietotne.
Pierakstiet lietotājvārdu un paroli, ko tam piešķirat.

---

## Iestatīšana

**Iestatījumi → Home Assistant** Toolkit vidē.

1. Ieslēdziet **Publicēt uz Home Assistant**.
2. Ievadiet brokera adresi, portu, lietotājvārdu un paroli.
3. Pēc izvēles atzīmējiet **Atļaut Home Assistant vadīt pļāvēju**. Atstājiet izslēgtu, ja vēlaties tikai
   rādījumus — kad tas ir izslēgts, pogas un slēdži vispār netiek publicēti.
4. Nospiediet **Saglabāt**.

Ar to vien jūs iegūstat ierīci un tās entītijas: Home Assistant tās atklāj pats, un nekāds YAML nav jāraksta.

### Ļaujiet Toolkit izdarīt pārējo

Tā paša paneļa augšā ir **Iestatīt Home Assistant**. Ielīmējiet piekļuves marķieri, nospiediet pogu, un tas:

- **instalē un palaiž Mosquitto brokeri** un izveido tā pierakstīšanos — iepriekšējais solis «Jums vajadzīgs
  MQTT brokeris» jums vispār nav vajadzīgs
- pievieno **MQTT integrāciju** Home Assistant videi
- iekārto pļāvēju **Lawn** (zālāja) apgabalā
- izveido pļāvējam **informācijas paneli**

Tas **vispirms pārbauda, kas jums jau ir**, un to uzskaita, pēc tam izdara tikai to, kas trūkst — tāpēc
nospiešana vēlreiz strādājošā instalācijā aizņem sekundes. Katrs solis rāda **atlikušo laiku**, un darbs
norit pašā Toolkit: jūs varat pamest lapu, pārslēgt cilnes vai pārlādēt, un tas turpinās. Uz Raspberry Pi
pirmā palaišana aizņem dažas minūtes, gandrīz visu no tā aizņem brokera instalēšana.

**Kā iegūt marķieri:** Home Assistant vidē noklikšķiniet uz sava lietotājvārda sānjoslas apakšā, atveriet
cilni **Security**, ritiniet līdz **Long-lived access tokens** un noklikšķiniet **Create Token**. Nokopējiet to
un ielīmējiet Toolkit. Tas tiek glabāts tikai jūsu iekārtā.

**Adresi** var atstāt tukšu — tad tiek izmantots `homeassistant.local` uz porta `8123`. Ievadiet IP adresi, ja
šis nosaukums jūsu tīklā neatrisinās. Jums nav jādomā, vai tiek izmantots HTTPS — Toolkit izmēģina abus un
patur to, kurš atbild.

Nospiediet pogu vēlreiz, kad vien vēlaties. Tas **atjaunina** to, kas jau ir, nevis veido kopijas, tāpēc to
ir droši palaist atkārtoti pēc jaunināšanas — un, ja jums ir vairāki pļāvēji, katrs iegūst savu informācijas
paneli, kas nosaukts pļāvēja vārdā.

---

## Informācijas panelis, ko tas izveido

Sensori, vadīklas un — augšā — pati Toolkit cilne **Tālvadība**: tiešraides kamera ar kursorsviru virsū, ceļā
svarīgā telemetrija, gaismas un tie paši pļaušanas augstuma un asmeņu vadīklas, ko iegūstat Toolkit. Uz
staciju un Atcelt darbojas braukšanas laikā, un **Stop** iziet no tālvadības, nevis atstāj pļāvēju tajā.

> ### ⚠️ Asmeņi un kamera
> Tāpat kā Toolkit, tālvadības braukšana ir atbloķēta tikai tad, kamēr pienāk tiešraides kameras attēls,
> un asmeņi paši apstājas, ja tas apstājas. Skatiet
> **[Drošība un atruna](Safety-and-Disclaimer-lv)**.

### Ja Home Assistant sasniedzat pa HTTPS

Pārlūks nerādīs `http` lapu `https` lapas iekšpusē — to nekādi nevar apiet, un nav iestatījuma, kas to
mainītu. Tāpēc, ja jūsu Home Assistant tiek publicēts pa `https` (DDNS nosaukums, reversais starpniekserveris,
Nabu Casa), tālvadības kartīte izmanto jūsu **ārpusmājas saiti**, kas ir `https`. Toolkit to izdomā pats,
pajautājot Home Assistant, kā tas tiek sasniegts.

Ja **Ārpusmājas piekļuve** ir izslēgta, nav nekādas `https` adreses, ko izmantot, tāpēc kartīte tiek izlaista
un iestatīšanas atskaite pasaka, kāpēc. Viss pārējais — sensori, pogas, pļaušanas augstums — turpina
darboties. Ieslēdziet ārpusmājas piekļuvi atpakaļ, un kartīte atgriežas pati.

---

## Tālruņa paziņojumi

Kad ir ieslēgts **Publicēt uz Home Assistant**, Toolkit sūta katru pļāvēja kustību kā push paziņojumu jūsu tālruņa Home Assistant lietotnē: sākta pļaušana, sasniegta pļaušanai izvēlēta zona un sākta tās pļaušana (zonas, kurām tas pa ceļam tikai brauc cauri, netiek paziņotas), zona pabeigta, gaitas atskaites punkti, pļaušana pabeigta ar kopsummām, atgriežas uz staciju, atpakaļ stacijā, pilnībā uzlādēts, pauzē, kļūdas ar kļūmes nosaukumu, iestrēdzis, pacelts, bezsaistē — un to, ko izdarīja pats Toolkit (plānota palaišana, automātiska atsākšana, RTK vai savienojuma sarga pauze, uz staciju pie zema akumulatora, drošības apturēšana). Katra ziņa nosauc pļāvēju, tāpēc flotei lasāms «Johnny 5: atpakaļ stacijā, lādējas (62%)».

Tie iet caur pašu Home Assistant uz katru tālruni ar Home Assistant Companion lietotni (papildinājumā piekļuves pilnvara nav vajadzīga). Sadaļā **Iestatījumi → Home Assistant → Tālruņa paziņojumi** izvēlaties tālruņus, ieslēdzat vai izslēdzat četras notikumu grupas, iestatāt gaitas atskaites punktus un pilnas uzlādes līmeni un nospiežat **Nosūtīt testa paziņojumu**, lai precīzi redzētu, ko Home Assistant atbildēja.

**Katram paziņojumam ir savs slēdzis** (v2.2.0). **Izvēlēties paziņojumus…** atver pilnu sarakstu ar 66 ziņām, ko Toolkit var nosūtīt — pa vienai rindai katrai ziņai, ne tikai četras grupas — katrai ar ieslēgšanas/izslēgšanas slēdzi, precīzu tekstu, ko rādīs tālrunis, un pogu **Testēt**, kas tūlīt nosūta tieši šo ziņu uz jūsu tālruņiem. Katrai grupai ir «Visus ieslēgt» / «Visus izslēgt», ir «Noklusējumi» un meklēšanas lodziņš; skaitlis blakus pogai rāda, cik no tiem ir ieslēgti. Tas ir viens saraksts visam kontam, saglabāts Toolkit, tāpēc katrā pārlūkā tas ir vienāds. Ziņu nosūta tikai tad, ja ir ieslēgti Push paziņojumi, ir ieslēgta tās grupa un ir ieslēgts tās paša slēdzis; notikuma entītija joprojām nostrādā par katru notikumu. Ziņas, to darbību pogas un piemēru teksti pienāk valodā, kas iestatīta sadaļā «Iestatījumi». Pogas **Pauze, Turpināt, Uz staciju, Atcelt uzdevumu un Notīrīt kļūdu** ir uz paziņojuma un izmanto to pašu komandu ceļu kā paneļa pogas, tāpēc tām nepieciešams **Atļaut Home Assistant vadīt pļāvēju**. Katrs notikums arī izraisa Home Assistant **notikuma entītiju** katram pļāvējam jūsu automatizācijām un skaļruņu paziņojumiem.

Tiek sūtītas arī paša pļāvēja ziņas — konstatēts lietus, uzlādes novirze, ģeožoga bloķēšana, jauna programmaparatūra, tā paša plānotais starts, stacijā kļūdas dēļ — katra ar savu rindu sarakstā, tai grupā, kurai tā pieder.

Paziņojumi nav atkarīgi no notikumu žurnāla: tie tiek sūtīti arī tad, ja «Reģistrēt notikumus» ir izslēgts.

---

## Sākt no jauna — Dzēst datus

Blakus iestatīšanai ir **Dzēst datus**. Tas noņem visu, ko Toolkit ielika Home Assistant vidē — MQTT
integrāciju, šī pļāvēja informācijas paneli (un tā veco kameras entītiju, ja tāda jums vēl ir), Lawn apgabalu,
tā izveidoto pierakstīšanos un Mosquitto papildinājumu —, pēc tam notīra jūsu iekārtā saglabātos brokera
iestatījumus, adresi un marķieri. Tas vispirms pajautā un precīzi uzskaita, ko noņems.

Jūsu pļāvējs, tā kartes un vēsture nekad netiek aiztiktas, un nekas cits Home Assistant vidē netiek aiztikts.
Ja vēlaties, lai tiek noņemts arī informācijas panelis, pievienojiet pļāvēju pirms lietošanas — tie ir nosaukti
konkrēta pļāvēja vārdā, tāpēc tas var tos atrast tikai tad, kad kāds ir pievienots.

## Problēmas?

**"Home Assistant already has an MQTT integration…"** — Home Assistant atļauj tikai vienu MQTT integrāciju,
un neviena no jūsu pļāvēja entītijām neatnāca caur to, kas tam ir, tāpēc tā norāda uz citu brokeri. Noņemiet
to sadaļā **Settings → Devices & Services → MQTT** un nospiediet iestatīšanu vēlreiz. Ja tikko ieslēdzāt
plūsmu, vispirms uzgaidiet dažas sekundes un mēģiniet vēlreiz.

**Home Assistant vidē nekas neparādās** — pārbaudiet, vai **Publicēt uz Home Assistant** ir ieslēgts un panelis
rāda, ka savienojums izveidots. Brokera adrese, lietotājvārds un parole ir ierastie vaininieki.

**Pogu un slēdžu nav** — **Atļaut Home Assistant vadīt pļāvēju** ir izslēgts. Kad tas ir izslēgts, tie vispār
netiek publicēti, tāpēc Home Assistant vidē nav ko atrast.

**"Home Assistant rejected the token"** — marķierus var atsaukt, un tie nepārdzīvo dažas atjaunošanas.
Izveidojiet jaunu un ielīmējiet to vēlreiz.

**"Not connected. Check the address, port, username and password."** — parasti brokera pierakstīšanās ir
izdzēsta Home Assistant vidē. Nospiediet **Iestatīt Home Assistant** vēlreiz: tas pamana, ka pierakstīšanās
vairs nedarbojas, izveido jaunu un atkal izveido savienojumu. Jūsu paša brokeris nekad netiek aiztikts.

Vairāk sadaļā **[Problēmu novēršana](Troubleshooting-lv)**.
