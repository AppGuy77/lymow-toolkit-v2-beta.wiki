🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt)

# 📜 Tab „Erweiterte Daten“

Alles Fortgeschrittene an einem Ort, in aufklappbaren Abschnitten. Nichts davon brauchst du fürs tägliche
Mähen — aber hier schaust du nach, wenn etwas schiefgelaufen ist, und daraus wird ein guter
Fehlerbericht.

## Mähverlauf und Gesamtsummen 🧰

Deine abgeschlossenen Mähvorgänge und die laufenden Summen: gemähte Fläche, aufgewendete Zeit, abgeschlossene Mähvorgänge.

**Lade ihn herunter.** Der Bereich Mähverlauf hat einen **Exportzeitraum** — Heute, Diese Woche, Letzte 30 Tage, Alle oder einen eigenen von/bis — mit **📋 Copy · ⬇ CSV · ⬇ TXT**. Die Datei ist in drei Teile gegliedert: deine **Gesamtwerte**, **jeden Mähvorgang** im Zeitraum (Datum, Zonen, Fläche, %, Zeit und verbrauchter Akku) und eine **Aufschlüsselung pro Zone**. Die Einstellungen pro Zone sind deine **aktuellen** Karteneinstellungen, denn der Mäher speichert, welche Zonen jeder Mähvorgang gemäht hat, sowie dessen Fläche/Zeit/%, aber nicht die Einstellungen, die er damals verwendet hat. Ein großer **Alle**-Export liest den gesamten Cloud-Verlauf, daher kann er einen Moment dauern — die Schaltflächen zeigen einen Ladekreis und bleiben deaktiviert, bis die Datei fertig ist, sodass ein Tipp genügt.

## Live-Diagnose 🧰

- **Motor und Messer** — Antriebs- und Messerprobleme, die der Mäher meldet, verständlich erklärt:
  Überhitzung, Blockade/Widerstand, Überstrom, festgefahren, Anheben/Neigung. Motortemperatur und Stromaufnahme
  findest du hier ebenfalls; hoher Strom bedeutet, dass der Motor gegen etwas ankämpft.
- **Toolkit-Computer** — freier Platz auf dem Laufwerk mit den Toolkit-Daten, live. Wird unter 2 GB rot: unter
  Home Assistant ist das die Grenze, ab der keine Add-on-Updates mehr angeboten werden und die Datenbank
  ausfallen kann. Dieses Feld öffnet sich auch dann, wenn die Speicher-Seite von Home Assistant nicht mehr lädt.
  Es meldet auch, wenn das Laufwerk **nur lesbar** ist (Linux schaltet nach einem Festplattenfehler darauf um — das
  Laufwerk könnte ausfallen): dann kann nichts gespeichert werden, Mäherbefehle gehen weiter raus, melden aber, dass keine Sicherung angelegt wurde.
- **RTK / GPS** — Fixqualität (Kein Fix / Float / RTK Fixed) als Urteil des Toolkits aus dem Positionierungs-Flag des Mähers und der aktuellen eigenen Messung des RTK-Empfängers (ein Hinweis sagt, welcher entschieden hat, wenn sie sich widersprechen), horizontale Präzision in Metern, verfolgte Satelliten pro Band, Signal-Rausch-Verhältnis und das Alter der Korrekturdaten von der Basis (niedriger ist frischer und besser).
- **Netzwerk / Mobilfunk** — welche Verbindung der Mäher nutzt, WiFi-Name und -Signal, LTE-Signal, SIM-Status.
- **„Alles“** — jeder Wert, den der Mäher sendet, roh. Nützlich, wenn dich jemand bittet, etwas Bestimmtes
  nachzusehen.

Fahre mit der Maus über das **?** neben einem Wert, um eine verständliche Erklärung zu bekommen, was er bedeutet.

## 🔋 Akku & Laden *(v1.46, in v1.49 neu aufgebaut)*

Ein Akku tut drei verschiedene Dinge, und bis v1.49 konnte dieses Protokoll nur eines davon sehen. Es wusste,
ob der Mäher lädt, also wurde **alles andere als Stehen auf der Ladestation aufgezeichnet** — auch
abgeschlossene Mähvorgänge. Eine Fahrt, die in zwei Stunden 63 % des Akkus verbraucht hatte, erschien als *„Auf der
Ladestation, lädt nicht — 99 % → 36 %“*, und sie zog den Wert für die Entladung im Stand gleich mit hinunter.

Mähen, Aufladen und Stehen auf der Ladestation sind jetzt drei getrennte Dinge.

**Mähen** — eine Ausfahrt von der Ladestation, vom Verlassen bis zur Rückkehr, einschließlich der Heimfahrt
und jeder Fahrt per Fernsteuerung. Es zeigt, was diese Ausfahrt gekostet hat: Akkuverbrauch pro Stunde und **wie viel
Rasen das gebracht hat**, in deinen eigenen Einheiten. Diese letzte Zahl solltest du über eine Saison hinweg im Auge
behalten — wenn die gemähte Fläche pro Prozent Akku sinkt, zeigen sich stumpfe Messer, dichter Wuchs oder ein alternder
Akku, bevor sie dich überraschen.

**Aufladen** — ein Ladezyklus, vom Prozentwert beim Andocken bis voll, in einer einzigen Zeile. Ein angedockter
Lymow lädt nicht bis voll und hört dann auf: Er sinkt ein paar Prozent ab, lädt wieder nach und wiederholt das, oft
dutzende Male am Tag. Ein echter Ladezyklus verteilt sich über viele dieser Zyklen, deshalb werden sie wieder
zusammengesetzt — Lücken eingeschlossen, denn diese Zeit gehört dazu, wie lange es gedauert hat. Ein kleines Nachladen
bei einem bereits vollen Akku zählt nicht als Ladezyklus.

**Auf der Ladestation** — die langsame Entladung im geparkten Zustand, nur aus Zeit gemessen, die tatsächlich geparkt verbracht wurde.

Darunter bleibt der vollständige Verbindungs- und Trennungsverlauf genau wie bisher erhalten, denn er macht einen
Ladefehler lesbar: Jeder Fehler, den der Mäher in diesem Moment gemeldet hat, steht in seiner Zeile, und aus
*„schon wieder Fehler 51“* wird *„Fehler 51, nachdem er vierzig Minuten geladen hatte“*.

Es beginnt mit einer verständlichen Zusammenfassung des letzten Tages, zum Beispiel:

> Beim Mähen wurden über 2 Fahrten etwa 27 % des Akkus pro Stunde verbraucht. Das Aufladen brauchte etwa 1,2 Stunden,
> um 63 % nachzuladen. Geparkt auf der Ladestation verliert er etwa 3 % pro Stunde. Beim Laden wurde zweimal ein Fehler gemeldet:
> Kein Ladevorgang erkannt.

Zeilen, die **vor v1.49** aufgezeichnet wurden, bleiben, wie sie sind, und zählen zu keinem der beiden Werte — sie
können nicht sagen, welcher der beiden sie waren, und Raten würde das Mähen wieder in den Ladestations-Wert stecken.
**Laden aufzeichnen** aus- und wieder einschalten startet ein sauberes Protokoll.

Eine Zeile pro **Änderung** des Ladezustands, nie eine pro Messwert, damit ein Mäher, der eine Woche geparkt steht, die
Datei nicht füllt. Die Aufzeichnung ist standardmäßig eingeschaltet: Sie liest Daten, die der Mäher ohnehin sendet, und
verursacht keinen zusätzlichen Cloud-Verkehr. Es gibt einen Schalter, um neue Zeilen zu stoppen, und ein 🗑, um den
Verlauf zu löschen.

## Ereignisprotokoll 🧰

Eine Historie mit Zeitstempeln von allem, was wichtig war:

- Jede **Sicherheitspause, Auto-Wiederaufnahme und jeder erneute Versuch** — mit dem Ort und den Messwerten, die
  sie ausgelöst haben.
- Jeder **Fehler und jede Warnung, die der Mäher meldet, verständlich übersetzt** — „Messer-Überstrom“,
  „Mäher festgefahren“, „Schwaches RTK-Signal“ und so weiter.
- **Verbindungsereignisse** — Verbindungsabbrüche, Wiederverbindungen und Konto-Konflikte („eine andere App
  nutzt dieses Konto“).

**Es wird auf der Festplatte gespeichert**, überlebt also einen Neustart, ein Update oder einfach das Schließen des
Browsers — das Protokoll, das du morgens liest, enthält noch die letzte Nacht.

Du kannst den Fehler-/Warnungsstrom ein- oder ausschalten; **Sicherheitsaktionen werden immer protokolliert**.
Flüchtige Codes, die beim Start hin- und herspringen (wie „Ortungsdienst: Startzeit überschritten“), werden sparsam
protokolliert, damit sie die Liste nicht überfluten.

**📋 Kopieren** greift das ganze Protokoll mit einem Tipp ab — das ist das Nützlichste, was du einem
[Fehlerbericht](Reporting-Bugs-and-Security-de) beilegen kannst.

## RTK-Protokolle 🧰

Zum Aufspüren von Problemen mit dem LoRa-Funk oder der GPS-Navigation.

- Eine Live-Anzeige von **Bits pro Sekunde** und **Präzision** in der Kopfzeile.
- Ein optionaler **Recorder**, der GPS- und LoRa-Daten zusammen protokolliert, **eine Zeile pro Heartbeat**. Er
  zeichnet **auch ohne geöffneten Browser** weiter auf.
- Seit **v1.48.2** fragt das Toolkit den Mäher bei eingeschalteter Aufzeichnung **etwa alle 2 Sekunden** ab
  statt wie üblich alle 30, wenn niemand zuschaut — so schnell, wie der Mäher antwortet. Das ist wichtig:
  Vorher zeigte das Protokoll, wie oft *das Toolkit* gefragt hat, und nicht, wie oft *dein Mäher* gemeldet
  hat, sodass ein schnell meldender Mäher genauso aussah wie ein langsam meldender. **Solange sie eingeschaltet
  ist, verbraucht sie deutlich mehr Daten — schalte sie aus, wenn du mit der Aufzeichnung fertig bist.**
- Sortiere es, filtere nach GPS oder LoRa, **📋 kopiere** es oder **exportiere als CSV oder TXT** — der Download
  entspricht dem Tab, auf dem du gerade bist.
- Jede Zeile beginnt mit **Mäher** — welche Maschine sie erzeugt hat, damit Protokolle mehrerer Maschinen
  unterscheidbar bleiben — gefolgt von **Status**: was dieser Mäher in dem Moment gerade tat (Mäht, Pausiert,
  Kehrt zur Ladestation zurück, Lädt, Fernsteuerung und so weiter). Der Status ist der Kontext, den der Rest der Zeile
  braucht. Ein schwacher Fix, während der Mäher unter dem Dachvorsprung auf der Ladestation steht, ist normal; dieselben
  Zahlen bei **Mäht** sind der Fehler, den du suchst. Beide Spalten sind auch in den CSV- und TXT-Downloads enthalten,
  mit dem Status in Worten ausgeschrieben.
- Dann die Zeit der Messung und die Werte: Fixqualität als eigenes Flag des Mähers (**Fix-Qual.**) und als Urteil des Toolkits (**Fix** — das Flag, angehoben durch eine aktuelle Messung des RTK-Empfängers, der Wert, den die Präzisionsüberwachung beurteilt) nebeneinander, Präzision, Korrekturalter, LoRa-Durchsatz pro Kanal, Basisstatus und Fehlerrate, **Satelliten gesamt und pro Band (L1/L2/L5)**, **Signal-Rausch-Verhältnis pro Band**, **Funkstörungen (CW)** und **Empfängerverstärkung (PAG)** pro Kanal sowie die Position.
- Protokolle, die du **vor v1.41.1** aufgezeichnet hast, zeigen ebenfalls beide Spalten — der Status wurde schon immer
  aufgezeichnet, nur nicht angezeigt. Nichts muss neu aufgezeichnet werden.

> Nicht sicher, was eine Spalte bedeutet? Das **📖 Glossar** (neben der Version in der Kopfzeile) definiert jede
> einzelne, schreibt jede Abkürzung aus und erklärt alle 113 Fehler- und Warncodes des Mähers.

Wenn dein Mäher zufällig seine RTK-Verbindung verliert und abdriftet, schalte den Recorder ein und lass ihn laufen —
exportiere dann den Zeitraum rund um den Vorfall. Sieh dir auch das automatische **Abbruchprotokoll** in
**[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)** an, das Abbrüche von selbst erfasst, ohne dass du
zuschauen musst.

## Telemetrieverlauf und Feld-Scanner 🧰

Ein fortlaufender Verlauf der Mäherdaten, plus Forschungswerkzeuge, die die Live-Daten nach neuen oder
unbekannten Feldern durchsuchen — so wächst das Toolkit weiter, wenn sich die Firmware des Mähers ändert.
**📋 Kopieren** greift die vollständige Scan-Ausgabe ab.

Das sind reine Beobachtungswerkzeuge. Sie lassen sich gefahrlos ausführen und ändern nichts am
Mäher.

## Was du einem Fehlerbericht beilegen solltest

1. Deine **Version** (in der Kopfzeile angezeigt).
2. Die Kopie des **Ereignisprotokolls**, die den Zeitpunkt des Problems abdeckt.
3. Was du erwartet hast, was stattdessen passiert ist, und wann es passiert ist.
4. Falls es mit RTK/Verbindung zu tun hat: ein **RTK-Protokoll-Export**.

> ⚠️ **Bevor du irgendwo öffentlich etwas einfügst:** Diese Exporte können deine **GPS-Koordinaten** enthalten,
> also den Standort deines Grundstücks. Füge keine rohen Karten- oder Positionsdaten in ein öffentliches
> Ticket ein. Siehe **[Fehler und Sicherheitsprobleme melden](Reporting-Bugs-and-Security-de)**.
