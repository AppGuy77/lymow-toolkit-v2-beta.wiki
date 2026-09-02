🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Rapportering af fejl og sikkerhedsproblemer

## 🐞 Fundet en fejl, eller ønsker du en funktion?

**[Åbn et issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
der er en formular, der guider dig igennem.

### Hvad der gør en rapport reelt løsbar

1. **Din version** — vist i dashboardets sidehoved.
2. **Din platform** — Windows `.msi`, macOS, Linux, Docker eller Home Assistant-add-on'et.
3. **Hvad du forventede** kontra **hvad der skete**, og omtrent hvornår.
4. **Hændelsesloggen.** Gå til **[Avancerede data](Advanced-Data-Tab-da)** → Hændelseslog → **📋 Kopiér**,
   for det tidsrum, hvor det gik galt. Det er langt det mest nyttige, du kan vedhæfte.
5. Ved problemer med RTK, forbindelse eller „den gik offline“: en **RTK-logeksport** (CSV eller TXT) og
   **droploggen** fra Forbindelsesvarmekortets ⚙️ — se
   **[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**.

### ⚠️ Før du indsætter noget offentligt

> **Medtag aldrig:**
> - din **Lymow-kontos e-mail eller adgangskode**
> - **rå kort- eller GPS-data** — dit kort er **grænsen for din ejendom**, og koordinater
>   afslører præcis, hvor du bor
> - skærmbilleder, der viser din adresse, din gade eller genkendelige omgivelser
>
> Issue-formularen har et privatlivs-afkrydsningsfelt som påmindelse. Slør eller beskær kort-skærmbilleder, og
>   beskriv steder relativt („det fjerne hjørne bag skuret“) i stedet for med koordinater.

Hvis en vedligeholder har brug for data på koordinatniveau for at diagnosticere noget, beder de om det
privat.

---

## 🔒 Fundet en sikkerhedssårbarhed?

**Rapportér det privat. Aldrig i et offentligt issue.**

👉 **[Rapportér en sårbarhed](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Det åbner en **privat sikkerhedsmeddelelse**, der kun er synlig for vedligeholderen. De fulde vilkår findes i
repositoriets
**[Security Policy](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**,
som dækker:

- **Understøttede versioner** — den nyeste udgivelse
- **Et mål om bekræftelse inden for 7 dage**
- **Koordineret offentliggørelse** — tid til at rette, før detaljer bliver offentlige
- **Safe harbor** for research i god tro
- **Omfang** — hvad der tæller, og hvad der ikke gør
- **Vejledning til operatøren** — hvordan du kører Toolkit sikkert

**Undlad venligst at slå fungerende exploits op offentligt.** Denne software styrer en maskine med knive i
folks haver; en offentlig exploit sætter rigtige brugere i fare, før en rettelse kan nå frem til dem.

---

## 💬 Har du bare et spørgsmål?

**[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/)** er det rette sted —
omkring 5.400 Lymow-ejere, og nogen har som regel allerede stødt på dit problem. Tjek
**[Fejlfinding](Troubleshooting-da)** og **[FAQ](FAQ-da)** først; de dækker det meste.

---

## 🙏 Feedback der er særligt ønsket

**Fejlgenopretning har brug for data fra den virkelige verden.** Der er langt flere fejlkoder derude, end nogen
enkelt græsplæne frembringer. Hvis din plæneklipper kaster en kode, og Toolkit håndterer den — godt eller dårligt —
så sig venligst:

- **hvilken kode** (Hændelsesloggen navngiver den i almindeligt sprog)
- **hvad Toolkit gjorde** — kom sig, gik i løkke, gav op?
- **hvad du forventede**

Den feedback er det, der gør **[sikkerhedsvagterne](Safety-Guards-and-Auto-Recovery-da)** bedre for
alle.

---

## Hvad dette projekt ikke kan hjælpe med

- **Hardwarefejl, garanti og reparationer** → kontakt Lymow. Dette er et uafhængigt community-
  projekt og har ingen tilknytning til dem.
- **Kortproblemer** (tegning, opdeling, sammenlægning af zoner) → det gøres i den officielle Lymow-
  app over Bluetooth.
- **Firmwarefejl** → Toolkit rapporterer, hvad plæneklipperen siger; det kan ikke ændre firmwarens
  adfærd.
