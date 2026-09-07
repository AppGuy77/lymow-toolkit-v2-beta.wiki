🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# FAQ

## Die Grundlagen

**Was ist das?**
Ein kostenloses Begleit-Dashboard für den Lymow One. Du lässt es auf deinem eigenen Computer laufen; es meldet
sich mit deinem Lymow-Konto an und steuert deinen echten Mäher — und bringt obendrein einen Zeitplaner, einen
Kalender mit der Mähhistorie, eine Zonenfrische-Karte, RTK- und Funkverbindungs-Heatmaps und automatische
Schutzfunktionen mit.

**Kommt es von Lymow?**
Nein. Es ist ein unabhängiges Community-Projekt — **nicht mit Lymow verbunden, nicht von Lymow unterstützt
oder freigegeben**. Frag den Lymow-Support nicht danach.

**Kostet es etwas?**
Nein. Es ist kostenlos und Open Source (GNU AGPL v3).

**Ersetzt es die offizielle App?**
Nein — es ergänzt sie. Die Kartenerstellung (Zonen zeichnen, teilen, zusammenführen) passiert weiterhin in
der offiziellen App. Alles andere ist hier meist angenehmer.

**Verliere ich damit meine Garantie?**
Es spricht mit deinem Mäher auf dieselbe Weise wie die offizielle App, über dein eigenes Konto. Aber du bist
dafür verantwortlich, deine Garantiebedingungen und die örtlichen Gesetze einzuhalten. Siehe
**[Sicherheit und Haftungsausschluss](Safety-and-Disclaimer-de)**.

---

### Kann ich das Toolkit in meiner eigenen Sprache verwenden?

Ja. Einstellungen → **Sprache** bietet 17 Sprachen, und der Anmeldebildschirm hat dieselbe Auswahl. Die Wahl
wird auf dem Server gespeichert, sodass jedes Gerät, das das Toolkit öffnet, ihr folgt. Wiki-Seiten, die es in
deiner Sprache gibt, werden über die Schaltfläche 📚 in deiner Sprache verlinkt; noch nicht übersetzte Seiten
öffnen sich auf Englisch. Siehe [Einstellungen](Settings-Tab#-language-).

## Betrieb

**Muss mein Computer an bleiben?**
**Ja, für alles Automatische.** Zeitplanung, Schutzfunktionen, Heatmaps und die Aufzeichnung der Historie
laufen alle auf deinem Computer. Der **Browser-Tab muss nicht offen sein** — aber das Programm muss laufen.

**Welches Gerät eignet sich am besten dafür?**
Etwas, das immer an und leise ist: ein Raspberry Pi, ein NAS oder Home Assistant. Ein Desktop-PC geht
auch, solange du ihn nicht in den Ruhezustand schickst.

**Muss es im selben Netzwerk wie der Mäher sein?**
**Nein** — alles läuft über die Cloud. Die **eine** Ausnahme ist der kostenlose WLAN-Kamerapfad. Installierst du
es woanders, verwendet die Kamera immer **4G/Mobilfunkdaten**. Siehe
**[Tab Fernsteuerung](Remote-Tab-de)**.

**Kann ich es auf zwei Computern gleichzeitig laufen lassen?**
Eigentlich nicht — die Lymow-Cloud erlaubt **eine Verbindung pro Konto**, zwei Instanzen (oder eine Instanz
plus die offizielle App) werfen sich also abwechselnd gegenseitig raus. Entscheide dich für eine.

**Funktioniert es mit mehreren Mähern?**
Ja. Wähle den Mäher in der Kopfzeile. Die Karte jedes Mähers wird strikt getrennt gehalten, damit ein Befehl nie
den falschen treffen kann.

**Welche Regionen werden unterstützt?**
USA, Europa, Sydney und Hongkong — wähle die, zu der dein Lymow-Konto gehört.

---

## Sicherheit und Steuerung

**Kann es mähen, während ich weg bin?**
Ja — dafür ist die Zeitplanung da. Aber bitte lies
**[Sicherheit und Haftungsausschluss](Safety-and-Disclaimer-de)**: Ein Roboter mit laufenden Messern ohne
Aufsicht ist deine Entscheidung und deine Verantwortung.

**Was passiert, wenn mein Internet mitten im Mähen ausfällt?**
Der Mäher mäht weiter — er ist autonom. Was aufhört, ist die *Überwachung* durch das Toolkit: Die
Schutzfunktionen können ihn nicht pausieren, und du siehst ihn nicht. Kommt die Verbindung zurück, verbindet
sich das Toolkit neu und holt die Historie nach.

**Drehen die Messer weiter, wenn die Kamera bei der Fernsteuerung ausfällt?**
Nein. Das manuelle Drehen der Messer im Tab Fernsteuerung ist nur erlaubt, **solange ein Live-Kamerabild
ankommt**, und das Toolkit selbst setzt das durch. Bricht das Video ab, stoppen die Messer. Normales autonomes
Mähen ist davon nicht betroffen.

**Kann es den Mäher stoppen, wenn das GPS schlecht wird?**
Ja — das ist der **RTK-Präzisionsschutz**, mit einem separaten **Verbindungsschutz** für den Fall, dass die
Funkverbindung zur Basisstation abreißt. Siehe
**[Schutzfunktionen](Safety-Guards-and-Auto-Recovery-de)**.

---

## Funktionen

**Warum wird die Messerdrehzahl als Eco/Standard/Power/Turbo statt in U/min angezeigt?**
Weil der Mäher genau das tatsächlich akzeptiert — vier Stufen. Frühere Versionen boten eine Drehzahl an, die
der Mäher auf das Maximum begrenzte, sodass die Messer **ständig auf Turbo** liefen. Namen anzuzeigen ist
ehrlich. Die *gemessene* Drehzahl steht in der Diagnose unter
**[Erweiterte Daten](Advanced-Data-Tab-de)**.

**Warum kann ich die Mähgeschwindigkeit nicht während des Mähens ändern?**
Dafür gibt es keinen Cloud-Befehl — in der offiziellen App geht dieses Bedienelement nur per Bluetooth. Die
Mähgeschwindigkeit gilt beim **Start** eines Mähvorgangs. Das Toolkit zeigt keinen Regler an, der nichts
bewirken würde.

**Warum heißt es „Präzision“ und nicht „Genauigkeit“?**
Weil das zwei verschiedene Dinge sind, und die Zahl, die der Mäher meldet, ist die erste. **Präzision** ist,
wie eng der Mäher glaubt, seine Position zu kennen — der Wert ±0,02 m. **Genauigkeit** ist, wie nah diese
Position tatsächlich an der wirklichen Position der Maschine liegt. Man kann extrem präzise und komplett falsch
sein: Ein selbstsicherer Fix, der einen Meter daneben liegt, ist präzise und ungenau. Das Toolkit sieht immer
nur die Präzisionsschätzung des Mähers selbst, also nennt es sie auch so.

**Kann ich die Schutzfunktionen in verschiedenen Teilen meines Gartens unterschiedlich einstellen?**
Ja — beide, pro Zone und pro Verbindungsweg. Präzisionsgrenzen können im Freien lockerer und an einer Straße
strenger sein; dem Verbindungsschutz kann man sagen, schwache Verbindungen zu ignorieren oder in einem
bestätigten LoRa-Funkloch, wo der Mäher per Kamera einwandfrei die Spur hält, gar nicht zu pausieren. Wo sich
Zonen überlappen, gewinnt die strengste Einstellung. Siehe **[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**.

**Meine Ladestation steht in der Garage und der Mäher fährt nicht los. Was stelle ich ein?**
Drehe **Nahe der Ladestation überspringen** hoch — es gibt es für den Präzisionsschutz und den Verbindungsschutz, bis
15 m. Innerhalb dieses Radius bleiben die Schutzfunktionen still, und das ist richtig: Lymows eigenes Andocken und
Losfahren nutzen die Kamera, nicht den Satellitenfix.

**Ich habe ein Einstellungsfenster nur zum Nachsehen geöffnet, und jetzt sind meine Einstellungen anders.**
Nutze **Abbrechen** statt „Fertig“ — jedes Einstellungsfenster hat die Schaltfläche, und sie stellt alles genau
so wieder her, wie du es vorgefunden hast, einschließlich Kartenfarben und Overlay-Schaltern. (Diese Fenster
wenden Änderungen live an, damit sich die Kartenvorschau beim Ziehen aktualisiert — genau deshalb gibt es
„Abbrechen“.)

**Warum bleibt eine Zone in der Zonenfrische rot, obwohl ich sie gemäht habe?**
Die Zonenfrische rechnet nur Zonen an, die ein **abgeschlossener** Mähvorgang tatsächlich als gemäht gemeldet
hat. Sie rät nie. Ein unterbrochener Mähvorgang zählt nicht.

**Warum ist das Satellitenbild gegenüber meinen Zonen verschoben?**
Satellitenbilder liegen in der Regel um ein paar Meter daneben. Nutze **🔓 Sperren / Luftbild ausrichten**, um das
*Foto* an die richtige Stelle zu ziehen — **deine Zonen bewegen sich nie**. Die Ausrichtung ist eine Einstellung pro
Standort, die alle Mäher dort, jeder Browser und die Kamera-Minikarten gemeinsam nutzen.

**Kann ich Zonen aus zwei verschiedenen Karten in einem Durchgang mähen?**
Ja — **Mehrere Karten verwenden**. Beide Karten müssen dieselbe Ladestation und dieselbe RTK-Basisstation
teilen. Die offizielle App kann das überhaupt nicht.

**Kann ich eine Zone ohne Bluetooth umbenennen?**
Ja, über die Cloud, und das Toolkit liest die Karte zurück, um zu bestätigen, dass es übernommen wurde. Der
neue Name erscheint auch in der offiziellen App.

**Unterstützt es Nur-Rand- oder Nur-Innenflächen-Mähen?**
Die Mähreihenfolge bietet **Innenfläche zuerst**, **Rand zuerst** und **Nur Innenfläche**. Siehe
**[Schnitteinstellungen](Cutting-Settings-Explained-de)**.

**Kann ich meine Daten exportieren?**
Ja — RTK-Logs lassen sich als CSV/TXT exportieren, das Ereignisprotokoll hat ein **📋 Kopieren**, und
Kartensicherungen können in einem Desktop-Browser als `.zip` heruntergeladen werden.

---

### Warum schaltet meine WLAN-Kamera immer auf 4G um?

Fast immer sind es die **Multicast-Einstellungen deines Routers**. Das WLAN-Bild geht direkt von deinem
Handy/PC zum Mäher, und die beiden finden sich über Multicast — blockiert der Router das, treffen sie sich
nie, und die Kamera weicht auf 4G aus (das stattdessen über die Cloud läuft).

Schalte **beides** EIN: **Multicast-Routing** (meist unter LAN → IPTV) und **IGMP Snooping** (meist unter
Wireless → Professionell). IGMP Snooping auszuschalten macht die WLAN-Kamera kaputt.

Dass das die Ursache ist, erkennst du daran, dass **auch die WLAN-Kamera der offiziellen Lymow-App
versagt** — sie braucht dasselbe. Details und ein funktionierendes Beispiel: **[Fehlerbehebung](Troubleshooting-de)**.

Seit v2.1.8 versucht das Toolkit zuerst sein eigenes Relais („WiFi über das Toolkit“: Das Toolkit holt die
Kamera über dein Heimnetz und reicht sie an dich weiter), sodass es auch mit einem Router, der Multicast
blockiert, meist ein WLAN-Bild gibt — 4G ist nur die letzte Möglichkeit.

## Datenschutz und Sicherheit

**Wohin gehen meine Zugangsdaten?**
Zur Lymow-Cloud, genau wie bei der offiziellen App. Gespeichert werden sie auf **deinem** Rechner. Niemand
sonst erhält sie.

**Werden meine Daten irgendwohin gesendet?**
Keine Analysedienste von Dritten, keine Telemetrie an das Projekt. Deine Karte, Historie und Einstellungen
bleiben im Datenordner des Toolkits auf deinem Computer.

**Ist der Fernzugriffs-Link sicher?**
Er macht dein Dashboard aus dem Internet erreichbar, geschützt durch dein Dashboard-Passwort. Verwende ein
starkes, einzigartiges Passwort oder bleib beim Zugriff über LAN/VPN. Er ist aus, solange du ihn nicht
aktivierst. Siehe **[Fernzugriff](Remote-Access-and-Phone-de)**.

**Warum meldet Windows Defender die .exe?**
Fehlalarm wegen eines unsignierten Installers. Nimm die **`.msi`**. Details unter
**[Installation unter Windows](Install-Windows-de)**.

---

## Updates und Support

**Wie aktualisiere ich?**
Lade die [neueste Version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) erneut herunter
und installiere sie drüber. Deine Daten bleiben erhalten. Siehe **[Aktualisieren](Updating-de)**.

**Woher weiß ich, was sich geändert hat?**
**[Versionshistorie](Release-History)** — in verständlichem Klartext geschrieben.

**Wo bekomme ich Hilfe?**
In der [Facebook-Gruppe](https://www.facebook.com/share/g/1Jc7YfPStf/) für Fragen, über
[Issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) für Fehler und über eine
[vertrauliche Meldung](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)
für Sicherheitsprobleme. Siehe **[Fehler melden](Reporting-Bugs-and-Security-de)**.

**Kann ich mitwirken oder eine Funktion vorschlagen?**
Ja — eröffne einen
[Feature-Wunsch](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
Rückmeldungen aus der Praxis zur **Fehlerbehebung des Mähers** sind besonders wertvoll: welcher Fehlercode und
was passiert ist.
