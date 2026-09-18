🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Telepítés macOS-re

**Apple Silicon** (M-sorozat / A-sorozat) és **Intel** Maceken egyaránt működik.

## 1. Letöltés és kicsomagolás

A **[legújabb kiadásból](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
töltse le a **`lymow-mac-vX.Y.Z.tar.gz`** fájlt, és csomagolja ki (dupla kattintással vagy a `tar xzf`
paranccsal). Egy `lymow-mac` mappát kap.

## 2. Telepítés

Nyissa meg a **Terminált**, lépjen be a mappába a `cd` paranccsal, és futtassa:

```bash
sudo bash install.sh
```

### Miért kell ehhez `sudo`

Senkinek sem szabad ok nélkül rendszergazdai jogot adni, ezért itt a pontos indok.

A macOS-nek van egy **Helyi hálózati hozzáférés** nevű adatvédelmi funkciója, amely megakadályozza, hogy az
alkalmazások jóváhagyás nélkül kommunikáljanak a saját hálózat többi eszközével. A fűnyíró élő kamerája pontosan
ilyen: közvetlen kapcsolat erről a Macről a WiFi-n lévő fűnyíróhoz.

A macOS ezt a jóváhagyást csak bizonyos kapcsolattípusoknál *kéri*, és a kamera nem tartozik ezek közé.
Közönséges háttéralkalmazásként telepítve a Toolkit fűnyíró felé irányuló kapcsolatát a rendszer még azelőtt
elutasítja, hogy elhagyná a Macet – **„No route to host”** hibaként jelenik meg –, és a Rendszerbeállításokban
nincs semmi, amit be lehetne kapcsolni. A kamera így egy tökéletesen működő hálózaton is örökre hibázik.

A `sudo`-val telepített háttérszolgáltatásokra ez a korlátozás nem vonatkozik. Ez a teljes indok.

A `sudo` **kizárólag** a háttérszolgáltatás (a `/Library/LaunchDaemons` mappába) és az asztali alkalmazás
telepítéséhez kell. Semmi nem kerül elküldésre sehová, más szoftver nem települ rendszerszinten, és a
`sudo bash uninstall.sh` mindent eltávolít.

### Előfordulhat, hogy átköltözteti magát – ez szándékos

Ha a **Letöltések**, az **Íróasztal** vagy a **Dokumentumok** mappába csomagolta ki, a telepítő átmásolja magát a
`/usr/local/lymow-toolkit` mappába, és onnan folytatja. A macOS még root jogosultsággal is tiltja, hogy a
háttérszolgáltatások ezekből a mappákból olvassanak, így az oda telepített Toolkit soha nem tudna elindulni.
A telepítő jelzi, amikor költözik. Ezután a valódi telepítés ott él, a kicsomagolt példány pedig törölhető.

A telepítő letölti a kis **go2rtc** kamerasegédet is (az élő WiFi-kamerához kell), valamint egy támogatott
**Pythont**, ha a Macen nincs ilyen. Semmi más nem települ rendszerszinten.

## 3. Megnyitás

A Toolkit **már fut** – rendszerindításkor elindul, és újraindítja magát, ha leáll, ugyanúgy, mint a
Windows- és a Linux-verzió.

Kattintson duplán az Íróasztalon lévő **Lymow Toolkit** ikonra. Megnyitja a **http://127.0.0.1:8787** címet,
és ha a szolgáltatás le van állítva, előbb elindítja. Ezután kövesse az
**[Első indítás és bejelentkezés](First-Run-and-Sign-In-hu)** oldalt.

**iPhone-ról/iPadről** ugyanazon a WiFi-n használja az `install.sh` által kiírt `http://<your-Mac's-IP>:8787`
hivatkozást, majd az alkalmazáson belüli QR → **Hozzáadás a kezdőképernyőhöz** funkcióval tegye ki
alkalmazásgombként. (Az IP-cím itt található:  → Rendszerbeállítások → Wi-Fi → Részletek.) Ha a macOS
engedélyt kér a bejövő kapcsolatokhoz, kattintson az **Engedélyezés** gombra.

## Leállítás

Használja a Toolkit **Leállítás** gombját a Kijelentkezés mellett. Előbb megerősítést kér, mert amíg a Toolkit
ki van kapcsolva, semmi nem figyeli a fűnyírót – nincs riasztás, nincs automatikus folytatás, nincs biztonsági
automatikus szünet.

Újraindítani az Íróasztalon lévő **Lymow Toolkit** alkalmazással lehet. A Mac újraindítása is elindítja;
a leállítás nem tiltja le.

## Bejelentkezés Google- vagy Apple-fiókkal

Az e-mail-címes és jelszavas bejelentkezés egyszerűen működik. A **„Bejelentkezés Google-fiókkal”** és a **„Bejelentkezés Apple-lel”**
funkcióhoz böngésző kell, amely elkapja a bejelentkezési választ, és ezt az `install.sh` beállítja:

- Készít egy kis segédalkalmazást – **„Lymow Sign-In.app”**, közvetlenül a Macen, telepítés közben –, amely
  elkapja a választ. Első alkalommal a böngésző engedélyt kér a **„Lymow Sign-In”** megnyitásához: engedélyezze,
  és jelölje be a **Mindig engedélyezés** lehetőséget, hogy soha többé ne kérdezzen.
  Az `install.sh` ezt írja ki: `[2b] macOS — Google/Apple sign-in handler registered`.
- Az irányítópult **telefonról vagy másik számítógépről** történő megnyitása is működik: a Toolkit észreveszi,
  hogy nem magán a Macen van, és a bejelentkezési böngészőt közvetlenül az irányítópulton belül jeleníti meg.

Részletesebben: **[Első indítás és bejelentkezés](First-Run-and-Sign-In-hu)**.

## Opcionális: kattintható alkalmazásikon

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Nyissa meg a `.dmg` fájlt, és húzza az alkalmazást az Alkalmazások mappába.

## Folyamatos futás

A **v1.44.0** verziótól a macOS-en is háttérszolgáltatásként fut, ugyanúgy, mint Windowson és Linuxon.
Rendszerindításkor elindul, újraindítja magát, ha leáll, és nem kell hozzá nyitott Terminál-ablak. Ez azért
fontos, mert **az ütemezett nyírások és a biztonsági védelmek csak addig működnek, amíg a Toolkit fut**.

A v1.44.0 előtt csak addig futott, amíg egy Terminál-ablak nyitva maradt, és újraindítás után soha nem tért
vissza, így a felügyelet figyelmeztetés nélkül leállt. Régebbi verzió esetén a frissítés ezt megoldja.

A Macnek ébren kell maradnia a folyamatos figyeléshez. Ha a Mac elalszik, érdemes inkább egy folyamatosan
bekapcsolt gépen futtatni: Raspberry Pi-n, NAS-on vagy Home Assistanton. Lásd:
**[Telepítés Dockerrel](Install-Docker-hu)** és
**[A HA-alkalmazás (bővítmény) telepítése](Install-Home-Assistant-hu)**.

Megjegyzendő, hogy a Toolkitnek már nem kell a fűnyíróval azonos hálózaton lennie – az ingyenes WiFi-kamera
útvonalát kivéve minden a felhőn keresztül fut. Hogy ez mit jelent a kamera adatforgalmára nézve, lásd:
**[Távirányító lap](Remote-Tab-hu)**.

## Követelmények

Csak macOS és internetkapcsolat. A Toolkitnek **Python 3.10 vagy újabb** és a **go2rtc** kamerasegéd kell;
az `install.sh` megtalálja őket, ha megvannak, és letölti, ha nincsenek – semmi nem települ rendszerszinten,
és sosem kell semmit külön beszerezni.

(Az Apple Python 3.9-et szállít, ami túl régi. A telepítő ezt észreveszi, és egy támogatott verziót tölt le a
saját mappájába, ahelyett hogy a rendszerhez nyúlna.)

Az otthonon kívüli hivatkozáshoz egy kis segédprogram kell, amely ugyanígy töltődik le – a háttérben, és amit
tett, azt a `vendor/cloudflared/install.log` fájlba írja. Ha ez a letöltés nem fejeződik be, a Toolkit a
következő indításkor maga telepíti (v1.46.3 és újabb), így a távoli elérés miatt sosem kell újratelepíteni.
Lásd: **[Távoli elérés és telefon](Remote-Access-and-Phone-hu)**.

Inkább konténert használna? Használja a **[Docker](Install-Docker-hu)** letöltést helyette.

## Frissítés

A v1.44.0 verziótól a Toolkit jelzi, ha új verzió jelent meg, és telepíteni is tudja –
**Beállítások → Frissítések**, vagy a ⚠️ a fejlécben. Kézi frissítéshez töltse le az újabb `lymow-mac` kiadást,
és futtassa újra a `sudo bash install.sh` parancsot; a bejelentkezést és a mentéseket újrahasználja.
Lásd: **[Frissítés](Updating-hu)**.

## Eltávolítás

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

A valódi telepítési mappából futtassa – ez a `/usr/local/lymow-toolkit`, ha a telepítő odaköltöztette magát.
A fájlok mellett a háttérszolgáltatást és az asztali alkalmazást is eltávolítja.

Lásd: **[Eltávolítás](Uninstalling-hu)**.
