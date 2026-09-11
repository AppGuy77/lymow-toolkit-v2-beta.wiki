🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Odinštalovanie

Každá platforma oddeľuje **odstránenie programu** od **vymazania vašich údajov** (prihlásenie, zálohy
máp, nastavenia, história). Odstránenie programu vaše údaje zámerne ponechá, takže po opätovnej
inštalácii pokračujete tam, kde ste prestali. Vymazanie údajov je samostatný, zámerný krok — a je
**nezvratné**.

> **Odinštalovanie Toolkitu sa vašej kosačky nedotkne.** Vaše mapy, zóny a vlastné nastavenia
> kosačky žijú v kosačke a vo vašom účte Lymow. Plány, ktoré ste vytvorili *v Toolkite*,
> prestanú spúšťať, pretože bežia z vášho počítača — no ľubovoľný plán, ktorý ste vytvorili v oficiálnej
> aplikácii Lymow, zostáva nedotknutý.

## Windows

1. Nastavenia → **Aplikácie** → **Lymow Toolkit** → **Odinštalovať**.

Tým sa zastaví a odstráni služba `LymowToolkit`, súbory programu, odkazy a pravidlo brány
firewall.

2. Ak chcete vymazať aj svoje údaje — **nezvratné**:

```
C:\ProgramData\Lymow
```

Tento priečinok vymažte. Odinštalátor ho zámerne ponecháva.

## macOS

Od **v1.44.0** macOS inštaluje službu na pozadí a aplikáciu na plochu, takže odinštalovanie vyžaduje
`sudo` — a musí sa spustiť z **reálneho inštalačného priečinka**, ktorým je `/usr/local/lymow-toolkit`, ak
sa inštalátor počas inštalácie do neho sám presunul.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Potom vymažte samotný inštalačný priečinok.

Vynechanie `uninstall.sh` ponechá službu na pozadí na mieste: je nastavená tak, aby sa sama reštartovala, takže
by sa pri každom spustení systému znova spúšťala z priečinka, ktorý ste vymazali.

Na **starších verziách** (pred v1.44.0) žiadna služba nebola — stačilo `bash uninstall.sh` bez `sudo`
a jednoducho ste vymazali priečinok `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Potom odstráňte priečinok `lymow-ubuntu`, ak ho chcete úplne odstrániť.

## Docker

Zastavte a odstráňte kontajner spolu s obrazmi, ktoré vytvoril:

```bash
docker compose down --rmi all
```

Váš priečinok **`./data`** tým zostane nedotknutý. Ak chcete vymazať aj uložené prihlásenie, mapy a
nastavenia — **nezvratné**, a `docker compose down` to za vás zámerne *nespraví*:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Pre úplne čistý štart vymažte aj uložené vrstvy zostavenia (build layers):

```bash
docker builder prune
```

## Home Assistant

Na stránke aplikácie Lymow Toolkit kliknite na **Uninstall**. Tým sa odstráni aplikácia aj jej údaje naraz.

Ak chcete prestať sledovať aj repozitár: **Settings → Apps → Install app → ⋮ → Repositories** →
odstráňte `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 premenoval **Add-ons** na **Apps**. Na staršej verzii je táto ponuka
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Najprv si spravte zálohu

Ak je čo i len malá šanca, že sa vrátite, oplatí sa uložiť si vaše **zálohy máp**. V
**[Nastaveniach](Settings-Tab-sk)** → Mapy použite **Zálohovať aktuálnu mapu** a uložte pre každú mapu bod
obnovy v cloude, skôr než čokoľvek vymažete — zostávajú na vašom účte a možno ich obnoviť neskôr, aj do
novej inštalácie. Pozri **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-sk)**.
