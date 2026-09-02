🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Rapportera buggar och säkerhetsproblem

## 🐞 Hittat en bugg, eller önskar du en funktion?

**[Öppna ett ärende](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
det finns ett formulär som guidar dig igenom det.

### Vad som gör en rapport faktiskt åtgärdbar

1. **Din version** — visas i instrumentpanelens sidhuvud.
2. **Din plattform** — Windows `.msi`, macOS, Linux, Docker eller Home Assistant-tillägget.
3. **Vad du förväntade dig** kontra **vad som hände**, och ungefär när.
4. **Händelseloggen.** Gå till **[Avancerade data](Advanced-Data-Tab-sv)** → Händelselogg → **📋 Kopiera**,
   över tiden då det gick fel. Det här är utan konkurrens det mest användbara du kan bifoga.
5. För problem med RTK, länk eller ”den gick offline”: en **RTK-loggexport** (CSV eller TXT) och
   **avbrottsloggen** från Länkvärme ⚙️ — se
   **[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**.

### ⚠️ Innan du klistrar in något offentligt

> **Ta aldrig med:**
> - din **e-postadress eller ditt lösenord till Lymow-kontot**
> - **rå kart- eller GPS-data** — din karta är **gränsen för din tomt**, och koordinater
>   avslöjar exakt var du bor
> - skärmbilder som visar din adress, din gata eller identifierbar omgivning
>
> Ärendeformuläret har en integritetsruta som påminnelse. Sudda ut eller beskär kartskärmbilder, och
> beskriv platser relativt (”det bortre hörnet bortom skjulet”) i stället för med koordinater.

Om en underhållare behöver data på koordinatnivå för att diagnostisera något, ber de om det
privat.

---

## 🔒 Hittat en säkerhetssårbarhet?

**Rapportera den privat. Aldrig i ett offentligt ärende.**

👉 **[Rapportera en sårbarhet](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Det öppnar en **privat säkerhetsrådgivning** som bara är synlig för underhållaren. De fullständiga villkoren finns i
repots
**[säkerhetspolicy](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**,
som täcker:

- **Versioner som stöds** — den senaste utgåvan
- **Ett bekräftelsemål på 7 dagar**
- **Samordnad offentliggörning** — tid att åtgärda innan detaljerna blir offentliga
- **Safe harbor** för forskning i god tro
- **Omfattning** — vad som räknas och vad som inte gör det
- **Vägledning för operatörer** — hur du kör Toolkit säkert

**Publicera inte fungerande exploits offentligt.** Den här programvaran styr en maskin med knivar i
folks trädgårdar; en offentlig exploit utsätter verkliga användare för risk innan en åtgärd kan nå dem.

---

## 💬 Har du bara en fråga?

**[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/)** är rätt ställe —
omkring 5 400 Lymow-ägare, och någon har oftast redan stött på ditt problem. Kolla
**[Felsökning](Troubleshooting-sv)** och **[FAQ](FAQ-sv)** först; de täcker det mesta.

---

## 🙏 Återkoppling som är särskilt önskvärd

**Felåterhämtning behöver data från verkligheten.** Det finns långt fler felkoder ute i verkligheten än vad någon
enda gräsmatta ger upphov till. Om din klippare kastar en kod och Toolkit hanterar den — bra eller dåligt —
berätta gärna:

- **vilken kod** (Händelseloggen namnger den i klartext)
- **vad Toolkit gjorde** — återhämtade sig, fastnade i en loop, gav upp?
- **vad du förväntade dig**

Den återkopplingen är vad som gör **[säkerhetsvakterna](Safety-Guards-and-Auto-Recovery-sv)** bättre för
alla.

---

## Vad det här projektet inte kan hjälpa till med

- **Hårdvarufel, garanti och reparationer** → kontakta Lymow. Det här är ett oberoende community-
  projekt och har ingen relation med dem.
- **Kartläggningsproblem** (rita, dela, slå ihop zoner) → det görs i den officiella Lymow-
  appen över Bluetooth.
- **Firmware-buggar** → Toolkit rapporterar vad klipparen säger; den kan inte ändra firmwarens
  beteende.
