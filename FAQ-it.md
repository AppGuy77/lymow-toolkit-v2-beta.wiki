🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](FAQ-pt)

# FAQ

## Le basi

**Cos'è?**
Una dashboard gratuita per il Lymow One. La esegui sul tuo computer; accede con il tuo account Lymow e controlla il tuo robot vero — in più aggiunge una programmazione, un calendario con lo storico dei tagli, una mappa della freschezza, mappe di calore RTK e del collegamento radio, e protezioni di sicurezza automatiche.

**È fatto da Lymow?**
No. È un progetto indipendente della community — **non affiliato, approvato o supportato da Lymow**. Non chiedere all'assistenza Lymow.

**Costa qualcosa?**
No. È gratuito e open source (GNU AGPL v3).

**Sostituisce l'app ufficiale?**
No — la integra. La mappatura (disegnare, dividere, unire le zone) si fa ancora nell'app ufficiale. Tutto il resto in genere è più comodo qui.

**Invalida la garanzia?**
Parla con il tuo robot nello stesso modo dell'app ufficiale, usando il tuo account. Ma sei tu responsabile del rispetto delle condizioni di garanzia e delle leggi locali. Vedi **[Sicurezza e responsabilità](Safety-and-Disclaimer-it)**.

---

### Posso usare il Toolkit nella mia lingua?

Sì. Impostazioni → **Lingua** offre 17 lingue, e la schermata di accesso ha lo stesso selettore. La scelta è salvata sul server, quindi ogni dispositivo che apre il Toolkit la segue. Le pagine della wiki che esistono nella tua lingua sono collegate dal pulsante 📚 nella tua lingua; le pagine non ancora tradotte si aprono in inglese. Vedi [Impostazioni](Settings-Tab#-language-).

## Farlo funzionare

**Il mio computer deve restare acceso?**
**Sì, per tutto ciò che è automatico.** Programmazione, protezioni di sicurezza, mappe di calore e registrazione dello storico girano tutti dal tuo computer. La **scheda del browser non deve restare aperta** — ma il programma sì, deve restare in esecuzione.

**Qual è la macchina migliore su cui eseguirlo?**
Qualcosa di sempre acceso e silenzioso: un Raspberry Pi, un NAS o Home Assistant. Un PC desktop va benissimo se non lo metti in sospensione.

**Deve stare sulla stessa rete del robot?**
**No** — tutto passa dal cloud. L'**unica** eccezione è il percorso gratuito della telecamera via Wi-Fi. Installalo altrove e la telecamera userà sempre **4G/dati cellulare**. Vedi **[Scheda Controllo remoto](Remote-Tab-it)**.

**Posso eseguirlo su due computer contemporaneamente?**
Non proprio — il cloud Lymow consente **una sola connessione per account**, quindi due istanze (o un'istanza più l'app ufficiale) si butteranno fuori a vicenda a turno. Scegline una.

**Funziona con più robot?**
Sì. Scegli il robot nell'intestazione. La mappa di ogni robot è tenuta rigorosamente separata, così un comando non può mai finire su quello sbagliato.

**Quali regioni sono supportate?**
US, Europa, Sydney e Hong Kong — scegli quella a cui appartiene il tuo account Lymow.

---

## Sicurezza e controllo

**Può tagliare mentre non ci sono?**
Sì — la programmazione serve a questo. Ma leggi **[Sicurezza e responsabilità](Safety-and-Disclaimer-it)**: un robot con le lame in funzione senza sorveglianza è una tua scelta e una tua responsabilità.

**Cosa succede se internet cade a metà taglio?**
Il robot continua a tagliare — è autonomo. Ciò che si ferma è la *supervisione* del Toolkit: le protezioni non possono metterlo in pausa e tu non puoi vederlo. Quando la connessione torna, il Toolkit si ricollega e recupera lo storico.

**Le lame girano se la telecamera si interrompe durante il controllo remoto?**
No. La rotazione manuale delle lame nella scheda Controllo remoto è consentita solo **mentre arriva un'immagine dal vivo della telecamera**, e lo impone il Toolkit stesso. Se il video si interrompe, le lame si fermano. Il taglio autonomo normale non è interessato.

**Può fermare il robot se il GPS peggiora?**
Sì — è la **protezione precisione** RTK, con una **protezione collegamento** separata per quando cade il collegamento radio con la stazione base. Vedi **[Protezioni di sicurezza](Safety-Guards-and-Auto-Recovery-it)**.

---

## Funzioni

**Perché la velocità delle lame è mostrata come Eco/Standard/Power/Turbo invece che in giri al minuto?**
Perché è ciò che il robot accetta davvero — quattro livelli. Le versioni precedenti proponevano un numero di giri che il robot portava al massimo, il che significa che le lame giravano **sempre in Turbo**. Mostrare i nomi è onesto. I giri *misurati* sono nella diagnostica di **[Dati avanzati](Advanced-Data-Tab-it)**.

**Perché non posso cambiare la velocità di taglio durante un taglio?**
Non esiste un comando cloud per farlo — nell'app ufficiale quel controllo è solo via Bluetooth. La velocità di taglio si applica all'**inizio** di un taglio. Il Toolkit non mostra un cursore che non farebbe nulla.

**Perché dice «precisione» e non «accuratezza»?**
Perché sono due cose diverse, e il numero che il robot riporta è la prima. La **precisione** è quanto il robot crede di conoscere bene la propria posizione — il valore ±0,02 m. L'**accuratezza** è quanto quella posizione è vicina a dove si trova davvero la macchina. Si può essere estremamente precisi e completamente sbagliati: una posizione sicura di sé ma spostata di un metro è precisa e inaccurata. Il Toolkit vede solo la stima di precisione del robot, quindi la chiama così.

**Posso impostare le protezioni in modo diverso nelle varie parti del giardino?**
Sì — entrambe, per zona e per corridoio. I limiti di precisione possono essere più larghi all'aperto e più stretti vicino a una strada; alla protezione collegamento si può dire di ignorare i segnali deboli, o di non mettere affatto in pausa, in una zona morta LoRa confermata dove il robot si orienta bene con la telecamera. Dove le zone si sovrappongono vince l'impostazione più severa. Vedi **[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**.

**La mia base è in un garage e il robot non parte. Cosa imposto?**
Alza **Ignora vicino alla base** — disponibile per la protezione di precisione e per quella del collegamento, fino a
15 m. Dentro quel raggio le protezioni restano silenziose, ed è corretto: l’aggancio e la partenza propri di Lymow
usano la telecamera, non il fix satellitare.

**Ho aperto una finestra delle impostazioni solo per guardare e ora le mie impostazioni sono cambiate.**
Usa **Annulla** invece di Fatto — ogni finestra delle impostazioni ce l'ha, e rimette tutto esattamente com'era, compresi i colori della mappa e gli interruttori dei livelli. (Queste finestre applicano le modifiche in tempo reale, così l'anteprima della mappa si aggiorna mentre trascini: ecco perché esiste Annulla.)

**Perché una zona resta rossa nella Freschezza anche se l'ho tagliata?**
La freschezza accredita solo le zone che un taglio **completato** ha effettivamente riportato come tagliate. Non tira mai a indovinare. Un taglio interrotto non conta.

**Perché la foto satellitare è spostata rispetto alle mie zone?**
Le immagini satellitari sono di solito spostate di qualche metro. Usa **🔓 Blocca / allinea immagini** per trascinare la
*foto* al posto giusto — **le tue zone non si spostano mai**. L'allineamento è un'unica impostazione per posizione, condivisa
da tutti i robot che vi si trovano, da ogni browser e dalle mini-mappe delle telecamere.

**Posso tagliare zone di due mappe diverse in un'unica sessione?**
Sì — **Usa più mappe**. Entrambe le mappe devono condividere la stessa base e la stessa stazione base RTK. L'app ufficiale non può farlo affatto.

**Posso rinominare una zona senza Bluetooth?**
Sì, tramite il cloud, e il Toolkit rilegge la mappa per confermare che sia stato applicato. Il nuovo nome compare anche nell'app ufficiale.

**Supporta il taglio solo perimetro o solo interno?**
L'ordine di taglio offre **Prima l'interno**, **Prima il perimetro** e **Solo interno**. Vedi **[Impostazioni di taglio](Cutting-Settings-Explained-it)**.

**Posso esportare i miei dati?**
Sì — i log RTK si esportano in CSV/TXT, il Registro eventi ha un pulsante **📋 Copia**, e i backup della mappa si possono scaricare come `.zip` da un browser desktop.

---

### Perché la mia telecamera Wi-Fi passa sempre al 4G?

Quasi sempre sono le **impostazioni multicast del router**. L'immagine via Wi-Fi va direttamente dal tuo telefono/PC al robot, e i due si trovano tramite multicast — quindi se il router lo blocca, non si incontrano mai e la telecamera ripiega sul 4G (che passa invece dal cloud).

Attiva **entrambi**: **multicast routing** (di solito LAN → IPTV) e **IGMP Snooping** (di solito Wireless → Professionale). Disattivare IGMP Snooping rompe la telecamera Wi-Fi.

Puoi capire che è questa la causa quando **anche la telecamera Wi-Fi dell'app ufficiale Lymow fallisce** — ha bisogno della stessa cosa. Dettagli e un esempio funzionante: **[Risoluzione dei problemi](Troubleshooting-it)**.

Dalla v2.1.8 il Toolkit prova prima il proprio relay («WiFi tramite Toolkit»: il Toolkit preleva l'immagine
della telecamera sulla tua rete di casa e te la passa), quindi di solito anche un router che blocca il
multicast ottiene comunque un'immagine WiFi — il 4G è solo l'ultima risorsa.

## Privacy e sicurezza

**Dove vanno le mie credenziali?**
Al cloud Lymow, come con l'app ufficiale. Sono conservate sulla **tua** macchina. Nessun altro le riceve.

**I miei dati vengono inviati da qualche parte?**
Nessuna analitica di terze parti, nessuna telemetria verso il progetto. Mappa, storico e impostazioni restano nella cartella dati del Toolkit sul tuo computer.

**Il collegamento remoto è sicuro?**
Espone la tua dashboard a internet, protetta dalla password della dashboard. Usane una robusta e unica, oppure limitati all'accesso via LAN/VPN. È disattivato finché non lo attivi. Vedi **[Accesso remoto](Remote-Access-and-Phone-it)**.

**Perché Windows Defender segnala il file .exe?**
Falso positivo da installer non firmato. Usa il file **`.msi`**. Dettagli in **[Installazione su Windows](Install-Windows-it)**.

---

## Aggiornamenti e assistenza

**Come aggiorno?**
Scarica di nuovo dall'[ultima versione](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) e installa sopra. I tuoi dati vengono conservati. Vedi **[Aggiornamento](Updating-it)**.

**Come faccio a sapere cosa è cambiato?**
**[Cronologia delle versioni](Release-History)** — scritta in linguaggio semplice.

**Dove trovo aiuto?**
Il [gruppo Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) per le domande, le [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) per i bug e una [segnalazione privata](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new) per i problemi di sicurezza. Vedi **[Segnalare bug](Reporting-Bugs-and-Security-it)**.

**Posso contribuire o richiedere una funzione?**
Sì — apri una [richiesta di funzionalità](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). Il feedback dal campo sul **ripristino degli errori** è particolarmente prezioso: quale codice di errore, e cosa è successo.
