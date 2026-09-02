🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Kétlépcsős azonosítás

A kétlépcsős azonosítás (2FA) egy második zár **a Toolkit saját bejelentkezési képernyőjén**: az irányítópult feloldásához az alkalmazásjelszó **és egy 6 jegyű kód** is kell a telefonon lévő hitelesítő alkalmazásból. Aki megszerzi a jelszót, a telefon nélkül akkor sem tud bejutni.

**Nem kötelező, és alapból ki van kapcsolva**, és csak a Toolkitet védi – **a Lymow-fiókba való bejelentkezés változatlan marad.**

**Bármely szokásos hitelesítő alkalmazás megfelel:** Google Authenticator, Authy, 1Password, Bitwarden, Microsoft Authenticator vagy az iPhone beépített megoldása (Beállítások → Jelszavak).

---

## 1. eset – már használja a Toolkitet

1. Nyissa meg a **Beállítások → Biztonság** menüpontot.
2. Nyomja meg a **Kétlépcsős azonosítás bekapcsolása** gombot.
3. **Olvassa be a QR-kódot** a hitelesítő alkalmazással – vagy írja be kézzel a *beállítási kulcsot* az alkalmazásba.
4. **Adja meg a 6 jegyű kódot**, amelyet az alkalmazás most mutat. A kétlépcsős azonosítás csak e bizonyítás után kapcsol be, így soha nem tudja úgy bekapcsolni, hogy kizárja magát.
5. **Mentse el a 8 helyreállítási kódot.** Ezek pontosan egyszer jelennek meg – tegye őket jelszókezelőbe vagy más, ugyanilyen biztonságos helyre.

Ettől kezdve a bejelentkezés így kérdez: jelszó → 6 jegyű kód.

## 2. eset – vadonatúj telepítés

Az **Alkalmazásjelszó létrehozása** képernyőn látni fog egy **Kétlépcsős azonosítás bekapcsolása** kapcsolót. Kapcsolja be, állítsa be a jelszót, és ugyanaz a QR-beállítás (a fenti 3–5. lépés) rögtön itt lefut – még mielőtt egyáltalán megpillantaná az irányítópultot. Ha a kapcsolót kikapcsolva hagyja, később bármikor bekapcsolhatja az 1. eset szerint.

---

## A mindennapokban

- **Eszköz megjegyzése 30 napig** – jelölje be a saját számítógépén vagy telefonján való bejelentkezéskor, és az a böngésző egy hónapig nem kéri a kódot. Megosztott vagy nyilvános gépen soha ne jelölje be.
- **Elvesztette a telefonját?** A 6 jegyű kód helyett írja be az egyik **helyreállítási kódot**. Mindegyik pontosan egyszer működik. A Beállítások → Biztonság alatt új, 8 darabos készletet készíthet (ez érvényteleníti a régit).
- **Egy megjegyzett eszközt elvesztett vagy eladott?** A Beállítások → Biztonság → **Megjegyzett eszközök elfelejtése** egyszerre kijelentkeztet minden megjegyzett böngészőt – mindegyik kódot fog kérni a következő bejelentkezéskor.
- **A kikapcsolásához** aktuális kód (vagy helyreállítási kód) szükséges, így nem kapcsolhatja ki valaki, aki csak odalép egy feloldott irányítópulthoz.

## Hasznos tudnivalók

- **A Home Assistant felhasználóitól a HA-n belül soha nem kér kódot** – a Home Assistant már bejelentkeztette Önt, mielőtt a panel megnyílt. A közvetlen cím (`:8787`) megtartja a jelszót + kódot.
- **Teljesen kizárta magát?** A meglévő **Elfelejtette a jelszót?** visszaállítás továbbra is működik, és a jelszóval együtt a kétlépcsős azonosítást is törli. Mint mindig, a visszaállítás a Toolkitet is kijelentkezteti a Lymow-fiókból – így önmagában egy visszaállítás soha nem enged senkit a fűnyíróhoz.
- A kódok a szokásos 6 jegyű / 30 másodperces típusúak (TOTP). A hibás kódok ugyanabba a nyers erőből fakadó kizárásba számítanak bele, mint a hibás jelszavak.
