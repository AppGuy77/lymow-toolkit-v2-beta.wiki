🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# Mappe di calore RTK e del collegamento

Due sovrapposizioni di calore indipendenti sulla mappa, ognuna con le proprie impostazioni ⚙️. Mostra una, entrambe o
nessuna. Sono 🧰 solo del Toolkit, si costruiscono da **ogni taglio che fai** e **non aggiungono
alcun traffico cloud** — i dati stanno già arrivando.

Rispondono a due domande diverse, e sapere quale è quale risparmia un sacco di tentativi.

## Prima di tutto, le due cose che possono andare storte

Il tuo robot si posiziona con il **GPS RTK**: riceve i segnali dei satelliti *e* un flusso di correzioni
dalla tua **stazione base RTK**, inviato tramite un **collegamento radio LoRa**. Devono funzionare entrambi.

| Sovrapposizione | A quale domanda risponde | Causa tipica di una zona problematica |
|---|---|---|
| 🛰 **Mappa di calore precisione** | *Qui il robot vede abbastanza bene il cielo?* | Alberi, edifici, recinzioni, segnale che rimbalza sui muri |
| 📡 **Mappa di calore collegamento** | *Qui il robot sente ancora la stazione base?* | Distanza, terreno, un muro o un pendio tra base e robot |

**Un robot che esce dai confini di solito ha un problema di collegamento, non di precisione.** Quando
il collegamento radio cade, le correzioni smettono di arrivare e la posizione va alla deriva.

## 🛰 Mappa di calore precisione

Una griglia colorata che mostra quanto è buona la **posizione satellitare (RTK)** in tutta la tua proprietà —
precisa / degradata / scarsa.

Usala per:

- **Posizionare la tua base RTK.** Spostala, taglia, confronta. È il modo più rapido per trovare un punto
  davvero migliore invece di andare a tentativi.
- **Trovare gli angoli problematici** — quell'aiuola sotto gli alberi dove il robot diventa sempre nervoso.
- **Decidere dove allentare o stringere i limiti** (sotto).

## 📡 Mappa di calore collegamento

Quanto è in salute il **collegamento radio base ↔ robot** in ogni punto. È quella che trova
le **zone senza comunicazione** e i veri **limiti di portata e di terreno** della tua installazione.

Se un angolo lontano qui è sempre rosso, nessuna regolazione del GPS aiuta — lì il robot non riesce a sentire
la sua base. Sposta la base più in alto o più al centro, oppure accetta che quell'angolo richiede un approccio
diverso.

## Come leggerle

- Entrambe danno **più peso alle passate recenti**, così una zona morta **persistente** risalta chiaramente
  mentre un intoppo isolato sbiadisce. È voluto — evita che un brutto pomeriggio
  macchi la mappa per sempre.
- **Passa il mouse ovunque** per leggere i numeri esatti di quel punto.
- **Scegli i tuoi colori** per ogni fascia da una tavolozza — senza digitare codici esadecimali.
- Dipingono solo **dove il robot è passato davvero**. Le aree vuote significano nessun dato ancora, non
  dati buoni.

## 📡 Registro cadute automatico 🧰

Se il tuo robot **perde a caso il collegamento RTK e va offline** — e poi torna minuti dopo,
a volte dopo essere uscito dai confini — questo lo cattura per te.

Il Toolkit registra **ogni caduta e ogni ripristino da solo**, con:

- un **orario**
- il **luogo** in cui è successo
- i **valori del collegamento** in quel momento

Così una caduta rara e casuale viene catturata **senza che tu stia seduto a fissare una schermata di diagnostica
aspettandola**. Lo leggi nelle **⚙️ della Mappa di calore collegamento**.

È la singola cosa più utile da allegare quando segnali un problema del tipo «il mio robot continua ad andare
offline».

## 🛰 Limiti di precisione RTK per zona 🧰

Puoi impostare **quanto deve essere precisa la posizione GPS prima che il Toolkit metta in pausa il robot** — e impostarlo
**separatamente per ogni zona o corridoio**.

Perché è importante: una sola soglia globale impone una scelta impossibile se la tua proprietà è mista.
Abbastanza severa per la striscia lungo la strada significa che il robot si ferma di continuo nel campo aperto;
abbastanza permissiva per il campo significa nessuna vera protezione dove conta.

Quindi:

- **Più permissiva** nelle aree aperte dove un momento di deriva è innocuo.
- **Più severa** vicino a una strada, un dislivello, uno stagno o un'aiuola.
- Dove le zone si **sovrappongono**, vale il limite **più severo**.
- C'è un **raggio attorno alla base in cui il controllo viene saltato**, perché la posizione è di norma
  scarsa proprio alla base — senza quella zona di tolleranza, la protezione impedirebbe al robot di
  partire.

**Come impostarne uno:** seleziona **prima** le zone o i corridoi sulla mappa, poi apri le ⚙️, imposta il
valore e premi **Salva limite sui selezionati**. Le voci salvate mostrano un badge 📍 quando ci passi sopra
sulla mappa. **Rimuovi override sulle selezionate** le riporta al limite globale. Senza nulla selezionato,
il valore che imposti *è* il limite globale.

### Impostare i numeri

Il limite e il raggio della base usano **pulsanti ▼ ▲ con una casella in cui puoi digitare**, non un cursore. Tieni premuto
un pulsante per muoverti in fretta; il passo diventa più fine man mano che il numero si riduce, quindi 0,05 m è facile da
centrare quanto 87 m — cosa che un cursore su tutto l'intervallo non potrebbe mai fare, soprattutto con un pollice.

**Entrambi arrivano fino a 100 m.** Sembra assurdo per un prato, e per un prato lo è. Esiste per le basi
dentro un garage, un fienile o nascoste dietro casa, dove il robot può riportare *decine di metri* di
incertezza finché non esce all'aperto. Impostare un limite così alto equivale a dire
«non proteggere qui» — che è esattamente giusto in un punto in cui il robot naviga comunque con la telecamera.

> **Se hai impostato un limite permissivo da qualche parte e va comunque in pausa**, assicurati di avere la v1.39 o
> successiva. Prima, una lettura molto scarsa faceva considerare al Toolkit gran parte della tua proprietà in una volta
> e poi applicare il limite più severo trovato ovunque — così il limite permissivo che avevi impostato per quel preciso
> punto non poteva mai avere effetto. Vince il limite del posto in cui il robot si trova adesso.

## 📡 Pausa per collegamento (LoRa) per zona 🧰

La stessa idea, applicata al **collegamento radio** — e per la maggior parte delle persone questa è la più utile.

I punti morti LoRa seguono il **terreno**, non il tuo prato. Dietro un capanno, giù per un pendio, oltre un muro
di pietra: lì il collegamento cade ogni singola volta, e in molti di quei posti il robot continua a
tenere perfettamente la traccia con la telecamera. Fermare il taglio lì non è sicurezza, è solo
un'interruzione. Ma due zone più in là, accanto a una strada, un collegamento caduto è davvero un motivo per fermarsi.

Quindi ogni zona e corridoio può essere impostato su uno di tre comportamenti:

| Comportamento | Cosa succede lì |
|---|---|
| **Pausa normale** (predefinito) | Usa la tua impostazione globale della protezione collegamento |
| **Solo con perdita totale** | Una vera caduta mette comunque in pausa; un collegamento solo *debole* viene ignorato **qui** |
| **Non mettere mai in pausa qui** | La protezione collegamento è del tutto disattivata per quel punto |

- Seleziona zone/corridoi sulla mappa, apri le 📡 **⚙️ della Mappa di calore collegamento**, scegli il comportamento, premi
  **Salva comportamento sui selezionati**. I punti salvati mostrano un badge 📡 al passaggio del mouse.
- Dove il robot potrebbe trovarsi in più di uno alla volta, vale la scelta **più severa** — un'esenzione
  non prevale mai su un vicino più severo.
- Un'impostazione per zona può solo essere *più permissiva* della tua globale, mai più severa.
- **Salta vicino alla base** funziona anche qui, per lo stesso motivo della protezione precisione: una base in un
  edificio è un punto morto permanente, e mettere in pausa lì abbandona il robot nell'unico posto da cui deve
  poter uscire.

> **Inizia in piccolo.** Esenta il punto morto specifico che hai confermato sulla Mappa di calore collegamento — non
> mezza proprietà. La protezione esiste perché un robot che perde le correzioni può uscire dai
> confini, e ogni esenzione è un posto in cui questo può succedere.

Le protezioni che agiscono su tutto questo — mettere in pausa e riprendere il taglio — sono nella pagina
**[Protezioni di sicurezza e ripristino automatico](Safety-Guards-and-Auto-Recovery-it)**.

## Un flusso di lavoro pratico

1. **Taglia normalmente per una o due settimane.** Lascia che entrambe le mappe di calore si riempiano.
2. **Guarda prima la Mappa di calore collegamento.** Qualsiasi area sempre cattiva è un problema di posizione della base o di
   terreno — risolvi quello prima di regolare qualsiasi altra cosa.
3. **Poi guarda la Mappa di calore precisione.** Le zone scarse persistenti sotto gli alberi o accanto alla casa sono
   fisica; pianifica tenendone conto.
4. **Imposta i limiti di precisione per zona** — severi dove un errore costa caro, permissivi dove no.
5. **Esenta i punti morti LoRa confermati** — quelli che la Mappa di calore collegamento mostra rossi ogni volta, dove
   sai che il robot va avanti senza problemi. Usa prima *Solo con perdita totale*; ricorri a *Non mettere mai in pausa qui*
   solo dove nemmeno una perdita totale crea problemi.
6. **Attiva le protezioni** nella finestra ⚙️ di ogni mappa di calore, così il robot va davvero in pausa invece di
   tagliare alla cieca. Ogni protezione funziona da sola — nulla nelle Impostazioni deve essere attivo, e la finestra
   mostra dal vivo cosa la protezione vede e farebbe.
7. **Controlla il registro cadute** dopo ogni episodio del tipo «è andato di nuovo offline».

## Correlati

- Numeri dal vivo e il registratore RTK: **[Dati avanzati](Advanced-Data-Tab-it)**
- Cosa mette in pausa e riprende il taglio: **[Protezioni di sicurezza](Safety-Guards-and-Auto-Recovery-it)**


## 🛰 Aree Float e Nessuna posizione *(v1.46)*

Due colori in più accanto ai tre della precisione, attivati insieme con **Mostra aree Float / Nessuna posizione**.
Rispondono a una domanda diversa dai colori della precisione: non *quanto era precisa la posizione*, ma
*c'era una posizione utilizzabile o no*.

- **Posizione Float** — lì il robot è riuscito ad avere solo una posizione parziale, circa 40 cm invece di centimetri.
  Di solito alberi, un muro o un tetto che gli riducono la vista del cielo.
- **Nessun fix** — nessuna soluzione RTK: o nulla dai satelliti, o solo GPS normale,
  preciso al metro — altrettanto inutile per tagliare fino a un confine.

**I punti senza posizione non venivano mai registrati prima della v1.46.** Non hanno una lettura di precisione da memorizzare, quindi la
mappa semplicemente li scartava — il che significava che l'unica cosa che valeva più la pena vedere era l'unica che mancava. Ora
vengono registrati, e **non** influenzano i valori di precisione media e peggiore mostrati nelle
impostazioni della mappa di calore, perché non hanno mai misurato la precisione.

I due colori dipingono **sopra** i colori della precisione, così una zona senza posizione non resta mai nascosta sotto
uno di essi. Funzionano anche da soli: spegni la mappa di calore precisione e lascia attivi questi, e vengono mostrate solo le aree Float
e Nessuna posizione.
