🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Hlásenie chýb a bezpečnostných problémov

## 🐞 Našli ste chybu alebo chcete novú funkciu?

**[Otvorte issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
je tam formulár, ktorý vás celým procesom prevedie.

### Vďaka čomu je hlásenie skutočne opraviteľné

1. **Vaša verzia** — zobrazuje sa v hlavičke panela.
2. **Vaša platforma** — Windows `.msi`, macOS, Linux, Docker alebo doplnok pre Home Assistant.
3. **Čo ste očakávali** oproti **tomu, čo sa stalo**, a približne kedy.
4. **Denník udalostí.** Prejdite do **[Rozšírených údajov](Advanced-Data-Tab-sk)** → Denník udalostí → **📋 Kopírovať**,
   pokrývajúc čas, keď to zlyhalo. Toto je zďaleka najužitočnejšia vec, ktorú môžete priložiť.
5. Pri problémoch s RTK, spojením alebo „prešlo to do offline": **export denníka RTK** (CSV alebo TXT) a
   **denník výpadkov** z ⚙️ Teplotnej mapy spojenia — pozri
   **[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**.

### ⚠️ Skôr než niečo zverejníte

> **Nikdy neuvádzajte:**
> - svoj **e-mail alebo heslo účtu Lymow**
> - **surové údaje mapy alebo GPS** — vaša mapa je **hranicou vášho pozemku** a súradnice
>   presne prezradia, kde bývate
> - snímky obrazovky, na ktorých je vidieť vašu adresu, vašu ulicu alebo rozpoznateľné okolie
>
> Formulár issue má ako pripomienku zaškrtávacie pole o súkromí. Snímky mapy rozmažte alebo orežte a
> polohy opisujte relatívne („v zadnom rohu za kôlňou") namiesto súradníc.

Ak správca na diagnostiku niečoho potrebuje údaje na úrovni súradníc, vyžiada si ich
súkromne.

---

## 🔒 Našli ste bezpečnostnú zraniteľnosť?

**Nahláste ju súkromne. Nikdy nie vo verejnom issue.**

👉 **[Nahlásiť zraniteľnosť](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Tým sa otvorí **súkromné bezpečnostné upozornenie (security advisory)** viditeľné len pre správcu. Úplné podmienky sú v
**[Bezpečnostných zásadách](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**
repozitára, ktoré pokrývajú:

- **Podporované verzie** — najnovšie vydanie
- **Cieľ potvrdenia do 7 dní**
- **Koordinované zverejnenie** — čas na opravu skôr, než sa detaily zverejnia
- **Bezpečný prístav (safe harbor)** pre výskum v dobrej viere
- **Rozsah** — čo sa počíta a čo nie
- **Pokyny pre prevádzkovateľa** — ako Toolkit bezpečne prevádzkovať

**Nezverejňujte, prosím, funkčné exploity.** Tento softvér riadi stroj s nožmi na dvoroch ľudí;
verejný exploit vystaví skutočných používateľov riziku skôr, než sa k nim dostane oprava.

---

## 💬 Máte len otázku?

Správnym miestom je **[skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/)** —
približne 5 400 majiteľov Lymow, a niekto váš problém zvyčajne už riešil. Najprv si pozrite
**[Riešenie problémov](Troubleshooting-sk)** a **[FAQ](FAQ-sk)**; pokrývajú väčšinu z toho.

---

## 🙏 Spätná väzba, ktorá je obzvlášť vítaná

**Obnova po chybách potrebuje údaje z reálneho sveta.** Chybových kódov je v teréne oveľa viac, než
koľko ich vyprodukuje jeden trávnik. Ak vaša kosačka vyhodí kód a Toolkit ho spracuje — dobre či zle —
napíšte, prosím:

- **ktorý kód** (Denník udalostí ho pomenuje zrozumiteľnou rečou)
- **čo Toolkit spravil** — zotavil sa, zacyklil, vzdal to?
- **čo ste očakávali**

Práve táto spätná väzba robí **[bezpečnostné ochrany](Safety-Guards-and-Auto-Recovery-sk)** lepšími pre
všetkých.

---

## S čím tento projekt nedokáže pomôcť

- **Poruchy hardvéru, záruka a opravy** → kontaktujte Lymow. Toto je nezávislý komunitný
  projekt a nemá s nimi žiadny vzťah.
- **Problémy s mapovaním** (kreslenie, delenie, zlučovanie zón) → to sa robí v oficiálnej aplikácii
  Lymow cez Bluetooth.
- **Chyby firmvéru** → Toolkit hlási to, čo hovorí kosačka; nedokáže zmeniť správanie
  firmvéru.
