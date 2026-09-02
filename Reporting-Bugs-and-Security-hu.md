🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Hibák és biztonsági problémák jelentése

## 🐞 Talált egy hibát, vagy szeretne egy funkciót?

**[Nyisson egy hibajegyet](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** –
van egy űrlap, amely végigvezeti rajta.

### Mitől lesz egy jelentés valóban javítható

1. **A verziója** – az irányítópult fejlécében látható.
2. **A platformja** – Windows `.msi`, macOS, Linux, Docker vagy a Home Assistant-bővítmény.
3. **Mit várt** vs. **mi történt**, és nagyjából mikor.
4. **Az eseménynapló.** Menjen a **[Részletes adatok](Advanced-Data-Tab-hu)** → Eseménynapló → **📋 Másolás**
   menüpontra, arra az időszakra, amikor a hiba történt. Ez messze a leghasznosabb, amit csatolhat.
5. RTK-, kapcsolati vagy „lekapcsolódott” problémákhoz: egy **RTK-naplóexport** (CSV vagy TXT) és a **kiesési
   napló** a Kapcsolati hőtérkép ⚙️ menüjéből – lásd
   **[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**.

### ⚠️ Mielőtt bármit nyilvánosan beillesztene

> **Soha ne szerepeljen benne:**
> - a **Lymow-fiókja e-mail-címe vagy jelszava**
> - **nyers térkép- vagy GPS-adat** – a térképe az **ingatlana határvonala**, a koordináták pedig
>   pontosan elárulják, hol lakik
> - képernyőképek, amelyeken a címe, az utcája vagy azonosítható környezete látszik
>
> A hibajegy-űrlapon van egy adatvédelmi jelölőnégyzet emlékeztetőül. Homályosítsa el vagy vágja körbe a
> térkép-képernyőképeket, és
> a helyeket viszonyítva írja le („a túlsó sarok a fészer mögött”), ne koordinátával.

Ha egy karbantartónak koordináta szintű adatra van szüksége valami diagnosztizálásához, azt bizalmasan kéri el.

---

## 🔒 Talált egy biztonsági sérülékenységet?

**Jelentse bizalmasan. Soha ne nyilvános hibajegyben.**

👉 **[Sérülékenység jelentése](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Ez egy **privát biztonsági tanácsadót** nyit meg, amelyet csak a karbantartó lát. A teljes feltételek a tároló
**[Biztonsági szabályzatában](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**
találhatók, amely kitér erre:

- **Támogatott verziók** – a legújabb kiadás
- **7 napos visszaigazolási** célidő
- **Összehangolt közzététel** – idő a javításra, mielőtt a részletek nyilvánosságra kerülnek
- **Menedék** a jóhiszemű kutatásnak
- **Hatókör** – mi számít bele és mi nem
- **Üzemeltetői útmutató** – hogyan futtassa biztonságosan a Toolkitet

**Kérjük, ne tegyen közzé nyilvánosan működő exploitokat.** Ez a szoftver egy késekkel felszerelt gépet vezet
az emberek udvarán; egy nyilvános exploit valós felhasználókat veszélyeztet, mielőtt a javítás elérné őket.

---

## 💬 Csak egy kérdése van?

A **[Facebook-csoport](https://www.facebook.com/share/g/1Jc7YfPStf/)** a megfelelő hely – körülbelül 5400 Lymow-
tulajdonos, és valaki általában már belefutott a problémájába. Előbb nézze meg a
**[Hibaelhárítás](Troubleshooting-hu)** és a **[GYIK](FAQ-hu)** oldalt; a legtöbbet lefedik.

---

## 🙏 Különösen szívesen fogadott visszajelzés

**A hibakezeléshez valós adatokra van szükség.** Sokkal több hibakód létezik a gyakorlatban, mint amennyit egy
gyep produkál. Ha a fűnyírója hibakódot dob, és a Toolkit kezeli – jól vagy rosszul –, kérjük, írja meg:

- **melyik kód** (az eseménynapló egyszerű nyelven megnevezi)
- **mit tett a Toolkit** – helyreállt, körbe-körbe járt, feladta?
- **mit várt**

Ez a visszajelzés teszi mindenki számára jobbá **[a biztonsági védelmeket](Safety-Guards-and-Auto-Recovery-hu)**.

---

## Amiben ez a projekt nem tud segíteni

- **Hardverhibák, garancia és javítások** → forduljon a Lymow-hoz. Ez egy független közösségi projekt, és
  semmilyen kapcsolatban nem áll velük.
- **Térképezési problémák** (zónák rajzolása, felosztása, egyesítése) → ez a hivatalos Lymow-alkalmazásban
  történik, Bluetooth-on keresztül.
- **Firmware-hibák** → a Toolkit azt jelenti, amit a fűnyíró mond; a firmware viselkedését nem tudja
  megváltoztatni.
