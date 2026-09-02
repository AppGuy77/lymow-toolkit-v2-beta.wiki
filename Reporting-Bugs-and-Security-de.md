🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Fehler und Sicherheitsprobleme melden

## 🐞 Einen Fehler gefunden oder einen Funktionswunsch?

**[Ein Issue eröffnen](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
ein Formular führt dich durch.

### Was eine Meldung wirklich behebbar macht

1. **Deine Version** — steht in der Kopfzeile des Dashboards.
2. **Deine Plattform** — Windows `.msi`, macOS, Linux, Docker oder das Home-Assistant-Add-on.
3. **Was du erwartet hast** und **was passiert ist**, und ungefähr wann.
4. **Das Ereignisprotokoll.** Gehe zu **[Erweiterte Daten](Advanced-Data-Tab-de)** → Ereignisprotokoll → **📋 Kopieren**,
   für den Zeitraum, in dem es schiefging. Das ist mit Abstand das Nützlichste, was du anhängen kannst.
5. Bei RTK-, Verbindungs- oder „er ist offline gegangen“-Problemen: ein **RTK-Log-Export** (CSV oder TXT) und das
   **Abbruchprotokoll** aus den Verbindungs-Heatmap ⚙️ — siehe
   **[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**.

### ⚠️ Bevor du irgendetwas öffentlich einfügst

> **Niemals angeben:**
> - deine **E-Mail-Adresse oder dein Passwort des Lymow-Kontos**
> - **rohe Karten- oder GPS-Daten** — deine Karte ist die **Grenze deines Grundstücks**, und Koordinaten
>   verraten genau, wo du wohnst
> - Screenshots, auf denen deine Adresse, deine Straße oder eine erkennbare Umgebung zu sehen ist
>
> Das Issue-Formular hat als Erinnerung ein Datenschutz-Kästchen. Verwische oder beschneide Karten-Screenshots und
> beschreibe Orte relativ („die hintere Ecke hinter dem Schuppen“) statt per Koordinate.

Wenn ein Maintainer Daten auf Koordinatenebene braucht, um etwas zu diagnostizieren, fragt er privat
danach.

---

## 🔒 Eine Sicherheitslücke gefunden?

**Melde sie privat. Niemals in einem öffentlichen Issue.**

👉 **[Eine Sicherheitslücke melden](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Das öffnet ein **privates Security Advisory**, das nur der Maintainer sieht. Die vollständigen Bedingungen stehen in
der
**[Sicherheitsrichtlinie](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**
des Repositorys, die Folgendes abdeckt:

- **Unterstützte Versionen** — die neueste Version
- **Eine Rückmeldung innerhalb von 7 Tagen** als Ziel
- **Koordinierte Offenlegung** — Zeit zum Beheben, bevor Details öffentlich werden
- **Safe Harbor** für Forschung in gutem Glauben
- **Geltungsbereich** — was zählt und was nicht
- **Hinweise für Betreiber** — wie du das Toolkit sicher betreibst

**Bitte veröffentliche keine funktionierenden Exploits.** Diese Software steuert eine Maschine mit Messern in den
Gärten von Menschen; ein öffentlicher Exploit gefährdet echte Nutzer, bevor ein Fix sie erreichen kann.

---

## 💬 Nur eine Frage?

Die **[Facebook-Gruppe](https://www.facebook.com/share/g/1Jc7YfPStf/)** ist der richtige Ort —
rund 5.400 Lymow-Besitzer, und meist hatte jemand dein Problem schon. Sieh zuerst in die
**[Fehlerbehebung](Troubleshooting-de)** und die **[FAQ](FAQ-de)**; sie decken das meiste ab.

---

## 🙏 Besonders erwünschtes Feedback

**Die Fehlerbehandlung braucht Daten aus der Praxis.** Es gibt draußen weit mehr Fehlercodes, als ein einzelner
Rasen je hervorbringt. Wenn dein Mäher einen Code meldet und das Toolkit damit umgeht — gut oder schlecht —
sag bitte Bescheid:

- **welcher Code** (das Ereignisprotokoll benennt ihn in Klartext)
- **was das Toolkit getan hat** — wiederhergestellt, in einer Schleife gehangen, aufgegeben?
- **was du erwartet hast**

Dieses Feedback ist es, was **[die Schutzfunktionen](Safety-Guards-and-Auto-Recovery-de)** für alle besser
macht.

---

## Wobei dieses Projekt nicht helfen kann

- **Hardwaredefekte, Garantie und Reparaturen** → wende dich an Lymow. Dies ist ein unabhängiges
  Community-Projekt und steht in keiner Beziehung zu Lymow.
- **Kartierungsprobleme** (Zonen zeichnen, teilen, zusammenführen) → das passiert in der offiziellen Lymow-App
  über Bluetooth.
- **Firmware-Fehler** → das Toolkit meldet, was der Mäher sagt; es kann das Verhalten der Firmware nicht
  ändern.
