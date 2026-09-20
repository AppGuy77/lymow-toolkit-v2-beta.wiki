🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Fernsteuerung

Schau durch die Kamera des Mähers und fahre ihn selbst.

> ⚠️ **Messer.** Manuelles Messerdrehen setzt echte Messer in Bewegung. Halte Personen, Haustiere und Hände fern, und
> tu es nie, wenn der Mäher auf dem Kopf liegt oder angehoben ist. Siehe
> **[Sicherheit und Haftungsausschluss](Safety-and-Disclaimer-de)**.

## Live-Kamera und Fahren 🧰

Sieh dir die Live-Kamera an und fahre mit einem Joystick auf dem Bildschirm. Die **Pfeile werden erst freigegeben,
wenn die Kamera tatsächlich live ist**, damit du immer siehst, wohin du ihn schickst. Dreh dein Handy —
oder klick am Computer auf die **⛶**-Schaltfläche auf dem Bild — für eine Vollbildansicht mit einer
Positions-Mini-Karte. Auf dem Handy ist das das **echte Vollbild** deines Handys (die Browserleisten verschwinden;
das iPhone fragt eventuell nach einem Tipp). Verlässt das Handy das Vollbild — Tastatur, Benachrichtigung, ein
versehentliches Wischen —, bringt dich eine mittig platzierte **⛶**-Schaltfläche auf dem Bild direkt zurück. Nach
**✕ Beenden** bleibt es draußen, bis du wieder drehst oder selbst auf **⛶** tippst.

Die **Fahrgeschwindigkeit** lässt sich direkt dort im Tab Fernsteuerung einstellen.

> **Hinweis zur „Fahrgeschwindigkeit“:** Die *Mäh*geschwindigkeit des Mähers wird beim Start eines Mähvorgangs gesetzt, nicht
> live. Es gibt keinen Cloud-Befehl, um mitten im Mähvorgang zu ändern, wie schnell er fährt — der ist
> in der offiziellen App nur per Bluetooth verfügbar —, also tut das Toolkit nicht so, als könnte es das anbieten. Die
> Fahrgeschwindigkeit im Tab Fernsteuerung steuert das manuelle Fahren, und die Mähgeschwindigkeit findest du in den
> **[Schnitteinstellungen](Cutting-Settings-Explained-de)**.

## WiFi oder 4G — und deine Datenrechnung

Die Kamera streamt, egal ob der Mäher in deinem **WiFi** zu Hause ist oder draußen über **4G/Mobilfunk** läuft.

- Sie **nutzt zuerst WiFi** (keine Mobilfunkdaten) und weicht von selbst auf 4G aus — und wechselt wieder
  zurück auf WiFi, sobald der Mäher dort erreichbar ist.
- Der Status **sagt dir immer, auf welcher Verbindung du bist**, damit du weißt, wann du
  Mobilfunkdaten verbrauchst.
- **Von unterwegs, oder wenn die direkte Verbindung nicht zustande kommt, kommt das Bild „über das Toolkit“** (v2.1.8):
  Das Toolkit holt die Kamera des Mähers über dein Heimnetz und leitet sie über seine eigene angemeldete
  Verbindung an dich weiter — über den Link für unterwegs, Home Assistant und Nabu Casa. Sichere Seiten dekodieren
  es per Software, iPhones spielen es als Apple HLS ab, und ein Windows-PC auf einer einfachen `http://`-Seite
  (Home Assistant im LAN, `http://<address>:8787`) spielt es per WebRTC über Port **8788** (UDP + TCP) des
  Toolkit-Computers ab, den der Windows-Installer öffnet. Kann das Relais kein Bild zeigen, sagt der Status genau, warum.
- Mit der Einstellung **Kameraverbindung** (**Auto / WiFi / 4G**) kannst du sie erzwingen. Lass sie auf **Auto**,
  oder wähle **4G**, wenn dein Mäher ohnehin nur über Mobilfunk läuft. Sie ist in beiden Kameraansichten, im
  Vollbild und an jeder Kamera im Raster — eine Einstellung pro Mäher, auf dem Server gespeichert, also auf jedem
  Gerät gleich, mit dem du dich anmeldest, und immer wieder deine letzte Wahl. Ein nie eingestellter Mäher
  verwendet Auto.
- **Die Signalpegel gehören Ihnen** (v2.1.5). Standardmäßig verbindet sich das Bild neu, sobald das WLAN des Mähers -70 dBm oder besser meldet, und Auto verlässt WLAN, wenn das Bild etwa die Hälfte seiner Bilder verliert. Arbeitet Ihr Mäher in einem Teil des Gartens mit schwächerem Signal, öffnen Sie **Einstellungen → Kamera** und verschieben die Regler: den WLAN-Neuverbindungspegel (-95 bis -65 dBm), ein optionales 4G-Mindestsignal vor jedem 4G-Versuch, die Regel, nach der Auto WLAN verlässt (verlorene Bilder pro Sekunde oder ein WLAN-Signalpegel), und den Pegel, bei dem Auto zurückkehrt. Je Mäher gesetzt und auf dem Toolkit gespeichert, sodass jedes Gerät, an dem Sie sich anmelden, dieselben Pegel nutzt und ein Update sie behält. Eine Live-Zeile zeigt beim Wählen das aktuelle Signal des Mähers.

> ### 📍 Wo du das Toolkit installierst, ist wichtig — aber nur für die Kamera
> Alles andere läuft über die Cloud, das Toolkit kann also auf **jedem dauerhaft laufenden Computer
> mit Internet** liegen. Die einzige Ausnahme ist der **kostenlose WiFi-Kameraweg**, der nur funktioniert, wenn
> das Toolkit im **selben Netzwerk wie der Mäher** ist. Installierst du es woanders, nutzt die Kamera
> **immer 4G — das sind Mobilfunkdaten auf der SIM deines Mähers**. Für die meisten ist es am besten, es
> zu Hause neben dem Mäher laufen zu lassen: kostenlose WiFi-Kamera daheim, 4G nur, wenn der Mäher
> aus der WiFi-Reichweite herausfährt.

### Wenn die Kamera nicht startet

- **WiFi-Kamera weicht immer auf 4G aus? Prüfe zuerst die Multicast-Einstellungen deines Routers.** Das
  WiFi-Bild ist eine direkte Verbindung zwischen deinem Handy/PC und dem Mäher, und die beiden finden sich
  über Multicast. Schalte **Multicast-Routing** (LAN → IPTV) *und* **IGMP Snooping**
  (Wireless → Professional) EIN. Ist eines davon aus, kann die WiFi-Kamera nie verbinden — weder im
  Toolkit *noch* in der offiziellen Lymow-App —, während 4G weiter funktioniert. Siehe
  **[Fehlerbehebung](Troubleshooting-de)** für ein bekanntermaßen funktionierendes Beispiel.
- Der Mäher muss **wach** sein. Eine Kamera, die „wird gestartet…“ meldet und nie ankommt, ist meistens
  ein Mäher, der schläft oder mit stromloser Kamera auf der Ladestation steht — weck ihn auf und versuch es
  mit dem Mäher abseits der Ladestation.
- Der 4G-Start wird überwacht: Kommt kein Video an, versucht es das Toolkit **einmal** automatisch erneut und sagt
  dir dann klar, dass es nicht starten konnte, statt endlos zu drehen.
- Ein Bild, das mitten im Stream abbricht, meldet **„Verbindung verloren“**, statt so auszusehen, als würde es noch
  starten.

Mehr in der **[Fehlerbehebung](Troubleshooting-de)**.

## Du siehst weiterhin, was der Mäher tut 🧰

Der Mäher meldet immer nur **einen** Status gleichzeitig, sobald du die Fernsteuerung übernimmst, meldet er also
„Fernsteuerung“ und sonst nichts — früher verdeckte das, ob er gerade lädt oder ob ein Mähvorgang pausiert
auf dich wartet.

Das Toolkit zeigt jetzt den **echten** Zustand, während du fährst:

- **Lädt** oder **Geladen**, wenn er auf der Ladestation steht und Strom zieht.
- **Kehrt zur Ladestation zurück**, wenn er zum Nachladen nach Hause fährt.
- **Mähvorgang pausiert**, wenn darunter ein unvollendeter Mähvorgang liegt — mit **Fortsetzen** weiterhin verfügbar.
- **Wartet**, wenn wirklich nichts anderes los ist.

Der rohe Statuscode wird darunter weiterhin angezeigt, dir wird also nichts verborgen.

Ein **⚡ Ladeblitz** sitzt außerdem überall dort neben dem Akku, wo der Akku angezeigt wird. Der Mäher meldet das
Laden getrennt von seinem Status, der Blitz bleibt also in der Fernsteuerung, auf dem Weg zur Ladestation und
mitten im Mähvorgang korrekt — er kann von keinem Modus überdeckt werden, in dem du gerade bist.

---

## Manuelles Messerdrehen 🧰

Lass die Messer bei Bedarf mit einer gewählten Stufe drehen — **Eco, Standard, Power, Turbo** —, praktisch, um zu
testen, ob der Messermotor in Ordnung ist.

> ### 🛟 Eingebaute Sicherheitsregel
> **Im Tab Fernsteuerung drehen die Messer nur, solange ein Live-Kamerabild ankommt.** Wenn das
> Video stoppt — abgebrochene Verbindung, geschlossene Seite, Kameraausfall —, stoppen die Messer. Das wird
> vom Toolkit selbst durchgesetzt, nicht vom Browser, sodass ein zugeklappter Laptop oder ein WiFi-Ausfall
> keine Messer an einer Maschine drehen lassen kann, auf die niemand schaut.
>
> Das gilt nur für das **manuelle** Messerdrehen. Normales autonomes Mähen ist davon unberührt.

**Die Messerdrehzahl ist eine Stufe, keine Drehzahl in U/min.** Der Mäher akzeptiert vier Stufen — Eco, Standard,
Power, Turbo —, das Toolkit zeigt also Namen statt erfundener U/min-Werte. (Die *gemessene*
Drehzahl, mit der sich das Messer wirklich dreht, siehst du in der Diagnose unter
**[Erweiterte Daten](Advanced-Data-Tab-de)**.)

**Was du siehst, ist das, was die Messer tun.** Die Messerdrehzahl-Anzeige zeigt den tatsächlichen Zustand des
Mähers, nicht das, was zufällig im Dropdown ausgewählt ist — Turbo wählen und nicht auf Anwenden drücken behauptet
nicht, die Messer liefen auf Turbo. Wo die Stufe beim manuellen Messerlauf wirklich nicht bekannt sein kann,
**stoppt das Toolkit die Messer**, statt dir etwas Unbekanntes anzuzeigen.

### Bedienelemente auf der Vollbild-Kamera (nur im Tab Fernsteuerung)

Selbst fahren bedeutet nicht mehr, das Bild zu verlassen. In der Vollbildansicht dieses Tabs bekommst du:

- **Messerdrehzahl-Schaltflächen** rechts, neben dem Joystick — Eco, Std, Pwr, Turbo und **Aus**.
  Drehen die Messer bereits, ändert ein Tipp auf eine Stufe sie sofort. Sind sie aus, **startet** ein Tipp
  darauf die Messer, deshalb fragt er erst nach und braucht weiterhin die Live-Kamera.
- **Fahrgeschwindigkeit** und **Schnitthöhe** unten am Rand. Die Fahrgeschwindigkeit gilt sofort (an den Mäher
  wird nichts gesendet, bis du tatsächlich lenkst); die Schnitthöhe wird gesendet, wenn du den Regler loslässt.
- **Aufgaben-Schaltflächen** — **Fortsetzen / Pausieren**, **Ladestation** und **Aufgabe abbrechen** — damit du den Mäher stoppen, andocken oder fortsetzen kannst, ohne das Video zu verlassen. Ist der Mäher auf einem Fehler stehen geblieben, sagt dir ein Banner warum, und die Schaltfläche Ladestation wird zu **⚠ Fehler löschen**. Dieselben Schaltflächen gibt es auch bei der Pop-up-Kamera der Übersichtsseite, die nicht mehr nur zum Ansehen da ist.

**Die Fernsteuerung löscht einen Fehler für dich.** Ein Mäher, der auf einem Fehler stehen geblieben ist, bewegt sich nicht, wenn du den Joystick betätigst, bis der Fehler gelöscht ist. Ab **v1.53.0** löscht das Öffnen der Kamera, um den Mäher selbst zu fahren, einen Fehler, der ihn gestoppt hatte, automatisch, sodass er sich bewegt, sobald du lenkst — du bekommst eine Meldung, dass es passiert ist.

Ab **v1.50.2** **folgt der Schnitthöhen-Regler dem Zustand des Mähers** — er zeigt die Mäh-, Verbindungsweg- oder
Andockhöhe, die der Mäher tatsächlich verwendet, und wird beim Start der Fernsteuerungs-Kamera auf dem Mäher gesetzt.
Ein optionaler Schalter **Meine Fernsteuerungs-Einstellungen merken** nutzt stattdessen die Höhe, die du hier zuletzt
angewendet hast. Das Mähwerk wird nie bewegt, während ein Mähvorgang aktiv läuft.

**Aus** stoppt die Messer und verlässt die Fernsteuerung — die Kamera streamt weiter und der
Joystick bleibt aktiv, sodass eine Bewegung dich direkt wieder hineinbringt.

### Die Bedienelemente aus dem Weg räumen *(v1.49)*

Nach ein paar Sekunden ohne Berührung **blenden sich** die Kartenschalter und die Leiste Fahren/Mähwerk **aus**, sodass
du nichts als die Kamera siehst. **Die Nutzung des Joysticks räumt sie sofort weg** — genau dann musst du am
dringendsten sehen, wohin du fährst. Ein Tipp auf das Bild holt sie direkt zurück, und **Bedienelemente sichtbar lassen**
(bei den Kartenschaltern) schaltet das Ausblenden dauerhaft ab.

Die **Messer-Schaltflächen, Beenden und die Live-Statuszeile blenden sich nie aus.** Ein Stopp-Bedienelement an einer
Maschine mit drehenden Messern bleibt dort, wo du es erreichen kannst.

Wo das Video den Bildschirm nicht ausfüllt, sitzen die Kartenschalter im schwarzen Balken daneben statt
über dem Gras, und die Leiste Fahren/Mähwerk sitzt ganz unten am Rand, wo das Mähwerk des Mähers
ohnehin schon die Sicht verdeckt.

**Max. Fahrgeschwindigkeit** liegt bei den anderen Mähereinstellungen und ist die Geschwindigkeit, mit der der Mäher
fährt, wenn du den Joystick bewegst. Sie ist nicht die Mähgeschwindigkeit — die wird pro Zone in den
**[Schnitteinstellungen](Cutting-Settings-Explained-de)** festgelegt.

## Konnektivität ✅

Auch in der offiziellen App, das sind also echte Mähereinstellungen:

- **4G-/Mobilfunk-Ersatzverbindung** — schaltet die Mobilfunkverbindung des Mähers ein oder aus.
- **Licht** — die runde 💡-Schaltfläche auf der Kamera schaltet die Lichter ein oder aus. Sie zeigt, was der
  **Mäher selbst** meldet: Dein Tipp wird gehalten, bis die spätere eigene Meldung des Mähers übereinstimmt, und wenn der
  Mäher den Befehl verwirft, sendet das Toolkit ihn erneut, bis zu dreimal, bevor es den Zustand des Mähers
  anzeigt und das im Ereignisprotokoll vermerkt. Schnelle Tipps enden dort, wo dein letzter Tipp aufgehört hat, und die
  Schaltfläche pulsiert, während ein Befehl unterwegs ist. Eine gestrichelte Schaltfläche heißt, dass der Mäher sein Licht
  noch nicht gemeldet hat und gerade danach gefragt wird. **Während der Mäher auf der Ladestation lädt, hält er sein
  eigenes Licht aus**, ein Tipp antwortet dann also mit „Lichter bleiben beim Laden aus“, statt den Befehl zu senden; bei
  Wartet, während des Mähens und in der Fernsteuerung funktioniert das Licht. Der Mäher schaltet sein Licht auf jeder
  Fahrt zurück zur Ladestation selbst ein; das Toolkit schaltet das nie aus — der Mäher braucht es, um die Ladestation
  zu sehen. *(v2.6-beta)*

Dieselbe Schaltfläche sitzt neben dem Status des Mähers in der **[Übersicht](Overview-Tab-de)**. Für Licht nach
Zeitplan siehe **Nachts mit Licht fahren** in den **[Einstellungen](Settings-Tab-de)** — dieser Zeitplan ist
auf dem Mäher selbst gespeichert.
