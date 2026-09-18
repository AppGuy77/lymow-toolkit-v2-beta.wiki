🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Attālā piekļuve un jūsu tālrunis

Divas dažādas lietas, ko bieži jauc:

1. **Savā Wi-Fi tīklā** — sasniedziet toolkit adresē `http://<datora-IP>:8787`. Darbojas uzreiz,
   nekas nepamet jūsu tīklu.
2. **Ārpus mājām** — bezmaksas droša saite, kas darbojas no jebkuras vietas, **bez konta izveides,
   bez maršrutētāja iestatīšanas un bez portu pāradresācijas**.

## Jūsu mājas Wi-Fi tīklā

Atrodiet tā datora adresi, kurā darbojas toolkit:

| OS | Kā |
|---|---|
| Windows | `ipconfig` PowerShell logā → **IPv4 Address** |
| macOS |  → System Settings → Wi-Fi → Details |
| Linux | `hostname -I` vai `ip addr` |
| Home Assistant | jūsu Home Assistant iekārtas IP |

Pēc tam tālrunī (tajā pašā Wi-Fi tīklā): `http://<šis-IP>:8787`.

Ja neizdodas izveidot savienojumu, gandrīz vienmēr vainīgs ir **ugunsmūris** resursdatorā — skatiet
**[Problēmu novēršanu](Troubleshooting-lv)**.

## Ārpus mājām — pastāvīgā saite

Sadaļā **[Iestatījumi](Settings-Tab-lv)** → tālrunis un attālā piekļuve toolkit dod jums saiti, kas
darbojas no jebkuras vietas internetā.

- **Pastāvīga.** Adrese **paliek nemainīga** pēc pļāvēja vai toolkit restartēšanas. (Vecākās versijās
  adrese mainījās ik pēc pārstartēšanas, kas lika saglabātajiem QR kodiem pārstāt darboties. Tas ir
  novērsts.)
- **Pārbaudīta pirms parādīšanas.** Toolkit pārbauda, vai saite tiešām izveido savienojumu, pirms parāda
  QR kodu — tāpēc jūs nekad nenoskenējat mirušu saiti.
- **Bez konta, bez maršrutētāja izmaiņām.** Jūsu dators zvana *uz āru*; nekas netiek pāradresēts pa portu.
- **Joprojām aiz jūsu informācijas paneļa paroles.** Saite nenoņem autentifikāciju.

## Kā izslēgt piekļuvi ārpus mājām

Daži cilvēki labprātāk vēlas, lai toolkit būtu sasniedzams **tikai** no viņu sava tīkla — piemēram, ja
jūs jau lietojat VPN, lai piekļūtu mājām. Tam ir slēdzis tieši blakus **QR** pogai joslā informācijas
paneļa augšā, ar nosaukumu **Attālā piekļuve**. Pēc noklusējuma tas ir **ieslēgts**.

**Ko «izslēgts» patiešām dara.** Tas ne tikai paslēpj saiti — tas **noslēdz ārpusmājas tuneli**. Adrese
`mower-xxxx.lymowtk.cc` pārstāj darboties visiem, tostarp jums, un nekas no jūsu iekārtas nav sasniedzams
no interneta. Tālruņa QR tad dod jūsu mājas adresi (`http://your-ip:8787`) un neko citu.

**VPN joprojām darbojas.** Ar izslēgtu slēdzi jūs joprojām varat sasniegt toolkit pa VPN, jo VPN
novieto jūsu tālruni jūsu mājas tīklā — mājas adrese vienkārši darbojas, bez papildu iestatīšanas.

**Jūs nevarat to izslēgt, kamēr esat prom.** Ja skatāties informācijas paneli *caur* ārpusmājas saiti,
slēdzis ir pelēkots, tāpēc jūs nevarat nejauši nogriezt paši savu savienojumu. Dariet to no mājām vai pa
savu VPN.

**Ieslēgšana atpakaļ darbojas no jebkuras vietas** — ārpusmājas saite atgriežas pati dažu sekunžu laikā.

**Ko nozīmē zīme pie slēdža.** ✅ attālā saite darbojas. ⌛ **Sāk** — tā veido savienojumu. Sarkans ❌ nāk ar īsu iemeslu: „**Relejs noraidīja atslēgu — reģistrē atkal**“ apmēram 30 sekunžu laikā sakārtojas pats. „**Adresi izmanto cits šī konta Toolkit**“ nozīmē, ka otrs Toolkit, kas pierakstījies tajā pašā Lymow kontā — piemēram, Home Assistant papildinājums un dators —, jau tur jūsu adresi; vienlaikus to var turēt tikai viens, un šis pārbauda atkal katras 30 sekundes un pārņem, kad otrs pazūd. „**Adrese tiek atgūta no šī Toolkit vecās kopijas** nozīmē, ka iepriekšējās versijas šajā datorā atstātais tunelis joprojām turēja adresi un jaunā versija to atgūst, kas aizņem dažas sekundes. **Relejs noraidīja šo adresi — reģistrējas atkārtoti** nozīmē, ka aiz adreses neviena nav un relejs vēl nepazīst šī Toolkit atslēgu tai; tas pats reģistrējas atkārtoti. **Relejs nav sasniedzams**“ nozīmē, ka šis dators šobrīd nevar sasniegt releja serveri. „**Pakalpojums nedarbojas**“ nozīmē, ka attālā piekļuve ir izslēgta vai tās palīgprogramma šajā datorā nedarbojas.

**Tas tiek atcerēts.** Iestatījums pārdzīvo restartēšanu, pārstartēšanu un atjauninājumus. Ja to izslēdzat,
tas paliek izslēgts, līdz to ieslēdzat atpakaļ.

## Pievienojiet to tālruņa sākuma ekrānam

1. Atveriet toolkit savā tālrunī — noskenējiet **QR kodu** iestatījumos vai ievadiet adresi.
2. Izmantojiet pārlūka **Pievienot sākuma ekrānam**:
   - **iPhone/iPad (Safari):** koplietošanas poga → *Add to Home Screen*
   - **Android (Chrome):** ⋮ izvēlne → *Add to Home screen* / *Install app*
3. Tagad tas uzvedas kā lietotnes ikona — pilnekrāna režīmā, bez pārlūka apmales.

Noskenējiet QR vienreiz un saglabājiet to. Tas turpinās darboties.

## 🔒 Drošība — lūdzu, izlasiet šo daļu

Ārpusmājas saite padara jūsu informācijas paneli sasniedzamu **no interneta**. To joprojām aizsargā
jūsu informācijas paneļa parole, taču šī parole tagad ir vienīgais, kas atrodas starp internetu un
mašīnu ar asmeņiem.

- **Izmantojiet spēcīgu, unikālu informācijas paneļa paroli.** Tādu, ko nelietojat nekur citur.
- **Tikai LAN vai VPN ir drošāk.** Ja jums nekad reāli nav vajadzīga piekļuve ārpus mājām, neieslēdziet
  attālo saiti. Ja jums ir ērti ar VPN uz jūsu mājas tīklu, tā ir pati drošākā iespēja.
- **Izslēdziet to, kad tā nav vajadzīga.** Izmantojiet slēdzi **Attālā piekļuve** blakus QR pogai
  (skatiet [augstāk](#turning-away-from-home-access-off)) — izslēgts pilnībā noslēdz tuneli, un VPN
  joprojām ļauj piekļūt.
- **Nepareizām parolēm ir ātruma ierobežojums.** Piecas neveiksmīgas pierakstīšanās bloķē to ierīci uz
  15 minūtēm. Tas ir katrai ierīcei atsevišķi, tāpēc kāds, kas minina jūsu ārpusmājas saiti, nevar
  bloķēt *jūs* ārā.
- **Ikviens, kam ir saite un jūsu parole, var vadīt jūsu pļāvēju.** Izturieties pret to atbilstoši.

Nav ne koplietota konta, ne trešās puses pakalpojuma, kas glabātu jūsu Lymow akreditācijas datus — saite
tikai tunelē uz *jūsu* toolkit —, bet apdraudējums ir reāls, tāpēc padariet paroli nozīmīgu.

### Kā to izslēgt

Izslēdziet attālo saiti sadaļā **[Iestatījumi](Settings-Tab-lv)**. Linux un macOS jūs varat arī vispār izlaist
palīga instalēšanu instalēšanas laikā:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

LAN piekļuve netiek ietekmēta nevienā gadījumā.

## Vai man tas ir vajadzīgs plānošanai?

**Nē.** Grafiki tiek izpildīti no datora, kurā darbojas toolkit, neatkarīgi no tā, vai redzat informācijas
paneli vai ne. Attālā piekļuve ir tikai tāpēc, lai *jūs* varētu to apskatīt un spiest pogas no citurienes.

## Problēmu novēršana

**QR kods vai saite neparādās.**
Tas parādās, tiklīdz esat pierakstījies savā Lymow kontā, un tikai pēc tam, kad toolkit ir pārbaudījis, ka
saite izveido savienojumu. Dodiet tam brīdi pēc palaišanas.

Ja tālruņa ekrānā joprojām redzama tikai jūsu **mājas WiFi adrese** (`http://192.168.x.x:8787`), izlasiet,
kas rakstīts zem tās — sākot ar **v1.46.3**, tas pasaka, vai attālās piekļuves palīgs joprojām tiek
lejupielādēts, vai kāpēc attālā piekļuve nevar sākties.

Šis palīgs ir iekļauts Windows, Docker un Home Assistant, un tiek lejupielādēts uz **Linux un macOS**. Ja
šī lejupielāde nepabeidzās, kad instalējāt, attālā piekļuve nekad nevarēja sākties — versijās pirms v1.46.3
bez jebkāda ziņojuma. **Atjauniniet uz v1.46.3 vai jaunāku**: toolkit pats instalē palīgu palaišanas laikā
un katru reizi, kad ieslēdzat attālo piekļuvi atpakaļ. Nekas nav jāinstalē ar roku.

Lai pārbaudītu tieši, toolkit iekārtā:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` nozīmē, ka palīgs ir kārtībā un problēma ir kaut kur citur; `missing`, `broken` vai `failed` ir pats
palīgs. Instalētājs arī ieraksta, ko tas izdarīja, failā `vendor/cloudflared/install.log` jūsu toolkit mapē.

**Tas darbojās, tagad nedarbojas.**
Pārbaudiet, vai toolkit joprojām darbojas un vai iekārtai ir internets. Ja jūsu interneta savienojums
pazuda, saite atjaunojas pati, tiklīdz tas atgriežas.

**Es labāk to nelietotu vispār.**
Skatiet «Kā to izslēgt» augstāk — LAN piekļuve joprojām darbojas labi.

Vairāk sadaļā **[Problēmu novēršana](Troubleshooting-lv)**.
