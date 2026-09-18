🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Installation unter macOS

Funktioniert sowohl auf **Apple Silicon** (M-Serie / A-Serie) als auch auf **Intel**-Macs.

## 1. Herunterladen und entpacken

Lade aus der **[neuesten Version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
**`lymow-mac-vX.Y.Z.tar.gz`** herunter und entpacke sie (Doppelklick oder `tar xzf`). Du bekommst
einen Ordner `lymow-mac`.

## 2. Installieren

Öffne das **Terminal**, wechsle mit `cd` in diesen Ordner und führe aus:

```bash
sudo bash install.sh
```

### Warum das `sudo` braucht

Niemand sollte Adminrechte ohne Grund vergeben, also hier der genaue Grund.

macOS hat eine Datenschutzfunktion namens **Zugriff auf das lokale Netzwerk**, die Apps daran hindert, mit
anderen Geräten in deinem eigenen Netzwerk zu sprechen, solange du es nicht erlaubst. Die Live-Kamera deines
Mähers ist genau das: eine direkte Verbindung von diesem Mac zum Mäher in deinem WLAN.

macOS *fragt* nur bei bestimmten Verbindungsarten nach dieser Erlaubnis, und die Kamera gehört nicht dazu.
Als gewöhnliche Hintergrund-App installiert, wird die Verbindung des Toolkits zum Mäher vom System
abgewiesen, bevor sie den Mac überhaupt verlässt — gemeldet als **„No route to host“** — und in den
Systemeinstellungen gibt es nichts, was man einschalten könnte. Die Kamera scheitert dann dauerhaft,
obwohl das Netzwerk einwandfrei funktioniert.

Hintergrunddienste, die mit `sudo` installiert werden, unterliegen dieser Einschränkung nicht. Das ist der
ganze Grund.

`sudo` wird **nur** verwendet, um den Hintergrunddienst (in `/Library/LaunchDaemons`) und die Desktop-App
zu installieren. Nichts wird irgendwohin gesendet, keine weitere Software wird systemweit installiert, und
`sudo bash uninstall.sh` entfernt alles wieder.

### Er verschiebt sich unter Umständen selbst — mit Absicht

Wenn du es in **Downloads**, **Schreibtisch** oder **Dokumente** entpackt hast, kopiert sich der Installer
nach `/usr/local/lymow-toolkit` und macht von dort weiter. macOS verwehrt Hintergrunddiensten das Lesen
dieser Ordner — selbst als root —, ein dort installiertes Toolkit könnte also nie starten. Der Installer
sagt dir Bescheid, wenn er umzieht. Danach liegt die eigentliche Installation dort, und die entpackte
Kopie kann gelöscht werden.

Der Installer lädt außerdem den kleinen Kamera-Helfer **go2rtc** (nötig für die Live-Kamera über WLAN) und ein
unterstütztes **Python**, falls dein Mac keins hat. Sonst wird nichts systemweit installiert.

## 3. Öffnen

Das Toolkit **läuft bereits** — es startet beim Hochfahren und startet sich selbst neu, falls es stoppt,
genau wie die Windows- und Linux-Versionen.

Doppelklicke **Lymow Toolkit** auf deinem Schreibtisch. Es öffnet **http://127.0.0.1:8787** und startet
vorher den Dienst, falls er gestoppt ist. Dann folge
**[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

Von deinem **iPhone/iPad** im selben WLAN verwendest du den Link `http://<IP-deines-Macs>:8787`, den
`install.sh` ausgegeben hat, und dann den QR-Code in der App → **Zum Home-Bildschirm** , um es als
App-Symbol zu behalten. (Die IP findest du unter  → Systemeinstellungen → WLAN → Details.) Wenn macOS
fragt, ob eingehende Verbindungen erlaubt werden sollen, klicke auf **Erlauben**.

## Beenden

Verwende die Schaltfläche **Herunterfahren** im Toolkit, neben „Abmelden“. Sie fragt vorher nach, denn
solange das Toolkit aus ist, überwacht nichts den Mäher — keine Warnungen, keine Auto-Wiederaufnahme,
keine Sicherheits-Autopause.

Starte es wieder über die App **Lymow Toolkit** auf deinem Schreibtisch. Ein Neustart des Macs startet es
ebenfalls wieder; Herunterfahren deaktiviert es nicht.

## Anmelden mit Google oder Apple

Die Anmeldung mit E-Mail und Passwort funktioniert einfach so. **„Mit Google anmelden“** und **„Mit Apple anmelden“**
brauchen einen Browser, der die Antwort der Anmeldung entgegennimmt, und `install.sh` richtet das für dich ein:

- Es baut eine kleine Hilfs-App — **„Lymow Sign-In.app“**, direkt bei der Installation auf deinem Mac
  erzeugt —, die die Antwort auffängt. Beim ersten Mal fragt dein Browser um Erlaubnis, **„Lymow Sign-In“**
  zu öffnen: erlaube es und setze den Haken bei **Immer erlauben**, damit er nie wieder fragt.
  `install.sh` gibt `[2b] macOS — Google/Apple sign-in handler registered` aus.
- Das Dashboard **vom Handy oder einem anderen Computer** zu öffnen funktioniert auch: Das Toolkit merkt,
  dass du nicht am Mac selbst sitzt, und zeigt den Anmelde-Browser stattdessen direkt im Dashboard an.

Mehr dazu: **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

## Optional: ein klickbares App-Symbol

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Öffne die `.dmg` und ziehe die App in den Ordner „Programme“.

## Am Laufen halten

Ab **v1.44.0** läuft macOS als Hintergrunddienst, genau wie Windows und Linux. Er startet beim Hochfahren,
startet sich selbst neu, falls er stoppt, und braucht kein offenes Terminal-Fenster. Das ist wichtig, denn
**geplante Mähvorgänge und die Schutzfunktionen funktionieren nur, solange das Toolkit läuft**.

Vor v1.44.0 lief es nur, solange ein Terminal-Fenster offen blieb, und kam nach einem Neustart nie zurück,
sodass die Überwachung ohne Vorwarnung aufhörte. Wenn du eine ältere Version hast, behebt ein Update das.

Der Mac muss allerdings wach bleiben, um weiter zu überwachen. Wenn deiner in den Ruhezustand geht, überlege,
es stattdessen auf einem dauerhaft laufenden Gerät zu betreiben: einem Raspberry Pi, einem NAS oder Home
Assistant. Siehe **[Installation mit Docker](Install-Docker-de)** und
**[HA-App (Add-on) installieren](Install-Home-Assistant-de)**.

Beachte, dass das Toolkit nicht mehr im selben Netzwerk wie der Mäher sein muss — alles außer dem
kostenlosen WLAN-Kamerapfad läuft über die Cloud. Was das für den Datenverbrauch der Kamera bedeutet, steht
im **[Tab Fernsteuerung](Remote-Tab-de)**.

## Voraussetzungen

Nur macOS und eine Internetverbindung. Das Toolkit braucht **Python 3.10 oder neuer** und den Kamera-Helfer **go2rtc**;
`install.sh` findet sie, wenn du sie hast, und lädt sie herunter, wenn nicht — nichts wird systemweit
installiert, und du musst nie selbst etwas besorgen.

(Apple liefert Python 3.9 mit, das ist zu alt. Der Installer erkennt das und lädt ein unterstütztes Python
in seinen eigenen Ordner, statt dein System anzufassen.)

Der Link für unterwegs braucht einen kleinen Helfer, der auf dieselbe Weise heruntergeladen wird — im
Hintergrund, und was dabei passiert ist, steht in `vendor/cloudflared/install.log`. Wenn dieser Download
nicht fertig wird, installiert das Toolkit ihn beim nächsten Start selbst (ab v1.46.3), du musst für den
Fernzugriff also nie neu installieren. Siehe **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)**.

Lieber ein Container? Nimm stattdessen den **[Docker](Install-Docker-de)**-Download.

## Aktualisieren

Ab v1.44.0 sagt dir das Toolkit, wenn eine neue Version da ist, und kann sie für dich installieren —
**Einstellungen → Updates** oder das ⚠️ in der Kopfzeile. Um stattdessen von Hand zu aktualisieren, lade
die neuere `lymow-mac`-Version herunter und führe erneut `sudo bash install.sh` aus; deine Anmeldung und
Sicherungen werden übernommen. Siehe **[Aktualisieren](Updating-de)**.

## Deinstallieren

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Führe es aus dem tatsächlichen Installationsordner aus — `/usr/local/lymow-toolkit`, falls sich der
Installer dorthin verschoben hat. Es entfernt den Hintergrunddienst und die Desktop-App ebenso wie die Dateien.

Siehe **[Deinstallieren](Uninstalling-de)**.
