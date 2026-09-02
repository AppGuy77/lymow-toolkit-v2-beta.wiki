🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta-wiki

En gratis kompletterande instrumentpanel för robotgräsklipparen **Lymow One**. Du kör den på din egen dator, loggar in med **ditt eget Lymow-konto**, och den styr din riktiga klippare — dessutom gör den en massa saker som den officiella appen inte kan: ett riktigt schema, en kalender med klipphistorik, en fräschhetskarta per zon, värmekartor för RTK och radiolänk samt säkerhetsvakter som pausar och får igång klipparen igen på egen hand.

> **Oberoende communityprojekt — inte knutet till, godkänt av eller supportat av Lymow.**
> ”Lymow” och ”Lymow One” används bara för att beskriva vad programmet fungerar med.

> **🧪 Det här är v2-BETAN — flottläge.** Rekommenderas tills vidare till dem som har **två eller fler klippare**. Läs
> **[Beta](Beta-sv)** först: vad som ändras på din dator, hur du går tillbaka, hur du rapporterar ett problem. Den stabila
> verktygslådan finns på https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Ladda ner den senaste betan](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Innan du börjar

Den här programvaran styr en **riktig maskin med roterande knivar**, och den levereras **utan garanti**. Läs **[Säkerhet och ansvarsfriskrivning](Safety-and-Disclaimer-sv)** — den är kort.

---

## Kom igång på 5 minuter

1. **Installera** — välj din plattform nedan.
2. **Öppna instrumentpanelen** i en webbläsare, vanligtvis `http://localhost:8787` (eller
   `http://<den-datorns-IP>:8787` från din telefon).
3. **Ange ett lösenord för instrumentpanelen** och **logga in med ditt Lymow-konto** — samma e-postadress och lösenord (eller Google-konto) som du använder i den officiella Lymow-appen.
4. **Låt det vara igång.** Schemaläggning, säkerhetsvakterna och historikinsamlingen körs alla *från din dator*. Webbläsarfliken behöver **inte** vara öppen — men programmet måste vara igång. Alla installationsprogram kan ställa in det som en bakgrundstjänst som alltid är på.

Fullständig genomgång: **[Första start och inloggning](First-Run-and-Sign-In-sv)**

---

## Installationsguider

| Plattform | Guide | Vad du laddar ner |
|---|---|---|
| 🪟 **Windows 10/11** | **[Installera på Windows](Install-Windows-sv)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel eller Apple Silicon) | **[Installera på macOS](Install-macOS-sv)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Installera på Linux](Install-Linux-sv)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (alla operativsystem, NAS, Pi) | **[Installera med Docker](Install-Docker-sv)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Installera HA-appen (tillägg)](Install-Home-Assistant-sv)** | App store-arkiv |

Även: **[Uppdatera](Updating-sv)** · **[Avinstallera](Uninstalling-sv)**

---

## Flottläge (v2)

Att köra två eller fler klippare som en: **[Flottläge](Fleet-Mode-sv)** — platser, flottkartan, flottkontroller, flikar per klippare, flottkalendern, kamerarutnätet och att skicka inställningar.

## Så använder du det — de fem flikarna

Instrumentpanelen har fem flikar. Var och en har sin egen sida här:

| Flik | Vad den innehåller |
|---|---|
| 📊 **[Översikt](Overview-Tab-sv)** | Livestatus, kartan, överlägg och kontrollerna Klipp / Pausa / Docka |
| 📷 **[Fjärrstyrning](Remote-Tab-sv)** | Livekamera, kör den själv, knivrotation, LED, 4G på/av |
| 🗓️ **[Kalender och schemaläggning](Calendar-and-Scheduling-sv)** | Kalender med klipphistorik, fräschhet och schemat |
| 📜 **[Avancerade data](Advanced-Data-Tab-sv)** | Händelselogg, diagnostik, RTK-loggar, exporter |
| ⚙️ **[Inställningar](Settings-Tab-sv)** | Säkerhetsvakter, kartsäkerhetskopior, konto, nattbelysning, **tidszon**, enheter, fjärråtkomst |

## Gå djupare

- **[Klippinställningar förklarade](Cutting-Settings-Explained-sv)** — höjd, hastighet, mönster, klippordning, avstånd, och den enda regeln som avgör om en inställning gäller per zon eller globalt.
- **[Kartor, zoner och säkerhetskopior](Maps-Zones-and-Backups-sv)** — byt namn på zoner, klipp över två kartor, säkerhetskopiera och återställ, kopiera en karta till en andra klippare.
- **[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)** — hitta döda fläckar, placera din RTK-bas och fånga slumpmässiga avbrott automatiskt.
- **[Säkerhetsvakter och automatisk återhämtning](Safety-Guards-and-Auto-Recovery-sv)** — vad som pausar klipparen, vad som kvitterar fel åt dig, och vad den medvetet inte gör.
- **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)** — den permanenta länken, QR-koden och hur du lägger till den på hemskärmen som en app.

## 📖 Inbyggd ordlista

Varje term i appen förklaras **inuti appen** — tryck på **📖** bredvid versionsnumret. Den är grupperad per flik, sökbar, skriver ut varje förkortning, förklarar vad alternativen för varje inställning gör och täcker alla 113 fel- och varningskoder för klipparen. Den öppnas på den flik du redan tittar på.

## När något är fel

- **[Felsökning](Troubleshooting-sv)** — börja här.
- **[Vanliga frågor](FAQ-sv)** — de frågor som dyker upp oftast.
- **[Rapportera buggar och säkerhetsproblem](Reporting-Bugs-and-Security-sv)** — hur du rapporterar, och vad du aldrig ska klistra in offentligt.
- **[Versionshistorik](Release-History)** — vad som ändrats, nyast först.

---

## ☕ Donationer

Om du har nytta av Toolkit kan du stödja utvecklingen på
**<https://ko-fi.com/lymow_toolkit>**.

Det är gratis och kommer alltid att vara det — donationer uppskattas, men förväntas aldrig.

## Community

👉 **Facebook-grupp:** https://www.facebook.com/share/g/1Jc7YfPStf/

Frågor, idéer om funktioner och ”har det här hänt dig också?” hör hemma där. Buggrapporter passar bättre som [ärenden](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Tack

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — Home Assistant-integrationen för Lymow One, och den auktoritativa referensen för det enhetsprotokoll som det här projektet bygger på. Ett stort tack till det projektet och dess upphovspersoner.
