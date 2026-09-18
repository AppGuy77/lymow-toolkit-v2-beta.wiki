🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Die Home-Assistant-App (Add-on) installieren

Das komplette Toolkit-Dashboard als Home-Assistant-App. Das ist ein ideales Zuhause dafür: Home Assistant
ist immer an, sodass Zeitplanung, Schutzfunktionen und die Aufzeichnung der Historie rund um die Uhr
weiterlaufen.

> **Du brauchst Home Assistant OS oder Supervised.** Apps (Add-ons) gibt es auf **HA Container**
> und **HA Core** nicht — dort nimmst du stattdessen das **[Docker](Install-Docker-de)**-Paket. Es ist dieselbe
> Anwendung.

> ### 📛 „Add-ons“ heißen jetzt „Apps“
> Home Assistant **2026.2** (Februar 2026) hat **Add-ons** überall in der Oberfläche in **Apps**
> umbenannt. An der Funktionsweise hat sich nichts geändert — nur die Bezeichnungen. Diese Seite verwendet die
> neuen Namen, die alten stehen in Klammern. Ist dein Home Assistant älter als 2026.2, suche nach
> **Add-ons** und **Add-on Store**, wo unten **Apps** und **App Store** steht.


> **🧪 v2 Beta:** fügen Sie das Beta-Repository `https://github.com/AppGuy77/lymow-toolkit-v2-beta` im Add-on-Store hinzu und
> installieren Sie **Lymow Toolkit v2 Beta**. Home Assistant behandelt es als zweites Add-on mit eigenen Daten: melden Sie sich darin erneut an,
> und **stoppen Sie das v1-Add-on, solange die Beta läuft** (beide nutzen das Host-Netzwerk auf Port 8787). Um zurückzugehen,
> stoppen Sie das Beta-Add-on und starten das v1-Add-on — seine Daten wurden nie angerührt.

## 1. Das Repository hinzufügen

1. Geh in Home Assistant zu **Einstellungen → Apps** und wähle **App installieren**.
   *(Vor 2026.2: **Einstellungen → Add-ons → Add-on Store**.)*
2. Öffne das Menü **⋮** (oben rechts) → **Repositories**.
3. Füge diese URL ein und klicke auf **Hinzufügen**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Abkürzung:** [**Den App Store in deinem eigenen Home Assistant öffnen**](https://my.home-assistant.io/redirect/supervisor_store/)
— dieser Link ermittelt die Adresse deiner Instanz für dich, du musst also keine Adresse eintippen. Er
funktioniert auch weiter, wenn Home Assistant Dinge umsortiert, was in 2026.2 genau passiert ist. Dann
machst du bei Schritt 2 oben weiter.

## 2. Installieren

Suche **Lymow Toolkit** in der Store-Liste — aktualisiere die Seite, falls es nicht sofort auftaucht —
und klicke auf **Installieren**.

Die App wird **fertig für deinen Rechner heruntergeladen** (seit v2.1.7 wird nicht mehr auf dem Gerät
gebaut), die erste Installation dauert bei guter Verbindung ein bis zwei Minuten. Home Assistant entfernt
bei jedem Update das Image der vorherigen Version. Unterstützte Architekturen: `amd64`, `aarch64`, `armv7`.

## 3. Starten und öffnen

Klicke auf **Starten**, dann auf **Benutzeroberfläche öffnen**, und melde dich mit deinem Lymow-Konto an.

**„Mit Google anmelden“** und **„Mit Apple anmelden“** funktionieren hier ohne weitere Einrichtung — sie öffnen
einen Browser auf diesem Gerät direkt im Dashboard (die App bringt dafür Chromium mit), du meldest dich dort bei
Google oder Apple an, und es läuft von allein durch. Kein Kopieren/Einfügen. Nimm für Apple die E-Mail-Adresse und
das Passwort deines Apple-Accounts plus den 6-stelligen Code. Dann weiter mit **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

> **Auf einem leistungsschwachen Home-Assistant-System** (ein älterer Raspberry Pi, eine kleine VM) kann die Apple- oder die
> Google-Anmeldung **langsam oder mühsam** sein — sie lässt einen echten Browser auf dem Gerät laufen, und wenig
> Arbeitsspeicher oder ein langsamer Datenträger können ihm zu schaffen machen. Ein Computer, ein Mac oder ein
> schnellerer Rechner erledigt das mühelos. Wenn die Google-Anmeldung auf einem kleinen Gerät nicht erscheint,
> **melde dich stattdessen mit E-Mail und Passwort an** — das braucht diesen Browser gar nicht.

> **Ersteinrichtung nach dem Update auf v1.50.0** (die Version, die das Seitenleisten-Panel eingeführt hat): Wenn
> das Panel oder deine Mäher-Entitäten direkt nach dem Update falsch aussehen, öffne im Toolkit die Einrichtung
> für **Home Assistant**, wähle **Daten löschen** und dann erneut **Home Assistant einrichten** — und **wiederhole das
> bei Bedarf ein paar Mal**, bis alles sauber erscheint. Das ist ein einmaliges Einpendeln nach der
> Ingress-Umstellung, kein Fehler deines Mähers.

## Wissenswertes

- **Zwei Wege hinein, beide aktiv.** Ab **v1.50.0** erscheint das Toolkit in der Seitenleiste von Home
  Assistant (Ingress): Ein Klick öffnet es innerhalb von HA, mit deiner Home-Assistant-Anmeldung — kein Port,
  kein zweites Passwort, und es funktioniert über den Nabu-Casa-Fernzugriff. Die direkte Adresse unten
  funktioniert weiterhin genau wie bisher, und für eine Sache brauchst du sie noch: den QR-Link fürs Handy (ein
  Handy, das ihn scannt, befindet sich nicht innerhalb von Home Assistant). Die alte separate Kamera-Entität
  ist ab v1.50.2 abgeschafft — die Live-Kamera lebt im Toolkit-Panel, und das Update entfernt die alte Entität
  für dich.

- **Port 8787.** Die App läuft im eigenen Netzwerk des Home-Assistant-Hosts, sodass alles in deinem LAN
  `http://<home-assistant-ip>:8787` direkt erreichen kann — genau das lässt den Handy-Zugriff auf Anhieb
  funktionieren. Den Port kannst du im Tab **Konfiguration** der App ändern. Das WLAN-Kamerabild für einen
  Windows-PC, der auf einer einfachen `http://`-Seite surft, läuft über dasselbe Netzwerk auf Port **8788**
  (UDP + TCP); auf Home Assistant OS ist dafür nichts zu öffnen.
- **Lass sie gestartet.** *Beim Booten starten* ist standardmäßig an. Geplante Mähvorgänge und die
  Auto-Wiederaufnahme nach Fehlern laufen aus der App heraus — ist sie gestoppt, passieren sie nicht.
- **Deine Daten bleiben erhalten.** Anmeldung, Einstellungen und Kartensicherungen liegen im persistenten
  Datenordner der App und überstehen jedes Update und jeden Neubau.
- **Du willst auch Entitäten?** Diese App ist das Toolkit-Dashboard. Das Toolkit kann deinen Mäher *außerdem*
  als Gerät mit rund 70 Entitäten und Schaltflächen in Home Assistant veröffentlichen und dir ein Dashboard
  dafür bauen — siehe **[Dein Mäher in Home Assistant](Home-Assistant-Entities-de)**. Das funktioniert, egal ob
  das Toolkit als diese App oder auf einem anderen Rechner läuft.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** ist ein weiterer Weg zu Entitäten;
  all das existiert nebeneinander, mit einem Vorbehalt weiter unten.

> ### ⚠️ Eine Verbindung pro Lymow-Konto
> Die Lymow-Cloud erlaubt **eine Verbindung pro Konto**. Wenn die offizielle Handy-App, eine zweite
> Toolkit-Installation (etwa ein NAS *und* diese App) oder eine andere Integration gleichzeitig angemeldet
> ist, werfen sie sich abwechselnd gegenseitig raus. Das Toolkit erkennt das und sagt es klar
> in der Kopfzeile („eine andere App nutzt dieses Konto“), statt um die Verbindung zu kämpfen —
> aber die Lösung ist, **ein** Toolkit laufen zu lassen und die offizielle App zu schließen, wenn du
> sie nicht benutzt. Siehe **[Fehlerbehebung](Troubleshooting-de)**.

## Automatische Updates

Home Assistant zeigt auf der Add-on-Seite eine Schaltfläche **Update**, wenn eine neue Version da ist, und
das Toolkit zeigt ein ⚠️ in seiner eigenen Kopfzeile.

Um ohne Klick zu aktualisieren, schalte auf der Add-on-Seite **Automatisch aktualisieren** ein. **Watchdog**
daneben startet das Add-on neu, falls es je stehen bleibt — für einen überwachten Mäher lohnt es sich, das
einzuschalten.

Add-on-Updates sind Sache des Supervisors, der bereits weiß, wie er sie sicher durchführt, deshalb versucht das
Toolkit hier nicht, sich selbst zu aktualisieren.

## Aktualisieren

Wenn eine neue Toolkit-Version erscheint, zeigt Home Assistant auf der Seite der App eine Schaltfläche
**Update**. Klick drauf — deine Anmeldung, Einstellungen und Sicherungen bleiben erhalten.

## Deinstallieren

Seite der App → **Deinstallieren**. Das entfernt die App und ihre Daten. Um auch das Repository nicht mehr
zu verfolgen: **⋮ → Repositories** → die URL entfernen.

## Probleme?

- **Das Toolkit erscheint nicht im Store** → aktualisiere die Seite und lade dann den Browser neu. Prüfe, dass
  die Repository-URL genau wie oben hinzugefügt wurde.
- **Installation oder Update bricht beim Herunterladen ab** → meist eine langsame oder unterbrochene
  Verbindung. Noch einmal versuchen und im Log der App den eigentlichen Fehler nachsehen.
- **Nach Updates suchen zeigt nichts, und die eigenen Seiten Speicher oder Protokolle von Home Assistant
  öffnen sich nicht** → die Home-Assistant-Platte ist vermutlich voll: unter 2 GB frei verweigert Home Assistant
  Add-on-Updates. Öffne das Toolkit und schau unter **Erweiterte Daten → Toolkit-Computer**, dort steht der freie
  Platz auf dieser Platte. Versionen vor v2.1.7 ließen pro Update ein Image zurück; räume sie einmalig über die
  Home-Assistant-Konsole auf (`login`, dann `docker image prune -a -f`) und starte Home Assistant neu.
- **Die Benutzeroberfläche öffnet sich nicht** → stelle sicher, dass die App **gestartet** ist, und prüfe dann ihren Tab **Protokoll**.

Mehr in **[Fehlerbehebung](Troubleshooting-de)**.
