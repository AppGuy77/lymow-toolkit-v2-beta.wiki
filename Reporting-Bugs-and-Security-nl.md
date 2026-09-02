🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Bugs en beveiligingsproblemen melden

## 🐞 Een bug gevonden, of wil je een functie?

**[Open een issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
er is een formulier dat je er stap voor stap doorheen leidt.

### Wat een melding echt oplosbaar maakt

1. **Je versie** — te zien in de kop van het dashboard.
2. **Je platform** — Windows `.msi`, macOS, Linux, Docker of de Home Assistant-add-on.
3. **Wat je verwachtte** versus **wat er gebeurde**, en ongeveer wanneer.
4. **Het Gebeurtenislogboek.** Ga naar **[Geavanceerde gegevens](Advanced-Data-Tab-nl)** → Gebeurtenislogboek → **📋 Kopiëren**,
   over de periode waarin het misging. Dit is veruit het nuttigste wat je kunt bijvoegen.
5. Bij problemen met RTK, de verbinding of "hij ging offline": een **export van het RTK-logboek** (CSV of TXT) en het
   **uitvallogboek** uit de Verbindingskaart ⚙️ — zie
   **[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**.

### ⚠️ Voordat je iets openbaar plakt

> **Zet er nooit in:**
> - het **e-mailadres of wachtwoord van je Lymow-account**
> - **ruwe kaart- of GPS-gegevens** — je kaart is de **grens van je perceel**, en coördinaten
>   verraden precies waar je woont
> - screenshots waarop je adres, je straat of herkenbare omgeving te zien is
>
> Het issue-formulier heeft een privacyvinkje als geheugensteuntje. Vervaag of snij kaartscreenshots bij, en
> beschrijf locaties relatief ("de verste hoek voorbij het schuurtje") in plaats van met coördinaten.

Als een beheerder gegevens op coördinaatniveau nodig heeft om iets te onderzoeken, vraagt hij er
privé om.

---

## 🔒 Een beveiligingslek gevonden?

**Meld het privé. Nooit in een openbaar issue.**

👉 **[Meld een beveiligingslek](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Dat opent een **privé beveiligingsadvies** dat alleen de beheerder kan zien. De volledige voorwaarden staan in
het
**[beveiligingsbeleid](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)** van de repository,
dat het volgende behandelt:

- **Ondersteunde versies** — de nieuwste release
- Een streeftijd van **7 dagen voor een bevestiging**
- **Gecoördineerde openbaarmaking** — tijd om het op te lossen voordat de details openbaar worden
- **Safe harbor** voor onderzoek te goeder trouw
- **Reikwijdte** — wat er wel en niet onder valt
- **Richtlijnen voor beheerders** — hoe je de Toolkit veilig draait

**Plaats alsjeblieft geen werkende exploits openbaar.** Deze software bestuurt een machine met messen in
de tuinen van mensen; een openbare exploit brengt echte gebruikers in gevaar voordat een oplossing hen kan bereiken.

---

## 💬 Gewoon een vraag?

De **[Facebook-groep](https://www.facebook.com/share/g/1Jc7YfPStf/)** is de juiste plek —
zo'n 5.400 Lymow-eigenaren, en meestal is iemand jouw probleem al eens tegengekomen. Kijk eerst bij
**[Problemen oplossen](Troubleshooting-nl)** en de **[FAQ](FAQ-nl)**; die dekken het meeste.

---

## 🙏 Feedback die extra welkom is

**Storingsherstel heeft gegevens uit de praktijk nodig.** Er bestaan veel meer foutcodes dan één
gazon ooit oplevert. Als je maaier een code geeft en de Toolkit hem afhandelt — goed of slecht —
laat dan alsjeblieft weten:

- **welke code** (het Gebeurtenislogboek noemt hem in gewone taal)
- **wat de Toolkit deed** — hersteld, in een lus geraakt, opgegeven?
- **wat je verwachtte**

Die feedback is wat **[de veiligheidsbewakingen](Safety-Guards-and-Auto-Recovery-nl)** voor
iedereen beter maakt.

---

## Waar dit project niet bij kan helpen

- **Hardwarestoringen, garantie en reparaties** → neem contact op met Lymow. Dit is een onafhankelijk communityproject
  en heeft geen enkele relatie met hen.
- **Problemen met het in kaart brengen** (zones tekenen, splitsen, samenvoegen) → dat doe je in de officiële Lymow-app
  via Bluetooth.
- **Firmwarebugs** → de Toolkit meldt wat de maaier zegt; hij kan het gedrag van de firmware
  niet veranderen.
