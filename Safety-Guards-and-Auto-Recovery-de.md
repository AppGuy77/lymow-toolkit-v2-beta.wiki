🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Schutzfunktionen und Auto-Wiederaufnahme

🧰 **Nur im Toolkit.** Das läuft im Hintergrund, beobachtet sowohl den **Status** des Mähers als auch seine
**Fehler- und Warncodes** und greift automatisch ein — pausiert den Mähvorgang, wenn die Bedingungen schlecht
werden, und löscht Fehler und setzt fort, wenn es sich um die alltäglichen Fehlalarme handelt.

Alles davon stellst du in den **[Einstellungen](Settings-Tab-de)** ein. Jede Option hat einen **?**-Hover, der sie
in verständlichem Deutsch erklärt, und jeder Teil lässt sich unabhängig ein- oder ausschalten.

> ### ⚠️ Lies das, bevor du dich auf irgendetwas davon verlässt
> - **Es funktioniert nur, solange das Toolkit läuft.** Deshalb ist der dauerhafte
>   Hintergrunddienst so wichtig. Toolkit aus = keine Schutzfunktionen.
> - **Es ersetzt keine Aufsicht.** Nichts hier macht den Mäher sicher genug, um ihn in der Nähe
>   von Menschen, Haustieren oder Händen allein zu lassen. Siehe **[Sicherheit und Haftungsausschluss](Safety-and-Disclaimer-de)**.
> - **Die Firmware des Mähers hat weiterhin das letzte Wort.** Sie weigert sich zu fahren, solange eine echte
>   Gefahr — etwa Anheben oder Kippen — anhält, egal, was das Toolkit anfordert. Und genau so
>   soll es sein.

---

## Jeder Fehler hat seine eigene Neustart-Einstellung

*(v1.46)* Unter **Einstellungen → Warnungen & Fehler** sind die Fehler und Warnungen, die der Mäher melden kann,
nach dem Teil der Maschine gruppiert, aus dem sie kommen — **Messer & Schnitt, Antrieb & Räder, Festgefahren /
Rutschen / Hindernisse, Andocken / Laden / Akku, Navigation & Pfad, Sensoren & Kamera, Intern**.
Öffne eine Kategorie, um zu sehen, was jeder Fehler bedeutet, und lege zwei Dinge fest: ob das Toolkit den
Mähvorgang dafür neu startet, und **wie oft**.

Das heißt: Ein Stoß an die Stoßstange darf ein Dutzend Mal wiederholt werden, während eine ausgefallene Kamera
gar nicht wiederholt wird. Vor v1.46 galten ein einziger Schalter und ein einziges Feld „Max. Neustartversuche“
für alle Fehler auf einmal.

**Ein ausgeschalteter Fehler wird nicht ignoriert.** Der Mäher hält trotzdem an, du wirst trotzdem benachrichtigt,
und er landet trotzdem im Ereignisprotokoll. Das Toolkit startet ihn nur nicht für dich neu — genau so verhält sich
der Mäher auch ohne installiertes Toolkit.

### Standardmäßig ein

Die Blockaden und Hänger, bei denen ein Neustart an Ort und Stelle wirklich hilft: **Mäher festgefahren (#21, #66),
Messer blockiert (#45), Stoßstange klemmt (#44), Durchrutschen (#19, #84), Rutscht im Verbindungsweg (#83),
Hindernis im Verbindungsweg (#74, #75), Hindernis am Rand (#76, #77), Mäher befreit sich (W#24), Radschlupf (W#30),
Messer festgefahren (W#32), Messer-Überstrom (W#12)** sowie der mähereigene Zustand „Festgefahren — befreit sich“.

Alles andere ist **aus**, bis du es einschaltest.

### Fehler, bei denen immer du gefragt bist

**Angehoben, Heben blockiert, gefährlicher Absturz, zu starke Neigung und außerhalb der Grenze.** Solange einer
davon aktiv ist, sendet das Toolkit dem Mäher **gar nichts** — es löscht den Fehler nicht und startet ihn nicht neu.
Die Firmware hat aus gutem Grund gestoppt, und ein angehobener Mäher, der neu startet, heißt drehende Messer, wo
Hände sind. Sie stehen nicht in den Kategorien, weil es nichts einzustellen gibt.

### So läuft ein Neustart ab

Das Toolkit **löscht den Fehler**, wartet deinen Countdown **Wartezeit vor Neustart** ab, sendet **Fortsetzen** und
wiederholt das bis zur Anzahl dieses Fehlers, bevor es aufgibt und dich benachrichtigt. Die Benachrichtigungen nennen
den tatsächlichen Fehler — z. B. *„Kamerasignal verloren (#32)“*.

Ein Neustart kann einen echten Fehler nicht wegzaubern. Besteht die Ursache weiter, bleibt der Mäher einfach wieder
stehen — genau dafür ist die Anzahl der Wiederholungen da.

**Das Fortsetzen wird bestätigt, nicht angenommen** (v1.45.0). Den Befehl zu senden und Erfolg zu melden ist
nicht dasselbe wie ein fahrender Mäher — vor v1.45.0 tat das Toolkit Ersteres, und nach einem angehobenen Mähwerk
kam tatsächlich nur etwa jeder vierte Mäher wieder in Gang. Jetzt beobachtet es den eigenen Status des Mähers und
**sendet so lange erneut, bis der Mäher wirklich arbeitet**, und hält dann das Ergebnis im Ereignisprotokoll fest:
**`resume_confirmed`** mit der Anzahl der nötigen Versuche, oder **`resume_not_confirmed`** mit dem Zustand, in
dem der Mäher hängt. Startet dein Mäher nicht neu, ist dieser zweite Eintrag das, wonach du suchen solltest — und
es lohnt sich, ihn beizulegen, wenn du es meldest.

### Was in v1.46 umgezogen ist

Diese hatten eigene Felder und sind jetzt die Einstellung in der Zeile ihres eigenen Fehlers. Deine bisherigen
Einstellungen wurden übernommen.

| Vorher | Jetzt |
|---|---|
| Messerwarnungen in die Überwachung einbeziehen | Die Zeilen W#11 / W#12 / W#13 / W#32 unter **Messer & Schnitt** |
| Stoßstangen-Klemmer (E44) automatisch löschen + Max. E44-Löschversuche | Die Zeile **Stoßstange klemmt (#44)** unter Hindernisse & Stoßstange |
| Max. Neustartversuche (eine Obergrenze für alles) | Die eigene Anzahl jedes Fehlers |
| Bei niedrigem Akku (#31) zur Ladestation | Die Zeile **Akku schwach (#31)** — er kehrt zum Laden zurück, deshalb hat sie keine Wiederholungsanzahl |

**Motor überhitzt (#2)** und **Messer-Übertemperatur (W#11)** wurden vor v1.46 wie alles andere wiederholt und
warten jetzt auf dich, sofern du sie nicht einschaltest.

### Wiederaufnahme nach RTK-Fehlern

Die eigenen RTK- und Positionierungs-**Fehler** der Firmware sind jetzt gewöhnliche Zeilen in der Fehlerliste unter **RTK & Positionierung**, die neu gestartet werden, sofern du sie nicht ausschließt — es gibt keinen separaten Schalter mehr auf der Karten-Registerkarte. Was an ihnen besonders ist, bleibt unverändert: ein schlechter Fix ist ein **Zustand, kein Ereignis**, also löst ein Löschen bei noch schlechtem Fix ihn nur erneut aus. Das Toolkit wartet daher, bis der Fix zurück ist und **zurück bleibt**, bevor es einen Versuch macht, und ein zurückgehaltener Versuch kostet nichts. Das ist etwas anderes als die Präzisions- und Link-Wächter unten — die beobachten die gemessene Qualität und warten, bis sie sich **erholt**, ohne zu zählen.

## 🛟 Mähwerk anheben zum Befreien

Ein Mäher, der in hohem Gras stecken bleibt, meldet meist ein **blockiertes Messer**; einer, der im Gelände
aufsitzt, meldet **festgefahren** oder **Radschlupf**. In beiden Fällen reicht es normalerweise, das Mähwerk
anzuheben, damit er herausfahren kann.

Ist das eingeschaltet, läuft die Wiederaufnahme so: **Fehler löschen → Mähwerk auf die höchste Stufe anheben →
fortsetzen**. Danach kehrt es zu deiner normalen Höhe zurück, sobald der Mäher für die von dir eingestellte Zeit
**sauber** gemäht hat — jeder neue Fehler setzt diese Uhr zurück, sodass das Mähwerk nie direkt wieder in die
Stelle abgesenkt wird, die es blockiert hat.

| Einstellung | |
|---|---|
| **Mähwerk anheben zum Befreien** | Ein/Aus — **standardmäßig aus**, weil es die Schnitthöhe auf deinem Rasen verändert |
| **Mähwerk-Anhebeversuche** | 1–5, Standard **2** |
| **Zurück zur normalen Höhe nach** | Sekunden sauberen Mähens, Standard **90** |

- Wird **nur** bei Blockade-/Festgefahren-/Rutsch-Fehlern verwendet. Ein Stoßstangen-, Akku-, GPS- oder
  Kamerafehler hebt das Mähwerk nie an — ein höheres Mähwerk behebt keinen davon.
- **Bewusst begrenzt.** Sind deine Versuche aufgebraucht, hört das Toolkit auf, lässt den Mäher pausiert und
  benachrichtigt dich. Ein wirklich blockiertes Messer oder ein Mäher, der selbst bei maximaler Höhe festsitzt,
  darf nicht endlos wiederholt werden.
- Die Höhe wird **immer zurückgesetzt** — auch wenn der Mähvorgang endet, du abbrichst oder das Toolkit mitten in
  der Rettung neu startet. Sie bleibt nie angehoben.
- Jedes Anheben und jede Rückkehr landet im **Ereignisprotokoll**, mit den Höhen und der Versuchsnummer.

## Messerwiderstand — blockiert, festgefahren, Überstrom, Übertemperatur

Erkennt ein kämpfendes oder stehendes Messer, **selbst wenn der Mäher noch „Mäht“ meldet**.
Es pausiert den Mäher und nimmt mit denselben Einstellungen wie oben wieder auf.

Das ist die Funktion, die einen Messermotor davor bewahrt, sich in nassem, dichtem Gras selbst zu grillen.

## Stoßstange klemmt (Fehler 44 / „E44“)

Der häufigste **Fehlalarm** bei diesen Maschinen. Wenn aktiviert, **löscht** das Toolkit ihn **und setzt fort**,
mit einem neuen Versuch alle paar Sekunden — du legst fest, wie viele Versuche, oder unbegrenzt.

Seit v1.45.0 wartet es zuerst die **Wartezeit vor Neustart (Sekunden)** ab, wie bei jedem anderen Fehler. Früher
löschte es sofort, egal, was du dort eingestellt hattest — dadurch wirkte die Einstellung kaputt.

## Festgefahren / Widerstand („Befreit sich“)

„Festgefahren – befreit sich“ ist das **eigene Manöver** des Mähers: Er ist auf etwas gestoßen, setzt zurück, dreht und versucht es erneut — meist ist er innerhalb von Sekunden frei. **Mäher anhalten, wenn er auf Widerstand stößt** gibt ihm zuerst **30 Sekunden**, um sich selbst freizuarbeiten, so wie die offizielle App, und pausiert nur, wenn er danach noch feststeckt. Jede Version vor v2.2.3 hat ihn in dem Moment pausiert, in dem dieser Zustand auftrat. Ein Messer-Blockier-Code (ein verklemmtes Messer) wird weiterhin sofort behandelt. Ob er danach neu gestartet wird, entscheidet die Zeile „Mäher festgefahren – versucht sich zu befreien“ unter Festgefahren, Rutschen & Hindernisse.

Das Ereignisprotokoll hält den Moment fest, in dem es beginnt: **Mäher auf Widerstand gestoßen — er darf sich selbst befreien**. Wenn Sie das mehrmals am Tag an einer Stelle sehen, hat diese Stelle ein Hindernis oder eine Kante, an der der Mäher immer wieder hängen bleibt.

## 🛰 RTK-Präzisionsschutz

Pausiert den Mähvorgang, wenn die **Positionsqualität nachlässt** — schlechte Sicht zum Himmel, driftender Fix —
und setzt fort, wenn sie sich erholt, damit er nicht mäht, während er nicht sicher weiß, wo er ist.

Der Schutz arbeitet für sich: nichts in den Einstellungen muss dafür an sein. Du wählst die Auslöser:

- einen Regler **„schlechter als“** für die Präzision
- **Pause bei Float**-Fix (die Float-Messung des Mähers, etwa 40 cm)
- **Pause bei Kein Fix** (gar kein Satellitenfix oder nur reines GPS mit Metergenauigkeit). Beurteilt aus zwei Messwerten: dem Positionierungs-Flag des Mähers und dem eigenen Status des RTK-Empfängers, den die Überwachung alle paar Sekunden abfragt — eine aktuelle Fixed- oder Float-Meldung des Empfängers zählt als Fix, denn das Flag allein zeigt nach jeder Abfahrt von der Ladestation 5 bis 30 Sekunden lang Nur GPS, während der Empfänger mit Zentimetergenauigkeit auf Fixed bleibt (v2.2.2)

Die beiden Zusatzregeln sind ausgegraut, bis der Schutz selbst an ist — eine Option lässt sich nie ohne den Schalter
schalten, den sie braucht, und ein Tippen auf eine ausgegraute Option nennt diesen Schalter. Das Fenster zeigt live,
was der Schutz sieht und tun würde, jede Pause wird über den Pausiert-Zustand des Mähers selbst bestätigt, und eine
Pause, die der Schutz zurückgehalten hat (im Andock-Sperrradius, beim Andocken) oder nicht bestätigen konnte, landet
im Ereignisprotokoll.

Grenzwerte lassen sich **pro Zone oder Verbindungsweg** setzen — streng neben einer Straße, locker auf freier
Fläche — mit einem **Toleranzradius um die Ladestation**, in dem die Prüfung übersprungen wird (direkt an der
Ladestation ist der Fix normalerweise schlecht, und ohne die Toleranz könnte der Mäher nie losfahren). Siehe
**[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**.

Jede Pause und jede Fortsetzung wird **mit Position und Präzision** zu diesem Zeitpunkt protokolliert.

## 📡 RTK-Verbindungsschutz

Ein **separater, unabhängiger** Schutz, der den Mähvorgang in dem Moment pausiert, in dem die **Funkverbindung
zwischen RTK-Basisstation und Mäher abbricht**.

Das ist der Ausfall, bei dem ein Mäher keine Korrekturdaten mehr empfängt und **über die Grenze driftet** — ein
anderes Problem als ein schlechter Satelliten-Fix, und deshalb ein eigener Schutz.

- Er **pausiert an Ort und Stelle**, wartet und **setzt automatisch fort**, sobald die Verbindung stabil zurück ist.
- Er **dockt bewusst nicht automatisch an**, weil auch das Andocken die Verbindung braucht.
- Optional: *auch pausieren, wenn die Verbindung nur schwach ist*, nicht erst bei komplettem Abbruch.
- **Pro Zone und pro Verbindungsweg:** LoRa-Funklöcher folgen dem Gelände, und in vielen davon findet der Mäher
  mit seiner Kamera problemlos den Weg — deshalb kann jede Zone und jeder Verbindungsweg auf **Normal pausieren**,
  **Nur bei komplettem Abbruch** (schwache Verbindung dort ignorieren) oder **Hier nie pausieren** gestellt werden.
  Wo sie sich überlappen, gewinnt die strengste Einstellung, und eine Zoneneinstellung kann immer nur lockerer
  sein als deine globale.
- **Nahe der Ladestation überspringen:** Eine Ladestation in einer Garage oder Scheune ist ein dauerhaftes
  Funkloch; du kannst dem Schutz sagen, dass er den Mäher innerhalb eines bestimmten Abstands davon in Ruhe lässt,
  damit er nicht ausgerechnet an der einen Stelle strandet, aus der er herausfahren können muss.

Beides stellst du in der 📡 **Verbindungs-Heatmap ⚙️** der Karte ein — siehe
**[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**.

Nutze ihn zusammen mit dem Präzisionsschutz, jeden allein oder keinen von beiden — sie arbeiten zusammen und
streiten sich nie darüber, wann fortgesetzt wird. Jede Pause und jede Fortsetzung wird mit Position und
Verbindungswerten protokolliert.

## Akku schwach (#31) → zur Ladestation

Bei einem Fehler wegen niedrigem Akku fährt der Mäher **laden und setzt danach automatisch fort**, statt irgendwo
im Garten zu stranden.

---

## 🏠 Das mähereigene „Bei Fehler zur Ladestation“

Dein Mäher hat eine **eigene** Einstellung, die ihn bei jedem Fehler sofort nach Hause schickt. Es ist dieselbe
Einstellung wie in der offiziellen Lymow-App, und das Toolkit zeigt und setzt sie jetzt (**Einstellungen →
Sicherheit**), damit die beiden sich nie widersprechen können.

**Sie übersteuert die Auto-Wiederaufnahme, und sie gewinnt immer.** Der Mäher reagiert innerhalb von Sekunden auf
einen Fehler, während die Auto-Wiederaufnahme absichtlich wartet (standardmäßig 15 Sekunden), bevor sie löscht
und fortsetzt. Mit dieser Einstellung ist das übliche Ergebnis also ein Mäher, der **mit unvollendetem Mähvorgang
ladend auf der Ladestation** steht, statt einer, der von selbst wieder in Gang gekommen ist.

- Lass sie **ein**, wenn dir lieber ist, dass ein Mäher in Schwierigkeiten sicher zu Hause parkt.
- Schalte sie **aus**, wenn die Auto-Wiederaufnahme ihn dort wieder in Gang bringen soll, wo er stehen geblieben ist.

Weil beides nicht gleichzeitig funktionieren kann, **schaltet das Aktivieren von Sicherheits-Autopause
aktivieren diese Einstellung auf dem Mäher aus** — sendet das wirklich und zeigt den Schalter gesperrt-aus mit
dem Grund. Vor v1.45.0 behauptete das Toolkit, das getan zu haben, sendete aber nie etwas, sodass der Mäher
weiter von selbst nach Hause fuhr, während der Bildschirm etwas anderes sagte.

So oder so hält das Toolkit die Übergabe im Ereignisprotokoll fest.

**Ob er danach wieder losgeschickt wird, ist deine Entscheidung, nicht die des Toolkits.** Ab v1.46.2 wird ein
unvollendeter Mähvorgang nach dem Laden nur fortgesetzt, wenn **Automatisches Laden & Fortsetzen aktivieren**
eingeschaltet ist (**Einstellungen → Automatisches Laden**, auf dem Mäher gespeichert) — und er fährt bei
**deinem** Wert „Fortsetzen nach Laden auf“ los. Ist diese Einstellung aus, bleibt der Mähvorgang geparkt, bis du
ihn selbst fortsetzt.

**Andocken ist eine Anweisung.** Wenn du den Mäher mit der Schaltfläche Ladestation nach Hause schickst, bleibt er
zu Hause — auch mit eingeschaltetem automatischem Laden & Fortsetzen. Nur **Fortsetzen** oder das Starten eines
neuen Mähvorgangs schickt ihn wieder hinaus. Vor v1.46.2 konnte das Toolkit ihn nach dem Laden von selbst wieder
hinausschicken — auch wenn du ihn absichtlich angedockt hattest, um ihn aus dem Regen zu holen.

## 📡 Schwaches RTK-Signal (#15)

Ein schwaches RTK-Signal ist ein **Zustand, kein einmaliges Ereignis**. Den Fehler zu löschen, solange das Signal
noch schwach ist, löst ihn einfach wieder aus, deshalb **wartet** die Wiederaufnahme ab v1.46.2, **bis der Fix
zurückkommt und bleibt**, bevor sie löscht. Versuche, die während des Wartens zurückgehalten werden, **zählen nicht
gegen dein Wiederholungslimit** — ein Mäher, der unter einem Baum für ein paar Minuten seinen Fix verliert, wird
also nicht nach drei Versuchen abgeschrieben.

Sein Schalter und seine Wiederholungsanzahl liegen bei den anderen RTK-Einstellungen, in der
**Präzisions-Heatmap** auf der Karte — nicht in der Liste Warnungen & Fehler.

## Was protokolliert wird

Jede Sicherheitspause, jede Auto-Wiederaufnahme und jeder Wiederholungsversuch landet im **Ereignisprotokoll** unter
**[Erweiterte Daten](Advanced-Data-Tab-de)**, mit Zeitstempel, Position und den Messwerten, die ihn ausgelöst haben.
Sicherheitsaktionen werden **immer** protokolliert, auch wenn du den allgemeinen Fehler-/Warnungsstrom
ausgeschaltet hast.

**Das Protokoll liegt auf der Festplatte.** Es überlebt Neustarts, Updates und das Schließen des Browsers — „Was hat
das Toolkit um 3 Uhr nachts gemacht?“ ist also eine Frage, die du am nächsten Morgen tatsächlich beantworten kannst.

**📋 Kopieren** in diesem Protokoll ist das, was du an eine Fehlermeldung anhängen solltest.

## Empfohlene Startkonfiguration

| Schutz | Empfehlung |
|---|---|
| Stoßstange klemmt (E44) automatisch löschen | **Ein** — es ist fast immer ein Fehlalarm |
| Fehler-Neustarts | Alles wird jetzt standardmäßig neu gestartet — schalte die Fehler **aus**, die du lieber selbst ansiehst, und halte die globalen **Versuche** moderat (eine Handvoll, nicht Dutzende) |
| Messerwiderstand | **Ein** |
| RTK-Präzisionsschutz | **Ein**, global locker, streng in Zonen nahe Straßen oder Abhängen |
| RTK-Verbindungsschutz | **Ein**, wenn dein Mäher jemals mitten im Mähen offline gegangen ist — dann die konkreten Funklöcher ausnehmen, die du auf der Verbindungs-Heatmap bestätigt hast |
| Akku schwach → Ladestation | **Ein** |
| Mähwerk anheben zum Befreien | **Ein**, wenn du hohes oder unebenes Gelände mähst — 2 Versuche, Rückkehr nach 90 s |

Fang vorsichtig an und sieh dir nach einer Woche das **Ereignisprotokoll** an. Wenn ein Schutz ständig pausiert,
ist nicht der Schutz das Problem — er sagt dir etwas Echtes über diese Stelle.

---

## ⚠️ Hilf mit, das besser zu machen

Die Fehler-Wiederaufnahme braucht **Rückmeldungen aus der Praxis** — es gibt mehr Fehlercodes, als ein einzelner
Rasen jemals hervorbringen wird. Wenn dein Mäher einen Code meldet und das Toolkit gut damit umgeht — oder
schlecht —, sag es bitte:

- **Welcher Code** es war (das Ereignisprotokoll nennt ihn)
- **Was passiert ist** — hat er sich erholt, ist er in eine Schleife geraten oder hat er aufgegeben?
- **Was du erwartet hast**

Poste es in der [Facebook-Gruppe](https://www.facebook.com/share/g/1Jc7YfPStf/) oder eröffne ein
[Issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). Genau so wird die
Wiederaufnahme-Logik besser.
