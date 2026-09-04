🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Questa wiki e i suoi download sono per la BETA v2 del Lymow Toolkit.** Il Toolkit stabile (v1.54.x) ha le sue
pagine: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## A chi è rivolta la beta

v2 è la **Fleet Mode** (modalità flotta): gestire due o più robot come uno solo. Funziona anche con un solo robot, ma per ora è
consigliata a chi ha **due o più robot** — sono loro a ricevere le nuove funzioni e a poterci dire
se regge. Chi ha un solo robot non perde nulla restando sul Toolkit stabile finché v2 non diventa il Toolkit stabile.

## Cosa significa "beta"

- La linea v2 è completa e testata sulla flotta dell'autore. Ora ha bisogno di flotte vere, reti vere ed errori
  veri.
- Le build beta sono pubblicate su **questo** repository e si aggiornano dall'interno del Toolkit come ogni versione — ma solo
  verso beta più recenti. Il Toolkit stabile non vede mai una beta, e una beta non vede mai il canale stabile.
- Quando abbastanza persone ne saranno soddisfatte, v2 diventerà il Toolkit stabile e questo canale beta chiuderà. L'ultima beta
  vi dirà dove andare.

## Cosa cambia sulla vostra macchina

- La beta **si installa sopra** il Toolkit attuale — stesso programma, stesso servizio in background, stessa cartella dati.
  Accesso, mappe, impostazioni, programmazioni, cronologia e mappe di calore vengono conservati.
- **Tornare indietro:** installate di nuovo il Toolkit stabile da
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. I dati vengono conservati in entrambe le direzioni.
- **Home Assistant:** la beta è un **repository di componenti aggiuntivi separato**
  (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant lo tratta come un secondo componente aggiuntivo con i propri
  dati, quindi dovrete accedere di nuovo al suo interno, e dovreste **arrestare il componente aggiuntivo v1** mentre la beta è in esecuzione — entrambi usano la
  rete host sulla porta 8787. Vedere [Installazione — Home Assistant](Install-Home-Assistant-it).
- **Docker:** l'immagine beta è `ghcr.io/appguy77/lymow-toolkit-v2-beta`. I file compose nel pacchetto beta
  puntano già a essa.
- Per le beta **non esiste una cartella Google Drive**; i download sono solo sulla pagina delle versioni.

## Numeri di versione

Le beta sono `2.0.0-beta`, poi `2.1.0-beta` per le nuove funzioni e `2.0.1-beta` (e così via) per le correzioni — sempre con
il suffisso `-beta`. L'avviso di aggiornamento del Toolkit le ordina correttamente.

## Come segnalare un problema

1. Aprite **Dati avanzati → Registro eventi** e copiate le righe intorno al momento in cui è successo — ogni comando inviato dal Toolkit,
   ogni errore segnalato dal robot e ogni scrittura confermata o rifiutata è lì per nome.
2. Annotate il robot (nome), cosa avete fatto (quale pagina, quale pulsante) e cosa vi aspettavate.
3. Aprite una segnalazione: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — oppure scrivete nel
   [gruppo Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/).

Problemi di sicurezza: vedere [Segnalare bug e sicurezza](Reporting-Bugs-and-Security-it).

## Limiti noti di questa beta

- La griglia delle telecamere sulla mappa esegue un relay per telecamera sul vostro computer; una flotta molto grande su una macchina piccola (un Pi) può
  faticare con molte telecamere WiFi contemporaneamente.
- I robot di un'altra posizione sono mostrati solo quando quella posizione (o "Tutte le posizioni") è selezionata nell'intestazione.
- Una programmazione creata in Fleet Mode è memorizzata per robot; eliminare la copia di un robot rimuove quel robot da essa.
