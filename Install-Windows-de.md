🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Installation unter Windows

Windows 10 oder 11, 64-Bit. Das ist die einfachste Installation — eine Datei, und sie richtet sich selbst
als dauerhaften Hintergrunddienst ein.

## 1. Herunterladen

Hol dir aus der **[neuesten Version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
diese Datei:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — nimm diese

Die `.msi` ist der empfohlene Installer. Windows Defender lässt sie in Ruhe.

### `LymowToolkitSetup-vX.Y.Z.exe` — Alternative

Dasselbe Programm, anderes Installer-Format. Sie ist **unsigniert**, deshalb zeigt Windows Defender unter
Umständen eine Virenwarnung (oft `Trojan:Script/Wacatac.H!ml`). **Das ist ein Fehlalarm.** Es ist eine
bekannte Eigenheit der Machine-Learning-Erkennung, die unsignierte Installer dieser Art in der gesamten
Branche trifft — sie ist nicht spezifisch für dieses Programm, und nichts darin ist schädlich. Die einzige
echte Abhilfe ist ein kostenpflichtiges Code-Signing-Zertifikat. Die `.msi` vermeidet die Warnung komplett,
und genau deshalb ist sie der Standard. Wenn du keinen Grund hast, die `.exe` zu bevorzugen, nimm die `.msi`.

## 2. Installieren

Doppelklicke die `.msi` und folge den Anweisungen. Sie braucht Administratorrechte, weil sie einen
Windows-Dienst installiert.

Das passiert dabei tatsächlich:

| Was | Wo |
|---|---|
| Programmdateien | `C:\Program Files\Lymow Toolkit` |
| Deine Daten (Anmeldung, Karten, Sicherungen, Einstellungen) | `C:\ProgramData\Lymow` |
| Dienstprotokoll | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-Dienst | **`LymowToolkit`** — startet automatisch beim Hochfahren |
| Firewall | Eingehende Regeln für **TCP 8787** (das Dashboard) und **UDP + TCP 8788** (das WLAN-Kamerabild für Browser auf anderen PCs in deinem Netzwerk), damit Handys und andere PCs in deinem WLAN es erreichen |
| Verknüpfungen | Desktop + Startmenü: **Lymow Toolkit** (öffnet das Dashboard), **Lymow Tray** |

Es bringt sein eigenes Python, `go2rtc` (die Live-Kamera) und `cloudflared` mit — du musst nichts weiter installieren.

## 3. Öffnen

Doppelklicke die Verknüpfung **Lymow Toolkit** oder öffne im Browser:

```
http://localhost:8787
```

Dann folge **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

Von deinem **Handy oder einem anderen PC** im selben WLAN verwendest du stattdessen die LAN-Adresse des
Computers — führe `ipconfig` in PowerShell aus und nimm die **IPv4-Adresse**, z. B. `http://192.168.1.50:8787`.
Siehe **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)**.

## Das Tray-Symbol

**Lymow Tray** ist ein kleiner Manager im Infobereich der Taskleiste — er startet mit Windows und lässt dich
den Dienst starten, stoppen und neu starten sowie das Dashboard öffnen, ohne die Dienste-Konsole anzufassen.
Er ist nur eine Bedienoberfläche: **das Toolkit läuft weiter, egal ob das Tray offen ist oder nicht**, denn
die eigentliche Arbeit erledigt der Dienst `LymowToolkit`.

## Am Laufen halten

Geplante Mähvorgänge, die Schutzfunktionen und die Aufzeichnung der Historie laufen alle auf diesem Computer.
Der Dienst kümmert sich automatisch darum — er startet beim Hochfahren und läuft weiter, **ohne offenes
Fenster und ohne offenen Browser-Tab**. Fahr den Computer nur nicht gerade dann herunter, wenn ein Mähvorgang
geplant ist, und versetze ihn nicht in den Ruhezustand. (Ein schlafender Rechner löst keinen Zeitplan aus.)

## Den Dienst von Hand verwalten

Falls es je nötig ist, in einer PowerShell **mit Administratorrechten**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Die Protokolle liegen in `C:\ProgramData\Lymow\logs\service.log`.

## Aktualisieren

Lade die neuere `.msi` herunter und führe sie aus — einfach drüberinstallieren, jede Version über jede
andere. Deine Anmeldung, Karten und Einstellungen in `C:\ProgramData\Lymow` bleiben erhalten. Siehe
**[Aktualisieren](Updating-de)**.

> **Kommst du von einem alten `.exe`-Build?** Deinstalliere zuerst die alte `.exe`-Installation über
> „Apps und Features“ und installiere dann die `.msi`.

## Deinstallieren

Einstellungen → Apps → **Lymow Toolkit** → Deinstallieren. Siehe **[Deinstallieren](Uninstalling-de)** —
dort steht auch, wie du deine gespeicherten Daten löschst, die der Deinstaller absichtlich nicht anrührt.

## Probleme?

- **Seite lädt nicht / „Diese Seite ist nicht erreichbar“** → der Dienst läuft womöglich nicht. Prüfe
  `Get-Service LymowToolkit` und sieh in **[Fehlerbehebung](Troubleshooting-de)** nach.
- **Funktioniert auf diesem PC, aber nicht vom Handy** → Firewall oder falsche IP-Adresse.
  **[Fehlerbehebung](Troubleshooting-de)** geht beides durch.
- **Defender hat die `.exe` gemeldet** → siehe den Hinweis in Schritt 1; nimm die `.msi`.
