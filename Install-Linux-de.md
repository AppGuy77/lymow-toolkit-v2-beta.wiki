🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Installation unter Linux / Ubuntu / Raspberry Pi

Installiert sich als **Hintergrunddienst rund um die Uhr** auf Ubuntu, Debian, Raspberry Pi OS und ähnlichen
Systemen. Funktioniert auf Intel/AMD- und ARM-Rechnern. Das ist die beste Konfiguration für die Zeitplanung,
weil so ein Rechner normalerweise immer an ist.

Lieber ein Container? Nimm stattdessen **[Docker](Install-Docker-de)** — dieselbe Anwendung.

## 1. Herunterladen und entpacken

Aus der **[neuesten Version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Installieren

```bash
sudo bash install.sh
```

Das ist die ganze Installation. Sie richtet eine lokale Python-Umgebung ein, installiert den kleinen Kamera-Helfer **go2rtc**
(nötig für die Live-Kamera über WLAN), installiert den Hintergrunddienst, öffnet die Firewall, holt optional
den Fernzugriffs-Helfer und gibt dann deinen **lokalen Link und einen QR-Code** aus.

Jeder Schritt meldet, was tatsächlich passiert ist — wenn etwas nicht installiert werden konnte, sagt er das
und zeigt den echten Fehler statt einer allgemeinen Meldung. Der ausgegebene Link wird geprüft, bevor er
angezeigt wird.

Der Fernzugriffs-Helfer wird im Hintergrund heruntergeladen, damit er die Installation nie aufhalten kann, und
was dabei passiert ist, steht in `vendor/cloudflared/install.log`. Wenn dieser Download nicht fertig wird,
installiert das Toolkit den Helfer beim nächsten Start selbst (ab v1.46.3) — du musst nicht neu installieren.

Das Skript lässt sich gefahrlos erneut ausführen — es ist idempotent, und ein erneuter Lauf ist genau die
Art, wie du aktualisierst.

## 3. Öffnen

- Auf diesem Rechner: **http://127.0.0.1:8787**
- Vom Handy oder einem anderen Gerät im selben WLAN: der Link `http://<diese-IP>:8787`, den
  `install.sh` ausgegeben hat.

Auf dem Handy nutzt du **Zum Startbildschirm hinzufügen**, um es als App-Symbol zu behalten. Dann folge
**[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

## Anmelden mit Google — Desktop *und* Server ohne Bildschirm

Die Anmeldung mit E-Mail/Passwort funktioniert überall gleich, ohne zusätzliche Schritte. **„Mit Google
anmelden“** braucht einen echten Browser, der die Antwort von Google entgegennimmt, und `install.sh` richtet
den passenden Fall für dich ein:

- **Ubuntu-Desktop** (dieser Rechner hat eine grafische Oberfläche): Es registriert einen Anmelde-Handler,
  sodass die Google-Anmeldung von allein durchläuft — klicken, Konto wählen, fertig. Du siehst
  `[2b] Desktop detected — Google sign-in handler registered`.
  Das Dashboard vom **Handy oder einem anderen PC** zu öffnen funktioniert ebenfalls: Das Toolkit merkt, dass
  der Betrachter nicht an diesem Rechner sitzt, und zeigt den Anmelde-Browser direkt im Dashboard an.
- **Server ohne Bildschirm** (Ubuntu Server, ein Pi ohne Desktop): Es gibt keinen lokalen Browser, der die
  Antwort entgegennimmt, also installiert `install.sh` einen kleinen Browser auf diesem Gerät (Chromium), und
  „Mit Google anmelden“ öffnet sich **direkt im Dashboard** — du meldest dich dort an, und es läuft von allein
  durch, nichts zu kopieren oder einzufügen. Du siehst
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Lässt sich Chromium nicht installieren, weicht es darauf aus, dass du die zurückgegebene Adresse einfügst —
  und **die Anmeldung mit E-Mail/Passwort umgeht das alles** auf einem Server.

## Der Dienst

Der Installer legt einen systemd-Dienst an, der beim Hochfahren startet und bei einem Fehler neu startet:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Lass ihn laufen.** Geplante Mähvorgänge, die Schutzfunktionen und die Aufzeichnung der Historie werden alle
von diesem Rechner ausgelöst — der Browser-Tab muss nicht offen sein, aber der Dienst muss laufen.

## Optionen

| Variable | Wirkung |
|---|---|
| `LYMOW_PORT=8791` | Ändert den Port, auf dem es lauscht — Firewall-Regel, ausgegebener Link und Dienst folgen alle mit |
| `LYMOW_NO_REMOTE=1` | Überspringt den Download des Fernzugriffs-Helfers bei der Installation |

Zum Beispiel: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Aktualisieren

Ab **v1.44.0** sagt dir das Toolkit, wenn eine neue Version da ist, und kann sie für dich installieren —
**Einstellungen → Updates** oder das ⚠️ in der Kopfzeile. Um stattdessen von Hand zu aktualisieren, lade die
neuere Version herunter, entpacke sie über oder neben den alten Ordner und führe erneut `sudo bash install.sh`
aus. Deine Anmeldung und Sicherungen werden übernommen. Siehe **[Aktualisieren](Updating-de)**.

## Beenden

Verwende die Schaltfläche **Herunterfahren** im Toolkit, neben „Abmelden“. Sie fragt vorher nach, denn
solange das Toolkit aus ist, überwacht nichts den Mäher.

Auf einem Server ohne Bildschirm brauchst du Terminal- oder SSH-Zugang, um es wieder zu starten:

```bash
sudo systemctl start lymow
```

Ein Neustart des Rechners startet es ebenfalls wieder — Herunterfahren deaktiviert den Dienst nicht.

## Deinstallieren

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Siehe **[Deinstallieren](Uninstalling-de)**.

## Probleme?

- **Über `localhost` erreichbar, aber von anderen Geräten abgewiesen** → Firewall. Prüfe
  `sudo ufw status verbose`; falls 8787 nicht erlaubt ist:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, überträgt das WLAN-Kamerabild an Browser auf anderen PCs in deinem Netzwerk.)
- **Gar nicht erreichbar** → prüfe `sudo systemctl status lymow` und
  `sudo journalctl -u lymow -n 50`.

Mehr in **[Fehlerbehebung](Troubleshooting-de)**.
