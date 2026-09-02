🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Aktualizácia

Od verzie **v1.44.0** vám Toolkit oznámi, keď vyjde nová verzia, a na Windows, macOS a Linuxe
ju dokáže nainštalovať za vás. Docker a Home Assistant zobrazia upozornenie a aktualizujú sa tak,
ako vždy.

**Vaše údaje sa vždy zachovajú.** Prihlásenie, zálohy máp, nastavenia, história, teplotné mapy aj
vyfarbenie pokosenej plochy prežijú každú aktualizáciu na každej platforme. Nikdy sa nemusíte znova
prihlasovať ani nanovo vytvárať plány.

Čo sa zmenilo v jednotlivých verziách, nájdete v **[Histórii vydaní](Release-History)**.

## Beta kanál

Beta zostavenie sa aktualizuje len na novšie bety z tohto repozitára; stabilný Toolkit betu nikdy neponúkne. Ak chcete betu opustiť, nainštalujte stabilný Toolkit z https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — dáta zostávajú. Home Assistant: beta je samostatný doplnok (pozri [Beta](Beta-sk)).

## Upozornenie na aktualizáciu

Keď je k dispozícii nová verzia, vedľa **📖** v hlavičke sa objaví blikajúce **⚠️**. Kliknutím
zobrazíte, čo sa zmenilo, a potom **Aktualizovať teraz** (Windows, macOS, Linux).

Uvidíte, ako sa zastaví, nainštaluje a vráti späť — po dokončení sa stránka sama znova načíta.
Trvá to približne minútu.

**Nikdy neaktualizuje, kým kosačka pracuje.** Ak kosačka kosí, je pozastavená, dokuje alebo sa
vracia, aktualizácia počká, kým nebude v stanici alebo nečinná. Automatická aktualizácia, ktorá by
prebehla počas kosenia, sa odloží, nie vynechá.

## Nastavenia → Aktualizácie

| Nastavenie | Čo robí |
|---|---|
| **Skontrolovať aktualizácie** | Skontroluje hneď teraz, namiesto čakania na ďalšiu plánovanú kontrolu |
| **Ako často** | Hodiny, dni, týždenne, mesačne — alebo nikdy |
| **Inštalovať aktualizácie automaticky** | Predvolene vypnuté. Inštaluje v čase, ktorý si zvolíte |
| **Inštalovať o** | Denný čas automatických inštalácií — zvoľte taký, keď je kosačka bežne v stanici |
| **Verzia na vrátenie** | Návrat na staršiu verziu |

**„Inštalovať o“ používa vaše [časové pásmo Toolkitu](Settings-Tab-sk), nie hodiny počítača, na ktorom
beží.** Pred verziou v1.45.0 používalo hodiny hostiteľa, takže „3:00“ na NAS alebo serveri
nastavenom na UTC znamenalo niečo úplne iné. Najprv nastavte časové pásmo.

Ponúkajú sa iba skutočné vydania. Testovacie zostavenia (verzie `-inc`) sa nikdy neponúkajú.

## Návrat na staršiu verziu

**Nastavenia → Aktualizácie → Verzia na vrátenie** nainštaluje staršiu verziu.

**Vrátiť sa dá iba na v1.44.0 a novšie.** Staršie vydania v sebe nemajú aktualizátor, takže návrat
na ne by vás pripravil o možnosť znova aktualizovať inak než ručným stiahnutím. Výber ich
neponúkne.

Zoznam je prázdny, kým nemáte verziu, na ktorú sa dá vrátiť — na čerstvej inštalácii je to
normálne a stránka to uvedie, namiesto toho, aby možnosť skrývala.

Návrat späť je riskantnejší než postup vpred: novšia verzia dokáže čítať staršie nastavenia, ale
staršia verzia nikdy nevidela nič novšie. Vracajte sa iba vtedy, ak vám nová verzia skutočne
spôsobila problém.

## Windows

Použite **Aktualizovať teraz** alebo stiahnite novší **`.msi`** a spustite ho. Nainštaluje sa priamo
cez existujúcu verziu — akákoľvek verzia cez akúkoľvek inú — a po sebe upratá. Služba sa reštartuje
sama a ikona v oblasti oznámení sa vráti.

Prechádzate zo starej inštalácie **`.exe`**? Najprv ju odinštalujte v Nastavenia → Aplikácie a potom
nainštalujte `.msi`.

**Miesto na disku.** Až do verzie v1.46.1 si každý počítač, ktorý sa niekedy aktualizoval, ponechal
posledný použitý inštalátor — približne **143 MB**, spolu s inštalačným denníkom — a nič ho nikdy
neodstránilo. Od verzie v1.46.2 sa oboje po dokončení aktualizácie vymaže a čokoľvek, čo už na vašom
počítači zostalo, sa uprace pri ďalšom spustení. Neúspešná aktualizácia si inštalátor a denník ponechá
týždeň, aby sa zlyhanie dalo ešte diagnostikovať. Veľkosť zobrazená v **Pridať alebo odstrániť programy**
je teraz tiež správna; predtým sa hlásila výrazne vyššia, než koľko je skutočne nainštalované.

## macOS

Použite **Aktualizovať teraz**. Ak chcete radšej aktualizovať ručne, stiahnite novšie vydanie `lymow-mac` a spustite:

```bash
sudo bash install.sh
```

Od verzie v1.44.0 je potrebné `sudo` — prečo, nájdete v **[Inštalácii na macOS](Install-macOS-sk)**.

## Linux / Ubuntu / Raspberry Pi

Použite **Aktualizovať teraz** alebo stiahnite novšie vydanie `lymow-ubuntu`, rozbaľte ho a znova spustite:

```bash
sudo bash install.sh
```

Je idempotentný — použije vaše prihlásenie a zálohy, aktualizuje aplikáciu a reštartuje službu.

## Docker

Toolkit zobrazí upozornenie, ale kontajner sa nemôže nahradiť sám — na to by potreboval prístup
k Docker socketu, čo znamená práva root na hostiteľovi. Aktualizujte ho bežným spôsobom:

```bash
docker compose pull
docker compose up -d
```

### Aktualizácia z verzie staršej než v1.44.0 — urobte to raz

Staršie inštalácie **zostavujú obraz na vašom vlastnom počítači** namiesto stiahnutia hotového, takže
`docker compose pull` pre ne nič neurobí a každá aktualizácia sa zostavuje od začiatku.

Nahraďte svoj `docker-compose.yml` tým z nového balíka `lymow-docker`, alebo si riadok build
zmeňte sami:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Potom `docker compose pull && docker compose up -d`. Odvtedy sú aktualizácie len stiahnutím.
Váš priečinok `./data` — prihlásenie, nastavenia, zálohy máp — zostane nedotknutý.

**Na automatické aktualizácie** spustite popri ňom [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Ničím z toho sa váš priečinok `./data` nedotkne.

## Home Assistant

Keď vyjde nová verzia, Home Assistant zobrazí na stránke doplnku tlačidlo **Update**. Kliknite naň —
to je celý postup.

**Na automatické aktualizácie** zapnite na tej istej stránke doplnku **Auto update**. **Watchdog**
vedľa neho reštartuje doplnok, ak sa niekedy zastaví — pri sledovanej kosačke sa oplatí mať ho zapnutý.

Aktualizácie doplnkov patria Supervisoru, ktorý už vie, ako ich bezpečne vykonať, takže Toolkit sa
o to sám nepokúša.

## Ako zistím, ktorú verziu mám?

Zobrazuje sa v hlavičke panela. Ak niekedy ukazuje **0.0.0**, s inštaláciou sa niečo pokazilo —
uveďte to v [hlásení chyby](Reporting-Bugs-and-Security-sk).

## Mám aktualizovať?

Vo všeobecnosti áno — väčšina vydaní sú opravy chýb, na ktoré ľudia narazili v praxi, a
[zoznam zmien](Release-History) je napísaný zrozumiteľne, takže vidíte, či sa vás oprava týka.
Hlásenia chýb a bezpečnostné opravy sú podporované iba pre najnovšiu verziu.
