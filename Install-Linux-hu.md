🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Telepítés Linuxra / Ubuntura / Raspberry Pi-re

**Éjjel-nappal futó háttérszolgáltatásként** települ Ubuntun, Debianon, Raspberry Pi OS-en és hasonlókon.
Intel/AMD és ARM gépeken egyaránt működik. Ütemezéshez ez a legjobb felállás, mert az ilyen gép általában
mindig be van kapcsolva.

Inkább konténert használna? Használja a **[Dockert](Install-Docker-hu)** helyette – ugyanaz az alkalmazás.

## 1. Letöltés és kicsomagolás

A **[legújabb kiadásból](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Telepítés

```bash
sudo bash install.sh
```

Ennyi a teljes telepítés. Létrehoz egy helyi Python-környezetet, telepíti a kis **go2rtc** kamerasegédet (az élő
WiFi-kamerához kell), telepíti a háttérszolgáltatást, megnyitja a tűzfalat, opcionálisan letölti a távoli elérés
segédprogramját, majd kiírja a **helyi hivatkozást és egy QR-kódot**.

Minden lépés azt jelenti, ami ténylegesen történt – ha valamit nem sikerült telepíteni, megmondja, és általános
üzenet helyett a valódi hibát mutatja. A kiírt hivatkozást megjelenítés előtt ellenőrzi.

A távoli elérés segédprogramja a háttérben töltődik le, így soha nem tartja fel a telepítést, és amit tett, azt a
`vendor/cloudflared/install.log` fájlba írja. Ha ez a letöltés nem fejeződik be, a Toolkit a következő indításkor
maga telepíti a segédprogramot (v1.46.3 és újabb) – nem kell újratelepíteni.

Biztonságosan újrafuttatható – idempotens, és az újrafuttatás pontosan a frissítés módja.

## 3. Megnyitás

- Ezen a gépen: **http://127.0.0.1:8787**
- Telefonról vagy másik eszközről ugyanazon a WiFi-n: az `install.sh` által kiírt `http://<this-ip>:8787`
  hivatkozás.

Telefonon a **Hozzáadás a kezdőképernyőhöz** funkcióval tegye ki alkalmazásgombként. Ezután kövesse az
**[Első indítás és bejelentkezés](First-Run-and-Sign-In-hu)** oldalt.

## Bejelentkezés Google-fiókkal – asztali gépen *és* fej nélküli szerveren

Az e-mail/jelszavas bejelentkezés mindenhol ugyanúgy, extra lépések nélkül működik. A **„Bejelentkezés
Google-fiókkal”** funkciónak valódi böngészőre van szüksége, amely elkapja a Google válaszát, és az `install.sh`
beállítja azt az esetet, amelyikben éppen van:

- **Ubuntu asztali gép** (a gépnek van grafikus felülete): regisztrál egy bejelentkezés-kezelőt, így a
  Google-bejelentkezés magától befejeződik – kattintás, fiókválasztás, kész. Ezt látja:
  `[2b] Desktop detected — Google sign-in handler registered`.
  Az irányítópult **telefonról vagy másik PC-ről** történő megnyitása is működik: a Toolkit észreveszi, hogy
  a néző nem ezen a gépen van, és a bejelentkezési böngészőt közvetlenül az irányítópulton belül jeleníti meg.
- **Fej nélküli szerver** (Ubuntu Server, asztali környezet nélküli Pi): nincs helyi böngésző, amely elkapná a
  választ, ezért az `install.sh` telepít egy kis gépen futó böngészőt (Chromium), és a „Bejelentkezés
  Google-fiókkal” **közvetlenül az irányítópulton belül** nyílik meg – ott jelentkezik be, és magától
  befejeződik, nincs mit másolni vagy beilleszteni. Ezt látja:
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Ha a Chromium nem telepíthető, a visszakapott cím beillesztésére vált vissza – és szerveren
  **az e-mail/jelszavas bejelentkezés mindezt elkerüli**.

## A szolgáltatás

A telepítő létrehoz egy systemd-szolgáltatást, amely rendszerindításkor elindul, hiba esetén pedig újraindul:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Hagyja futni.** Az ütemezett nyírások, a biztonsági védelmek és az előzmények rögzítése mind erről a gépről
indul – a böngészőlapnak nem kell nyitva lennie, de a szolgáltatásnak futnia kell.

## Beállítási lehetőségek

| Változó | Hatás |
|---|---|
| `LYMOW_PORT=8791` | A figyelt port módosítása – a tűzfalszabály, a kiírt hivatkozás és a szolgáltatás mind követi |
| `LYMOW_NO_REMOTE=1` | A távoli elérés segédprogramjának letöltése kimarad a telepítésből |

Például: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Frissítés

A **v1.44.0** verziótól a Toolkit jelzi, ha új verzió jelent meg, és telepíteni is tudja –
**Beállítások → Frissítések**, vagy a ⚠️ a fejlécben. Kézi frissítéshez töltse le az újabb kiadást, csomagolja ki
a régi mappára/mellé, és futtassa újra a `sudo bash install.sh` parancsot. A bejelentkezést és a mentéseket
újrahasználja. Lásd: **[Frissítés](Updating-hu)**.

## Leállítás

Használja a Toolkit **Leállítás** gombját a Kijelentkezés mellett. Előbb megerősítést kér, mert amíg a Toolkit
ki van kapcsolva, semmi nem figyeli a fűnyírót.

Fej nélküli szerveren ne feledje, hogy az újraindításhoz terminál- vagy SSH-hozzáférés kell:

```bash
sudo systemctl start lymow
```

A gép újraindítása is elindítja – a leállítás nem tiltja le a szolgáltatást.

## Eltávolítás

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Lásd: **[Eltávolítás](Uninstalling-hu)**.

## Gond van?

- **A `localhost` címen elérhető, de más eszközökről elutasítja** → tűzfal. Ellenőrizze a
  `sudo ufw status verbose` paranccsal; ha a 8787 nincs engedélyezve:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (A 8788-as port, UDP + TCP, a WiFi-kamera képét viszi a hálózat többi PC-jén futó böngészőkhöz.)
- **Egyáltalán nem érhető el** → ellenőrizze a `sudo systemctl status lymow` és a
  `sudo journalctl -u lymow -n 50` parancsokkal.

Bővebben: **[Hibaelhárítás](Troubleshooting-hu)**.
