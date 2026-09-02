🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Autenticazione a due fattori

L'autenticazione a due fattori (2FA) è una seconda serratura sulla **schermata di accesso del Toolkit stesso**: per sbloccare la dashboard
servono la password dell'app **più un codice a 6 cifre** da un'app di autenticazione sul tuo telefono. Chi
scopre la tua password non può comunque entrare senza il tuo telefono.

È **facoltativa e disattivata per impostazione predefinita**, e protegge solo il Toolkit — **l'accesso al tuo account Lymow
non cambia.**

**Funziona con qualsiasi app di autenticazione standard:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator, o quella integrata nell'iPhone (Impostazioni → Password).

---

## Scenario 1 — usi già il Toolkit

1. Apri **Impostazioni → Sicurezza**.
2. Premi **Attiva l’autenticazione a due fattori**.
3. **Scansiona il codice QR** con la tua app di autenticazione — oppure digita a mano la *chiave di configurazione* nell'app.
4. **Inserisci il codice a 6 cifre** che l'app mostra adesso. La 2FA si attiva solo dopo questa verifica, quindi
   non puoi mai attivarla e ritrovarti chiuso fuori.
5. **Salva i tuoi 8 codici di recupero.** Vengono mostrati una sola volta — mettili in un gestore di password o
   in un posto altrettanto sicuro.

Da quel momento, l'accesso chiede: password → codice a 6 cifre.

## Scenario 2 — un'installazione nuova di zecca

Nella schermata **Crea una password dell'app** trovi un interruttore **Attiva l’autenticazione a due fattori**.
Attivalo, imposta la password, e la stessa configurazione con QR (passaggi 3–5 sopra) parte lì —
prima ancora di vedere la dashboard. Se lasci l'interruttore spento, puoi sempre attivarla più tardi
con lo Scenario 1.

---

## Giorno per giorno

- **Ricorda questo dispositivo per 30 giorni** — spuntalo all'accesso sul tuo computer o telefono e quel
  browser salta il codice per un mese. Non spuntarlo mai su una macchina condivisa o pubblica.
- **Hai perso il telefono?** Digita uno dei tuoi **codici di recupero** al posto del codice a 6 cifre. Ognuno funziona
  una sola volta. Puoi generare un nuovo set di 8 in Impostazioni → Sicurezza (il vecchio set viene ritirato).
- **Un dispositivo ricordato è stato perso o venduto?** Impostazioni → Sicurezza → **Dimentica i dispositivi ricordati**
  disconnette tutti i browser ricordati in un colpo solo — a ognuno verrà chiesto un codice al prossimo accesso.
- **Per disattivarla** serve un codice attuale (o un codice di recupero), così non può spegnerla
  chi si avvicina a una dashboard lasciata sbloccata.

## Buono a sapersi

- **Agli utenti di Home Assistant non viene mai chiesto un codice dentro HA** — Home Assistant ti ha già
  autenticato prima che il pannello si aprisse. L'indirizzo diretto (`:8787`) mantiene password + codice.
- **Completamente chiuso fuori?** Il reset **Password dimenticata?** funziona ancora, e cancella
  la 2FA insieme alla password. Come sempre, un reset disconnette anche il Toolkit dal tuo account
  Lymow — quindi un reset da solo non permette mai a nessuno di raggiungere il robot.
- I codici sono del tipo standard a 6 cifre / 30 secondi (TOTP). I codici sbagliati contano per lo stesso
  blocco anti-forza-bruta delle password sbagliate.
