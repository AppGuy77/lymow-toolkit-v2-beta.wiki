🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Karten, Zonen und Sicherungen

Deine Karte — Zonen, Verbindungswege, Sperrzonen, die Ladestation und die RTK-Basisstation — lebt auf dem Mäher und in deinem
Lymow-Konto. Das Toolkit liest sie live, zeichnet sie exakt und gibt dir Werkzeuge zum Sichern und
Wiederherstellen, die die offizielle App nicht hat.

> **Das Toolkit erstellt oder bearbeitet keine Kartengeometrie.** Zonen zeichnen, teilen und zusammenführen
> sowie Sperrzonen festlegen passiert weiterhin in der offiziellen Lymow-App (das ist eine Bluetooth-
> Kartierungsaufgabe). Was das Toolkit hinzufügt, ist alles *rund um* die Karte: Benennen, Sichern,
> Wiederherstellen, Kopieren zwischen Mähern und Mähen über mehrere Karten hinweg.

## Zonen auswählen und mähen ✅

Tippe Zonen auf der Karte an, um sie auszuwählen, und verwende dann die schwebende Schaltfläche **Mähen**.

**Es gibt keine künstlichen Grenzen.** Das Toolkit lässt dich **jede** Zone auswählen und mähen — auch
Zonen über mehr als eine Karte hinweg und Zonen, die du gerade in der offiziellen App zusammengeführt hast und die noch keinen
Namen haben. Zonen werden nie als „unerreichbar“ ausgegraut. Eine Zone ist mähbar, sobald der **Mäher**
sie aktiviert hat — dieselbe Regel wie in der offiziellen App. Kann der Mäher eine Stelle wirklich nicht erreichen,
meldet *er* „Zone nicht erreichbar“ — diese Entscheidung liegt bei der Lymow-Firmware,
nicht beim Toolkit.

**Deine Auswahl übersteht das Schließen der App.** Seit v1.46.2 gilt: Wählst du Zonen aus, startest den Mähvorgang und
schließt dann das Toolkit, bringt ein erneutes Öffnen die ausgewählten Zonen **mit ihren Mähreihenfolge-Nummern** zurück, so
lange der Mähvorgang läuft. Es werden nur Zonen wiederhergestellt, die auf der gerade geladenen Karte existieren, und ein
Mähvorgang, den du aus der offiziellen App gestartet hast, wird aus der eigenen Zonenliste des Mähers wiederhergestellt. Sobald der Mähvorgang beendet ist,
wird nichts wiederhergestellt — eine abgeschlossene Aufgabe zeichnet ihre Auswahl nie erneut.

## Eine Zone umbenennen ✅ — ganz ohne Bluetooth

Wähle **eine** Zone aus und drücke **Umbenennen…**. Der Name wird über die Cloud an den Mäher gesendet — über denselben
Kanal wie in der offiziellen App — und das Toolkit **liest die Karte anschließend zurück** und bestätigt,
dass der neue Name wirklich angekommen ist, bevor es dir Erfolg meldet.

Das ist besonders praktisch für eine frisch zusammengeführte Zone, die noch keinen Namen hat, damit du sie später
leicht wiederfindest. Die Umbenennung erscheint auch in der offiziellen App.

## 🧩 Mehrere Karten verwenden — über mehr als eine Karte mähen 🧰

Der Mäher hält **immer nur eine aktive Karte**, weshalb die offizielle App überhaupt nicht über mehrere Karten
hinweg mähen kann. Das Toolkit umgeht das:

1. Schalte **Mehrere Karten verwenden** ein und lege die Zonen einer anderen gespeicherten Karte über die aktuelle.
2. Tippe Zonen auf **beiden** Karten an, in der Reihenfolge, in der sie gemäht werden sollen.
3. Starte den Mähvorgang — er läuft als **ein Auftrag**.

Im Hintergrund gruppiert das Toolkit die Zonen nach Karte und arbeitet sie der Reihe nach ab: zur Ladestation (ein sicherer Punkt,
den alle Karten gemeinsam haben), aktive Karte wechseln, diese Gruppe mähen, und weiter zur nächsten.

> **Voraussetzung:** Beide Karten müssen **dieselbe Ladestation** verwenden. Sie dürfen **verschiedene RTK-Basen** verwenden
> *(v2.6-beta)*: Jede gespeicherte Karte enthält die Basis, mit der sie erstellt wurde, und wechselt der Lauf zu einer Karte,
> die mit einer anderen Basis erstellt wurde, bindet das Toolkit den Mäher an diese Basis, wartet auf die Bestätigung
> des Mähers und dann auf die RTK-Verbindung, bevor gemäht wird. Lehnt der Mäher die Bindung ab, stoppt der Lauf und
> nennt den Grund. Ein großes Grundstück mit mehreren Basen lässt sich in einem Lauf mähen.

Weil das vom Toolkit gesteuert wird, muss das Toolkit den ganzen Durchlauf über laufen. Es gibt eine
**Abbrechen**-Schaltfläche, falls du ihn zwischendurch stoppen musst.

## 💾 Kartensicherungen ✅

In **[Einstellungen](Settings-Tab-de)** → Karten:

| Aktion | Was sie macht |
|---|---|
| **Aktuelle Karte sichern** | Speichert eine Kopie der aktuellen Karte des Mähers |
| **Sicherung benennen** | Gib ihr einen aussagekräftigen Namen — „Frühling, vor dem Zusammenführen“ |
| **Wiederherstellen** | Spielt eine gespeicherte Karte zurück auf den Mäher — und bindet die RTK-Basis, mit der sie erstellt wurde, falls die von der aktuell gebundenen abweicht |
| **Zwischen Mähern kopieren** | Überträgt eine Karte auf einen zweiten Mäher, der dieselbe RTK-Basisstation nutzt |

Du kannst beim Wiederherstellen auch auswählen, welchen **Verbindungsweg** eine Sicherung verwendet.

### Wann sichern

- **Bevor du in der offiziellen App neu kartierst oder Zonen zusammenführst.** Kartierungsfehler sind mühsam
  rückgängig zu machen, eine Sicherung dauert Sekunden.
- **Vor einem Firmware-Update.**
- **Bevor du das Toolkit deinstallierst**, falls du Kopien behalten möchtest (siehe
  **[Deinstallieren](Uninstalling-de)**).
- Ab und zu, einfach so. Deine Karte steht für echte Stunden, in denen du die Grenze abgelaufen bist.

### Wiederherstellen

Wiederherstellen ersetzt die aktuelle Karte des Mähers. Der Mäher sollte dabei **im Ruhezustand und an der Ladestation** sein.
Lass das Toolkit nach einer Wiederherstellung die Karte neu einlesen — du siehst, wie die Zonen neu gezeichnet werden — bevor du
einen Mähvorgang startest.

Jede Sicherung in der Liste zeigt die **RTK-Basis**, mit der sie erstellt wurde, und ob das die Basis ist, an die der
Mäher gerade gebunden ist *(v2.6-beta)*. Das Wiederherstellen einer Karte, die mit einer anderen Basis erstellt wurde, bindet
diese Basis automatisch, mit demselben Befehl, den die Lymow-App beim Koppeln einer Basis sendet; das Toolkit wartet auf
die Bestätigung des Mähers und sagt dir das Ergebnis. Lehnt der Mäher ab, bleibt er auf seiner aktuellen
Basis.

> ⚠️ **Eine Karte auf einen anderen Mäher zu kopieren funktioniert nur, wenn beide Mäher dieselbe RTK-Basisstation verwenden**, denn
> die Koordinaten der Karte sind relativ zur realen Position dieser Basisstation. Kopierst du eine Karte auf einen Mäher
> an einer anderen Basisstation, liegen die Zonen auf dem Boden an der falschen Stelle.

## Wo deine Kartendaten liegen und warum sie sensibel sind

Deine Karte ist die **GPS-Grenze deines Grundstücks**. Das Toolkit bewahrt sie auf deinem eigenen Computer auf:

| Plattform | Speicherort |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | im Installationsordner |
| Docker | der Ordner `./data` neben `docker-compose.yml` |
| Home Assistant | der dauerhafte Datenordner des Add-ons |

> 🔒 **Füge niemals rohe Karten- oder GPS-Daten in ein öffentliches Issue, einen Forumsbeitrag oder einen Facebook-Kommentar ein.**
> Es ist der Standort deines Zuhauses. Siehe
> **[Fehler und Sicherheitsprobleme melden](Reporting-Bugs-and-Security-de)**.

## Das Satellitenbild ausrichten 🧰

Satellitenbilder liegen meist ein paar Meter daneben, wodurch deine Zonen falsch aussehen, selbst
wenn sie perfekt sind. Klicke auf der Karte auf **🔓 Bild sperren / ausrichten**, ziehe das **Foto**, bis
es zu deinen echten Zonen passt, und sperre es wieder.

**Deine Zonen bewegen sich nie — nur das Hintergrundbild.** Die Ausrichtung wird pro
Mäher gemerkt.


### 🗺️ Straßennamen auf der Satellitenkarte *(v1.46)*

Mit **Satellit** und **Straßenkarte** beide eingeschaltet bekommst du eine Hybridansicht: Straßen und Ortsnamen
über dem Luftbild, sodass du den Rasen siehst und trotzdem erkennst, welche Straße welche ist. Mit
Satellit aus ist die Straßenkarte wie bisher der Hintergrund. Mit beiden aus bekommst du einen schlichten Hintergrund, der
komplett offline funktioniert.

Die Beschriftungen werden von der **🔓 Bildausrichtung** nie verschoben — die verschiebt das *Foto*, damit es zu deinen
Zonen passt, und die Beschriftungen sind bereits an der richtigen Stelle.


## Sicherheit bei mehreren Mähern 🔒

Die Karte jedes Mähers wird strikt getrennt gehalten. **Keine Kartenänderung und kein Mähvorgang kann gesendet werden, bevor die
eigene Live-Karte dieses Mähers angekommen ist** — ein Befehl kann also nie auf die Karte eines anderen Mähers wirken, was
einen Roboter seine Position verlieren lassen könnte.

Seit v1.46.2 bleibt der Kartenbereich währenddessen nicht mehr leer. Deine **zuletzt gespeicherte Karte für diesen
Mäher** wird sofort gezeichnet, beschriftet mit *„Zeigt deine zuletzt gespeicherte Karte — warte auf die aktuelle Karte des Mähers,
bevor etwas geändert wird…“*, und wird ersetzt, sobald die Live-Karte eintrifft. Jede Kartenaktion
bleibt bis dahin gesperrt, genau wie bisher — du kannst schauen, aber nichts ändern und keinen Mähvorgang
gegen eine Karte starten, die der Mäher nicht bestätigt hat.

Wird dieser Datenstrom unterbrochen, **fragt das Toolkit jetzt von selbst erneut nach**, statt endlos bei
„Die aktuelle Karte dieses Mähers wird geladen…“ hängen zu bleiben. Dieser Zustand trat früher am häufigsten direkt nach
einem Update auf, und man musste die offizielle App öffnen, um ihn zu lösen.
