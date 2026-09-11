🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Odinstalace

Na každé platformě je **odebrání programu** odděleno od **smazání vašich dat** (přihlášení, zálohy
map, nastavení, historie). Odebrání programu vaše data záměrně ponechá, takže po
opětovné instalaci navážete tam, kde jste skončili. Smazání dat je záměrný, samostatný krok — a je
**nevratné**.

> **Odinstalace Toolkitu se sekačky nedotkne.** Vaše mapy, zóny a vlastní nastavení sekačky
> jsou uloženy v sekačce a ve vašem účtu Lymow. Plány, které jste vytvořili *v Toolkitu*,
> se přestanou spouštět, protože běží z vašeho počítače — ale jakýkoli plán, který jste vytvořili v oficiální
> aplikaci Lymow, zůstává beze změny.

## Windows

1. Nastavení → **Aplikace** → **Lymow Toolkit** → **Odinstalovat**.

Tím se zastaví a odebere služba `LymowToolkit`, soubory programu, zástupci a
pravidlo brány firewall.

2. Chcete-li smazat i svá data — **nevratné**:

```
C:\ProgramData\Lymow
```

Smažte tuto složku. Odinstalátor ji záměrně zachovává.

## macOS

Od **v1.44.0** macOS instaluje službu na pozadí a aplikaci na ploše, takže odinstalace vyžaduje
`sudo` — a musí se spustit ze **skutečné instalační složky**, kterou je `/usr/local/lymow-toolkit`, pokud
se tam instalátor během instalace přesunul.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Poté smažte samotnou instalační složku.

Vynecháním `uninstall.sh` zůstane služba na pozadí na místě: je nastavená tak, aby se sama restartovala, takže
by se spouštěla při každém startu ze složky, kterou jste smazali.

U **starších verzí** (před v1.44.0) žádná služba nebyla — stačil `bash uninstall.sh` bez `sudo`
a jen jste smazali složku `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Poté odeberte složku `lymow-ubuntu`, pokud ji chcete zcela odstranit.

## Docker

Zastavte a odeberte kontejner spolu s obrazy, které vytvořil:

```bash
docker compose down --rmi all
```

Vaše složka **`./data`** tím zůstane nedotčena. Chcete-li smazat i uložené přihlášení, mapy a
nastavení — **nevratné**, a `docker compose down` to za vás záměrně *neudělá*:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Pro úplně čistý začátek vymažte také vyrovnávací paměť sestavovacích vrstev:

```bash
docker builder prune
```

## Home Assistant

Na stránce aplikace Lymow Toolkit klikněte na **Odinstalovat**. Tím se aplikace i její data odeberou najednou.

Chcete-li přestat sledovat i repozitář: **Nastavení → Aplikace → Instalovat aplikaci → ⋮ → Repozitáře** →
odeberte `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 přejmenoval **Doplňky** na **Aplikace**. Ve starší verzi je toto menu
**Nastavení → Doplňky → Obchod s doplňky → ⋮ → Repozitáře**.)*

## Nejprve si udělejte zálohu

Pokud je jakákoli šance, že se vrátíte, stojí za uložení vaše **zálohy map**. V
**[Nastavení](Settings-Tab-cs)** → Mapy použijte **Zálohovat aktuální mapu** a uložte pro každou mapu bod
obnovy v cloudu, než cokoli smažete — zůstávají na vašem účtu a lze je obnovit později, i do nové
instalace. Viz **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-cs)**.
