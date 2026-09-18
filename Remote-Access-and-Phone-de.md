🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Fernzugriff und dein Handy

Zwei verschiedene Dinge, die oft verwechselt werden:

1. **In deinem eigenen WLAN** — das Toolkit unter `http://<computer-IP>:8787` erreichen. Funktioniert
   sofort, nichts verlässt dein Netzwerk.
2. **Unterwegs** — ein kostenloser, sicherer Link, der von überall funktioniert, **ohne Konto anlegen,
   ohne Router-Einrichtung und ohne Portweiterleitung**.

## In deinem Heim-WLAN

Finde die Adresse des Computers, auf dem das Toolkit läuft:

| OS | So geht's |
|---|---|
| Windows | `ipconfig` in PowerShell → **IPv4-Adresse** |
| macOS |  → Systemeinstellungen → WLAN → Details |
| Linux | `hostname -I` oder `ip addr` |
| Home Assistant | die IP deines Home-Assistant-Rechners |

Dann auf deinem Handy (gleiches WLAN): `http://<that-IP>:8787`.

Wenn es sich nicht verbindet, ist es fast immer die **Firewall** auf dem Host — siehe
**[Fehlerbehebung](Troubleshooting-de)**.

## Unterwegs — der dauerhafte Link

Unter **[Einstellungen](Settings-Tab-de)** → Handy & Fernzugriff gibt dir das Toolkit einen Link, der von
überall über das Internet funktioniert.

- **Dauerhaft.** Die Adresse **bleibt gleich**, auch nachdem der Mäher oder das Toolkit neu gestartet wurde. (In
  älteren Versionen änderte sich die Adresse bei jedem Neustart, weshalb gespeicherte QR-Codes nicht mehr
  funktionierten. Das ist behoben.)
- **Geprüft, bevor er angezeigt wird.** Das Toolkit prüft, ob der Link tatsächlich verbindet, bevor es den
  QR-Code anzeigt — du scannst also nie einen toten Link.
- **Kein Konto, keine Router-Änderungen.** Dein Computer wählt sich *nach draußen* ein; nichts wird per Port
  weitergeleitet.
- **Weiterhin hinter deinem Dashboard-Passwort.** Der Link hebt die Anmeldung nicht auf.

## Den Zugriff von unterwegs ausschalten

Manche möchten das Toolkit lieber **nur** aus dem eigenen Netzwerk erreichbar haben — zum Beispiel, wenn du
ohnehin ein VPN nach Hause nutzt. Dafür gibt es einen Schalter, direkt neben der Schaltfläche **QR** in der
Leiste oben im Dashboard, beschriftet mit **Fernzugriff**. Er ist standardmäßig **ein**.

**Was „aus“ wirklich bewirkt.** Es versteckt nicht nur den Link — es **fährt den Tunnel für unterwegs
herunter**. Die Adresse `mower-xxxx.lymowtk.cc` funktioniert für niemanden mehr, auch für dich nicht, und nichts
von dir ist aus dem Internet erreichbar. Der Handy-QR-Code gibt dann deine Heimadresse
(`http://your-ip:8787`) aus und sonst nichts.

**Ein VPN funktioniert weiterhin.** Mit ausgeschaltetem Schalter erreichst du das Toolkit trotzdem über ein VPN,
weil ein VPN dein Handy in dein Heimnetz holt — die Heimadresse funktioniert einfach, ohne weitere Einrichtung.

**Von unterwegs kannst du ihn nicht ausschalten.** Wenn du das Dashboard *über* den Fernzugriffs-Link ansiehst,
ist der Schalter ausgegraut, damit du dir nicht versehentlich die eigene Verbindung kappst. Mach es von zu Hause
aus oder über dein VPN.

**Wieder einschalten geht von überall** — der Link für unterwegs kommt innerhalb weniger Sekunden von selbst zurück.

**Was die Markierung neben dem Schalter bedeutet.** ✅ der Unterwegs-Link steht. ⌛ **Startet** — er verbindet sich gerade. Ein rotes ❌ kommt mit einem kurzen Grund: **Schlüssel vom Relay abgelehnt — wird neu registriert** heilt sich innerhalb von etwa 30 Sekunden von selbst. **Adresse wird von einem anderen Toolkit dieses Kontos benutzt** heißt, dass ein zweites Toolkit, das mit demselben Lymow-Konto angemeldet ist — zum Beispiel ein Home-Assistant-Add-on und ein PC —, deine Adresse bereits hält; es kann immer nur eines, und dieses prüft alle 30 Sekunden erneut und übernimmt, sobald das andere verschwindet. **Adresse wird von einer alten Kopie dieses Toolkits zurückgeholt** bedeutet, dass ein von der vorherigen Version auf diesem Rechner zurückgelassener Tunnel die Adresse noch hielt und die neue Version sie gerade zurückholt, was ein paar Sekunden dauert. **Das Relay hat diese Adresse abgelehnt — erneute Registrierung** bedeutet, dass niemand hinter der Adresse steht und das Relay den Schlüssel dieses Toolkits dafür noch nicht kennt; es registriert sich von selbst neu. **Relay nicht erreichbar** heißt, dass dieser Computer den Relay-Server gerade nicht erreicht. **Dienst läuft nicht** heißt, dass der Unterwegs-Zugriff aus ist oder sein Helfer auf diesem Computer nicht läuft.

**Es wird gemerkt.** Die Einstellung übersteht Neustarts, Reboots und Updates. Wenn du ihn ausschaltest, bleibt er
aus, bis du ihn wieder einschaltest.

## Auf den Home-Bildschirm deines Handys legen

1. Öffne das Toolkit auf deinem Handy — scanne den **QR-Code** in den Einstellungen oder tippe die Adresse ein.
2. Verwende die Funktion **Zum Home-Bildschirm** deines Browsers:
   - **iPhone/iPad (Safari):** Teilen-Schaltfläche → *Zum Home-Bildschirm*
   - **Android (Chrome):** ⋮-Menü → *Zum Startbildschirm hinzufügen* / *App installieren*
3. Es verhält sich jetzt wie ein App-Symbol — Vollbild, ohne Browser-Rahmen.

Scanne den QR-Code einmal und speichere ihn. Er funktioniert weiter.

## 🔒 Sicherheit — bitte lies diesen Teil

Der Link für unterwegs macht dein Dashboard **aus dem Internet** erreichbar. Es ist weiterhin durch dein
Dashboard-Passwort geschützt, aber dieses Passwort ist jetzt das Einzige zwischen dem Internet und einer Maschine
mit Messern.

- **Verwende ein starkes, einmaliges Dashboard-Passwort.** Keines, das du woanders auch benutzt.
- **Nur LAN oder ein VPN ist sicherer.** Wenn du den Zugriff von unterwegs eigentlich nie brauchst, schalte den
  Fernzugriffs-Link gar nicht erst ein. Wenn du mit einem VPN in dein Heimnetz vertraut bist, ist das die
  sicherste Option von allen.
- **Schalte ihn aus, wenn du ihn nicht brauchst.** Verwende den Schalter **Fernzugriff** neben der
  QR-Schaltfläche (siehe [oben](#turning-away-from-home-access-off)) — „aus“ fährt den Tunnel komplett
  herunter, und über ein VPN kommst du trotzdem rein.
- **Falsche Passwörter werden gedrosselt.** Fünf fehlgeschlagene Anmeldungen sperren dieses Gerät für 15
  Minuten. Das gilt pro Gerät, sodass jemand, der an deinem Fernzugriffs-Link herumrät, *dich* nicht aussperren kann.
- **Jeder mit dem Link und deinem Passwort kann deinen Mäher fahren.** Behandle ihn entsprechend.

Es gibt kein gemeinsames Konto und keinen Drittanbieterdienst, der deine Lymow-Zugangsdaten hält — der Link
tunnelt einfach zu *deinem* Toolkit — aber die Exposition ist real, also lass das Passwort zählen.

### Ausschalten

Schalte den Fernzugriffs-Link in den **[Einstellungen](Settings-Tab-de)** aus. Unter Linux und macOS kannst du die
Installation des Hilfsprogramms auch schon bei der Installation komplett überspringen:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Der LAN-Zugriff bleibt so oder so unberührt.

## Brauche ich das für die Zeitplanung?

**Nein.** Zeitpläne laufen auf dem Computer, auf dem das Toolkit läuft, egal ob du das Dashboard sehen kannst
oder nicht. Fernzugriff ist rein dafür da, dass *du* von woanders draufschauen und Schaltflächen drücken kannst.

## Fehlerbehebung

**Der QR-Code oder Link erscheint nicht.**
Er erscheint, sobald du bei deinem Lymow-Konto angemeldet bist, und erst nachdem das Toolkit geprüft hat, dass
der Link verbindet. Gib ihm nach dem Start einen Moment.

Wenn der Handy-Bildschirm weiterhin nur deine **Heim-WLAN-Adresse** (`http://192.168.x.x:8787`) zeigt, lies,
was darunter steht — ab **v1.46.3** sagt es dir, ob das Hilfsprogramm für den Fernzugriff noch heruntergeladen
wird oder warum der Fernzugriff nicht starten kann.

Dieses Hilfsprogramm ist unter Windows, Docker und Home Assistant enthalten und wird unter **Linux und
macOS** heruntergeladen. Wenn dieser Download bei der Installation nicht abgeschlossen wurde, konnte der
Fernzugriff nie starten — auf Versionen vor v1.46.3 ganz ohne Meldung. **Aktualisiere auf v1.46.3 oder neuer**:
Das Toolkit installiert das Hilfsprogramm beim Start selbst, und jedes Mal, wenn du den Fernzugriff wieder
einschaltest. Nichts von Hand zu installieren.

Zum direkten Prüfen, auf dem Toolkit-Rechner:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` bedeutet, das Hilfsprogramm ist in Ordnung und das Problem liegt woanders; `missing`, `broken` oder
`failed` ist das Hilfsprogramm selbst. Der Installer schreibt außerdem, was er getan hat, nach
`vendor/cloudflared/install.log` in deinem Toolkit-Ordner.

**Es hat funktioniert, jetzt nicht mehr.**
Prüfe, ob das Toolkit noch läuft und der Rechner Internet hat. Wenn deine Internetverbindung abgerissen ist,
baut sich der Link von selbst wieder auf, sobald sie zurück ist.

**Ich möchte es lieber gar nicht nutzen.**
Siehe „Ausschalten“ oben — der LAN-Zugriff funktioniert weiterhin einwandfrei.

Mehr unter **[Fehlerbehebung](Troubleshooting-de)**.
