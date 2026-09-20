🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Tab „Einstellungen“

Alles, was du konfigurierst. Jedes Bedienelement hier hat daneben ein **?** zum Darüberfahren, das in
einfachen Worten genau erklärt, was es tut — wenn sich ein Wert ändern lässt, gibt es eine Hilfe dazu.

> **Einstellungen gelten sofort, während du sie vornimmst**, die Kartenvorschau aktualisiert sich also beim Ziehen. Das heißt,
> du musst keine Speichern-Schaltfläche suchen — aber es heißt auch, dass ein Fenster nur zum Nachsehen zu öffnen schon
> etwas ändern würde. Jedes Einstellungsfenster hat deshalb eine Schaltfläche **Abbrechen**, die alles genau so zurücksetzt,
> wie du es vorgefunden hast, einschließlich Kartenfarben und Overlay-Schaltern. **Fertig** behält, was du geändert hast.

Ab **v1.44.0** sind die Einstellungen in **Abschnitte auf der linken Seite** aufgeteilt statt in eine lange Scroll-Liste —
klicke auf einen Abschnitt, um direkt dorthin zu springen. Auf dem Handy werden die Abschnitte zu einer Reihe von Chips
oben. Das Toolkit merkt sich, in welchem du zuletzt warst.

## 🚜 Einstellungen auf andere Mäher kopieren 🧰

Kopiert die Toolkit-Einstellungen dieses Mähers auf **einen anderen Mäher oder alle auf einmal** — wenn du mehrere
Maschinen auf derselben Karte betreibst, richtest du eine ein und kopierst sie, statt die Arbeit zu wiederholen.

Hake an, was übernommen wird:

| | |
|---|---|
| **Zonen- & Schnitteinstellungen** | Präzisionsgrenzen pro Zone, Verbindungsschutz-Modi und Schnitteinstellungen (Höhe, Mähgeschwindigkeit, Messer, Muster, Bahnabstand, Rand), plus deine globalen Schnitteinstellungen |
| **Sicherheit, Schutz, Heatmap-Bänder & Zonenfrische** | das ganze Sicherheits-Panel, plus die Schwellenwerte der Heatmap-Bänder und die Tages-Schwellenwerte der Zonenfrische |
| **Fahreinstellungen für Verbindungswege** | Hindernismodus, Mähwerkhöhe im Verbindungsweg, Radanheben |
| **Satellitenbild-Ausrichtung** | der Bildversatz, den du zurechtgezogen hast |

**Prüfen, was kopiert wird** zeigt den Plan, bevor du es auslöst. An keinen Mäher wird etwas gesendet — ein Mäher,
der nicht verbunden ist, übernimmt die Einstellungen bei der nächsten Verbindung. Ladestation, Fernzugriffs-Link,
Anmeldung, Mähverlauf und Abdeckung werden nie kopiert, ebenso wenig aufgezeichnete Heatmaps oder die Mähspur-Färbung:
Das ist, was jede Maschine tatsächlich gemessen hat.

Zoneneinstellungen werden nach Zone zugeordnet, die Mäher müssen also auf derselben Karte sein.

## 🩹 Warnungen & Fehler 🧰

Das große Thema, und der Grund, warum viele das Toolkit installieren. Es beobachtet im Hintergrund den Status
*und* die Fehlercodes des Mähers und greift automatisch ein — löscht Fehler, pausiert bei schlechtem GPS, setzt fort,
wenn sich die Lage bessert. Es ändert nie, was der Mäher *erkennt*; es entscheidet, was als Nächstes passiert.

*(v1.46)* **Jeder Fehler hat seinen eigenen Schalter und seine eigene Anzahl an Neustartversuchen**, gruppiert nach dem
Teil der Maschine, von dem er kommt. Öffne eine Kategorie, um zu sehen, was jeder Fehler bedeutet, und wähle, was das
Toolkit dagegen tut. Ein **ausgeschalteter** Fehler wird nicht ignoriert — der Mäher hält weiterhin an, und du wirst
weiterhin benachrichtigt; er wird nur nicht für dich neu gestartet.

**Manche Fehler brauchen immer dich** — angehoben, gekippt, gefährliches Absacken, außerhalb der Grenzen. Solange einer
davon aktiv ist, sendet das Toolkit dem Mäher überhaupt nichts.

Es funktioniert nur, solange das Toolkit läuft — deshalb ist der dauerhaft laufende Dienst so wichtig.

Hier findest du auch **🛟 Mähwerk anheben zum Befreien** — bei einer Messerblockade, einem festgefahrenen Mäher oder
durchdrehenden Rädern hebt es das Mähwerk an, setzt fort und kehrt nach einem sauberen Lauf zu deiner Höhe zurück, mit
einer Obergrenze für die Versuche.

**🏠 Mäher kehrt bei einem Fehler zur Ladestation zurück** ist ebenfalls hier. Das ist eine Einstellung **auf dem Mäher
selbst** — dieselbe, die auch die offizielle Lymow-App hat — und wird hier angezeigt und gesetzt, damit beide Apps immer
übereinstimmen. In der Praxis übersteuert sie die Auto-Wiederaufnahme: Der Mäher macht sich innerhalb von Sekunden nach
einem Fehler auf den Heimweg, lange bevor die Wartezeit der Auto-Wiederaufnahme abgelaufen ist. Schalte sie aus, wenn du
lieber möchtest, dass das Toolkit einen angehaltenen Mäher an Ort und Stelle wieder in Gang bringt.

👉 Alle Details, jede Option und was es ganz bewusst nicht tut:
**[Schutzfunktionen und Auto-Wiederaufnahme](Safety-Guards-and-Auto-Recovery-de)**

## 💾 Karten — sichern und wiederherstellen ✅

Sichere deine aktuelle Karte, **benenne** deine Sicherungen, **stelle** eine gespeicherte Karte **wieder her** und **kopiere eine Karte zwischen zwei Mähern**, die dieselbe RTK-Basisstation teilen. Sicherungen sind Cloud-Wiederherstellungspunkte, du kannst sie also auf denselben Mäher oder einen anderen dir gehörenden Mäher zurückspielen.

👉 **[Karten, Zonen und Sicherungen](Maps-Zones-and-Backups-de)**

## 📷 Kamera — Signalpegel 🧰

Verliert die Live-Kamera ihr Bild, verbindet sie sich von selbst neu, und Auto wechselt selbstständig zwischen WLAN und 4G. Die Pegel, die beides steuern, legen Sie hier fest, **je Mäher**, und sie werden auf dem Toolkit selbst gespeichert, sodass jeder Browser und jedes Gerät, an dem Sie sich anmelden, dieselben Pegel nutzt und ein Update sie behält. Die Standardwerte sind genau das, was das Toolkit vor diesen Reglern tat.

- **Nur WLAN — neu verbinden, wenn das WLAN-Signal mindestens** (Standard -70 dBm). Senken Sie ihn Richtung -95 dBm, wenn Ihr Mäher in einem Teil des Gartens mit schwachem Signal arbeitet und die Kamera dort nie von selbst zurückkam.
- **Vor jedem 4G-Versuch auf ein 4G-Mindestsignal warten** (standardmäßig aus: ein verlorenes 4G-Bild wird alle 5 Sekunden erneut versucht). Schalten Sie es ein, damit jeder Versuch auf den 4G-Pegel des dann erscheinenden Reglers wartet.
- **Auto — WLAN für 4G verlassen bei**: **Verlorene Bilder** (Standard, 5 pro Sekunde gegenüber der normalen Rate des Bildes) oder **WLAN-Signal (dBm)**. Jede Wahl zeigt ihren eigenen Regler. Ein Bild unter 3 Bildern pro Sekunde ist immer ein Grund zu wechseln.
- **Auto — zurück zu WLAN, wenn das WLAN-Signal mindestens** (Standard -70 dBm). Er bleibt immer mindestens 5 dBm über dem Verlassen-Pegel, damit Auto nicht hin und her springen kann; das Toolkit sagt es, wenn es einen der beiden verschiebt, um den Abstand zu halten.

Eine Live-Zeile über den Reglern zeigt das aktuelle WLAN- und 4G-Signal des Mähers und, während ein Auto-WLAN-Bild läuft, dessen Bildrate und verlorene Bilder, sodass Sie einen Pegel mit der echten Zahl vor Augen wählen. **Standardwerte wiederherstellen** setzt einen Mäher auf das Verhalten vor 2.1.5 zurück. dBm ist die Signalstärke: näher an 0 ist stärker, -65 dBm stark, -95 dBm sehr schwach.

## 🌍 Konto ✅

Melde dich aus **jeder Region** an — USA, Europa, Sydney, Hongkong — und in der Kopfzeile gibt es eine Schaltfläche
**Abmelden**, um Region oder Konto zu wechseln. Wenn dein Mäher nicht in der Liste erscheint, liegt es fast immer an
der Region. Siehe **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

## 🌙 Nachts mit Licht fahren 🧰

Das ist der eigene **Scheinwerfermodus** des Mähers (dieselbe Einstellung wie in der Lymow-App), von hier aus gesetzt.
Das Toolkit schreibt das Fenster **auf den Mäher**, prüft, dass der Mäher es übernommen hat, und der Mäher führt es
dann selbst aus — ob das Toolkit offen ist oder nicht. *(v2.6-beta)*

Wähle einen **Modus**:

- **Feste Zeiten** — das Von und Bis, das du festlegst.
- **Sonnenuntergang bis Sonnenaufgang** — täglich aus der eigenen Position des Mähers berechnet (sein Kartenursprung oder
  letzter GPS-Fix), denn der Mäher hat keinen Tageslichtsensor. **Puffer** fügt auf beiden Seiten Minuten Dunkelheit
  hinzu: Das Fenster öffnet so viele Minuten vor Sonnenuntergang und schließt so viele Minuten nach
  Sonnenaufgang (20–30 decken Abend- und Morgendämmerung ab). Das Panel zeigt den heute berechneten Sonnenuntergang, Sonnenaufgang und das Fenster.

In beiden Fällen gehen die Lichter **nur an, während der Mäher innerhalb des Fensters tatsächlich mäht oder fährt** —
nie während er wartet, lädt oder auf der Ladestation steht. **Die Rückfahrt zur Ladestation zählt als
Fahren**: Der Mäher schaltet sein Licht für die ganze Heimfahrt ein, denn genau dann muss er den QR-Code der
Ladestation sehen, und das Licht geht aus, sobald er angekommen ist.

Der Mäher hält sein Fenster in der UTC-Uhr; das Toolkit rechnet am Tag des Schreibens aus deiner Toolkit-**Zeitzone**
(nächster Abschnitt) um und schreibt neu, wenn die Sommerzeit es verschiebt. Die Zeile
**Auf dem Mäher gespeichert** unter dem Zeitplan zeigt, was der Mäher tatsächlich hält, in deiner Zeit, und
sagt, wenn ein Schreiben nicht bestätigt wurde. Das Ausschalten des Zeitplans löscht nur ein Fenster, das das Toolkit
geschrieben hat; ein Fenster, das du in der Lymow-App gesetzt hast, bleibt unangetastet.

Ein **manueller** Tipp auf das Licht schaltet es sofort, auf der Kamera oder in der **[Übersicht](Overview-Tab-de)**.

## 🕐 Zeitzone 🧰

**Stelle das früh ein — es wirkt sich auf viel mehr aus, als es den Anschein hat.** Eine Zeitzone bestimmt jede Zeit,
die das Toolkit dir *anzeigt*, und jede Zeit, zu der es *handelt*:

- Zeitstempel in Protokoll und Ereignisprotokoll
- den **[Mähkalender](Calendar-and-Scheduling-de)** — einschließlich, auf welchem Tag jeder Mähvorgang landet
- die Zeiten, zu denen deine **Zeitpläne** starten
- das Von/Bis-Fenster des Nachtlichts oben
- die Zeit, zu der automatische **[Updates](Updating-de)** installiert werden

Stelle sie auf die Zeitzone ein, in der dein **Mäher** steht. Das ist nicht immer die Zeitzone des Handys oder Computers,
auf dem du das Toolkit gerade ansiehst, und auch nicht die des Rechners, auf dem es läuft —
ein NAS oder ein Server steht sehr oft auf UTC.

**An Sommerzeit anpassen** — lass das **eingeschaltet**, dann wandert die Uhr mit den Jahreszeiten, so wie es deine
Region tut, und 20:00 Uhr bleibt 20:00 Uhr im Sommer wie im Winter. Schalte es **aus**, und das Toolkit hält das ganze
Jahr über einen festen Versatz zu UTC: New York bleibt auch im Juli auf UTC−05:00. Das Panel zeigt den Versatz, auf
dem es gerade steht, und warnt dich, wenn ein fester Versatz eine Stunde von den Uhren deiner Region abgedriftet ist.

## 🔋 Automatisches Laden ✅

Bei niedrigem Akku andocken und den Mähvorgang nach dem Laden fortsetzen. Das ist eine echte Mäher-Einstellung, die
offizielle App sieht sie also auch.

## 🌐 Sprache 🧰

**Toolkit anzeigen auf** einer von 17 Sprachen: Englisch (US), Englisch (UK), Niederländisch, Deutsch, Französisch,
Spanisch, Dänisch, Finnisch, Schwedisch, Tschechisch, Slowakisch, Ungarisch, Estnisch, Lettisch, Litauisch, Italienisch
und Portugiesisch. Jeder Tab, jede Hilfe, jede Meldung und die Wiki-Links folgen ihr, und Datum und Uhrzeit werden so
geschrieben, wie deine Sprache sie schreibt.

Die Auswahl wird **auf dem Server gespeichert** und gilt damit für die ganze Installation — jeder Browser, jedes Handy
und jedes Home-Assistant-Panel, das das Toolkit öffnet, zeigt dieselbe Sprache. Du kannst sie auch auf dem
Anmeldebildschirm wählen, bevor du dich angemeldet hast. Eine Änderung lädt die Seite neu.

Die Übersetzungen werden von Besitzern in der Community geprüft. Wenn eine Formulierung falsch klingt, verwende
**Bessere Formulierung vorschlagen** im Sprach-Panel — es öffnet einen vorausgefüllten Bericht mit dem betreffenden Text.

## 📏 Einheiten ✅

**Imperial oder Metrisch** für alles, was angezeigt wird — Präzision in Yards oder Metern, Fläche, Schnitthöhe
und so weiter.

## ⚙️ Mähoptionen ✅

Drei echte Mäher-Einstellungen, jede zeigt, **worauf dein Mäher gerade eingestellt ist**, damit du sie mit der
offiziellen App vergleichen kannst.

| Einstellung | Was sie tut |
|---|---|
| **Bei Regen mähen** | Ob der Mäher bei Regen mäht. Ist es aus und wird Regen erkannt, kehrt der Mäher zur Ladestation zurück und du bekommst eine Benachrichtigung — und ein Zeitplan, der während Regen startet, beginnt keinen Mähvorgang. |
| **Lade-Handbremse** | Eine Parkbremse für die Ladestation: **Ein** blockiert die Räder des Mähers, während er lädt, damit er nicht von den Ladekontakten rollen oder geschoben werden kann. **Aus** lässt sie frei. *(Hieß vor v1.48.1 „Ladesperre“.)* |
| **Weg zur Ladestation** | Die Route nach Hause. **Direkter Weg** fährt geradewegs über den Rasen zurück; **Am Rand entlang** folgt stattdessen der Zonengrenze — länger, bleibt aber am Rand. *(Neu in v1.48.1.)* |

Alle drei sind **auf dem Mäher** gespeichert, gelten also auch für geplante Mähvorgänge und für Mähvorgänge, die aus
der offiziellen App gestartet werden. Wenn du eine änderst, liest das Toolkit sie vom Mäher zurück und meldet sie erst
als gespeichert, wenn der Mäher es bestätigt.

> **Behoben in v1.48.1:** Jede dieser Einstellungen, deren Wert eine „Null“ ist — **Bei Regen mähen → Aus**, die
> **Lade-Handbremse** und **Am Rand entlang** — ging auf dem Weg zum Mäher verloren, der dann behielt, was
> er ohnehin schon hatte. Sie auszuwählen sah so aus, als würde es funktionieren, änderte aber nichts. Jetzt werden sie
> korrekt übernommen.

Die Dropdowns zeigen nicht mehr „Auswählen…“ — jedes beginnt mit der echten Einstellung deines Mähers. Bis der Mäher
eine gemeldet hat, wartet das Bedienelement, statt einen Wert zu zeigen, den er nicht bestätigt hat.

## 📱 Handy und Fernzugriff 🧰

Ein kostenloser, sicherer Link, um das Toolkit von überall zu erreichen — **kein Konto anlegen, keine Router-Einrichtung,
keine Portweiterleitung** — plus ein **QR-Code**, um es wie eine App auf den Startbildschirm deines Handys zu legen.

Die Adresse ist **dauerhaft**: Sie bleibt nach einem Neustart des Mähers oder des Toolkits gleich, und es wird
**geprüft, dass sie wirklich verbindet, bevor der QR-Code angezeigt wird** — du scannst also nie einen toten Link.

👉 **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)** — einschließlich dessen, was das für die Sicherheit
bedeutet, und wie du ihn abschaltest.

## 🌱 Schwellenwerte der Zonenfrische 🧰

Nach wie vielen Tagen eine Zone orange wird, und nach wie vielen rot. Beschrieben in
**[Kalender und Zeitplanung](Calendar-and-Scheduling-de)**.

## 🛰 RTK-Präzision und Verbindungsgrenzen 🧰

Wie präzise der GPS-Fix sein muss, bevor das Toolkit den Mäher pausiert, und was bei einer abgerissenen Funkverbindung
passiert — beides **pro Zone oder Verbindungsweg** einstellbar, nicht nur global, plus jeweils ein Abstand „nahe der
Ladestation überspringen“. Diese Bedienelemente findest du in den Einstellungen der **Präzisions-Heatmap (🛰)** und der
**Verbindungs-Heatmap (📡)** auf der Karte, wo du die Zonen sehen und auswählen kannst.

👉 **[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**

## 🔑 Dashboard-Passwort

Das Passwort, das die Webseite selbst schützt — getrennt von deinem Lymow-Konto. Es hält jeden anderen in deinem
Netzwerk (oder im Internet, falls du den Fernzugriffs-Link aktiviert hast) davon ab, deinen Mäher zu fahren. Wähle
ein starkes.

## 🔔 Updates ✅

Neu in **v1.44.0**. Sagt dir, wenn eine neue Version erschienen ist, und kann sie unter Windows, macOS und Linux
für dich installieren.

| Bedienelement | Was es tut |
|---|---|
| **Nach Updates suchen** | Jetzt sofort nachsehen, statt auf die nächste geplante Prüfung zu warten |
| **Wie oft** | Stündlich, täglich, wöchentlich, monatlich — oder nie |
| **Updates automatisch installieren** | Standardmäßig aus. Installiert zu der Zeit, die du unten festlegst |
| **Installieren um** | Tageszeit für automatische Installationen — wähle eine, zu der der Mäher normalerweise auf der Ladestation steht |
| **Rollback-Version** | Zu einer früheren Version zurückkehren (nur v1.44.0 und neuer) |

Es installiert **nie, während der Mäher arbeitet** — wenn er mäht, pausiert, andockt oder zurückkehrt, wartet das
Update, bis er auf der Ladestation oder im Ruhezustand ist, statt den Tag auszulassen.

**Installieren um** richtet sich nach deinem Abschnitt **Zeitzone** oben, nicht nach der Uhr des Rechners, auf dem es
läuft — ein NAS oder Server steht sehr oft auf UTC. Behoben in v1.45.0.

Unter **Docker** und **Home Assistant** kann das Toolkit sich nicht selbst ersetzen, deshalb sind die Bedienelemente
für die automatische Installation dort ausgeblendet, statt wirkungslos angezeigt zu werden: Docker aktualisiert mit
`docker compose pull`, und das Add-on aktualisiert sich über seine eigene Seite in Home Assistant.

Es werden nur echte Releases angeboten; Testbuilds werden nie angekündigt. Die Prüfung fragt die öffentliche
Release-Seite auf GitHub, welche Version die neueste ist — nichts über dich oder deinen Mäher wird gesendet, und du
kannst sie komplett abschalten.

Docker und Home Assistant zeigen den Hinweis, werden aber auf ihre eigene Weise aktualisiert — siehe
**[Aktualisieren](Updating-de)**.

## Eine Einstellung nicht gefunden?

Manches ist dort, wo du es benutzt, und nicht in den Einstellungen:

| Du suchst | Hier ist es |
|---|---|
| Schnitthöhe, Geschwindigkeit, Muster, Winkel, Bahnabstand, Mähreihenfolge | **Mäheinstellungen** auf der Karte — **[Schnitteinstellungen](Cutting-Settings-Explained-de)** |
| Messerdrehzahl pro Zone, RTK-Grenzen pro Zone | Overlay-Einstellungen der Karte — **[RTK-Heatmaps](RTK-and-Link-Heat-Maps-de)** |
| Farbe der Mähspur und Löschen | Die Overlay-Zeile auf der Karte — **[Übersicht](Overview-Tab-de)** |
| Kamera-Wahl WiFi/4G | **[Tab „Fernsteuerung“](Remote-Tab-de)** |
| Kamera-Signalpegel — Neuverbindungspegel, 4G-Minimum, wann Auto geht und zurückkommt | Abschnitt **Kamera** oben |
| Zeitpläne | **[Kalender](Calendar-and-Scheduling-de)** |
