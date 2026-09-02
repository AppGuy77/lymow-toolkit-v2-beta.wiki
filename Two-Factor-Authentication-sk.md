🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Dvojfaktorové overenie

Dvojfaktorové overenie (2FA) je druhý zámok na **prihlasovacej obrazovke samotného Toolkitu**: na odomknutie panela potrebujete heslo aplikácie **a k tomu 6-miestny kód** z autentifikačnej aplikácie vo vašom telefóne. Kto sa dozvie vaše heslo, aj tak sa bez vášho telefónu dnu nedostane.

Je **voliteľné a v predvolenom nastavení vypnuté** a chráni iba Toolkit — **prihlásenie do vášho účtu Lymow zostáva nezmenené.**

**Funguje s ľubovoľnou bežnou autentifikačnou aplikáciou:** Google Authenticator, Authy, 1Password, Bitwarden, Microsoft Authenticator alebo tá zabudovaná v iPhone (Nastavenia → Heslá).

---

## Scenár 1 — Toolkit už používate

1. Otvorte **Nastavenia → Zabezpečenie**.
2. Stlačte **Zapnúť dvojfaktorové overenie**.
3. **Naskenujte QR kód** svojou autentifikačnou aplikáciou — alebo do aplikácie ručne zadajte *kľúč nastavenia*.
4. **Zadajte 6-miestny kód**, ktorý aplikácia teraz zobrazuje. Dvojfaktorové overenie sa zapne až po tomto potvrdení, takže sa nikdy nemôžete zamknúť sami pred sebou.
5. **Uložte si svojich 8 obnovovacích kódov.** Zobrazia sa presne raz — uložte ich do správcu hesiel alebo na rovnako bezpečné miesto.

Od tej chvíle sa pri prihlásení pýta: heslo → 6-miestny kód.

## Scenár 2 — úplne nová inštalácia

Na obrazovke **Vytvoriť heslo aplikácie** uvidíte prepínač **Zapnúť dvojfaktorové overenie**. Zapnite ho, nastavte si heslo a rovnaké nastavenie cez QR kód (kroky 3 – 5 vyššie) prebehne priamo tam — ešte skôr, než vôbec uvidíte panel. Ak prepínač necháte vypnutý, môžete ho vždy zapnúť neskôr podľa scenára 1.

---

## Bežné používanie

- **Zapamätať si toto zariadenie na 30 dní** — začiarknite to pri prihlásení na svojom vlastnom počítači alebo telefóne a tento prehliadač bude mesiac kód preskakovať. Nikdy to nezačiarkávajte na zdieľanom alebo verejnom zariadení.
- **Stratili ste telefón?** Namiesto 6-miestneho kódu zadajte jeden zo svojich **obnovovacích kódov**. Každý funguje presne raz. V časti Nastavenia → Zabezpečenie si môžete vygenerovať novú sadu 8 kódov (čím sa stará sada zruší).
- **Zapamätané zariadenie sa stratilo alebo predalo?** Nastavenia → Zabezpečenie → **Zabudnúť zapamätané zariadenia** naraz odhlási každý zapamätaný prehliadač — každý bude pri ďalšom prihlásení požiadaný o kód.
- **Vypnutie** vyžaduje aktuálny kód (alebo obnovovací kód), takže ho nemôže vypnúť niekto, kto príde k odomknutému panelu.

## Dobré vedieť

- **Používatelia Home Assistant nie sú vnútri HA nikdy žiadaní o kód** — Home Assistant vás prihlásil ešte pred otvorením panela. Priama adresa (`:8787`) si ponecháva heslo aj kód.
- **Úplne zamknutí?** Existujúce obnovenie cez **Zabudli ste heslo?** stále funguje a spolu s heslom vymaže aj dvojfaktorové overenie. Ako vždy, obnovenie zároveň odhlási Toolkit z vášho účtu Lymow — takže samotné obnovenie nikdy nikomu neumožní dostať sa ku kosačke.
- Kódy sú štandardného 6-miestneho / 30-sekundového typu (TOTP). Nesprávne kódy sa počítajú do rovnakého zablokovania proti hádaniu ako nesprávne heslá.
