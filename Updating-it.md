🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Updating-pt)

# Aggiornamento

Dalla **v1.44.0** il Toolkit ti avvisa quando esce una nuova versione e, su Windows, macOS e Linux, può installarla per te. Docker e Home Assistant mostrano l'avviso e si aggiornano come hanno sempre fatto.

**I tuoi dati vengono sempre conservati.** Accesso, backup della mappa, impostazioni, storico, mappe di calore e la colorazione delle aree tagliate sopravvivono a ogni aggiornamento su ogni piattaforma. Non devi mai accedere di nuovo né ricostruire le programmazioni.

Vedi **[Cronologia delle versioni](Release-History)** per cosa è cambiato in ogni versione.

## Canale beta

Una build beta si aggiorna solo verso beta più recenti da questo repository; il Toolkit stabile non offre mai una beta. Per lasciare la
beta, installate il Toolkit stabile da https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — i vostri
dati vengono conservati. Home Assistant: la beta è un componente aggiuntivo separato (vedere [Beta](Beta-it)).

## L'avviso di aggiornamento

Un **⚠️** lampeggiante compare accanto al **📖** nell'intestazione quando è disponibile una nuova versione. Fai clic per vedere cosa è cambiato, poi **Aggiorna ora** (Windows, macOS, Linux).

Lo vedrai fermarsi, installare e tornare — la pagina si ricarica da sola quando ha finito. Ci vuole circa un minuto.

**Non si aggiorna mai mentre il robot sta lavorando.** Se il robot sta tagliando, è in pausa, sta rientrando o tornando alla base, l'aggiornamento aspetta finché non è alla base o inattivo. Un aggiornamento automatico che sarebbe partito durante un taglio viene rimandato, non saltato.

## Impostazioni → Aggiornamenti

| Impostazione | Cosa fa |
|---|---|
| **Controlla aggiornamenti** | Controlla subito, invece di aspettare il prossimo controllo programmato |
| **Ogni quanto** | Ore, giorni, ogni settimana, ogni mese — oppure mai |
| **Installa gli aggiornamenti automaticamente** | Disattivato per impostazione predefinita. Installa a un orario scelto da te |
| **Installa alle** | L'ora del giorno per le installazioni automatiche — scegline una in cui il robot è normalmente alla base |
| **Versione precedente** | Torna a una versione precedente |

**«Installa alle» usa il [fuso orario del Toolkit](Settings-Tab-it), non l'orologio della macchina su cui gira.** Prima della v1.45.0 usava l'orologio dell'host, quindi «3:00» su un NAS o un server impostato su UTC significava tutt'altro. Imposta prima il fuso orario.

Vengono proposte solo le versioni ufficiali. Le build di prova (versioni `-inc`) non vengono mai annunciate.

## Tornare alla versione precedente

**Impostazioni → Aggiornamenti → Versione precedente** installa una versione precedente.

**Si può tornare solo alla v1.44.0 o successive.** Le versioni precedenti non contengono il sistema di aggiornamento, quindi tornare a una di quelle ti lascerebbe senza modo di aggiornare di nuovo, se non scaricando a mano. Il selettore non le propone.

L'elenco è vuoto finché non hai una versione a cui tornare — è normale su un'installazione nuova, e la pagina lo dice invece di nascondere l'opzione.

Tornare indietro è più rischioso che andare avanti: una versione più nuova sa leggere impostazioni più vecchie, ma una versione più vecchia non ha mai visto nulla di più nuovo. Torna indietro solo se una nuova versione ti ha davvero causato un problema.

## Windows

Usa **Aggiorna ora**, oppure scarica il nuovo **`.msi`** ed eseguilo. Si installa direttamente sopra — qualsiasi versione sopra qualsiasi altra — e fa pulizia da solo. Il servizio si riavvia da sé e l'icona nell'area di notifica ricompare.

Vieni da una vecchia installazione **`.exe`**? Disinstallala prima in Impostazioni → App, poi installa il file `.msi`.

**Spazio su disco.** Fino alla v1.46.1 ogni macchina che si era aggiornata almeno una volta conservava l'ultimo installer usato — circa **143 MB**, con il log di installazione — e niente lo rimuoveva mai. Dalla v1.46.2 entrambi vengono eliminati una volta completato l'aggiornamento, e ciò che è già rimasto sulla tua macchina viene ripulito al prossimo avvio. Un aggiornamento fallito conserva installer e log per una settimana, così il problema può ancora essere diagnosticato. Anche la dimensione mostrata in **Installazione applicazioni** ora è corretta; prima risultava ben superiore a quanto effettivamente installato.

## macOS

Usa **Aggiorna ora**. Per aggiornare a mano, invece, scarica la nuova versione di `lymow-mac` ed esegui:

```bash
sudo bash install.sh
```

`sudo` è necessario dalla v1.44.0 — vedi **[Installazione su macOS](Install-macOS-it)** per il motivo.

## Linux / Ubuntu / Raspberry Pi

Usa **Aggiorna ora**, oppure scarica la nuova versione di `lymow-ubuntu`, decomprimila ed esegui di nuovo:

```bash
sudo bash install.sh
```

È idempotente — riutilizza il tuo accesso e i tuoi backup, aggiorna l'app e riavvia il servizio.

## Docker

Il Toolkit mostra l'avviso, ma un container non può sostituirsi da solo — servirebbe l'accesso al socket di Docker, che sull'host equivale a root. Aggiornalo nel modo consueto:

```bash
docker compose pull
docker compose up -d
```

### Aggiornare da una versione più vecchia della v1.44.0 — da fare una volta sola

Le installazioni più vecchie **compilano l'immagine sulla tua macchina** invece di scaricarne una precompilata, quindi per loro `docker compose pull` non fa nulla e ogni aggiornamento ricompila da zero.

Sostituisci il tuo `docker-compose.yml` con quello contenuto nel nuovo download `lymow-docker`, oppure cambia tu la riga di build:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Poi `docker compose pull && docker compose up -d`. Da lì in poi gli aggiornamenti sono un semplice download. La tua cartella `./data` — accesso, impostazioni, backup della mappa — non viene toccata.

**Per aggiornare automaticamente**, esegui [Watchtower](https://containrrr.dev/watchtower/) insieme al container:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

La tua cartella `./data` non viene toccata da nulla di tutto questo.

## Home Assistant

Home Assistant mostra un pulsante **Aggiorna** nella pagina dell'add-on quando esce una nuova versione. Fai clic — tutto qui.

**Per aggiornare automaticamente**, attiva **Aggiornamento automatico** nella stessa pagina dell'add-on. **Watchdog**, lì accanto, riavvia l'add-on se mai dovesse fermarsi — vale la pena tenerlo attivo per un robot sotto monitoraggio.

Gli aggiornamenti degli add-on spettano al Supervisor, che sa già come farli in sicurezza, quindi il Toolkit non prova a farlo da solo.

## Come faccio a sapere quale versione ho?

È indicata nell'intestazione della dashboard. Se mai leggi **0.0.0**, qualcosa è andato storto nell'installazione — segnalalo in un [bug report](Reporting-Bugs-and-Security-it).

## Devo aggiornare?

In genere sì — la maggior parte delle versioni corregge problemi incontrati dagli utenti sul campo, e il [changelog](Release-History) è scritto in linguaggio semplice, così puoi vedere se una correzione ti riguarda. Solo l'ultima versione è supportata per segnalazioni di bug e correzioni di sicurezza.
