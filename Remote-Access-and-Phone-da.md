🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Fjernadgang og din telefon

To forskellige ting, der ofte forveksles:

1. **På dit eget Wi-Fi** — nå Toolkit på `http://<computer-IP>:8787`. Virker uden videre,
   intet forlader dit netværk.
2. **Væk hjemmefra** — et gratis, sikkert link, der virker overalt fra, med **ingen konto at
   oprette, ingen routeropsætning og ingen portviderestilling**.

## På dit hjemme-Wi-Fi

Find adressen på den computer, der kører Toolkit:

| OS | Sådan |
|---|---|
| Windows | `ipconfig` i PowerShell → **IPv4 Address** |
| macOS |  → Systemindstillinger → Wi-Fi → Detaljer |
| Linux | `hostname -I` eller `ip addr` |
| Home Assistant | IP-adressen på din Home Assistant-maskine |

Så på din telefon (samme Wi-Fi): `http://<den-IP>:8787`.

Hvis den ikke vil forbinde, er det næsten altid **firewallen** på værten — se
**[Fejlfinding](Troubleshooting-da)**.

## Væk hjemmefra — det permanente link

Under **[Indstillinger](Settings-Tab-da)** → telefon og fjernadgang giver Toolkit dig et link, der
virker overalt fra via internettet.

- **Permanent.** Adressen **er den samme**, efter at plæneklipperen eller Toolkit genstarter. (I
  ældre versioner skiftede adressen ved hver genstart, og det var det, der fik gemte QR-koder til at holde
  op med at virke. Det er rettet.)
- **Verificeret, før det vises.** Toolkit tjekker, at linket faktisk forbinder, før QR-koden
  vises — så du scanner aldrig et dødt link.
- **Ingen konto, ingen routerændringer.** Din computer ringer *ud*; intet portviderestilles.
- **Stadig bag din dashboard-adgangskode.** Linket fjerner ikke godkendelsen.

## Sådan slår du adgang væk hjemmefra fra

Nogle vil hellere have, at Toolkit **kun** kan nås fra deres eget netværk — for eksempel hvis
du allerede bruger en VPN til at komme hjem. Der er en kontakt til det, lige ved siden af **QR**-knappen i
linjen øverst på dashboardet, mærket **Adgang hjemmefra**. Den er **slået til** som standard.

**Hvad "fra" faktisk gør.** Den skjuler ikke bare linket — den **lukker tunnelen væk hjemmefra
ned**. Adressen `mower-xxxx.lymowtk.cc` holder op med at virke for alle, også dig, og intet af
dit kan nås fra internettet. Telefon-QR'en giver så din hjemmeadresse
(`http://your-ip:8787`) og intet andet.

**En VPN virker stadig.** Med kontakten slået fra kan du stadig nå Toolkit via en VPN, fordi en VPN
sætter din telefon på dit hjemmenetværk — hjemmeadressen virker bare, uden ekstra opsætning.

**Du kan ikke slå den fra, mens du er væk.** Hvis du ser dashboardet *gennem* linket væk hjemmefra,
er kontakten grå, så du ikke ved et uheld afskærer din egen forbindelse. Gør det hjemmefra
eller via din VPN.

**At slå den til igen virker overalt fra** — linket væk hjemmefra kommer tilbage af sig selv inden for få sekunder.

**Hvad mærket ved siden af kontakten betyder.** ✅ fjernlinket er oppe. ⌛ **Starter** — det er ved at forbinde. Et rødt ❌ kommer med en kort grund: **Nøgle afvist af relæet — registrerer igen** heler sig selv inden for cirka 30 sekunder. **Adressen bruges af et andet Toolkit på denne konto** betyder, at et andet Toolkit logget ind på samme Lymow-konto — for eksempel et Home Assistant-add-on og en pc — allerede holder din adresse; kun ét kan ad gangen, og dette tjekker igen hvert 30. sekund og tager over, når det andet forsvinder. **Tager adressen tilbage fra en gammel kopi af dette Toolkit** betyder, at en tunnel, som den forrige version efterlod på denne computer, stadig holdt adressen, og den nye version tager den tilbage, hvilket tager et par sekunder. **Relæet afviste denne adresse — registrerer igen** betyder, at der ikke er nogen bag adressen, og relæet endnu ikke kender dette Toolkits nøgle til den; det registrerer sig selv igen. **Relæet kan ikke nås** betyder, at denne computer ikke kan nå relæserveren lige nu. **Tjenesten kører ikke** betyder, at adgang udefra er slået fra, eller at dens hjælper ikke kører på denne computer.

**Det huskes.** Indstillingen overlever genstarter, genopstart og opdateringer. Slår du den fra, forbliver den
slået fra, indtil du slår den til igen.

## Føj det til din telefons hjemmeskærm

1. Åbn Toolkit på din telefon — scan **QR-koden** i Indstillinger, eller indtast adressen.
2. Brug din browsers **Føj til hjemmeskærm**:
   - **iPhone/iPad (Safari):** Del-knappen → *Føj til hjemmeskærm*
   - **Android (Chrome):** ⋮-menuen → *Føj til startskærm* / *Installer app*
3. Nu opfører det sig som et app-ikon — fuld skærm, ingen browserramme.

Scan QR-koden én gang, og gem den. Den bliver ved med at virke.

## 🔒 Sikkerhed — læs venligst denne del

Linket væk hjemmefra gør dit dashboard tilgængeligt **fra internettet**. Det er stadig
beskyttet af din dashboard-adgangskode, men den adgangskode er nu det eneste mellem
internettet og en maskine med knive.

- **Brug en stærk, unik dashboard-adgangskode.** Ikke en, du bruger andre steder.
- **Kun LAN eller en VPN er sikrere.** Hvis du aldrig reelt har brug for adgang væk hjemmefra, så lad være med at slå
  fjernlinket til. Er du tryg ved en VPN ind på dit hjemmenetværk, er det den
  sikreste mulighed af alle.
- **Slå det fra, når du ikke har brug for det.** Brug kontakten **Adgang hjemmefra** ved siden af QR-
  knappen (se [ovenfor](#turning-away-from-home-access-off)) — fra lukker tunnelen ned
  helt, og en VPN får dig stadig ind.
- **Forkerte adgangskoder er hastighedsbegrænset.** Fem mislykkede logins låser den enhed ude i 15
  minutter. Det er pr. enhed, så en, der gætter på dit link væk hjemmefra, kan ikke låse *dig* ude.
- **Enhver med linket og din adgangskode kan styre din plæneklipper.** Behandl det derefter.

Der er ingen delt konto og ingen tredjepartstjeneste, der har dine Lymow-legitimationsoplysninger — 
linket tunnelerer bare til *dit* Toolkit — men eksponeringen er reel, så sørg for, at adgangskoden tæller.

### Sådan slår du det fra

Slå fjernlinket fra under **[Indstillinger](Settings-Tab-da)**. På Linux og macOS kan du også helt springe
installationen af hjælpeprogrammet over ved installationstidspunktet:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

LAN-adgang er upåvirket uanset hvad.

## Har jeg brug for det til planlægning?

**Nej.** Tidsplaner udløses fra den computer, der kører Toolkit, uanset om du kan se
dashboardet eller ej. Fjernadgang er udelukkende, så *du* kan se det og trykke på knapper andre steder fra.

## Fejlfinding

**QR-koden eller linket vises ikke.**
Det kommer frem, når du er logget ind på din Lymow-konto, og først når Toolkit har
verificeret, at linket forbinder. Giv det et øjeblik efter opstart.

Hvis telefonskærmen bliver ved med kun at vise din **hjemme-WiFi-adresse** (`http://192.168.x.x:8787`),
så læs, hvad der står nedenunder — fra **v1.46.3** fortæller den dig, om hjælpeprogrammet til adgang væk hjemmefra
stadig downloader, eller hvorfor adgang væk hjemmefra ikke kan starte.

Det hjælpeprogram er inkluderet på Windows, Docker og Home Assistant og downloades på **Linux og
macOS**. Hvis den download ikke blev færdig, da du installerede, kunne adgang væk hjemmefra aldrig starte —
på versioner før v1.46.3 helt uden en besked. **Opdater til v1.46.3 eller nyere**: Toolkit
installerer selv hjælpeprogrammet ved opstart og hver gang, du slår adgang væk hjemmefra til igen. Intet at
installere manuelt.

For at tjekke direkte, på Toolkit-maskinen:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` betyder, at hjælpeprogrammet er fint, og at problemet er et andet sted; `missing`, `broken` eller `failed` er
selve hjælpeprogrammet. Installationsprogrammet skriver også, hvad det gjorde, til `vendor/cloudflared/install.log`
inde i din Toolkit-mappe.

**Det virkede, nu gør det ikke.**
Tjek, at Toolkit stadig kører, og at maskinen har internet. Hvis din internetforbindelse
blev afbrudt, genetableres linket af sig selv, når den er tilbage.

**Jeg vil helst slet ikke bruge det.**
Se "Sådan slår du det fra" ovenfor — LAN-adgang virker stadig fint.

Mere i **[Fejlfinding](Troubleshooting-da)**.
