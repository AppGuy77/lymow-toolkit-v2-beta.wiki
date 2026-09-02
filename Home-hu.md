🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta wiki

Ingyenes kiegészítő irányítópult a **Lymow One** robotfűnyíróhoz. A saját számítógépen fut,
a **saját Lymow-fiókkal** kell bejelentkezni, és a valódi fűnyírót vezérli – ráadásul egy csomó
olyat is tud, amit a hivatalos alkalmazás nem: valódi ütemezőt, nyírási előzménynaptárat,
zónánkénti frissességi térképet, RTK- és rádiókapcsolati hőtérképeket, valamint biztonsági
védelmeket, amelyek maguktól szüneteltetik és helyreállítják a fűnyírót.

> **Független közösségi projekt – a Lymow-hoz nem kötődik, a Lymow nem támogatja és nem hagyta jóvá.**
> A „Lymow” és a „Lymow One” elnevezés csak azt jelzi, mivel működik együtt.

> **🧪 Ez a v2 BÉTA — flottamód.** Egyelőre azoknak ajánlott, akiknek **két vagy több fűnyírója** van. Először
> olvassa el a **[Béta](Beta-hu)** oldalt: mi változik a gépén, hogyan lép vissza, hogyan jelent problémát. A stabil
> eszköztár itt található: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ A legújabb béta letöltése](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Mielőtt elkezdené

Ez a szoftver egy **valódi, forgó késekkel felszerelt gépet** vezérel, és **mindenféle garancia
nélkül** érhető el. Kérjük, olvassa el a **[Biztonság és felelősségkizárás](Safety-and-Disclaimer-hu)** oldalt – rövid.

---

## Üzembe helyezés 5 perc alatt

1. **Telepítés** – válassza ki alább a platformot.
2. **Az irányítópult megnyitása** böngészőben, általában a `http://localhost:8787` címen (vagy
   telefonról a `http://<that-computer's-IP>:8787` címen).
3. **Irányítópult-jelszó beállítása**, majd **bejelentkezés a Lymow-fiókkal** – ugyanazzal az
   e-mail-címmel és jelszóval (vagy Google-fiókkal), amelyet a hivatalos Lymow-alkalmazásban használ.
4. **Hagyja futni.** Az ütemezés, a biztonsági védelmek és az előzmények rögzítése mind *a
   számítógépről* fut. A böngészőlapnak **nem** kell nyitva maradnia – a programnak viszont
   futnia kell. Minden telepítő be tudja állítani folyamatosan futó háttérszolgáltatásként.

Teljes útmutató: **[Első indítás és bejelentkezés](First-Run-and-Sign-In-hu)**

---

## Telepítési útmutatók

| Platform | Útmutató | Mit kell letölteni |
|---|---|---|
| 🪟 **Windows 10/11** | **[Telepítés Windowsra](Install-Windows-hu)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel vagy Apple Silicon) | **[Telepítés macOS-re](Install-macOS-hu)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Telepítés Linuxra](Install-Linux-hu)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (bármely OS, NAS, Pi) | **[Telepítés Dockerrel](Install-Docker-hu)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[A HA-alkalmazás (bővítmény) telepítése](Install-Home-Assistant-hu)** | Alkalmazásbolt-tároló |

Továbbá: **[Frissítés](Updating-hu)** · **[Eltávolítás](Uninstalling-hu)**

---

## Flottamód (v2)

Két vagy több fűnyíró működtetése egyként: **[Flottamód](Fleet-Mode-hu)** — helyszínek, a flottatérkép, flottavezérlők, fűnyírónkénti lapok, a flottanaptár, a kamerarács és a beállítások küldése.

## Használat – az öt lap

Az irányítópultnak öt lapja van. Mindegyiknek külön oldala van itt:

| Lap | Mi található rajta |
|---|---|
| 📊 **[Áttekintés](Overview-Tab-hu)** | Élő állapot, a térkép, rétegek, valamint a Nyírás / Szünet / Dokkolás vezérlők |
| 📷 **[Távirányító](Remote-Tab-hu)** | Élő kamera, kézi vezetés, késforgatás, LED, 4G be/ki |
| 🗓️ **[Naptár és ütemezés](Calendar-and-Scheduling-hu)** | Nyírási előzménynaptár, frissesség és az ütemező |
| 📜 **[Részletes adatok](Advanced-Data-Tab-hu)** | Eseménynapló, diagnosztika, RTK-naplók, exportálás |
| ⚙️ **[Beállítások](Settings-Tab-hu)** | Biztonsági védelmek, térképmentések, fiók, éjszakai fény, **időzóna**, mértékegységek, távoli elérés |

## Mélyebbre

- **[A nyírási beállítások magyarázata](Cutting-Settings-Explained-hu)** – magasság, sebesség, minta,
  nyírási sorrend, sávtávolság, és az az egyetlen szabály, amely eldönti, hogy egy beállítás zónánkénti vagy globális.
- **[Térképek, zónák és mentések](Maps-Zones-and-Backups-hu)** – zónák átnevezése, nyírás két térképen,
  mentés és visszaállítás, térkép másolása egy második fűnyíróra.
- **[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)** – holtterek felderítése, az RTK-bázis
  elhelyezése és a véletlenszerű kiesések automatikus elkapása.
- **[Biztonsági védelmek és automatikus helyreállítás](Safety-Guards-and-Auto-Recovery-hu)** – mi
  szünetelteti a fűnyírót, mi törli a hibákat automatikusan, és mit nem tesz meg szándékosan.
- **[Távoli elérés és a telefon](Remote-Access-and-Phone-hu)** – az állandó hivatkozás, a QR-kód,
  és hogyan kerül alkalmazásként a kezdőképernyőre.

## 📖 Beépített szójegyzék

Az alkalmazás minden kifejezését **maga az alkalmazás** magyarázza el – koppintson a verziószám melletti
**📖** ikonra. Lapok szerint csoportosított, kereshető, minden rövidítést kiír, elmagyarázza az egyes
beállítások lehetőségeit, és lefedi mind a 113 fűnyíró-hibakódot és figyelmeztetést. Mindig azon a lapon
nyílik meg, amelyet éppen néz.

## Ha valami nem stimmel

- **[Hibaelhárítás](Troubleshooting-hu)** – itt érdemes kezdeni.
- **[GYIK](FAQ-hu)** – a leggyakrabban felmerülő kérdések.
- **[Hibák és biztonsági problémák bejelentése](Reporting-Bugs-and-Security-hu)** – hogyan jelentsen,
  és mit ne tegyen közzé soha nyilvánosan.
- **[Kiadási előzmények](Release-History)** – mi változott, a legújabb elöl.

---

## ☕ Támogatás

Ha a Toolkit hasznosnak bizonyul, a fejlesztését itt lehet támogatni:
**<https://ko-fi.com/lymow_toolkit>**.

Ingyenes, és az is marad – az adományokat köszönettel fogadjuk, de sosem várjuk el.

## Közösség

👉 **Facebook-csoport:** https://www.facebook.com/share/g/1Jc7YfPStf/

A kérdések, funkcióötletek és a „nálatok is előfordult?” típusú beszélgetések helye ott van. A hibabejelentéseket
jobb [issue-ként](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) beküldeni.

## Köszönet

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** – a Lymow One Home Assistant-integrációja,
és a mérvadó referencia ahhoz az eszközprotokollhoz, amelyre ez a projekt épül. Hatalmas köszönet a projektnek
és szerzőinek.
