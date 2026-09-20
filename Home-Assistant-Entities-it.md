🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Il tuo robot in Home Assistant

Qui due cose diverse condividono il nome «Home Assistant», e vale la pena sapere quale delle due
vuoi:

| | Cos'è |
|---|---|
| **[L'app (add-on)](Install-Home-Assistant-it)** | L'intera dashboard del Toolkit, in esecuzione sulla tua macchina Home Assistant. |
| **Questa pagina** | Pubblica il tuo robot **dentro** Home Assistant come dispositivo con entità su cui puoi creare automazioni. |

Lavorano insieme, e puoi usare anche una sola delle due. Questa pagina riguarda la seconda.

---

## Cosa ottieni

Un dispositivo con circa **70 entità**: batteria, stato ed errori, posizione RTK, precisione, satelliti
ed età delle correzioni, WiFi o 4G con intensità del segnale, altezza di taglio, velocità delle lame e di avanzamento, area
della sessione, tempo e avanzamento, totali complessivi, elenco delle mappe, firmware e numeri di serie.

**RTK fix** è il verdetto del Toolkit, non l'indicatore grezzo: l'indicatore di posizionamento del robot, alzato dalla lettura recente del ricevitore RTK stesso quando dice Fisso o Float — lo stesso valore che la protezione di precisione giudica (v2.2.2). L'indicatore grezzo resta disponibile come **Position quality**.

Le due più utili sono **Zona attuale** e **Corridoio attuale**. Il robot non riporta nessuna delle due — il
Toolkit le ricava dalla sua posizione confrontata con la tua mappa. Dove le zone si sovrappongono, Zona attuale è la zona che si sta tagliando — la zona che il taglio in corso ha selezionato e non ha ancora completato — non un poligono qualsiasi che per caso contiene il robot. **Nel corridoio di rientro** che si attiva è un
ottimo trigger per la porta del garage, molto meglio che indovinare dal solo stato.

Attivare il **controllo** (disattivo per impostazione predefinita) aggiunge: Base, Base e annulla lavoro, Annulla lavoro, Cancella errore,
Autodiagnosi, un interruttore WiFi/4G, un interruttore Luci, un controllo Altezza di taglio e pulsanti
di guida. **Il ripristino di fabbrica non viene mai esposto.**

> Dalla v1.50.2 non c'è più un'entità telecamera separata né un interruttore Telecamera — la telecamera dal vivo vive nella
> scheda di controllo remoto della dashboard (la scheda Controllo remoto del Toolkit stesso, incorporata qui sotto). Se avevi la vecchia
> entità telecamera, l'aggiornamento la rimuove per te.

---

## Ti serve un broker MQTT

Home Assistant parla con dispositivi come questo tramite MQTT, quindi ti serve un broker. La scelta abituale è
l'app **Mosquitto broker**, installata dallo store di Home Assistant come qualsiasi altra app.
Prendi nota del nome utente e della password che le assegni.

---

## Configurazione

**Impostazioni → Home Assistant** nel Toolkit.

1. Attiva **Pubblica su Home Assistant**.
2. Inserisci indirizzo, porta, nome utente e password del tuo broker.
3. Facoltativamente spunta **Consenti a Home Assistant di controllare il robot**. Lascialo disattivo se vuoi solo
   le letture — con questa opzione disattiva, i pulsanti e gli interruttori non vengono pubblicati affatto.
4. Premi **Salva**.

Questo da solo ti dà il dispositivo e le sue entità: Home Assistant le scopre da sé, e
non c'è nessuno YAML da scrivere.

### Lascia che il Toolkit faccia il resto

In cima allo stesso pannello c'è **Configura Home Assistant**. Incolla un token di accesso, premi il pulsante,
e farà quanto segue:

- **installa e avvia il broker Mosquitto** e crea il suo accesso — il passaggio «Ti serve
  un broker MQTT» qui sopra non ti serve affatto
- aggiunge l'**integrazione MQTT** a Home Assistant
- colloca il robot in un'area **Lawn**
- costruisce una **dashboard** per il robot

**Controlla prima cosa hai già** e lo elenca, poi fa solo ciò che manca — quindi premerlo
di nuovo su un'installazione funzionante richiede pochi secondi. Ogni passaggio mostra il **tempo rimanente**, e il lavoro
gira sul Toolkit stesso: puoi lasciare la pagina, cambiare scheda o ricaricare e continua. Su un
Raspberry Pi la prima esecuzione richiede qualche minuto, quasi tutto per installare il broker.

**Ottenere un token:** in Home Assistant, clicca sul tuo nome utente in fondo alla barra laterale, apri
la scheda **Sicurezza**, scorri fino a **Token di accesso a lunga durata** e clicca **Crea token**. Copialo
e incollalo nel Toolkit. Viene salvato solo sulla tua macchina.

**L'indirizzo** può essere lasciato vuoto — usa `homeassistant.local` sulla porta `8123`. Scrivi invece un indirizzo IP se
quel nome non viene risolto sulla tua rete. Non devi capire se usa HTTPS —
il Toolkit prova entrambi e tiene quello che risponde.

Premi di nuovo il pulsante ogni volta che vuoi. **Aggiorna** ciò che c'è già invece di fare
copie, quindi è sicuro rieseguirlo dopo un aggiornamento — e se hai più robot, ognuno riceve
la propria dashboard, con il nome del robot.

---

## La dashboard che costruisce

Sensori, controlli e — in cima — la **scheda Controllo remoto del Toolkit stesso**: la telecamera dal vivo con
il joystick sopra, la telemetria che conta mentre guidi, le luci e gli stessi controlli di
altezza di taglio e lame che hai nel Toolkit. Base e Annulla funzionano mentre guidi,
e **Stop** esce dal controllo remoto invece di lasciarci il robot dentro.

> ### ⚠️ Lame e telecamera
> Come nel Toolkit, la guida a distanza è sbloccata solo mentre arriva l'immagine della telecamera dal vivo,
> e le lame si fermano da sole se questa si interrompe. Vedi
> **[Sicurezza e responsabilità](Safety-and-Disclaimer-it)**.

### Se raggiungi Home Assistant tramite HTTPS

Un browser non mostra una pagina `http` dentro una `https` — non c'è modo di aggirarlo, e nessuna
impostazione lo cambia. Quindi quando il tuo Home Assistant è pubblicato tramite `https` (un nome DDNS, un
reverse proxy, Nabu Casa), la scheda di controllo remoto usa il tuo **collegamento da fuori casa**, che è
`https`. Il Toolkit lo capisce da solo chiedendo a Home Assistant come viene raggiunto.

Se **Accesso da fuori** è disattivato non c'è nessun indirizzo `https` da usare, quindi la scheda viene omessa
e il rapporto di configurazione ti dice perché. Tutto il resto — sensori, pulsanti, altezza di taglio —
continua a funzionare. Riattiva Accesso da fuori e la scheda torna da sola.

---

## Notifiche al telefono

Con **Pubblica su Home Assistant** attivo, il Toolkit invia ogni movimento del robot come notifica push all’app Home Assistant sul tuo telefono: taglio avviato, zona selezionata per il taglio raggiunta e taglio iniziato (le zone solo attraversate lungo il percorso non vengono annunciate), zona completata, traguardi di avanzamento, taglio completato con i totali, ritorno alla base, di nuovo sulla base, carica completa, in pausa, errori con il nome del guasto, bloccato, sollevato, offline — più ciò che il Toolkit stesso ha fatto (un avvio programmato, una ripresa automatica, una pausa RTK o della guardia del collegamento, un ritorno alla base per batteria scarica, un arresto di sicurezza). Ogni messaggio nomina il robot, quindi con una flotta leggi «Johnny 5: di nuovo sulla base, in carica (62%)».

Passano da Home Assistant stesso, verso ogni telefono con l’app Home Assistant Companion (nel componente aggiuntivo
non serve alcun token di accesso). **Impostazioni → Home Assistant → Notifiche al telefono** ti permette di scegliere i
telefoni, attivare o disattivare i quattro gruppi di eventi, impostare i traguardi di avanzamento e il livello di carica
completa, e di premere **Invia una notifica di prova** per vedere esattamente cosa ha risposto Home Assistant.

**Ogni notifica ha il proprio interruttore** (v2.2.0). **Scegli le notifiche…** apre l’elenco completo dei 66 messaggi
che il Toolkit può inviare — una riga per ogni messaggio, non solo i quattro gruppi — ciascuna con un interruttore, il
testo esatto che il telefono mostrerà e un pulsante **Prova** che invia subito quel singolo messaggio ai tuoi telefoni.
Attiva tutte / Disattiva tutte per gruppo, i valori predefiniti e una casella di ricerca; il conteggio accanto al
pulsante mostra quante sono attive. È un solo elenco per tutto l’account, salvato nel Toolkit, quindi ogni browser vede
la stessa cosa. Un messaggio viene inviato solo quando «Notifiche push» è attivo, il suo gruppo è attivo e il suo
interruttore è attivo; l’entità evento continua ad attivarsi per ogni evento. I messaggi, i loro pulsanti di azione e i
testi di esempio arrivano nella lingua scelta in Impostazioni. I pulsanti **Pausa, Riprendi, Base, Annulla lavoro e
Cancella errore** sono sulla notifica e usano la stessa via di comando dei pulsanti del pannello, quindi richiedono
**Consenti a Home Assistant di controllare il robot**. Ogni evento attiva anche un’**entità evento** di Home Assistant
per robot, per le tue automazioni e gli annunci sugli altoparlanti.

Anche i messaggi del robot stesso vengono inviati — pioggia rilevata, ricarica anomala, blocco geofence, nuovo firmware, il suo avvio programmato, sulla base a causa di un errore — ciascuno con una riga propria nell’elenco, nel gruppo a cui appartiene.

Le notifiche non dipendono dal registro eventi: vengono inviate anche con «Registra eventi» disattivato.

---

## Ricominciare da capo — Cancella dati

Accanto a Configura c'è **Cancella dati**. Rimuove tutto ciò che il Toolkit ha messo in Home Assistant — l'integrazione
MQTT, la dashboard di questo robot (e la sua vecchia entità telecamera, se ce l'hai ancora), l'area Lawn, l'accesso che ha creato e
l'add-on Mosquitto — poi cancella le impostazioni del broker, l'indirizzo e il token salvati sulla tua macchina. Chiede
prima ed elenca esattamente cosa rimuoverà.

Il tuo robot, le sue mappe e la sua cronologia non vengono mai toccati, e nient'altro in Home Assistant viene
toccato. Collega il robot prima di usarlo se vuoi che venga rimossa anche la dashboard — quelle
prendono il nome da un robot specifico, quindi può trovarle solo quando uno è collegato.

## Problemi?

**«Home Assistant already has an MQTT integration…»** — Home Assistant permette una sola integrazione
MQTT, e nessuna delle entità del tuo robot è arrivata tramite quella che ha, quindi punta a un
broker diverso. Rimuovila in **Impostazioni → Dispositivi e servizi → MQTT** e premi di nuovo Configura.
Se hai appena attivato la pubblicazione, aspetta qualche secondo e riprova prima.

**Non compare nulla in Home Assistant** — controlla che **Pubblica su Home Assistant** sia attivo e che il pannello
dica connesso. Indirizzo del broker, nome utente e password sono i soliti colpevoli.

**Mancano i pulsanti e gli interruttori** — **Consenti a Home Assistant di controllare il robot** è disattivo.
Con questa opzione disattiva non vengono pubblicati affatto, quindi non c'è nulla da trovare in Home Assistant.

**«Home Assistant rejected the token»** — i token possono essere revocati e non sopravvivono ad alcuni ripristini.
Creane uno nuovo e incollalo di nuovo.

**«Not connected. Check the address, port, username and password.»** — di solito l'accesso del broker è stato
cancellato in Home Assistant. Premi di nuovo **Configura Home Assistant**: si accorge che l'accesso non funziona
più, ne crea uno nuovo e si riconnette. Un broker tuo non viene mai toccato.

Altro in **[Risoluzione dei problemi](Troubleshooting-it)**.
