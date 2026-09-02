🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Tvåfaktorsautentisering

Tvåfaktorsautentisering (2FA) är ett andra lås på **Toolkits egen inloggningsskärm**: för att låsa upp instrumentpanelen krävs ditt applösenord **plus en 6-siffrig kod** från en autentiseringsapp i din telefon. Någon som får reda på ditt lösenord kommer ändå inte in utan din telefon.

Den är **valfri och avstängd som standard**, och den skyddar bara Toolkit — **inloggningen till ditt Lymow-konto är oförändrad.**

**Vilken vanlig autentiseringsapp som helst fungerar:** Google Authenticator, Authy, 1Password, Bitwarden, Microsoft Authenticator eller iPhones inbyggda (Inställningar → Lösenord).

---

## Scenario 1 — du kör redan Toolkit

1. Öppna **Inställningar → Säkerhet**.
2. Tryck på **Aktivera tvåfaktorsautentisering**.
3. **Skanna QR-koden** med din autentiseringsapp — eller skriv in *installationsnyckeln* i appen för hand.
4. **Ange den 6-siffriga koden** som appen nu visar. Tvåfaktorsautentiseringen slås bara på efter det här beviset, så du kan aldrig aktivera den och låsa ute dig själv.
5. **Spara dina 8 återställningskoder.** De visas exakt en gång — lägg dem i en lösenordshanterare eller någonstans lika säkert.

Från och med då frågar inloggningen: lösenord → 6-siffrig kod.

## Scenario 2 — en helt ny installation

På skärmen **Skapa ett applösenord** ser du en omkopplare **Aktivera tvåfaktorsautentisering**. Slå på den, välj ditt lösenord, så körs samma QR-inställning (steg 3–5 ovan) direkt där — innan du ens ser instrumentpanelen. Om du låter omkopplaren vara av kan du alltid aktivera det senare via Scenario 1.

---

## I vardagen

- **Kom ihåg den här enheten i 30 dagar** — bocka i den vid inloggning på din egen dator eller telefon så hoppar den webbläsaren över koden i en månad. Bocka aldrig i den på en delad eller offentlig dator.
- **Tappat bort telefonen?** Skriv in en av dina **återställningskoder** i stället för den 6-siffriga koden. Var och en fungerar exakt en gång. Du kan skapa en ny uppsättning med 8 i Inställningar → Säkerhet (vilket gör den gamla uppsättningen ogiltig).
- **En ihågkommen enhet tappades bort eller såldes?** Inställningar → Säkerhet → **Glöm ihågkomna enheter** loggar ut alla ihågkomna webbläsare på en gång — var och en får ange en kod vid nästa inloggning.
- **Att stänga av det** kräver en aktuell kod (eller en återställningskod), så det kan inte stängas av av någon som går fram till en olåst instrumentpanel.

## Bra att veta

- **Home Assistant-användare får aldrig frågan om en kod inne i HA** — Home Assistant loggade redan in dig innan panelen öppnades. Den direkta adressen (`:8787`) behåller sitt lösenord + kod.
- **Helt utelåst?** Den vanliga återställningen **Glömt lösenordet?** fungerar fortfarande, och den rensar tvåfaktorsautentiseringen tillsammans med lösenordet. Som alltid loggar en återställning också ut Toolkit från ditt Lymow-konto — så en återställning ensam låter aldrig någon nå klipparen.
- Koderna är av den vanliga 6-siffriga/30-sekunderstypen (TOTP). Felaktiga koder räknas mot samma spärr mot lösenordsgissning som felaktiga lösenord.
