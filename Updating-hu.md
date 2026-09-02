🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Frissítés

A **v1.44.0** verziótól a Toolkit jelzi, ha új verzió jelent meg, és Windowson, macOS-en és Linuxon
telepíteni is tudja. Docker és Home Assistant esetén megjelenik az értesítés, a frissítés pedig a megszokott
módon történik.

**Az adatok mindig megmaradnak.** A bejelentkezés, a térképmentések, a beállítások, az előzmények, a hőtérképek és a
lenyírt terület festése minden platformon minden frissítést túlél. Soha nem kell újra bejelentkezni vagy
újraépíteni az ütemezéseket.

Hogy az egyes verziókban mi változott, lásd: **[Kiadási előzmények](Release-History)**.

## Béta csatorna

A béta build csak ebből a tárolóból származó újabb bétákra frissül; a stabil eszköztár sosem kínál bétát. A béta elhagyásához telepítse a stabil eszköztárat innen: https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — az adatai megmaradnak. Home Assistant: a béta külön bővítmény (lásd [Béta](Beta-hu)).

## A frissítési értesítés

Villogó **⚠️** jelenik meg a fejlécben a **📖** mellett, ha új verzió érhető el. Kattintson rá, hogy lássa, mi
változott, majd **Frissítés most** (Windows, macOS, Linux).

Látni fogja, ahogy leáll, telepít és visszatér – az oldal magától újratöltődik, amikor kész. Körülbelül egy
percet vesz igénybe.

**Soha nem frissít, amíg a fűnyíró dolgozik.** Ha a fűnyíró nyír, szünetel, dokkol vagy visszatér, a frissítés
megvárja, amíg a töltőállomáson vagy tétlen lesz. A nyírás közben esedékes automatikus frissítés elhalasztódik,
nem marad ki.

## Beállítások → Frissítések

| Beállítás | Mit csinál |
|---|---|
| **Frissítések keresése** | Azonnali ellenőrzés a következő ütemezett ellenőrzés megvárása helyett |
| **Milyen gyakran** | Óránként, naponta, hetente, havonta – vagy soha |
| **Frissítések automatikus telepítése** | Alapból ki. A választott időpontban telepít |
| **Telepítés ekkor** | Az automatikus telepítés napszaka – olyat válasszon, amikor a fűnyíró általában a töltőállomáson van |
| **Visszalépési verzió** | Visszatérés egy korábbi verzióra |

**A „Telepítés ekkor” a [Toolkit időzónáját](Settings-Tab-hu) használja, nem a futtató gép óráját.** A v1.45.0 előtt
a gazdagép óráját használta, így egy UTC-re állított NAS-on vagy szerveren a „3:00” egészen mást jelentett.
Előbb az időzónát állítsa be.

Csak valódi kiadásokat ajánl fel. Tesztbuildeket (`-inc` verziók) soha nem hirdet.

## Visszalépés

A **Beállítások → Frissítések → Visszalépési verzió** egy korábbi verziót telepít.

**Csak a v1.44.0 és újabb verziókra lehet visszalépni.** A korábbi kiadásokban nincs frissítő, így egy ilyenre
visszalépve nem maradna más frissítési lehetőség, mint a kézi újraletöltés. A választó nem ajánlja fel őket.

A lista üres, amíg nincs verzió, amelyre visszalépni lehet – friss telepítésen ez normális, és az oldal ezt ki is
írja, ahelyett hogy elrejtené a lehetőséget.

A visszalépés kockázatosabb, mint az előrelépés: egy újabb verzió tudja olvasni a régebbi beállításokat, de egy
régebbi verzió sosem látott semmi újabbat. Csak akkor lépjen vissza, ha egy új verzió ténylegesen problémát
okozott.

## Windows

Használja a **Frissítés most** gombot, vagy töltse le az újabb **`.msi`** fájlt, és futtassa. Egyszerűen a
meglévőre telepít – bármelyik verzió bármelyik másikra –, és rendet rak maga után. A szolgáltatás magától
újraindul, és a tálcaikon visszatér.

Régi **`.exe`** telepítésről vált? Előbb távolítsa el a Beállítások → Alkalmazások alatt, majd telepítse az
`.msi`-t.

**Lemezterület.** A v1.46.1-ig minden gép, amely valaha frissített, megőrizte az utoljára használt telepítőt –
körülbelül **143 MB** a telepítési naplóval együtt –, és semmi nem távolította el. A v1.46.2-től mindkettő
törlődik, amint a frissítés megérkezett, és ami már korábban ott maradt a gépen, azt a következő indítás
kitakarítja. Egy sikertelen frissítés egy hétig megőrzi a telepítőjét és a naplóját, hogy a hiba még
diagnosztizálható legyen. A **Programok hozzáadása vagy eltávolítása** alatt mutatott méret is helyes már;
korábban jóval nagyobbat jelzett a ténylegesen telepítettnél.

## macOS

Használja a **Frissítés most** gombot. Kézi frissítéshez töltse le az újabb `lymow-mac` kiadást, és futtassa:

```bash
sudo bash install.sh
```

A v1.44.0-tól `sudo` szükséges – hogy miért, lásd: **[Telepítés macOS-re](Install-macOS-hu)**.

## Linux / Ubuntu / Raspberry Pi

Használja a **Frissítés most** gombot, vagy töltse le az újabb `lymow-ubuntu` kiadást, csomagolja ki, és futtassa
újra:

```bash
sudo bash install.sh
```

Idempotens – újrahasználja a bejelentkezést és a mentéseket, frissíti az alkalmazást, és újraindítja a
szolgáltatást.

## Docker

A Toolkit megmutatja az értesítést, de egy konténer nem cserélheti le önmagát – ehhez a Docker socket elérése
kellene, ami a gazdagépen root. A szokásos módon frissítse:

```bash
docker compose pull
docker compose up -d
```

### Frissítés v1.44.0-nál régebbi verzióról – ezt egyszer kell megtenni

A régebbi telepítések **a saját gépen építik a képet** az előre elkészített letöltése helyett, így náluk a
`docker compose pull` nem csinál semmit, és minden frissítés nulláról épít újra.

Cserélje le a `docker-compose.yml` fájlt az új `lymow-docker` letöltésben lévőre, vagy módosítsa a build sort
saját kezűleg:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Ezután `docker compose pull && docker compose up -d`. Ettől kezdve a frissítés egy letöltés.
A `./data` mappa – bejelentkezés, beállítások, térképmentések – érintetlen marad.

**Automatikus frissítéshez** futtassa mellette a [Watchtowert](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

A `./data` mappát mindez nem érinti.

## Home Assistant

A Home Assistant **Update** gombot mutat a bővítmény oldalán, ha új verzió jelent meg. Kattintson rá – ennyi az
egész folyamat.

**Automatikus frissítéshez** kapcsolja be az **Auto update** lehetőséget ugyanazon a bővítményoldalon. A mellette
lévő **Watchdog** újraindítja a bővítményt, ha valaha leállna – felügyelt fűnyíró mellett érdemes bekapcsolva
tartani.

A bővítmények frissítése a Supervisor dolga, amely már tudja, hogyan tegye ezt biztonságosan, ezért a Toolkit
nem próbálja maga elvégezni.

## Honnan tudom, melyik verzión vagyok?

Az irányítópult fejlécében látható. Ha valaha **0.0.0** olvasható, valami hiba történt a telepítéssel – jelezze
egy [hibabejelentésben](Reporting-Bugs-and-Security-hu).

## Érdemes frissíteni?

Általában igen – a legtöbb kiadás olyan hibákat javít, amelyekbe a felhasználók a gyakorlatban belefutottak, és
a [változásnapló](Release-History) közérthetően van megírva, így látható, hogy egy javítás érinti-e Önt.
Hibabejelentéshez és biztonsági javításokhoz csak a legújabb verzió támogatott.
