🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Uninstalling-pt)

# Disinstallazione

Ogni piattaforma separa la **rimozione del programma** dalla **cancellazione dei tuoi dati** (accesso, backup
delle mappe, impostazioni, storico). Rimuovere il programma lascia apposta i tuoi dati al loro posto, così una
reinstallazione riparte da dove eri rimasto. Cancellare i dati è un passaggio deliberato e separato — ed
è **irreversibile**.

> **Disinstallare il Toolkit non tocca il tuo robot.** Le tue mappe, le zone e le impostazioni del
> robot stesso vivono sul robot e nel tuo account Lymow. Le programmazioni che hai creato *nel Toolkit*
> smettono di scattare, perché girano dal tuo computer — ma qualsiasi programmazione fatta nell'app
> ufficiale Lymow non viene toccata.

## Windows

1. Impostazioni → **App** → **Lymow Toolkit** → **Disinstalla**.

Questo ferma e rimuove il servizio `LymowToolkit`, i file del programma, i collegamenti e la
regola del firewall.

2. Per cancellare anche i tuoi dati — **irreversibile**:

```
C:\ProgramData\Lymow
```

Elimina quella cartella. Il programma di disinstallazione la conserva di proposito.

## macOS

Dalla **v1.44.0** macOS installa un servizio in background e un'app sulla Scrivania, quindi la disinstallazione richiede
`sudo` — e va eseguita dalla **vera cartella di installazione**, cioè `/usr/local/lymow-toolkit` se
l'installer si è spostato lì durante l'installazione.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Poi elimina la cartella di installazione stessa.

Saltare `uninstall.sh` lascia il servizio in background al suo posto: è impostato per riavviarsi da solo, quindi
continuerebbe a partire a ogni avvio da una cartella che hai eliminato.

Sulle **versioni più vecchie** (prima della v1.44.0) non c'era alcun servizio — bastava `bash uninstall.sh` senza `sudo`,
e poi eliminavi semplicemente la cartella `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Poi rimuovi la cartella `lymow-ubuntu` se vuoi che sparisca del tutto.

## Docker

Ferma e rimuovi il container più le immagini che ha costruito:

```bash
docker compose down --rmi all
```

La tua cartella **`./data`** non viene toccata da questo. Per cancellare anche l'accesso salvato, le mappe e le
impostazioni — **irreversibile**, e `docker compose down` di proposito *non* lo fa per te:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Per ripartire completamente da zero, svuota anche i layer di build in cache:

```bash
docker builder prune
```

## Home Assistant

Nella pagina dell'app Lymow Toolkit, clicca **Disinstalla**. Questo rimuove l'app e i suoi dati insieme.

Per smettere anche di seguire il repository: **Impostazioni → App → Installa app → ⋮ → Repository** →
rimuovi `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 ha rinominato i **Componenti aggiuntivi** in **App**. Su una versione più vecchia quel menu è
**Impostazioni → Componenti aggiuntivi → Add-on Store → ⋮ → Repository**.)*

## Prima fai un backup

Se c'è anche solo una possibilità che tu torni, la cosa che vale la pena salvare sono i tuoi **backup delle mappe**. In
**[Impostazioni](Settings-Tab-it)** → Mappe, usa **Fai il backup della mappa attuale** per salvare un punto di ripristino nel cloud
per ogni mappa prima di eliminare qualsiasi cosa — restano sul tuo account e possono essere ripristinati più tardi,
anche su una nuova installazione. Vedi **[Mappe, zone e backup](Maps-Zones-and-Backups-it)**.
