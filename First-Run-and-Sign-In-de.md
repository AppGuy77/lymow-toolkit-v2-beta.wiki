🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Erster Start und Anmeldung

Es gibt **zwei getrennte Anmeldungen**, und sie zu verwechseln ist die häufigste Verwirrung beim ersten Start:

1. **Ein Dashboard-Passwort** — das denkst du dir beim ersten Start aus. Es schützt die eigene Webseite des
   Toolkits, weil die Seite aus deinem Netzwerk erreichbar ist.
2. **Dein Lymow-Konto** — dieselbe E-Mail-Adresse und dasselbe Passwort (oder Google- oder Apple-Konto) wie in der
   offiziellen Lymow-App. Damit kann das Toolkit deinen Mäher sehen und steuern.

## Schritt 1 — Das Dashboard öffnen

| Wo du es installiert hast | Adresse |
|---|---|
| Windows | `http://localhost:8787` (oder die Desktop-Verknüpfung) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` oder der Link, den `install.sh` ausgegeben hat |
| Docker | `http://localhost:8787` |
| Home Assistant | **Benutzeroberfläche öffnen** auf der Add-on-Seite |

Vom Handy oder einem anderen Computer aus verwendest du `http://<IP-dieses-Computers>:8787`.

## Schritt 2 — Dein Dashboard-Passwort festlegen

Beim ersten Start wirst du gebeten, ein Passwort anzulegen. Wähle ein **starkes** — es ist das Einzige, was
zwischen deinem Mäher und allen anderen steht, die diese Adresse erreichen können, und es schützt auch den
Link für unterwegs, wenn du den später einschaltest.

Danach bleibst du in diesem Browser angemeldet; du tippst es nicht ständig ein.

**So wird es gespeichert.** Dein Passwort wird nie als Text gespeichert. Es durchläuft 600.000 Runden
PBKDF2-HMAC-SHA256 mit einem zufälligen Salt, und nur dieses Ergebnis wird behalten — auf deinem eigenen
Rechner, in einer Datei, die der Installer nie mitliefert. Beim Upgrade von einer älteren Version funktioniert
dein bestehendes Passwort weiter; es wird bei der nächsten Anmeldung automatisch neu abgesichert.

**Sperre bei falschem Passwort.** Fünf Fehlversuche sperren dieses Gerät für 15 Minuten, und der Anmeldebildschirm
zählt die verbleibenden Versuche herunter. Das gilt absichtlich **pro Gerät**: Fängt jemand an, an deinem Link
für unterwegs herumzuraten, wird er ausgesperrt, während du dich von zu Hause weiter ganz normal anmelden
kannst. Die Sperre übersteht einen Neustart des Toolkits, sie lässt sich also nicht durch Aus- und Einschalten
aufheben.

**Vergessen?** Nutze *Passwort vergessen?* auf dem Anmeldebildschirm — siehe [Fehlerbehebung](Troubleshooting-de).
Das löscht das Dashboard-Passwort und meldet das Toolkit von deinem Lymow-Konto ab, damit ein Fremder nicht
allein mit einem neuen Passwort an deinen Mäher kommt.

## Schritt 3 — Mit deinem Lymow-Konto anmelden

Wähle deine **Region** und melde dich an. Die Region muss die sein, in der dein Lymow-Konto angelegt wurde:

- **USA**
- **Europa**
- **Sydney**
- **Hongkong**

> **Mäher taucht nicht auf?** In neun von zehn Fällen ist es die falsche Region. Nutze **Abmelden** in
> der Kopfzeile und melde dich mit einer anderen erneut an.

### E-Mail und Passwort

Funktioniert überall ohne zusätzliche Schritte. Die einfachste Option, besonders auf einem Server ohne Bildschirm.

### Mit Google anmelden

Unterstützt unter Windows, macOS, Linux, Docker und im Home-Assistant-Add-on. Wie der Vorgang abgeschlossen wird,
hängt davon ab, wo du sitzt:

- **Am Computer, auf dem das Toolkit läuft** — ein Anmeldefenster öffnet sich, du wählst dein Google-Konto,
  und es läuft von allein durch. Das Fenster kann sich **von selbst schließen**, sobald Google die Kontrolle
  zurückgibt; das ist normal. Zurück zum Toolkit-Tab, und du bist angemeldet.
- **Vom Handy oder einem anderen Computer aus** — der Anmelde-Browser läuft **auf dem Toolkit-Computer** und
  wird ins Dashboard gestreamt. Zwei Dinge, mit denen du rechnen solltest:
  - Der **Passwort-Manager deines Handys füllt nichts aus**, weil der Browser nicht auf deinem Handy läuft.
    Halte dein Google-Passwort bereit, um es einmal einzutippen.
  - Alles andere läuft von allein durch — nichts zu kopieren oder einzufügen.

### Mit Apple anmelden *(v2.5)*

Für Lymow-App-Konten, die Apple-Accounts sind. Es funktioniert überall dort, wo die Google-Anmeldung funktioniert — Windows,
macOS, Linux, Docker und das Home-Assistant-Add-on — und wird auf dieselbe Weise abgeschlossen:

- **Am Computer, auf dem das Toolkit läuft** — die Anmeldeseite von Apple öffnet sich in deinem eigenen Browser.
  Gib die E-Mail-Adresse und das Passwort deines Apple-Accounts ein, dann den 6-stelligen Code, den Apple auf
  deinem iPhone, iPad oder Mac anzeigt. Apples eigene Option **Mit iPhone anmelden** steht hier ebenfalls zur Verfügung.
- **Vom Handy oder einem anderen Computer aus** — die Anmeldeseite läuft **auf dem Toolkit-Computer** und
  wird ins Dashboard gestreamt. Melde dich mit der E-Mail-Adresse und dem Passwort deines Apple-Accounts und dem
  6-stelligen Code an; **Mit iPhone anmelden wird dort nicht angeboten**, denn diese Option setzt voraus, dass der
  Browser das Gerät neben deinem iPhone ist, und das ist er hier nicht. Der Passwort-Manager deines Handys
  füllt ebenfalls nichts aus — halte das Passwort bereit, um es einmal einzutippen.

### Angemeldet bleiben *(v1.49)*

Deine Lymow-Anmeldung hat eine Lebensdauer, die Lymows eigene Cloud festlegt — etwa einen Monat —, und nichts
im Toolkit kann sie verlängern. Läuft sie ab, meldet das Toolkit **„Dein Token ist abgelaufen, bitte melde
dich erneut an.“** und zeigt diesen Bildschirm wieder an, mit E-Mail-Adresse und Region bereits ausgefüllt.
Dein Mäher, seine Karte, deine Zonen und jede Einstellung bleiben unberührt, und dein gespeicherter Link für
unterwegs funktioniert weiter, sodass du dich von überall anmelden kannst.

Damit das gar nicht erst passiert, setze vor der Anmeldung den Haken bei **Angemeldet bleiben**. Das Toolkit
meldet sich dann von da an selbst wieder an. Dafür speichert es dein Lymow-Passwort auf diesem Computer,
deshalb bittet es dich zuerst um Bestätigung und sagt dir, was es dort schützt:

- **Windows und macOS** übergeben es dem Schutz des Betriebssystems selbst.
- **Alles andere, einschließlich jedes Raspberry Pi**, bindet es an die Hardware dieses Rechners — eine kopierte
  SD-Karte, ein kopierter Ordner oder eine Sicherung öffnet auf einem anderen Rechner nichts.

Standardmäßig ist es aus. Entferne den Haken bei der nächsten Anmeldung oder nutze **Abmelden**, um das
gespeicherte Passwort zu entfernen. **Google- und Apple-Konten können es nicht nutzen** — es gibt kein Passwort zu
speichern, deshalb fragen Google und Apple etwa einmal im Monat erneut.

Was jemand mit vollem Zugriff auf diesen Computer lesen kann, kann er lesen, solange es läuft; das gilt für jede
App, die sich selbst anmeldet, die offizielle Lymow-App eingeschlossen. Was das verhindert, ist, dass eine Kopie
deiner Dateien anderswo etwas nützt.

Die Besonderheiten jeder Plattform stehen in der jeweiligen Installationsanleitung: **[Windows](Install-Windows-de)** ·
**[macOS](Install-macOS-de)** · **[Linux](Install-Linux-de)** · **[Docker](Install-Docker-de)** ·
**[Home Assistant](Install-Home-Assistant-de)**.

## Schritt 4 — Deinen Mäher wählen

Hat dein Konto nur **einen** Mäher, verbindet sich das Toolkit automatisch mit ihm. Bei mehreren wählst du ihn in
der Kopfzeile — und beim nächsten Mal öffnet es sich mit **dem Mäher, den du zuletzt benutzt hast**.

> **Sicherheit bei mehreren Mähern:** Wenn du den Mäher wechselst, zeigt das Toolkit *„Die aktuelle Karte
> dieses Mähers wird geladen…“*, bis die eigene Live-Karte dieses Mähers angekommen ist. Das ist Absicht — so
> ist es unmöglich, einen Befehl gegen die Karte des falschen Mähers zu senden, was einen Roboter seine
> Position verlieren lassen könnte.

## Schritt 5 — Warmlaufen lassen

Der **Kalender** und die **Zonenfrische**-Karte lesen deine *echte* Mähhistorie Seite für Seite aus der
Lymow-Cloud, plus die Details zu jedem einzelnen Mähvorgang. Das Toolkit beginnt damit, sobald du dich verbindest,
sodass beides meist fertig ist, wenn du es öffnest — beim ersten Öffnen oder über eine langsame Verbindung musst
du aber mit einem kurzen Ladekreis rechnen. Danach ist es zwischengespeichert, und solange das Toolkit läuft,
bleibt es aktuell.

## Schritt 6 — Für den echten Einsatz einrichten

Ein sinnvoller erster Durchgang:

1. **[Einstellungen](Settings-Tab-de)** → stelle deine Einheiten ein (Imperial/Metrisch), dann die **Zeitzone**
   (eigener Abschnitt) — wähle die Zone, in der der **Mäher** steht. Sie bestimmt jede Zeit, die das Toolkit
   anzeigt, und jede, nach der es handelt: Protokolle, den Mähkalender, Zeitpläne, Nachtlicht und automatische
   Updates.
2. **[Einstellungen](Settings-Tab-de)** → schalte die **[Schutzfunktionen](Safety-Guards-and-Auto-Recovery-de)**
   ein, die du möchtest. Das ist die Funktion, für die die meisten das Toolkit installieren.
3. **[Übersicht](Overview-Tab-de)** → öffne **Mäheinstellungen** und prüfe deine
   **[Schnitteinstellungen](Cutting-Settings-Explained-de)**.
4. **[Kalender](Calendar-and-Scheduling-de)** → richte einen Zeitplan ein.
5. **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)** → scanne den QR-Code und lege ihn auf deinen
   Startbildschirm.

## Die eine Regel, die du dir merken musst

**Das Toolkit funktioniert nur, solange es läuft.** Zeitplanung, Sicherheits-Autopause und Fehlerbehebung,
die Heatmaps und die Aufzeichnung der Historie passieren alle auf *deinem Computer*, nicht auf dem Mäher.
Der Browser-Tab muss **nicht** offen sein — aber das Programm muss laufen. Unter Windows und Linux richten die
Installer dafür einen dauerhaften Hintergrunddienst ein; unter macOS lässt du `./lymow` laufen; bei Docker und
Home Assistant übernimmt das der Container.

## Kommst du nicht weiter?

**[Fehlerbehebung](Troubleshooting-de)** behandelt „Seite nicht erreichbar“, falsche Region, Mäher nicht in der
Liste und die Meldung „eine andere App nutzt dieses Konto“.


## Zwei-Faktor-Authentifizierung beim ersten Start

Der Bildschirm **App-Passwort erstellen** hat einen Schalter **Zwei-Faktor-Authentifizierung aktivieren** (v1.51.0). Schalte ihn ein, und die QR-Einrichtung für deine Authenticator-App läuft direkt nach dem Festlegen des Passworts — die vollständige Anleitung samt Wiederherstellungscodes steht unter **[Zwei-Faktor-Authentifizierung](Two-Factor-Authentication-de)**.
