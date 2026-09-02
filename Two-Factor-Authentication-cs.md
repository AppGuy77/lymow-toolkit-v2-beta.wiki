🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Dvoufázové ověření

Dvoufázové ověření (2FA) je druhý zámek na **vlastní přihlašovací obrazovce Toolkitu**: k odemčení dashboardu
je potřeba heslo aplikace **plus šestimístný kód** z ověřovací aplikace ve vašem telefonu. Někdo,
kdo se dozví vaše heslo, se bez vašeho telefonu stejně nedostane dovnitř.

Je **volitelné a ve výchozím stavu vypnuté** a chrání pouze Toolkit — **přihlášení k vašemu účtu Lymow
zůstává beze změny.**

**Funguje jakákoli běžná ověřovací aplikace:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator nebo ta vestavěná v iPhonu (Nastavení → Hesla).

---

## Scénář 1 — Toolkit už provozujete

1. Otevřete **Nastavení → Zabezpečení**.
2. Stiskněte **Zapnout dvoufázové ověření**.
3. **Naskenujte QR kód** svou ověřovací aplikací — nebo do aplikace *klíč pro nastavení* zadejte ručně.
4. **Zadejte šestimístný kód**, který aplikace nyní zobrazuje. Dvoufázové ověření se zapne až po tomto ověření, takže
   se jeho zapnutím nikdy nemůžete připravit o přístup.
5. **Uložte si svých 8 záložních kódů.** Zobrazí se přesně jednou — uložte je do správce hesel nebo
   na stejně bezpečné místo.

Od té chvíle se při přihlašování vyžaduje: heslo → šestimístný kód.

## Scénář 2 — úplně nová instalace

Na obrazovce **Vytvořit heslo aplikace** uvidíte přepínač **Zapnout dvoufázové ověření**.
Přepněte ho, nastavte si heslo a stejné nastavení přes QR (kroky 3–5 výše) proběhne rovnou tam —
ještě než dashboard vůbec uvidíte. Pokud přepínač necháte vypnutý, můžete ho vždy zapnout později
podle Scénáře 1.

---

## Každodenní používání

- **Zapamatovat toto zařízení na 30 dní** — zaškrtněte při přihlášení na vlastním počítači nebo telefonu a
  tento prohlížeč bude kód na měsíc přeskakovat. Nikdy nezaškrtávejte na sdíleném nebo veřejném počítači.
- **Ztratili jste telefon?** Místo šestimístného kódu zadejte jeden ze svých **záložních kódů**. Každý funguje
  přesně jednou. Novou sadu 8 kódů si můžete vytvořit v Nastavení → Zabezpečení (tím se stará sada zruší).
- **Ztratili nebo prodali jste zapamatované zařízení?** Nastavení → Zabezpečení → **Zapomenout zapamatovaná zařízení**
  odhlásí všechny zapamatované prohlížeče najednou — každý bude při příštím přihlášení požádán o kód.
- **Vypnutí** vyžaduje aktuální kód (nebo záložní kód), takže ho nemůže vypnout
  někdo, kdo přijde k odemčenému dashboardu.

## Dobré vědět

- **Uživatelé Home Assistant nejsou uvnitř HA nikdy dotázáni na kód** — Home Assistant vás
  přihlásil ještě předtím, než se panel otevřel. Přímá adresa (`:8787`) si heslo + kód ponechává.
- **Úplně bez přístupu?** Stávající obnovení přes **Zapomněli jste heslo?** stále funguje a spolu s heslem
  vymaže i dvoufázové ověření. Jako vždy reset také odhlásí Toolkit z vašeho účtu
  Lymow — takže samotný reset nikomu nikdy neumožní dostat se k sekačce.
- Kódy jsou standardního typu 6 číslic / 30 sekund (TOTP). Nesprávné kódy se započítávají do stejného
  zámku proti hrubé síle jako nesprávná hesla.
