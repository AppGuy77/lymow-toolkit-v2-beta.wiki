🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Aktualisieren

Ab **v1.44.0** sagt dir das Toolkit, wenn eine neue Version da ist, und unter Windows, macOS und Linux kann es
sie für dich installieren. Docker und Home Assistant zeigen den Hinweis an und werden so aktualisiert wie immer.

**Deine Daten bleiben immer erhalten.** Anmeldung, Kartensicherungen, Einstellungen, Historie, Heatmaps und die
Einfärbung der gemähten Fläche überstehen jedes Update auf jeder Plattform. Du musst dich nie neu anmelden oder
deine Zeitpläne neu anlegen.

Was sich in jeder Version geändert hat, steht in der **[Versionshistorie](Release-History)**.

## Beta-Kanal

Ein Beta-Build aktualisiert nur auf neuere Betas aus diesem Repository; das stabile Toolkit bietet nie eine Beta an. Um die Beta zu verlassen, installieren Sie das stabile Toolkit von https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — Ihre Daten bleiben erhalten. Home Assistant: die Beta ist ein eigenes Add-on (siehe [Beta](Beta-de)).

## Der Update-Hinweis

Ein blinkendes **⚠️** erscheint neben dem **📖** in der Kopfzeile, wenn eine neue Version verfügbar ist.
Klick drauf, um zu sehen, was sich geändert hat, dann auf **Jetzt aktualisieren** (Windows, macOS, Linux).

Du siehst, wie es anhält, installiert und zurückkommt — die Seite lädt sich selbst neu, wenn es fertig ist. Das
dauert etwa eine Minute.

**Es aktualisiert nie, während der Mäher arbeitet.** Wenn der Mäher mäht, pausiert, andockt oder zurückkehrt,
wartet das Update, bis er angedockt oder im Ruhezustand ist. Ein automatisches Update, das während eines
Mähvorgangs gelaufen wäre, wird verschoben, nicht übersprungen.

## Einstellungen → Updates

| Einstellung | Was sie tut |
|---|---|
| **Nach Updates suchen** | Jetzt sofort nachsehen, statt auf die nächste geplante Prüfung zu warten |
| **Wie oft** | Stunden, Tage, wöchentlich, monatlich — oder nie |
| **Updates automatisch installieren** | Standardmäßig aus. Installiert zu einer Uhrzeit deiner Wahl |
| **Installieren um** | Die Tageszeit für automatische Installationen — wähle eine, zu der der Mäher normalerweise angedockt ist |
| **Rollback-Version** | Zu einer früheren Version zurückkehren |

**„Installieren um“ verwendet deine [Toolkit-Zeitzone](Settings-Tab-de), nicht die Uhr des Rechners, auf dem es
läuft.** Vor v1.45.0 wurde die Uhr des Hosts verwendet, sodass „3:00 Uhr“ auf einem NAS oder Server mit UTC
etwas ganz anderes bedeutete. Stelle zuerst die Zeitzone ein.

Es werden nur echte Veröffentlichungen angeboten. Testbuilds (`-inc`-Versionen) werden nie angezeigt.

## Zurück zu einer früheren Version

**Einstellungen → Updates → Rollback-Version** installiert eine frühere Version.

**Nur auf v1.44.0 und neuer kann zurückgerollt werden.** Frühere Versionen haben keinen Updater, ein Rückschritt
dorthin ließe dich also ohne jede Möglichkeit, wieder zu aktualisieren — außer durch erneutes Herunterladen von
Hand. Die Auswahl bietet sie nicht an.

Die Liste ist leer, bis es eine Version gibt, zu der du zurückkehren kannst — das ist bei einer frischen
Installation normal, und die Seite sagt das auch, statt die Option zu verstecken.

Rückwärts ist riskanter als vorwärts: Eine neuere Version kann ältere Einstellungen lesen, aber eine ältere
Version hat nie etwas Neueres gesehen. Geh nur zurück, wenn eine neue Version dir tatsächlich ein Problem
bereitet hat.

## Windows

Nutze **Jetzt aktualisieren** oder lade die neuere **`.msi`** herunter und führe sie aus. Sie installiert einfach
drüber — jede Version über jede andere — und räumt hinter sich auf. Der Dienst startet von selbst neu, und dein
Tray-Symbol kommt zurück.

Kommst du von einer alten **`.exe`**-Installation? Deinstalliere die zuerst unter Einstellungen → Apps und
installiere dann die `.msi`.

**Speicherplatz.** Bis v1.46.1 behielt jeder Rechner, der je aktualisiert hatte, den zuletzt verwendeten
Installer — rund **143 MB**, samt Installationsprotokoll — und nichts hat ihn je entfernt. Ab v1.46.2 werden
beide gelöscht, sobald das Update angekommen ist, und was auf deinem Rechner bereits liegen geblieben ist, wird
beim nächsten Start aufgeräumt. Ein fehlgeschlagenes Update behält Installer und Protokoll eine Woche lang, damit
der Fehler noch untersucht werden kann. Die unter **Apps und Features** angezeigte Größe stimmt jetzt ebenfalls;
früher lag sie deutlich über dem, was tatsächlich installiert ist.

## macOS

Nutze **Jetzt aktualisieren**. Um stattdessen von Hand zu aktualisieren, lade die neuere `lymow-mac`-Version
herunter und führe aus:

```bash
sudo bash install.sh
```

Ab v1.44.0 ist `sudo` erforderlich — warum, steht unter **[Installation unter macOS](Install-macOS-de)**.

## Linux / Ubuntu / Raspberry Pi

Nutze **Jetzt aktualisieren** oder lade die neuere `lymow-ubuntu`-Version herunter, entpacke sie und führe erneut aus:

```bash
sudo bash install.sh
```

Es ist idempotent — es übernimmt deine Anmeldung und Sicherungen, aktualisiert die App und startet den Dienst neu.

## Docker

Das Toolkit zeigt den Hinweis an, aber ein Container kann sich nicht selbst ersetzen — dafür bräuchte er Zugriff
auf den Docker-Socket, und der ist root auf dem Host. Aktualisiere ihn auf dem normalen Weg:

```bash
docker compose pull
docker compose up -d
```

### Update von einer Version älter als v1.44.0 — einmalig nötig

Ältere Installationen **bauen das Image auf deinem eigenen Rechner**, statt ein fertiges zu ziehen, sodass
`docker compose pull` bei ihnen nichts bewirkt und jedes Update von Grund auf neu baut.

Ersetze deine `docker-compose.yml` durch die aus dem neuen `lymow-docker`-Download, oder ändere die build-Zeile
selbst:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Dann `docker compose pull && docker compose up -d`. Von da an sind Updates ein Download.
Dein `./data` — Anmeldung, Einstellungen, Kartensicherungen — bleibt unberührt.

**Für automatische Updates** lass [Watchtower](https://containrrr.dev/watchtower/) nebenher laufen:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Dein Ordner `./data` bleibt von alledem unberührt.

## Home Assistant

Home Assistant zeigt auf der Add-on-Seite eine Schaltfläche **Update**, wenn eine neue Version da ist. Klick
drauf — das ist der ganze Vorgang.

**Für automatische Updates** schalte auf derselben Add-on-Seite **Automatisch aktualisieren** ein. **Watchdog**
daneben startet das Add-on neu, falls es je stehen bleibt — für einen überwachten Mäher lohnt es sich, das
einzuschalten.

Add-on-Updates sind Sache des Supervisors, der bereits weiß, wie er sie sicher durchführt, deshalb versucht das
Toolkit nicht, es selbst zu tun.

## Woher weiß ich, welche Version ich habe?

Sie steht in der Kopfzeile des Dashboards. Steht dort je **0.0.0**, ist bei der Installation etwas schiefgegangen —
erwähne das in einer [Fehlermeldung](Reporting-Bugs-and-Security-de).

## Soll ich aktualisieren?

Grundsätzlich ja — die meisten Versionen beheben Fehler, auf die Nutzer in der Praxis gestoßen sind, und das
[Änderungsprotokoll](Release-History) ist in verständlichem Klartext geschrieben, sodass du siehst, ob dich eine
Korrektur betrifft. Nur die neueste Version wird bei Fehlermeldungen und Sicherheitskorrekturen unterstützt.
