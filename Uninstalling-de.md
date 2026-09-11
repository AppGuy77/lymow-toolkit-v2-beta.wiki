🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Deinstallieren

Auf jeder Plattform ist das **Entfernen des Programms** vom **Löschen deiner Daten** (Anmeldung, Kartensicherungen,
Einstellungen, Verlauf) getrennt. Das Entfernen des Programms lässt deine Daten absichtlich in Ruhe, damit eine
Neuinstallation dort weitermacht, wo du aufgehört hast. Das Löschen der Daten ist ein bewusster, separater Schritt —
und er ist **unumkehrbar**.

> **Das Deinstallieren des Toolkits berührt deinen Mäher nicht.** Deine Karten, Zonen und die eigenen
> Einstellungen des Mähers liegen auf dem Mäher und in deinem Lymow-Konto. Zeitpläne, die du *im Toolkit* angelegt hast,
> laufen nicht mehr, weil sie von deinem Computer aus ausgeführt werden — aber jeder Zeitplan, den du in der offiziellen
> Lymow-App erstellt hast, bleibt unberührt.

## Windows

1. Einstellungen → **Apps** → **Lymow Toolkit** → **Deinstallieren**.

Das stoppt und entfernt den Dienst `LymowToolkit`, die Programmdateien, die Verknüpfungen und die
Firewall-Regel.

2. Um auch deine Daten zu löschen — **unumkehrbar**:

```
C:\ProgramData\Lymow
```

Lösche diesen Ordner. Der Deinstaller lässt ihn absichtlich stehen.

## macOS

Ab **v1.44.0** installiert macOS einen Hintergrunddienst und eine Desktop-App, deshalb braucht das Deinstallieren
`sudo` — und es muss aus dem **echten Installationsordner** heraus ausgeführt werden, das ist `/usr/local/lymow-toolkit`,
falls der Installer sich bei der Installation dorthin verschoben hat.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Lösche danach den Installationsordner selbst.

Wenn du `uninstall.sh` überspringst, bleibt der Hintergrunddienst bestehen: Er ist so eingerichtet, dass er sich selbst
neu startet, und würde bei jedem Systemstart aus einem Ordner starten, den du gelöscht hast.

Bei **älteren Versionen** (vor v1.44.0) gab es keinen Dienst — `bash uninstall.sh` ohne `sudo`
reichte, und du hast einfach den Ordner `lymow-mac` gelöscht.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Entferne danach den Ordner `lymow-ubuntu`, wenn er ganz verschwinden soll.

## Docker

Container stoppen und entfernen, samt der Images, die er gebaut hat:

```bash
docker compose down --rmi all
```

Dein Ordner **`./data`** bleibt davon unberührt. Um auch deine gespeicherte Anmeldung, Karten und
Einstellungen zu löschen — **unumkehrbar**, und `docker compose down` tut das absichtlich *nicht* für dich:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Für einen komplett sauberen Neuanfang räume auch die zwischengespeicherten Build-Layer auf:

```bash
docker builder prune
```

## Home Assistant

Klicke auf der App-Seite des Lymow Toolkits auf **Deinstallieren**. Das entfernt die App und ihre Daten zusammen.

Um auch das Repository nicht mehr zu verfolgen: **Einstellungen → Apps → App installieren → ⋮ → Repositories** →
`https://github.com/AppGuy77/lymow-toolkit-v2-beta` entfernen.

*(Home Assistant 2026.2 hat **Add-ons** in **Apps** umbenannt. Auf einer älteren Version heißt das Menü
**Einstellungen → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Vorher sichern

Falls du irgendwann zurückkommen könntest, lohnt es sich vor allem, deine **Kartensicherungen** aufzuheben. Verwende in
**[Einstellungen](Settings-Tab-de)** → Karten die Funktion **Aktuelle Karte sichern**, um für jede Karte einen Cloud-Wiederherstellungspunkt
anzulegen, bevor du irgendetwas löschst — sie bleiben in deinem Konto und lassen sich später wiederherstellen,
sogar auf einer Neuinstallation. Siehe **[Karten, Zonen und Sicherungen](Maps-Zones-and-Backups-de)**.
