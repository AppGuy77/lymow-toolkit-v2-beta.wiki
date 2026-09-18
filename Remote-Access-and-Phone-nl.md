🌐 [🇬🇧 English](Remote-Access-and-Phone) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Toegang op afstand en je telefoon

Twee verschillende dingen die vaak door elkaar worden gehaald:

1. **Op je eigen Wi-Fi** — open de Toolkit via `http://<computer-IP>:8787`. Werkt meteen,
   niets verlaat je netwerk.
2. **Buitenshuis** — een gratis beveiligde link die overal werkt, **zonder account aan te
   maken, zonder routerinstellingen en zonder port forwarding**.

## Op je thuis-Wi-Fi

Zoek het adres op van de computer waarop de Toolkit draait:

| OS | Hoe |
|---|---|
| Windows | `ipconfig` in PowerShell → **IPv4 Address** |
| macOS |  → Systeeminstellingen → Wi-Fi → Details |
| Linux | `hostname -I` of `ip addr` |
| Home Assistant | het IP-adres van je Home Assistant-machine |

Daarna op je telefoon (zelfde Wi-Fi): `http://<dat-IP>:8787`.

Als het niet wil verbinden, is het bijna altijd de **firewall** op de hostcomputer — zie
**[Problemen oplossen](Troubleshooting-nl)**.

## Buitenshuis — de permanente link

In **[Instellingen](Settings-Tab-nl)** → telefoon en toegang op afstand geeft de Toolkit je een link die
overal via internet werkt.

- **Permanent.** Het adres **blijft hetzelfde** na een herstart van de maaier of de Toolkit. (In
  oudere versies veranderde het adres bij elke herstart, en daardoor werkten opgeslagen QR-codes niet
  meer. Dat is opgelost.)
- **Gecontroleerd voordat hij wordt getoond.** De Toolkit controleert of de link echt verbindt voordat
  hij de QR-code laat zien — je scant dus nooit een dode link.
- **Geen account, geen routerwijzigingen.** Je computer belt *naar buiten*; er wordt niets doorgestuurd via poorten.
- **Nog steeds achter je dashboardwachtwoord.** De link haalt de aanmelding niet weg.

## Toegang van buitenshuis uitzetten

Sommige mensen willen liever dat de Toolkit **alleen** vanaf hun eigen netwerk bereikbaar is — bijvoorbeeld als
je al een VPN gebruikt om thuis te komen. Daar is een schakelaar voor, direct naast de **QR**-knop in de
balk bovenaan het dashboard, met het label **Toegang onderweg**. Hij staat standaard **aan**.

**Wat „uit” echt doet.** Het verbergt niet alleen de link — het **zet de tunnel voor buitenshuis
uit**. Het adres `mower-xxxx.lymowtk.cc` werkt voor niemand meer, ook niet voor jou, en niets van
jou is nog vanaf internet bereikbaar. De telefoon-QR geeft dan je thuisadres
(`http://your-ip:8787`) en verder niets.

**Een VPN werkt nog steeds.** Met de schakelaar uit kun je de Toolkit nog altijd via een VPN bereiken, omdat een VPN
je telefoon op je thuisnetwerk zet — het thuisadres werkt dan gewoon, zonder extra instellingen.

**Je kunt hem niet uitzetten terwijl je van huis bent.** Als je het dashboard *via* de link voor buitenshuis
bekijkt, is de schakelaar grijs, zodat je niet per ongeluk je eigen verbinding afsnijdt. Doe het vanuit
huis, of via je VPN.

**Weer aanzetten werkt overal** — de link voor buitenshuis komt binnen een paar seconden vanzelf terug.

**Wat het teken naast de schakelaar betekent.** ✅ de link voor onderweg werkt. ⌛ **Starten** — hij maakt verbinding. Een rood ❌ komt met een korte reden: **Sleutel geweigerd door de relay — opnieuw registreren** herstelt zichzelf binnen ongeveer 30 seconden. **Adres in gebruik door een andere Toolkit op dit account** betekent dat een tweede toolkit die met hetzelfde Lymow-account is ingelogd — bijvoorbeeld een Home Assistant-add-on en een pc — je adres al vasthoudt; er kan er maar één tegelijk, en deze probeert het elke 30 seconden opnieuw en neemt het over zodra de andere verdwijnt. **Adres wordt teruggenomen van een oude kopie van deze Toolkit** betekent dat een tunnel die de vorige versie op deze computer heeft achtergelaten het adres nog vasthield en de nieuwe versie het nu terugneemt, wat een paar seconden duurt. **De relay heeft dit adres geweigerd — opnieuw registreren** betekent dat er niemand achter het adres zit en de relay de sleutel van deze Toolkit daarvoor nog niet kent; hij registreert zich vanzelf opnieuw. **Relay niet bereikbaar** betekent dat deze computer de relayserver nu niet kan bereiken. **Service draait niet** betekent dat toegang onderweg uit staat, of dat de helper ervan niet draait op deze computer.

**Het wordt onthouden.** De instelling overleeft herstarts, reboots en updates. Zet je hem uit, dan blijft hij
uit tot je hem weer aanzet.

## Zet hem op het beginscherm van je telefoon

1. Open de Toolkit op je telefoon — scan de **QR-code** in Instellingen, of typ het adres.
2. Gebruik **Zet op beginscherm** van je browser:
   - **iPhone/iPad (Safari):** Deel-knop → *Zet op beginscherm*
   - **Android (Chrome):** ⋮-menu → *Toevoegen aan startscherm* / *App installeren*
3. Het gedraagt zich nu als een app-icoon — volledig scherm, zonder browserranden.

Scan de QR één keer en sla hem op. Hij blijft werken.

## 🔒 Beveiliging — lees dit stuk alsjeblieft

De link voor buitenshuis maakt je dashboard bereikbaar **vanaf internet**. Het is nog steeds
beschermd door je dashboardwachtwoord, maar dat wachtwoord is nu het enige dat tussen het
internet en een machine met messen staat.

- **Gebruik een sterk, uniek dashboardwachtwoord.** Niet een dat je ergens anders ook gebruikt.
- **Alleen LAN of een VPN is veiliger.** Als je eigenlijk nooit toegang van buitenshuis nodig hebt, zet
  de link op afstand dan niet aan. Als je vertrouwd bent met een VPN naar je thuisnetwerk, is dat de
  veiligste optie van allemaal.
- **Zet hem uit als je hem niet nodig hebt.** Gebruik de schakelaar **Toegang onderweg** naast de QR-knop
  (zie [hierboven](#turning-away-from-home-access-off)) — uit zet de tunnel helemaal
  uit, en met een VPN kom je er nog steeds in.
- **Verkeerde wachtwoorden worden afgeremd.** Vijf mislukte logins sluiten dat apparaat 15
  minuten buiten. Het geldt per apparaat, dus iemand die op je link voor buitenshuis zit te gokken kan *jou* niet buitensluiten.
- **Iedereen met de link en je wachtwoord kan je maaier besturen.** Behandel hem daarnaar.

Er is geen gedeeld account en geen externe dienst die je Lymow-inloggegevens bewaart — de
link tunnelt gewoon naar *jouw* Toolkit — maar de blootstelling is echt, dus zorg dat het wachtwoord telt.

### Uitzetten

Zet de link op afstand uit in **[Instellingen](Settings-Tab-nl)**. Op Linux en macOS kun je het installeren
van de helper ook helemaal overslaan tijdens de installatie:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

LAN-toegang blijft in beide gevallen gewoon werken.

## Heb ik dit nodig voor de planning?

**Nee.** Schema's gaan af vanaf de computer waarop de Toolkit draait, of je het dashboard nu kunt zien
of niet. Toegang op afstand is er puur voor *jou*, om ernaar te kijken en van elders op knoppen te drukken.

## Problemen oplossen

**De QR-code of link verschijnt niet.**
Die verschijnt zodra je bent ingelogd op je Lymow-account, en pas nadat de Toolkit heeft
gecontroleerd dat de link verbindt. Geef het even de tijd na het opstarten.

Als het telefoonscherm alleen je **thuis-WiFi-adres** (`http://192.168.x.x:8787`) blijft tonen,
lees dan wat eronder staat — vanaf **v1.46.3** vertelt hij je of de helper voor toegang van buitenshuis
nog aan het downloaden is, of waarom toegang van buitenshuis niet kan starten.

Die helper zit ingebouwd op Windows, Docker en Home Assistant, en wordt gedownload op **Linux en
macOS**. Als die download bij het installeren niet is afgerond, kon toegang van buitenshuis nooit starten —
op versies vóór v1.46.3 zonder enige melding. **Werk bij naar v1.46.3 of nieuwer**: de Toolkit
installeert de helper dan zelf bij het opstarten en elke keer dat je toegang van buitenshuis weer aanzet. Niets
met de hand te installeren.

Om het direct te controleren, op de computer met de Toolkit:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` betekent dat de helper in orde is en het probleem ergens anders zit; `missing`, `broken` of `failed` is
de helper zelf. Het installatieprogramma schrijft ook wat het heeft gedaan naar `vendor/cloudflared/install.log`
in je Toolkit-map.

**Het werkte, en nu niet meer.**
Controleer of de Toolkit nog draait en of de computer internet heeft. Als je internetverbinding
is weggevallen, herstelt de link zichzelf zodra die terug is.

**Ik gebruik hem liever helemaal niet.**
Zie „Uitzetten” hierboven — LAN-toegang blijft gewoon werken.

Meer in **[Problemen oplossen](Troubleshooting-nl)**.
