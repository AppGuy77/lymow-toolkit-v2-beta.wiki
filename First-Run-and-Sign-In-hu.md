🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Első indítás és bejelentkezés

**Két külön bejelentkezés** van, és ezek összekeverése a leggyakoribb zavar az első indításkor:

1. **Irányítópult-jelszó** – ezt az első indításkor találja ki. A Toolkit saját weboldalát védi, mert az oldal
   elérhető a hálózatról.
2. **A Lymow-fiók** – ugyanaz az e-mail-cím és jelszó (vagy Google- vagy Apple-fiók), amelyet a hivatalos
   Lymow-alkalmazásban használ. Ettől látja és vezérli a Toolkit a fűnyírót.

## 1. lépés – Az irányítópult megnyitása

| Hová telepítette | Cím |
|---|---|
| Windows | `http://localhost:8787` (vagy az asztali parancsikon) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, vagy az `install.sh` által kiírt hivatkozás |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** a bővítmény oldalán |

Telefonról vagy másik számítógépről a `http://<that-computer's-IP>:8787` címet használja.

## 2. lépés – Az irányítópult-jelszó beállítása

Az első indításkor jelszó létrehozását kéri. Válasszon **erőset** – ez az egyetlen, ami a fűnyíró és bárki más
között áll, aki eléri azt a címet, és ez védi az otthonon kívüli hivatkozást is, ha később bekapcsolja.

Ezután abban a böngészőben bejelentkezve marad; nem kell folyton beírni.

**Hogyan tárolódik.** A jelszó soha nem kerül szövegként mentésre. 600 000 kör PBKDF2-HMAC-SHA256-on megy át
véletlenszerű sóval, és csak az eredmény marad meg – a saját gépen, egy olyan fájlban, amelyet a telepítő soha
nem szállít. Régebbi verzióról frissítve a meglévő jelszó továbbra is működik; a következő bejelentkezéskor
automatikusan újra biztonságossá válik.

**Zárolás hibás jelszó után.** Öt sikertelen próbálkozás 15 percre kizárja az adott eszközt, és a bejelentkezési
képernyő visszaszámolja a hátralévő próbálkozásokat. Szándékosan **eszközönként** működik: ha valaki találgatni
kezd az otthonon kívüli hivatkozáson, ő kizáródik, miközben otthonról továbbra is normálisan be lehet
jelentkezni. A zárolás túléli a Toolkit újraindítását, így ki-be kapcsolással nem törölhető.

**Elfelejtette?** Használja az *Elfelejtette a jelszót?* hivatkozást a bejelentkezési képernyőn – lásd:
[Hibaelhárítás](Troubleshooting-hu). Törli az irányítópult-jelszót, és kijelentkezteti a Toolkitet a Lymow-fiókból,
hogy egy idegen ne juthasson a fűnyíróhoz pusztán egy új jelszóval.

## 3. lépés – Bejelentkezés a Lymow-fiókkal

Válassza ki a **régiót**, és jelentkezzen be. A régiónak meg kell egyeznie azzal, amelyben a Lymow-fiók
létrejött:

- **USA**
- **Európa**
- **Sydney**
- **Hongkong**

> **Nem jelenik meg a fűnyíró?** Tízből kilencszer rossz a régió. Használja a fejléc **Kijelentkezés**
> gombját, és jelentkezzen be újra egy másikkal.

### E-mail-cím és jelszó

Mindenhol működik, extra lépések nélkül. A legegyszerűbb lehetőség, különösen fej nélküli szerveren.

### Bejelentkezés Google-fiókkal

Windowson, macOS-en, Linuxon, Dockerben és a Home Assistant-bővítményben támogatott. Hogy miként fejeződik be,
az attól függ, hol ül éppen:

- **A Toolkitet futtató számítógépnél** – megnyílik egy bejelentkezési ablak, kiválasztja a Google-fiókot, és
  magától befejeződik. Az ablak **magától bezárulhat** abban a pillanatban, amikor a Google visszaadja a
  vezérlést; ez normális. Térjen vissza a Toolkit lapjára, és be van jelentkezve.
- **Telefonról vagy másik számítógépről nézve** – a bejelentkezési böngésző **a Toolkit gépén** fut, és
  az irányítópultra közvetítődik. Két dologra kell számítani:
  - A telefon **jelszókezelője nem tölti ki automatikusan**, mert a böngésző nem a telefonon van. Legyen kéznél a
    Google-jelszó, hogy egyszer be lehessen írni.
  - Minden más magától befejeződik – nincs mit másolni vagy beilleszteni.

### Bejelentkezés Apple-lel *(v2.5)*

Azokhoz a Lymow-fiókokhoz, amelyek Apple-fiókok. Mindenhol működik, ahol a Google-bejelentkezés is – Windowson,
macOS-en, Linuxon, Dockerben és a Home Assistant-bővítményben –, és ugyanúgy fejeződik be:

- **A Toolkitet futtató számítógépnél** – az Apple bejelentkezési oldala a saját böngészőben nyílik meg. Adja meg az
  Apple-fiók e-mail-címét és jelszavát, majd azt a 6 jegyű kódot, amelyet az Apple az iPhone-on, iPaden vagy
  Macen mutat. Az Apple saját **Bejelentkezés iPhone-nal** lehetősége is elérhető itt.
- **Telefonról vagy másik számítógépről nézve** – a bejelentkezési oldal **a Toolkit gépén** fut, és az
  irányítópultra közvetítődik. Jelentkezzen be az Apple-fiók e-mail-címével és jelszavával, valamint a 6 jegyű
  kóddal; **a „Bejelentkezés iPhone-nal” ott nem érhető el**, mert ahhoz a böngészőnek kell az iPhone melletti
  eszköznek lennie, ez pedig nem az. A telefon jelszókezelője sem tölti ki automatikusan – legyen kéznél a
  jelszó, hogy egyszer be lehessen írni.

### Maradjon bejelentkezve *(v1.49)*

A Lymow-bejelentkezés élettartamát a Lymow saját felhője szabja meg – körülbelül egy hónap –, és a Toolkitben
semmi nem hosszabbíthatja meg. Amikor lejár, a Toolkit ezt írja: **„A token lejárt, jelentkezzen be újra.”**, és
ismét ezt a képernyőt mutatja, az e-mail-címmel és a régióval már kitöltve. A fűnyíró, a térképe, a zónák és
minden beállítás érintetlen marad, és a mentett otthonon kívüli hivatkozás is tovább működik, így bárhonnan be
lehet jelentkezni.

Hogy ez egyáltalán ne forduljon elő, jelölje be a **Maradjon bejelentkezve** lehetőséget bejelentkezés előtt.
A Toolkit ezután magától újra bejelentkezik. Ehhez a Lymow-jelszót azon a számítógépen elmenti, ezért előbb
megerősítést kér, és elmondja, mi védi ott:

- **Windowson és macOS-en** az operációs rendszer saját védelmére bízza.
- **Minden más esetben, az összes Raspberry Pi-t is beleértve**, az adott gép hardveréhez köti – egy lemásolt
  SD-kártya, egy lemásolt mappa vagy egy mentés másik gépen semmit nem nyit meg.

Alapból ki van kapcsolva. A mentett jelszó eltávolításához a következő bejelentkezéskor vegye ki a jelölést,
vagy használja a **Kijelentkezés** gombot. **Google- és Apple-fiókkal nem használható** – nincs menthető jelszó, ezért a
Google és az Apple körülbelül havonta újra kérdez.

Amit bárki, akinek teljes hozzáférése van ahhoz a számítógéphez, el tud olvasni, azt futás közben el is
olvashatja; ez minden magától bejelentkező alkalmazásra igaz, a hivatalos Lymow-alkalmazást is beleértve. Amit ez
megakadályoz, az az, hogy a fájlok másolata máshol is használható legyen.

A platformspecifikus részletek az egyes telepítési útmutatókban vannak: **[Windows](Install-Windows-hu)** ·
**[macOS](Install-macOS-hu)** · **[Linux](Install-Linux-hu)** · **[Docker](Install-Docker-hu)** ·
**[Home Assistant](Install-Home-Assistant-hu)**.

## 4. lépés – A fűnyíró kiválasztása

Ha a fiókhoz csak **egy** fűnyíró tartozik, a Toolkit automatikusan csatlakozik hozzá. Több esetén válassza ki
a fejlécben – legközelebb **az utoljára használt fűnyíróval** nyílik meg.

> **Több fűnyíró biztonsága:** fűnyíróváltáskor a Toolkit a *„A fűnyíró aktuális térképének
> betöltése…”* feliratot mutatja, amíg annak a fűnyírónak a saját élő térképe meg nem érkezik. Ez szándékos – így
> lehetetlen parancsot küldeni a rossz fűnyíró térképe alapján, amitől egy robot elveszíthetné
> a pozícióját.

## 5. lépés – Bemelegedés

A **Naptár** és a **Frissesség** térkép a *valódi* nyírási előzményeket olvassa a Lymow-felhőből, oldalanként,
plusz minden nyíráshoz a részletes adatokat. A Toolkit a csatlakozás pillanatában elkezdi bemelegíteni
mindkettőt, így általában készen állnak, mire megnyitja őket – de első megnyitáskor vagy lassú kapcsolaton
rövid várakozásra kell számítani. Utána gyorsítótárazva van, és a futva hagyott Toolkit melegen tartja.

## 6. lépés – Beállítás a valódi használathoz

Ésszerű első kör:

1. **[Beállítások](Settings-Tab-hu)** → állítsa be a mértékegységeket (Angolszász/Metrikus), majd az **Időzónát**
   (külön szakasz) – arra a zónára, amelyben a **fűnyíró** van. Ez határoz meg minden időpontot, amelyet a
   Toolkit megjelenít, és minden időpontot, amelyre cselekszik: naplók, nyírási naptár, ütemezések, éjszakai
   fény és automatikus frissítések.
2. **[Beállítások](Settings-Tab-hu)** → kapcsolja be a kívánt **[biztonsági védelmeket](Safety-Guards-and-Auto-Recovery-hu)**.
   A legtöbben ezért a funkcióért telepítik a Toolkitet.
3. **[Áttekintés](Overview-Tab-hu)** → nyissa meg a **Nyírási beállítások** panelt, és ellenőrizze a
   **[nyírási beállításokat](Cutting-Settings-Explained-hu)**.
4. **[Naptár](Calendar-and-Scheduling-hu)** → állítson be egy ütemezést.
5. **[Távoli elérés és a telefon](Remote-Access-and-Phone-hu)** → olvassa be a QR-kódot, és tegye a
   kezdőképernyőre.

## Az egyetlen megjegyzendő szabály

**A Toolkit csak addig működik, amíg fut.** Az ütemezés, a biztonsági automatikus szünet és a hibák
helyreállítása, a hőtérképek és az előzmények rögzítése mind *a számítógépen* történik, nem a fűnyírón.
A böngészőlapnak **nem** kell nyitva lennie – a programnak viszont futnia kell. Windowson és Linuxon a telepítők
folyamatosan futó háttérszolgáltatásként állítják be; macOS-en a `./lymow` fut tovább; Dockerrel és Home
Assistanttal a konténer gondoskodik róla.

## Elakadt?

A **[Hibaelhárítás](Troubleshooting-hu)** lefedi a nem elérhető oldalt, a rossz régiót, a listából hiányzó fűnyírót
és az „egy másik alkalmazás használja ezt a fiókot” üzenetet.


## Kétlépcsős azonosítás az első indításkor

Az **Alkalmazásjelszó létrehozása** képernyőn van egy **Kétlépcsős azonosítás bekapcsolása** kapcsoló (v1.51.0). Kapcsolja be, és a hitelesítő alkalmazás QR-kódos beállítása közvetlenül a jelszó beállítása után lefut – a teljes útmutatót, a helyreállítási kódokkal együtt, lásd: **[Kétlépcsős azonosítás](Two-Factor-Authentication-hu)**.
