🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Eltávolítás

Minden platform elkülöníti **a program eltávolítását** az **adatok törlésétől** (bejelentkezés, térképmentések, beállítások, előzmények). A program eltávolítása szándékosan érintetlenül hagyja az adatokat, így egy újratelepítés ott folytatja, ahol abbahagyta. Az adatok törlése egy tudatos, külön lépés – és **visszavonhatatlan**.

> **A Toolkit eltávolítása nem érinti a fűnyírót.** A térképek, a zónák és a fűnyíró saját
> beállításai a fűnyírón és a Lymow-fiókban vannak tárolva. Az *a Toolkitben* létrehozott ütemezések
> leállnak, mert a számítógépről futnak – de a hivatalos Lymow-alkalmazásban létrehozott
> bármely ütemezést ez nem érinti.

## Windows

1. Beállítások → **Alkalmazások** → **Lymow Toolkit** → **Eltávolítás**.

Ez leállítja és eltávolítja a `LymowToolkit` szolgáltatást, a programfájlokat, a parancsikonokat és a
tűzfalszabályt.

2. Az adatok törléséhez is – **visszavonhatatlan**:

```
C:\ProgramData\Lymow
```

Törölje azt a mappát. Az eltávolító szándékosan megőrzi.

## macOS

A **v1.44.0**-tól a macOS telepít egy háttérszolgáltatást és egy asztali alkalmazást, így az eltávolításhoz
`sudo` szükséges – és a **valódi telepítési mappából** kell futtatni, amely `/usr/local/lymow-toolkit`, ha
az telepítő telepítés közben ide helyezte át magát.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Ezután törölje magát a telepítési mappát.

Az `uninstall.sh` kihagyása helyben hagyja a háttérszolgáltatást: úgy van beállítva, hogy újraindítsa magát,
így minden indításkor újra megpróbálna elindulni egy már törölt mappából.

A **korábbi verziókban** (v1.44.0 előtt) nem volt szolgáltatás – a `bash uninstall.sh` `sudo` nélkül
is elegendő volt, és csak törölni kellett a `lymow-mac` mappát.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Ezután távolítsa el a `lymow-ubuntu` mappát, ha teljesen meg szeretne szabadulni tőle.

## Docker

Állítsa le és távolítsa el a konténert az általa készített képekkel együtt:

```bash
docker compose down --rmi all
```

A **`./data`** mappát ez nem érinti. A mentett bejelentkezés, a térképek és a beállítások törléséhez is –
**visszavonhatatlan**, és a `docker compose down` szándékosan *nem* teszi meg helyette:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

A teljesen tiszta kezdéshez törölje a gyorsítótárazott build-rétegeket is:

```bash
docker builder prune
```

## Home Assistant

A Lymow Toolkit alkalmazás oldalán kattintson az **Uninstall** gombra. Ez az alkalmazást és az adatait együtt távolítja el.

A tároló nyomon követésének leállításához is: **Settings → Apps → Install app → ⋮ → Repositories** →
távolítsa el a `https://github.com/AppGuy77/lymow-toolkit-v2-beta` címet.

*(A Home Assistant 2026.2 átnevezte az **Add-ons** menüt **Apps**-ra. Régebbi verzióban ez a menü
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Előzetes biztonsági mentés

Ha bármi esély van rá, hogy visszatér, az érdemes megmenteni a **térképmentéseket**. A
**[Beállítások](Settings-Tab-hu)** → Térképek részben az **Aktuális térkép mentése** gombbal mentsen minden térképről egy felhő-visszaállítási pontot,
mielőtt bármit törölne — ezek a fiókján maradnak és később visszaállíthatók,
akár egy új telepítésbe is. Lásd: **[Térképek, zónák és mentések](Maps-Zones-and-Backups-hu)**.
