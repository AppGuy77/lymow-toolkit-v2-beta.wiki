🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Hlášení chyb a bezpečnostních problémů

## 🐞 Našli jste chybu nebo chcete novou funkci?

**[Založte issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
provede vás tím formulář.

### Co dělá hlášení skutečně opravitelným

1. **Vaše verze** — zobrazuje se v záhlaví dashboardu.
2. **Vaše platforma** — Windows `.msi`, macOS, Linux, Docker nebo doplněk Home Assistant.
3. **Co jste očekávali** vs. **co se stalo**, a zhruba kdy.
4. **Protokol událostí.** Přejděte na **[Pokročilá data](Advanced-Data-Tab-cs)** → Protokol událostí → **📋 Kopírovat**,
   za dobu, kdy k problému došlo. Tohle je zdaleka nejužitečnější věc, kterou můžete přiložit.
5. U problémů s RTK, spojením nebo „přešlo do offline“: **export protokolu RTK** (CSV nebo TXT) a
   **protokol výpadků** z Teplotní mapy spojení ⚙️ — viz
   **[Teplotní mapy RTK a spojení](RTK-and-Link-Heat-Maps-cs)**.

### ⚠️ Než něco vložíte na veřejnost

> **Nikdy neuvádějte:**
> - **e-mail nebo heslo k účtu Lymow**
> - **surová data mapy nebo GPS** — vaše mapa je **hranicí vašeho pozemku** a souřadnice
>   přesně prozrazují, kde bydlíte
> - snímky obrazovky s vaší adresou, ulicí nebo rozpoznatelným okolím
>
> Formulář issue má pro připomenutí zaškrtávací pole o soukromí. Snímky mapy rozmažte nebo ořízněte a
> místa popisujte relativně („vzdálený roh za kůlnou“), nikoli souřadnicemi.

Pokud správce k diagnostice něčeho potřebuje data na úrovni souřadnic, vyžádá si je
soukromě.

---

## 🔒 Našli jste bezpečnostní zranitelnost?

**Nahlaste ji soukromě. Nikdy ve veřejném issue.**

👉 **[Nahlásit zranitelnost](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Tím se otevře **soukromé bezpečnostní upozornění** viditelné pouze pro správce. Úplné podmínky najdete v
**[bezpečnostních zásadách](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**
repozitáře, které zahrnují:

- **Podporované verze** — nejnovější vydání
- **cíl potvrzení do 7 dnů**
- **Koordinované zveřejnění** — čas na opravu, než se podrobnosti zveřejní
- **bezpečný přístav** pro výzkum v dobré víře
- **Rozsah** — co se počítá a co ne
- **pokyny pro provozovatele** — jak Toolkit bezpečně provozovat

**Nezveřejňujte prosím funkční exploity.** Tento software řídí stroj s noži na
zahradách lidí; veřejný exploit vystaví skutečné uživatele riziku dřív, než k nim dorazí oprava.

---

## 💬 Máte jen dotaz?

Správným místem je **[skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/)** —
kolem 5 400 majitelů Lymow a na váš problém už někdo obvykle narazil. Nejdřív se podívejte do
**[řešení potíží](Troubleshooting-cs)** a **[častých otázek](FAQ-cs)**; pokrývají většinu věcí.

---

## 🙏 Zpětná vazba, kterou zvlášť uvítáme

**Obnovení po poruše potřebuje data z reálného provozu.** V praxi existuje mnohem víc chybových kódů, než
kolik jich vyprodukuje jeden trávník. Pokud vaše sekačka vyhodí kód a Toolkit ho zpracuje — dobře, nebo špatně —
napište prosím:

- **který kód** (Protokol událostí ho pojmenuje srozumitelně)
- **co Toolkit udělal** — obnovil se, zacyklil se, vzdal to?
- **co jste očekávali**

Právě díky této zpětné vazbě jsou **[bezpečnostní pojistky](Safety-Guards-and-Auto-Recovery-cs)** lepší pro
všechny.

---

## S čím tento projekt nepomůže

- **Hardwarové závady, záruka a opravy** → obraťte se na Lymow. Toto je nezávislý komunitní
  projekt a nemá s nimi žádný vztah.
- **Problémy s mapováním** (kreslení, rozdělování, slučování zón) → to se dělá v oficiální aplikaci Lymow
  přes Bluetooth.
- **Chyby firmwaru** → Toolkit hlásí, co říká sekačka; chování firmwaru
  změnit nedokáže.
