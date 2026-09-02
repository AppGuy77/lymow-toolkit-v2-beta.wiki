🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Segnalare bug e problemi di sicurezza

## 🐞 Hai trovato un bug o vuoi una funzione?

**[Apri una segnalazione](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
c'è un modulo che ti guida passo passo.

### Cosa rende una segnalazione davvero risolvibile

1. **La tua versione** — mostrata nell'intestazione della dashboard.
2. **La tua piattaforma** — Windows `.msi`, macOS, Linux, Docker o l'add-on di Home Assistant.
3. **Cosa ti aspettavi** e **cosa è successo**, e più o meno quando.
4. **Il Registro eventi.** Vai in **[Dati avanzati](Advanced-Data-Tab-it)** → Registro eventi → **📋 Copia**,
   coprendo il momento in cui è andato storto. È di gran lunga la cosa più utile che puoi allegare.
5. Per problemi di RTK, collegamento o «è andato offline»: un **export del registro RTK** (CSV o TXT) e il
   **registro delle cadute** dall'⚙️ della Mappa di calore collegamento — vedi
   **[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**.

### ⚠️ Prima di incollare qualcosa in pubblico

> **Non includere mai:**
> - **l'email o la password del tuo account Lymow**
> - **dati grezzi della mappa o del GPS** — la tua mappa è il **confine della tua proprietà**, e le coordinate
>   rivelano esattamente dove abiti
> - screenshot che mostrano il tuo indirizzo, la tua via o dintorni riconoscibili
>
> Il modulo di segnalazione ha una casella sulla privacy come promemoria. Sfoca o ritaglia gli screenshot della mappa, e
> descrivi i luoghi in modo relativo («l'angolo in fondo, oltre il capanno») invece che con le coordinate.

Se a chi mantiene il progetto servono dati a livello di coordinate per diagnosticare qualcosa, te li chiederà
in privato.

---

## 🔒 Hai trovato una vulnerabilità di sicurezza?

**Segnalala in privato. Mai in una segnalazione pubblica.**

👉 **[Segnala una vulnerabilità](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Si apre un **avviso di sicurezza privato**, visibile solo a chi mantiene il progetto. Le condizioni complete sono nella
**[Security Policy](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**
del repository, che copre:

- **Versioni supportate** — l'ultima release
- **Una conferma di ricezione entro 7 giorni** come obiettivo
- **Divulgazione coordinata** — il tempo per correggere prima che i dettagli diventino pubblici
- **Safe harbor** per la ricerca in buona fede
- **Ambito** — cosa conta e cosa no
- **Indicazioni per chi lo gestisce** — come eseguire il Toolkit in sicurezza

**Per favore non pubblicare exploit funzionanti.** Questo software guida una macchina con lame nei
giardini delle persone; un exploit pubblico mette a rischio utenti reali prima che una correzione possa raggiungerli.

---

## 💬 Hai solo una domanda?

Il **[gruppo Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/)** è il posto giusto —
circa 5.400 proprietari di Lymow, e di solito qualcuno ha già avuto il tuo problema. Controlla prima
**[Risoluzione dei problemi](Troubleshooting-it)** e le **[FAQ](FAQ-it)**; coprono la maggior parte dei casi.

---

## 🙏 Feedback particolarmente graditi

**Il ripristino dagli errori ha bisogno di dati reali.** In giro ci sono molti più codici di errore di quanti
ne produca un singolo prato. Se il tuo robot segnala un codice e il Toolkit lo gestisce — bene o male —
per favore racconta:

- **quale codice** (il Registro eventi lo nomina in parole semplici)
- **cosa ha fatto il Toolkit** — ha ripristinato, è andato in loop, ha rinunciato?
- **cosa ti aspettavi**

Sono questi feedback a rendere **[le protezioni di sicurezza](Safety-Guards-and-Auto-Recovery-it)** migliori per
tutti.

---

## Con cosa questo progetto non può aiutarti

- **Guasti hardware, garanzia e riparazioni** → contatta Lymow. Questo è un progetto indipendente della community
  e non ha alcun rapporto con loro.
- **Problemi di mappatura** (disegnare, dividere, unire zone) → si fa nell'app ufficiale Lymow
  via Bluetooth.
- **Bug del firmware** → il Toolkit riporta ciò che dice il robot; non può cambiare il comportamento
  del firmware.
