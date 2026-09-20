🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Dein Mäher in Home Assistant

Zwei verschiedene Dinge tragen hier den Namen „Home Assistant“, und es lohnt sich zu wissen, welches du
möchtest:

| | Was es ist |
|---|---|
| **[Die App (Add-on)](Install-Home-Assistant-de)** | Das komplette Toolkit-Dashboard, laufend auf deinem Home-Assistant-Rechner. |
| **Diese Seite** | Veröffentlicht deinen Mäher **in** Home Assistant als Gerät mit Entitäten, auf denen du Automatisierungen aufbauen kannst. |

Sie arbeiten zusammen, und du kannst jedes von beiden auch allein betreiben. Auf dieser Seite geht es um das zweite.

---

## Was du bekommst

Ein Gerät mit rund **70 Entitäten**: Akku, Status und Fehler, RTK-Fix, Präzision, Satelliten und
Korrekturalter, WiFi oder 4G mit Signalstärke, Schnitthöhe, Messer- und Fahrgeschwindigkeit, Fläche, Zeit und
Fortschritt der Sitzung, Gesamtwerte, Kartenbestand, Firmware- und Seriennummern.

**RTK fix** ist das Urteil des Toolkits, nicht das rohe Flag: das Positionierungs-Flag des Mähers, angehoben durch die aktuelle eigene Messung des RTK-Empfängers, wenn dieser Fixed oder Float meldet — derselbe Wert, den die Präzisionsüberwachung beurteilt (v2.2.2). Das rohe Flag gibt es weiterhin als **Position quality**.

Die zwei nützlichsten sind **Current zone** (aktuelle Zone) und **Current channel** (aktueller Verbindungsweg). Der Mäher meldet keines von beiden —
das Toolkit ermittelt sie aus seiner Position gegen deine Karte. Wo sich Zonen überlappen, ist Current zone die Zone, die gerade gemäht wird — die Zone, die der laufende Mähvorgang ausgewählt und noch nicht beendet hat — nicht irgendein Polygon, in dem der Mäher zufällig steht. Wenn **In dock channel** einschaltet, ist das ein
sauberer Auslöser für das Garagentor, weit besser als eine Vermutung allein aus dem Status.

Wenn du **Steuerung** einschaltest (standardmäßig aus), kommen hinzu: Ladestation, Andocken & abbrechen, Aufgabe
abbrechen, Fehler löschen, Selbsttest, ein WiFi/4G-Schalter, ein Licht-Schalter, eine Schnitthöhen-Steuerung und
Fahrtasten. **Ein Zurücksetzen auf Werkseinstellungen wird nie freigegeben.**

> Ab v1.50.2 gibt es keine separate Kamera-Entität und keinen Kamera-Schalter mehr — die Live-Kamera lebt in der
> Fernsteuerungskarte des Dashboards (der eigene Fernsteuerungs-Tab des Toolkits, unten eingebettet). Wenn du die alte
> Kamera-Entität hattest, entfernt das Update sie für dich.

---

## Du brauchst einen MQTT-Broker

Home Assistant spricht mit Geräten wie diesem über MQTT, also brauchst du einen Broker. Die übliche Wahl ist die
App **Mosquitto broker**, installiert aus dem Home-Assistant-Store wie jede andere App auch.
Notiere dir den Benutzernamen und das Passwort, die du ihr gibst.

---

## Einrichtung

**Einstellungen → Home Assistant** im Toolkit.

1. Schalte **An Home Assistant veröffentlichen** ein.
2. Trage Adresse, Port, Benutzernamen und Passwort deines Brokers ein.
3. Optional den Haken bei **Home Assistant darf den Mäher steuern** setzen. Lass ihn weg, wenn du nur Messwerte
   willst — ist er aus, werden die Schaltflächen und Schalter gar nicht erst veröffentlicht.
4. Drücke **Speichern**.

Das allein bringt dir das Gerät und seine Entitäten: Home Assistant entdeckt sie von selbst, und
es ist kein YAML zu schreiben.

### Lass das Toolkit den Rest erledigen

Oben im selben Bereich steht **Home Assistant einrichten**. Füge ein Zugriffstoken ein, drücke die Schaltfläche,
und es wird:

- **den Mosquitto-Broker installieren und starten** und seinen Login anlegen — den Schritt „Du brauchst
  einen MQTT-Broker“ oben brauchst du dann gar nicht
- die **MQTT-Integration** zu Home Assistant hinzufügen
- den Mäher unter einem Bereich **Lawn** einordnen
- dem Mäher ein **Dashboard** bauen

Es **prüft zuerst, was du schon hast**, listet es auf und erledigt dann nur, was fehlt — ein erneutes Drücken auf
einer funktionierenden Installation dauert also Sekunden. Jeder Schritt zeigt die **verbleibende Zeit**, und die
Arbeit läuft auf dem Toolkit selbst: Du kannst die Seite verlassen, den Tab wechseln oder neu laden, und es macht
weiter. Auf einem Raspberry Pi dauert der erste Durchlauf ein paar Minuten, fast alles davon die Installation des
Brokers.

**Ein Token bekommen:** Klicke in Home Assistant unten in der Seitenleiste auf deinen Benutzernamen, öffne den
Tab **Sicherheit**, scrolle zu **Langlebige Zugangstoken** und klicke auf **Token erstellen**. Kopiere es
und füge es im Toolkit ein. Es wird nur auf deinem Rechner gespeichert.

**Die Adresse** kann leer bleiben — dann wird `homeassistant.local` auf Port `8123` verwendet. Tippe stattdessen
eine IP-Adresse ein, wenn dieser Name in deinem Netzwerk nicht aufgelöst wird. Ob HTTPS verwendet wird, musst du
nicht herausfinden — das Toolkit probiert beides und behält, was antwortet.

Drücke die Schaltfläche, so oft du willst. Sie **aktualisiert**, was schon da ist, statt Kopien anzulegen, und
kann daher nach einem Upgrade gefahrlos erneut ausgeführt werden — und wenn du mehrere Mäher hast, bekommt jeder
sein eigenes Dashboard, benannt nach dem Mäher.

---

## Das Dashboard, das es baut

Sensoren, Steuerung und — ganz oben — der **Fernsteuerungs-Tab des Toolkits selbst**: die Live-Kamera mit dem
Joystick darüber, die Telemetrie, die beim Fahren zählt, das Licht und dieselbe Schnitthöhen- und Messersteuerung
wie im Toolkit. Ladestation und Abbrechen funktionieren während der Fahrt, und **Stopp** verlässt die
Fernsteuerung, statt den Mäher darin zu lassen.

> ### ⚠️ Messer und die Kamera
> Wie im Toolkit ist das Fahren per Fernsteuerung nur freigegeben, solange das Live-Kamerabild ankommt,
> und die Messer stoppen von selbst, wenn es abbricht. Siehe
> **[Sicherheit und Haftungsausschluss](Safety-and-Disclaimer-de)**.

### Wenn du Home Assistant über HTTPS erreichst

Ein Browser zeigt keine `http`-Seite innerhalb einer `https`-Seite an — daran führt kein Weg vorbei, und keine
Einstellung ändert das. Wenn dein Home Assistant also über `https` veröffentlicht ist (ein DDNS-Name, ein
Reverse-Proxy, Nabu Casa), verwendet die Fernsteuerungskarte deinen **Link für unterwegs**, der `https` ist.
Das Toolkit findet das selbst heraus, indem es Home Assistant fragt, wie es erreicht wird.

Ist **Fernzugriff** ausgeschaltet, gibt es keine `https`-Adresse, die sich verwenden ließe, also wird die Karte
weggelassen, und der Einrichtungsbericht sagt dir, warum. Alles andere — Sensoren, Schaltflächen, Schnitthöhe —
funktioniert weiter. Schalte den Fernzugriff wieder ein, und die Karte kommt von selbst zurück.

---

## Handy-Benachrichtigungen

Ist **An Home Assistant veröffentlichen** an, schickt das Toolkit jede Bewegung des Mähers als Push an die Home Assistant App auf deinem Handy: Mähen gestartet, eine vom Mähvorgang ausgewählte Zone erreicht und mit dem Mähen begonnen (Zonen, die er unterwegs nur durchfährt, werden nicht gemeldet), Zone fertig, Fortschrittsmarken, Mähen beendet mit den Gesamtwerten, fährt zur Ladestation zurück, zurück an der Ladestation, vollständig geladen, pausiert, Fehler mit dem Namen der Störung, festgefahren, angehoben, offline — plus das, was das Toolkit selbst getan hat (geplanter Start, automatisches Fortsetzen, eine RTK- oder Funkverbindungs-Pause, Andocken bei niedrigem Akku, ein Sicherheitsstopp). Jede Nachricht nennt den Mäher, eine Flotte liest sich also als „Johnny 5: zurück an der Ladestation, lädt (62%)“.

Sie laufen über Home Assistant selbst an jedes Handy mit der Home Assistant Companion-App (im Add-on ist kein
Zugangstoken nötig). Unter **Einstellungen → Home Assistant → Handy-Benachrichtigungen** wählst du die Handys,
schaltest die vier Ereignisgruppen ein oder aus, setzt die Fortschrittsmarken und den Wert für „vollständig geladen“
und drückst **Test-Benachrichtigung senden**, um genau zu sehen, was Home Assistant geantwortet hat.

**Jede Benachrichtigung hat ihren eigenen Schalter** (v2.2.0). **Benachrichtigungen wählen…** öffnet die vollständige
Liste der 66 Nachrichten, die das Toolkit senden kann — eine Zeile pro Nachricht, nicht nur die vier Gruppen — jeweils
mit einem Ein/Aus-Schalter, dem genauen Text, den das Handy zeigen wird, und einer Schaltfläche **Test**, die genau
diese eine Nachricht sofort an deine Handys sendet. „Alle ein“ / „Alle aus“ pro Gruppe, „Standard (alle ein)“ und ein
Suchfeld; die Zahl neben der Schaltfläche zeigt, wie viele eingeschaltet sind. Es ist eine Liste für das ganze Konto,
im Toolkit gespeichert, sodass jeder Browser dasselbe sieht. Eine Nachricht wird nur gesendet, wenn
„Push-Benachrichtigungen“ eingeschaltet sind, ihre Gruppe eingeschaltet ist und ihr eigener Schalter eingeschaltet
ist; die Ereignis-Entität löst weiterhin bei jedem Ereignis aus. Die Nachrichten, ihre Aktionstasten und die
Beispieltexte kommen in der Sprache an, die in den Einstellungen gesetzt ist. Die Tasten **Pausieren, Fortsetzen,
Ladestation, Aufgabe abbrechen und Fehler löschen** sitzen auf der Benachrichtigung und nutzen denselben Befehlsweg
wie die Tasten des Dashboards, brauchen also **Home Assistant darf den Mäher steuern**. Jedes Ereignis löst außerdem
pro Mäher eine Home-Assistant-**Ereignis-Entität** aus, für deine eigenen Automatisierungen und Lautsprecher-Ansagen.

Auch die eigenen Meldungen des Mähers werden gesendet — Regen erkannt, Ladeproblem, Geofence-Sperre, neue Firmware, sein eigener geplanter Start, wegen eines Fehlers angedockt — jede mit einer eigenen Zeile in der Liste, in der Gruppe, zu der sie gehört.

Benachrichtigungen hängen nicht vom Ereignisprotokoll ab: Sie werden auch gesendet, wenn „Ereignisse protokollieren“ aus ist.

---

## Von vorn anfangen — Daten löschen

Neben „Einrichten“ steht **Daten löschen**. Es entfernt alles, was das Toolkit in Home Assistant eingerichtet hat —
die MQTT-Integration, das Dashboard dieses Mähers (und seine alte Kamera-Entität, falls du sie noch hast), den Bereich Lawn, den angelegten Login und das
Mosquitto-Add-on — und löscht dann die auf deinem Rechner gespeicherten Broker-Einstellungen, die Adresse und das
Token. Es fragt vorher nach und listet genau auf, was es entfernen wird.

Dein Mäher, seine Karten und seine Historie werden nie angerührt, und sonst nichts in Home Assistant wird
angerührt. Verbinde den Mäher vorher, wenn du auch das Dashboard entfernt haben willst — das ist nach einem
bestimmten Mäher benannt, also kann es nur gefunden werden, wenn einer verbunden ist.

## Probleme?

**„Home Assistant already has an MQTT integration…“** — Home Assistant erlaubt nur eine MQTT-Integration, und
keine der Entitäten deines Mähers ist über die vorhandene angekommen, also zeigt sie auf einen anderen Broker.
Entferne sie unter **Einstellungen → Geräte & Dienste → MQTT** und drücke erneut auf „Einrichten“.
Wenn du die Veröffentlichung gerade erst eingeschaltet hast, warte zuerst ein paar Sekunden und versuche es noch einmal.

**In Home Assistant erscheint nichts** — prüfe, ob **An Home Assistant veröffentlichen** eingeschaltet ist und der
Bereich „verbunden“ anzeigt. Broker-Adresse, Benutzername und Passwort sind die üblichen Übeltäter.

**Die Schaltflächen und Schalter fehlen** — **Home Assistant darf den Mäher steuern** ist aus.
Ist es aus, werden sie gar nicht erst veröffentlicht, also gibt es in Home Assistant nichts zu finden.

**„Home Assistant rejected the token“** — Token können widerrufen werden und überstehen manche Wiederherstellungen
nicht. Erstelle ein neues und füge es erneut ein.

**„Not connected. Check the address, port, username and password.“** — meist wurde der Broker-Login in Home
Assistant gelöscht. Drücke erneut auf **Home Assistant einrichten**: Es merkt, dass der Login nicht mehr
funktioniert, legt einen neuen an und verbindet sich wieder. Ein eigener Broker von dir wird nie angerührt.

Mehr unter **[Fehlerbehebung](Troubleshooting-de)**.
