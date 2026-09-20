🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Übersicht

Dein Hauptbildschirm: Live-Status, die Karte und die Bedienelemente, die den Mäher tatsächlich bewegen.

> **Zwei Markierungen, die in diesem Wiki überall verwendet werden**
> ✅ **Auch in der offiziellen App** — ändert eine echte Einstellung am Mäher oder in deinem Konto, sodass
> die offizielle Lymow-App sie ebenfalls sieht.
> 🧰 **Nur im Toolkit** — das kann die offizielle App nicht. Es wirkt trotzdem auf deinen echten Mäher, aber
> nur, solange das Toolkit läuft.

## Statusleiste 🧰

Eine kompakte Leiste am oberen Rand, die auch über der Vollbild-Kamera und der Karte liegt:

- **RTK-Präzisionsnadel** — grün = Fixed (Zentimetergenauigkeit), orange = Float (ungefähr), rot = kein Fix — mit dem Live-Wert, z. B. ±0,02 m. Die Farbe ist das Urteil des Toolkits aus zwei Messwerten, dem Positionierungs-Flag des Mähers und dem aktuellen eigenen Status des RTK-Empfängers; wenn sie sich widersprechen, sagt der Hover der Nadel, welcher entschieden hat.
- **Akku**-Anzeige und Prozentwert.
- **Status**-Wort — Mäht, Pausiert, Kehrt zur Ladestation zurück, Lädt, Fehler und so weiter.
- **WiFi**- und **4G**-Symbole — welche Verbindung der Mäher gerade tatsächlich nutzt.

Die Statuskarten unter der Karte zeigen dieselben Dinge in voller Länge. Die **Status**-Karte trägt die
runde 💡-Licht-Schaltfläche, dieselbe wie auf der Kamera (leuchtend = an, dunkel = aus, gestrichelt = der Mäher
hat sein Licht noch nicht gemeldet); tippe darauf, um das Licht umzuschalten, und sieh im **[Tab Fernsteuerung](Remote-Tab-de)**
nach, wie das Toolkit es mit dem Mäher bestätigt. **WiFi / 4G** ist eine Karte: die WiFi-Zeile zuerst,
die 4G-Zeile darunter.
- **Fortschritt in %** des aktuellen Mähvorgangs.
- **📡 Verbindungsrate** — die aktuellen Bits pro Sekunde auf der RTK-Funkverbindung.

Wenn die Verbindung zur Lymow-Cloud hakt, sagt es die Kopfzeile ehrlich —
„wird neu verbunden…“ oder „eine andere App nutzt dieses Konto“, wenn etwas anderes die
einzige Verbindung belegt hat, die dein Konto haben darf (siehe **[Fehlerbehebung](Troubleshooting-de)**).

## Die Karte 🧰

Deine echten RTK-Zonen, gezeichnet über Satelliten- oder Straßenkartenbilder.

- **Satellit** und **Straßenkarte** lassen sich unabhängig voneinander ein- und ausschalten. Schalte **beide aus**, um den
  Hintergrund komplett auszublenden und nur deine Zonen zu zeigen — vollständig offline und bei einer langsamen
  Verbindung deutlich übersichtlicher. Dieselbe Wahl gilt auch für die Mini-Karte in den Kameraansichten.
- **🔓 Bild sperren / ausrichten** — Satellitenfotos liegen meist um ein paar Meter daneben. Entsperren,
  **das Foto verschieben**, bis es mit deinen echten Zonen übereinstimmt, dann wieder sperren. **Deine Zonen
  bewegen sich nie — nur das Hintergrundbild**. Die Ausrichtung ist **eine Einstellung pro Standort**:
  alle Mäher in diesem Garten, jeder Browser, die Kamera-Minikarten und der Telefon-Link nutzen dieselbe (ein
  Mäher ohne Standort teilt sich eine Ausrichtung für das ganze Konto).
- Mäher, Ladestation und RTK-Basisstation werden in **echter Originalgröße** gezeichnet (der Mäher ist 56 cm
  breit) und behalten beim Zoomen die richtige Größe. Der Mäher gleitet zwischen den GPS-Updates sanft weiter,
  statt zu springen.
- **📷 Kamera-Symbol** (oben rechts) öffnet die Live-Ansicht, ohne die Karte zu verlassen. Die Kamera ist nicht mehr nur zum Ansehen da: **Fortsetzen / Pausieren**, **Ladestation** (wird bei einem Fehler zu **⚠ Fehler löschen**) und **Aufgabe abbrechen** sitzen direkt auf dem Bild, sodass du auf das reagieren kannst, was du siehst — einen Fehler löschen, andocken, abbrechen —, ohne die Kamera zu schließen. Ein Banner sagt dir, ob der Mäher auf einem Fehler stehen geblieben ist. Ein **Kamera anlassen**-Schalter (im Pop-up und in dessen Vollbild) hält die Live-Ansicht am Laufen, wenn du in ein anderes Fenster klickst oder minimierst, statt anzuhalten, um Daten zu sparen — er betrifft nur diese Kamera, nie die Fernsteuerung, und bei 4G nutzt er weiterhin mobile Daten, während das Fenster ausgeblendet ist.
- **🎯 Auf den Mäher zentrieren** (direkt unter dem Kamerasymbol) springt mit der Karte zum Mäher und zoomt
  auf ihn — für den Fall, dass du beim Betrachten des ganzen Grundstücks weggeschoben hast oder in eine Zone
  gezoomt bist und die Maschine nicht findest. Im Flottenmodus, wenn mehrere Mäher auf der einen Karte sind, öffnet es eine Auswahl, damit du wählst, auf welchen Mäher zentriert werden soll; ein Mäher, der noch keine Live-Position gemeldet hat, wird angezeigt, aber ausgegraut. Es bewegt nur die Karte: Der Mäher wird nicht angefasst, und deine
  Overlays und die Bildausrichtung bleiben, wie sie waren. Es zoomt nur **hinein**, ein Tipp darauf, wenn du schon
  nah dran bist, zentriert also neu, ohne dich wieder herauszuziehen, und es folgt dem Mäher danach nicht weiter.

### Karten-Overlays

### Die Mäherauswahl

Das Dropdown oben wählt, welchen Mäher das Toolkit steuert — alle Tabs folgen ihm. Das Wort hinter dem
Namen ist die Erreichbarkeit dieses Mähers. Seit **v1.48.2** wird sie laufend neu geprüft, während du das
Toolkit benutzt, und solange du verbunden bist, stammt sie aus Daten, die tatsächlich von diesem Mäher
eintreffen; davor wurde sie einmal beim Start gelesen und nie wieder, sodass ein Mäher, der in diesem Moment
schlief, so lange **(offline)** anzeigen konnte, wie das Toolkit lief — mit seinen Live-Daten auf dem Bildschirm.
Kann der Zustand nicht bestätigt werden, wird nur der Name angezeigt statt eines Worts, hinter dem man nicht stehen kann.

Eine Reihe von Schaltern steuert, was darüber gezeichnet wird. Jeder merkt sich, ob du ihn eingeschaltet gelassen hast.

| Overlay | Was es zeigt |
|---|---|
| **Gemäht** | Die tatsächlich gemähte Fläche, so wie der Mäher selbst sie meldet — ausgelassene Stellen inklusive |
| **🛰 Präzisions-Heatmap** | Wie gut der GPS/RTK-Fix über dein Grundstück hinweg ist |
| **📡 Verbindungs-Heatmap** | Wie gesund die Funkverbindung RTK-Basisstation ↔ Mäher an jeder Stelle ist |
| **🌱 Zonenfrische** | Jede Zone eingefärbt danach, wie lange sie zuletzt vollständig gemäht wurde |
| **📍 Bei Fehler markieren** | Setzt eine Markierung an der Stelle, an der ein Mäher auf einen von Ihnen gewählten Fehlercode gestoßen ist — über die gesamte Flotte hinweg |

**Präzisions-Heatmap** und **Verbindungs-Heatmap** haben ihre eigene Seite:
**[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**. Die **Zonenfrische** wird in
**[Kalender und Zeitplanung](Calendar-and-Scheduling-de)** behandelt.

### Das Gemäht-Overlay im Detail

Das ist das Overlay, das dir **ausgelassene Streifen und Überlappungen** zeigt.

- Es zeichnet **den Boden, den der Mäher als gemäht meldet** — keine Schätzung und keine dünne Spur aus
  abgetasteten Punkten. Es nutzt die eigene Aufzeichnung des Mähers über die gemähte Fläche, dasselbe, was die
  Lymow-App zeichnet, und dazu gehören auch die **ungemähten Stellen innerhalb einer Zone**, die durchscheinen,
  sodass du genau siehst, was ausgelassen wurde.
- Es **hält Schritt, während der Mähvorgang noch läuft**, du kannst also zusehen, wie sich der Rasen füllt, statt
  auf das Ende des Mähvorgangs zu warten.
- Nur dort, wo der Mäher wirklich mäht (innerhalb deiner Zonen), **blau**, wo er durch einen
  Verbindungsweg fährt, und **nie** in Sperrzonen oder über freies Gelände.
- **Die Färbung zeigt nur, was dein Mäher als gemäht gemeldet hat.** Bis v1.48.1 wurde eine Zone in dem Moment
  komplett gefüllt, in dem der Mäher sie als fertig meldete — das deckte auch Boden ab, den der Mäher nie erreicht
  hat: um Hindernisse herum, übersprungene Streifen, Ecken, in die er nicht hineinkam. Seit **v1.48.2** ist diese
  Füllung der ganzen Zone weg, eine fertige Zone kann also echte Lücken zeigen. Das ist Absicht: Eine Lücke auf der
  Karte ist eine Lücke auf dem Rasen. Das gilt für normale Mähvorgänge und Kreuzschnitte gleichermaßen.
- Es zeigt die **aktuelle Mähsitzung** und übersteht Pausen und Nachladen mitten im Mähvorgang.
- **Seit v1.47 löscht ein neuer Mähvorgang die Färbung nur für die Zonen, die dieser Mähvorgang tatsächlich mäht** —
  egal, ob er vom Toolkit, von der offiziellen App oder von einem Zeitplan kam. Mähst du den Vorgarten, bleibt der
  Hintergarten genau so, wie du ihn verlassen hast. Vor v1.47 löschte jeder Mähvorgang die ganze Karte dieses Mähers.
- **Der Querdurchgang eines Kreuzschnitts wird in eigener Farbe gezeichnet** (standardmäßig orange), über dem
  ersten Durchgang, sodass ein Streifen, den er noch nicht erreicht hat, darunter weiterhin als gemäht erscheint und
  sich abhebt. Farbe und Transparenz stellst du neben dem Kontrollkästchen **Kreuzschnitt** ein — siehe
  [Schnitteinstellungen](Cutting-Settings-Explained-de). Beide Farben bleiben nach dem Mähvorgang auf der Karte,
  auch nach einem Abbruch und einer Rückkehr zur Ladestation.
- Das **Farbfeld** neben dem Schalter ist das Live-Quadrat, das deine gewählte Färbungsfarbe zeigt;
  klick darauf, um sie zu ändern. Deine Wahl wird browserübergreifend gespeichert.
- Die **🗑️-Schaltfläche** löscht die Färbung von Hand. Dieses Löschen ist **dauerhaft** — sie taucht später
  nicht wieder auf und überlebt Neustarts — bis du wieder mähst.
- Den Schalter **auszuschalten blendet die Färbung nur aus**. Die Aufzeichnung läuft im Hintergrund weiter.
- Wird **pro Mäher** gespeichert und übersteht Verschieben, Zoomen, Neuverbindungen, App-Neustarts und den
  Wechsel zwischen Mähern.

**Mähvorgänge, die aus der offiziellen Lymow-App gestartet wurden.** Wird ein Mähvorgang aus der offiziellen App
gestartet — oder von einem dort angelegten Zeitplan —, sagt der Mäher dem Toolkit nie, welche Zonen dieser
Mähvorgang abdecken wird; er meldet Zonen nur, sobald er sie abgeschlossen hat. Vom Toolkit gestartete Mähvorgänge
sind nicht betroffen. In der Praxis: Wird ein aus der App gestartener Mähvorgang unterwegs abgebrochen, kann das
Toolkit nicht erkennen, zu welcher Zone diese Teilfärbung gehört, also wird sie beim Start des nächsten Mähvorgangs
gelöscht statt behalten. Abgeschlossene Zonen werden in beiden Fällen korrekt erfasst.

### Bei Fehler markieren im Detail 🧰

Der Umschalter **📍 Bei Fehler markieren** setzt eine farbige, antippbare **Markierung auf die Karte an genau der Stelle, an der ein Mäher auf einen Fehler gestoßen ist** — so gehen Sie direkt zur Problemstelle auf Ihrem Rasen, statt zu raten, wo ein Fehler aufgetreten ist.

- Öffnen Sie das zugehörige **⚙️** und wählen Sie die **Fehler- oder Warncodes**, die Sie interessieren (zum Beispiel *E44 — Stoßstange klemmt*). Die Liste ist derselbe Fehlerkatalog, den der Mäher meldet, sie weicht also nie ab. Drücken Sie **＋**, um einen Code hinzuzufügen, **✕**, um einen zu entfernen, und dann **Speichern**.
- Die Codes und die Markierungsfarbe sind **global — sie gelten für jeden Mäher**. Das ist der Flottenmodus: Die Fehler jedes Mähers erscheinen **live** auf der einen gemeinsamen Karte, und jede Markierung ist **mit dem Mäher beschriftet**, der sie ausgelöst hat (fahren Sie mit dem Zeiger über eine Markierung oder tippen Sie sie an, um zu sehen, welcher es war), sodass überlappende Markierungen nie mehrdeutig sind.
- Nur Fehler, die **auftreten, nachdem Sie das Overlay eingeschaltet haben**, werden markiert — ältere Fehler werden nicht nachträglich eingetragen. Schalten Sie es aus und wieder ein, beginnt die Zählung von vorn.
- Hat ein Mäher in dem Moment, in dem der Fehler auftritt, **keinen aktiven Satelliten-Fix** — bereit, angedockt oder genau beim Anhalten —, verwendet die Markierung die **letzte bekannte Position** dieses Mähers und wird als **ungefähr** gekennzeichnet (gestrichelter Umriss und ein `~` an der Beschriftung). Sie erfindet niemals eine Position.
- Jeder markierte Fehler wird zudem mit Breiten- und Längengrad in das **Ereignisprotokoll** geschrieben, sodass die Markierungen **nach einem Neuladen wieder erscheinen**.
- Eine **Markierungsfarbe** für alle Fehler, im ⚙️ eingestellt wie die anderen Kartenfarben und browserübergreifend gespeichert. Tippen Sie auf eine Markierung, um Mäher, Code, Uhrzeit und die genaue Position zu sehen.

### Die Karte merkt sich, wo du warst *(v1.47)*

Position und Zoom werden **pro Mäher** gespeichert, sodass du beim Öffnen des Toolkits wieder dort landest, wo du
warst, statt auf das ganze Grundstück hinausgeworfen zu werden. Die **🔄️-Schaltfläche** direkt unter der
Vollbild-Schaltfläche setzt die Ansicht wieder auf das ganze Grundstück zurück.

### Schnittwinkel-Vorschau ✔️

Wenn du mehrere Zonen gleichzeitig auswählst, zeichnen die Schnittwinkel- und Kreuzschnitt-Vorschauen
**den eigenen Winkel jeder Zone**, statt allen einen gemeinsamen Winkel aufzuzwingen — eine Schachbrett-Vorschau
über mehrere Zonen stimmt also wirklich.

### Zonen zum Mähen auswählen ✅

Tippe Zonen auf der Karte an, um sie auszuwählen.

- **Keine künstlichen Grenzen.** Das Toolkit lässt dich **jede** Zone auswählen und mähen — auch Zonen
  über mehr als eine Karte hinweg und Zonen, die du gerade in der offiziellen App zusammengelegt hast und die noch
  keinen Namen haben. Es graut Zonen nicht aus und sperrt sie nicht als „unerreichbar“. Eine Zone ist mähbar, sobald
  der **Mäher** sie aktiviert hat — dieselbe Regel, die auch die offizielle App verwendet. Kommt der Mäher
  wirklich irgendwo nicht hin, meldet *er* „Zone nicht erreichbar“ — diese Entscheidung liegt bei der
  Lymow-Firmware, nicht beim Toolkit.
- **Eine Zone umbenennen — ohne Bluetooth.** Wähle eine Zone aus und drücke **Umbenennen…**. Der neue Name
  geht über die Cloud an den Mäher (derselbe Weg, den die offizielle App nutzt), und das Toolkit
  **liest die Karte zurück**, um zu bestätigen, dass er übernommen wurde, bevor es „fertig“ meldet. Praktisch, um
  eine frisch zusammengelegte Zone zu benennen. Die Umbenennung erscheint auch in der offiziellen App.

Mehr dazu: **[Karten, Zonen und Sicherungen](Maps-Zones-and-Backups-de)**.

## Schwebende Steuerleiste 🧰 — das bewegt den echten Mäher

Drei große Schaltflächen, die am unteren Bildschirmrand angeheftet sind und beim Scrollen an Ort und Stelle bleiben:

- **Mähen / Pausieren / Fortsetzen** — eine Schaltfläche, die dem Zustand des Mähers folgt. Wenn ein Mähvorgang
  **unterwegs abgebrochen** ist — er ist zum Laden zurückgefahren oder seine eigene Fehler-Rückkehr hat ihn nach
  Hause gebracht —, steht hier **Fortsetzen**, nicht Mähen starten, weil die Aufgabe nicht beendet ist. (Mähen
  starten würde dort einen ganz neuen Mähvorgang beginnen und den Rest des Schnitts verwerfen.) Während der Mäher
  **zur Ladestation fährt**, ist **Pausieren** die einzige Wahl.
- **🏠 Ladestation** — schickt ihn nach Hause, mit der Wahl *Laden & fortsetzen* oder *Andocken & abbrechen*. Sie
  wird automatisch zu **⚠ Fehler löschen**, wenn der Mäher einen Fehler hat, damit du ihn an derselben
  Stelle löschen kannst.
- **Aufgabe abbrechen** — stoppt den Mähvorgang, wo er gerade ist, ohne anzudocken. Sie bleibt für einen
  unvollendeten Mähvorgang auf der Ladestation verfügbar, damit du ihn verwerfen kannst, statt ihn fortzusetzen.

Ein unvollendeter Mähvorgang wird außerdem als **Mähvorgang pausiert** mit dem erreichten Fortschritt angezeigt, statt
des Ergebnisses des vorherigen Mähvorgangs.

**Meldungen auf dieser Seite gibt es nur bei Fehlern** — Fehler und Warnungen des Mähers sowie die Versuche des
Toolkits, sie zu löschen und fortzusetzen. Routine-Ereignisse (Mähvorgang gestartet, angedockt, Einstellungen
geschrieben) landen im **[Ereignisprotokoll](Advanced-Data-Tab-de)**, ohne dich zu unterbrechen.

Jede Aktion, die zählt (Starten, Abbrechen, Ladestation), fragt vorher kurz nach Bestätigung, und
Bestätigungen erscheinen in der **Bildschirmmitte**, damit sie sich hinter nichts verstecken können.

## Mäheinstellungen ✂️

Die Schaltfläche **Mäheinstellungen** auf der Karte öffnet alles dazu, *wie* gemäht wird — Höhe,
Geschwindigkeit, Bahnabstand, Messerdrehzahl, Muster, Winkel, Mähreihenfolge, Randrunden, Verhalten bei Hindernissen —
mit einer Live-Vorschau der Mähstreifen, während du die Regler ziehst. Eine Schaltfläche **Alle Einstellungen speichern**
sichert alles, und der Mäher nutzt die Werte ab deinem nächsten Mähvorgang.

Es gibt eine Regel, die entscheidet, ob eine Einstellung für bestimmte Zonen oder für alles gespeichert wird, und
die solltest du verstehen, bevor du etwas änderst:

👉 **[Schnitteinstellungen erklärt](Cutting-Settings-Explained-de)**

## Mehrfach-Durchgang (Aufholen) ⧉ 🧰

Für hohes oder verwildertes Gras: Die ausgewählten Zonen **mehrmals in einem Lauf** mähen, jeder Durchgang mit
**eigener Schnitthöhe**, damit du das Gras schrittweise herunterholst, statt es zu skalpieren.

- Schalte **⧉ Mehrfach-Durchgang (Aufholen)** unter den Kartenbedienelementen ein.
- Ziehe **Anzahl der Durchgänge** (1–9) — so viele Schnitthöhen-Balken erscheinen, einer pro Durchgang.
- Optional setzt du den Haken bei **Jeden Durchgang in einem anderen Winkel mähen** für ein sauberer schraffiertes Ergebnis.
- **Rand (Kante)** legt fest, wann der Rand gemäht wird: **Jeder Durchgang** (Standard),
  **Nur erster Durchgang** oder **Nur letzter Durchgang**.
- Jeder Durchgang kann außerdem seinen eigenen **Bahnabstand**, seine eigene **Mähgeschwindigkeit**, **Messerdrehzahl** und
  sein eigenes **Muster** haben — nicht nur die Höhe. Jeder Durchgang wird auf dem Mäher eingerichtet und bestätigt, bevor
  er zu schneiden beginnt, und wenn sich ein Durchgang nicht einrichten lässt, **stoppt der Lauf und sagt dir, welche
  Einstellung fehlgeschlagen ist**, statt ihn mit den Einstellungen des vorherigen Durchgangs zu mähen.
- Drücke **Mähen starten**. Es läuft **auf deinem Computer** — du kannst die Seite schließen. Die Fortschrittskarte
  zeigt **Durchgang X/N** und den Gesamtprozentwert.
- **Zwischen den Durchgängen fährt er nicht nach Hause.** Normalerweise kehrt der Mäher in dem Moment zur Ladestation
  zurück, in dem ein Mähvorgang endet; zwischen den Durchgängen mäht diese Fahrt nichts, also nimmt das Toolkit den
  nächsten Durchgang dort auf, wo der Mäher steht. Ist der Akku wirklich niedrig, darf er wie gewohnt laden gehen.
- Deine gespeicherte Schnitthöhe und dein Winkel werden **automatisch wiederhergestellt**, wenn der Lauf endet oder
  abgebrochen wird.

## Mehrere Karten verwenden 🧩 🧰

Lege die Zonen einer anderen gespeicherten Karte über die aktuelle, tippe Zonen auf **beiden** Karten in der
gewünschten Reihenfolge an und mähe sie alle in einem Lauf. Beide Karten müssen dieselbe Ladestation und
RTK-Basisstation verwenden, damit sie zusammenpassen. Die offizielle App kann überhaupt nicht über Karten hinweg mähen.
Siehe **[Karten, Zonen und Sicherungen](Maps-Zones-and-Backups-de)**.

## Sicherheit bei mehreren Mähern 🔒 🧰

Hast du mehr als einen Mäher, wird die Karte jedes Mähers getrennt gehalten. Beim Wechsel des Mähers erscheint
**„Die aktuelle Karte dieses Mähers wird geladen…“**, bis die eigene Live-Karte dieses Mähers angekommen ist, sodass
ein Befehl nie gegen die Karte eines anderen Mähers gesendet werden kann — was einen Roboter seine Position verlieren
lassen könnte.

## Abschluss, Verlauf und Benachrichtigungen 🧰

- **Genauer Abschluss.** Wenn ein Mähvorgang endet, liest das Toolkit den **eigenen Abschlussbericht des Mähers** —
  du bekommst also den exakten Prozentwert und ob er **Abgeschlossen** oder **Abgebrochen** wurde, keine
  Schätzung. Jeder beendete Mähvorgang (Prozent, Fläche, Laufzeit) wird in deinem Verlauf gespeichert.
- **Benachrichtigungen** in dem Moment, in dem der Mäher zu mähen beginnt, pausiert, fortsetzt, zur Ladestation
  zurückfährt oder zu laden beginnt — plus die eigenen Meldungen des Mähers, etwa Regen erkannt → Rückkehr zur
  Ladestation, Ladeprobleme und neue Firmware verfügbar.

## Live-Diagnose 🧰

Unter der Karte: **Motor- und Messerstatus** (Überhitzung, Blockade/Widerstand, Überstrom, festgefahren,
Anheben/Neigung) in verständlichen Worten, dazu **RTK/GPS**- und **Netzwerk/Mobilfunk**-Anzeigen. Der komplette
Satz findet sich unter **[Erweiterte Daten](Advanced-Data-Tab-de)**.
