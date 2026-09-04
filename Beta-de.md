🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Dieses Wiki und seine Downloads gelten für die v2-BETA des Lymow Toolkits.** Das stabile Toolkit (v1.54.x) hat eigene Seiten: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Für wen die Beta ist

v2 ist der **Flottenmodus**: zwei oder mehr Mäher als eine Einheit. Er funktioniert auch mit einem Mäher, wird aber vorerst Leuten mit **zwei oder mehr Mähern** empfohlen — sie bekommen die neuen Funktionen, und sie können uns sagen, ob er sich bewährt. Wer einen Mäher hat, verpasst nichts, wenn er beim stabilen Toolkit bleibt, bis v2 das stabile Toolkit wird.

## Was "Beta" bedeutet

- Die v2-Linie ist vollständig und auf der Flotte des Autors getestet. Jetzt braucht sie echte Flotten, echte Netzwerke und echte Fehler.
- Beta-Builds werden auf **diesem** Repository veröffentlicht und aktualisieren sich aus dem Toolkit heraus wie jede Version — aber nur auf neuere Betas. Das stabile Toolkit sieht nie eine Beta, und eine Beta sieht nie den stabilen Kanal.
- Wenn genug Leute zufrieden sind, wird v2 das stabile Toolkit und dieser Beta-Kanal schließt. Die letzte Beta sagt Ihnen, wohin.

## Was sich auf Ihrem Rechner ändert

- Die Beta **installiert sich über** Ihr aktuelles Toolkit — gleiches Programm, gleicher Hintergrunddienst, gleicher Datenordner. Anmeldung, Karten, Einstellungen, Zeitpläne, Verlauf und Heatmaps bleiben erhalten.
- **Zurück:** installieren Sie das stabile Toolkit erneut von https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Ihre Daten bleiben in beide Richtungen erhalten.
- **Home Assistant:** die Beta ist ein **eigenes Add-on-Repository** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant behandelt sie als zweites Add-on mit eigenen Daten, Sie melden sich darin also erneut an und sollten das **v1-Add-on stoppen**, solange die Beta läuft — beide nutzen das Host-Netzwerk auf Port 8787. Siehe [Installation — Home Assistant](Install-Home-Assistant-de).
- **Docker:** das Beta-Image ist `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Die Compose-Dateien im Beta-Bundle zeigen bereits darauf.
- Es gibt **keinen Google-Drive-Ordner** für Betas; Downloads nur auf der Release-Seite.

## Versionsnummern

Betas heißen `2.0.0-beta`, dann `2.1.0-beta` für neue Funktionen und `2.0.1-beta` (und so weiter) für Fixes — immer mit dem Suffix `-beta`. Die Update-Meldung des Toolkits ordnet sie richtig.

## Ein Problem melden

1. Öffnen Sie **Erweiterte Daten → Ereignisprotokoll** und kopieren Sie die Zeilen um den Zeitpunkt — jeder Befehl, den das Toolkit gesendet hat, jeder vom Mäher gemeldete Fehler und jeder bestätigte oder abgelehnte Schreibvorgang steht dort mit Namen.
2. Notieren Sie den Mäher (Name), was Sie getan haben (welche Seite, welche Schaltfläche) und was Sie erwartet haben.
3. Öffnen Sie ein Issue: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — oder schreiben Sie in die [Facebook-Gruppe](https://www.facebook.com/share/g/1Jc7YfPStf/).

Sicherheitsprobleme: siehe [Fehler und Sicherheit melden](Reporting-Bugs-and-Security-de).

## Bekannte Grenzen dieser Beta

- Das Kameraraster der Karte betreibt pro Kamera ein Relay auf Ihrem Rechner; eine sehr große Flotte auf einem kleinen Gerät (einem Pi) kann mit vielen WLAN-Kameras gleichzeitig Mühe haben.
- Mäher an einem anderen Standort werden nur angezeigt, wenn dieser Standort (oder "Alle Standorte") in der Kopfzeile gewählt ist.
- Ein im Flottenmodus erstellter Zeitplan wird pro Mäher gespeichert; das Löschen der eigenen Kopie eines Mähers nimmt ihn heraus.
