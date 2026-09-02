🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Aktualizace

Od verze **v1.44.0** vám Toolkit oznámí, že vyšla nová verze, a na Windows, macOS a
Linuxu ji umí za vás nainstalovat. Docker a Home Assistant oznámení zobrazí a aktualizují se
tak, jako vždy.

**Vaše data zůstávají vždy zachována.** Přihlášení, zálohy map, nastavení, historie, teplotní mapy i
vybarvení posekané plochy přežijí každou aktualizaci na každé platformě. Nikdy se nemusíte znovu přihlašovat ani
znovu vytvářet plány.

Co se v jednotlivých verzích změnilo, najdete v **[Historii vydání](Release-History)**.

## Beta kanál

Beta sestavení se aktualizuje jen na novější bety z tohoto repozitáře; stabilní Toolkit betu nikdy nenabídne. Chcete-li betu opustit, nainstalujte stabilní Toolkit z https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — data zůstávají. Home Assistant: beta je samostatný doplněk (viz [Beta](Beta-cs)).

## Oznámení o aktualizaci

Když je k dispozici nová verze, vedle **📖** v záhlaví se objeví blikající **⚠️**.
Kliknutím zobrazíte, co se změnilo, a poté **Aktualizovat nyní** (Windows, macOS, Linux).

Uvidíte, jak se zastaví, nainstaluje a vrátí — stránka se po dokončení sama znovu načte. Trvá to
zhruba minutu.

**Nikdy neaktualizuje, když sekačka pracuje.** Pokud sekačka seká, je pozastavená, dokuje nebo
se vrací, aktualizace počká, dokud není ve stanici nebo nečinná. Automatická aktualizace, která by proběhla
během sekání, se odloží, nikoli přeskočí.

## Nastavení → Aktualizace

| Nastavení | Co dělá |
|---|---|
| **Zkontrolovat aktualizace** | Podívá se hned teď, místo čekání na příští naplánovanou kontrolu |
| **Jak často** | Hodiny, dny, týdně, měsíčně — nebo nikdy |
| **Instalovat aktualizace automaticky** | Ve výchozím stavu vypnuto. Instaluje v čase, který si zvolíte |
| **Instalovat v** | Denní doba pro automatické instalace — zvolte takovou, kdy je sekačka obvykle ve stanici |
| **Verze pro návrat** | Návrat na dřívější verzi |

**„Instalovat v“ používá vaše [časové pásmo Toolkitu](Settings-Tab-cs), ne hodiny stroje, na kterém
běží.** Před verzí v1.45.0 používal hodiny hostitele, takže „3:00“ na NAS nebo serveru nastaveném na UTC znamenalo
něco úplně jiného. Nejprve nastavte pásmo.

Nabízejí se jen skutečná vydání. Testovací sestavení (verze `-inc`) se nikdy nenabízejí.

## Návrat na starší verzi

**Nastavení → Aktualizace → Verze pro návrat** nainstaluje dřívější verzi.

**Vrátit se lze pouze na v1.44.0 a novější.** Dřívější vydání v sobě nemají aktualizační mechanismus, takže
návrat na ně by vás připravil o možnost znovu aktualizovat jinak než ručním stažením.
Výběr je nenabídne.

Seznam je prázdný, dokud nemáte verzi, na kterou se vrátit — na čerstvé instalaci je to normální a
stránka to říká, místo aby možnost skrývala.

Návrat zpět je riskantnější než postup vpřed: novější verze umí číst starší nastavení, ale
starší verze nikdy neviděla nic novějšího. Vracejte se jen tehdy, když vám nová verze skutečně způsobila
problém.

## Windows

Použijte **Aktualizovat nyní**, nebo stáhněte novější **`.msi`** a spusťte ho. Instaluje se přímo přes
stávající verzi — jakákoli verze přes jakoukoli jinou — a po sobě uklidí. Služba se sama restartuje
a ikona v oznamovací oblasti se vrátí.

Přecházíte ze staré instalace **`.exe`**? Nejprve ji odinstalujte v Nastavení → Aplikace a poté nainstalujte
`.msi`.

**Místo na disku.** Až do v1.46.1 si každý stroj, který kdy aktualizoval, ponechával naposledy použitý instalátor —
zhruba **143 MB**, spolu s instalačním protokolem — a nikdy je nic neodstranilo. Od v1.46.2 se oboje
po dokončení aktualizace smaže a cokoli, co už na vašem stroji zůstalo, se uklidí při
příštím spuštění. Neúspěšná aktualizace si instalátor i protokol ponechá týden, aby se selhání dalo
diagnostikovat. Velikost zobrazená v **Přidat nebo odebrat programy** je teď také správná; dříve se hlásila
výrazně vyšší, než kolik je skutečně nainstalováno.

## macOS

Použijte **Aktualizovat nyní**. Chcete-li aktualizovat ručně, stáhněte novější vydání `lymow-mac` a spusťte:

```bash
sudo bash install.sh
```

Od v1.44.0 je vyžadováno `sudo` — proč, vysvětluje **[Instalace na macOS](Install-macOS-cs)**.

## Linux / Ubuntu / Raspberry Pi

Použijte **Aktualizovat nyní**, nebo stáhněte novější vydání `lymow-ubuntu`, rozbalte ho a znovu spusťte:

```bash
sudo bash install.sh
```

Je idempotentní — zachová přihlášení i zálohy, aktualizuje aplikaci a restartuje službu.

## Docker

Toolkit oznámení zobrazí, ale kontejner sám sebe nahradit nemůže — potřeboval by přístup
k soketu Dockeru, což je na hostiteli root. Aktualizujte ho běžným způsobem:

```bash
docker compose pull
docker compose up -d
```

### Aktualizace z verze starší než v1.44.0 — udělejte to jednou

Starší instalace **sestavují image na vašem vlastním stroji**, místo aby stáhly předpřipravený, takže
`docker compose pull` pro ně nic nedělá a každá aktualizace se sestavuje od začátku.

Nahraďte svůj `docker-compose.yml` tím ze stažení nového `lymow-docker`, nebo řádek
build změňte sami:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Poté `docker compose pull && docker compose up -d`. Od té chvíle je aktualizace jen stažení.
Váš adresář `./data` — přihlášení, nastavení, zálohy map — zůstává nedotčen.

**Pro automatickou aktualizaci** spusťte vedle něj [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Vaší složky `./data` se nic z toho nedotkne.

## Home Assistant

Když vyjde nová verze, Home Assistant zobrazí na stránce doplňku tlačítko **Update**. Klikněte
na něj — to je celý postup.

**Pro automatickou aktualizaci** zapněte na téže stránce doplňku **Auto update**. **Watchdog**
vedle něj doplněk restartuje, kdyby se kdy zastavil — u hlídané sekačky se to vyplatí mít zapnuté.

Aktualizace doplňků patří Supervisoru, který už umí, jak je provést bezpečně, takže se o to Toolkit
sám nepokouší.

## Jak zjistím, jakou verzi mám?

Zobrazuje se v záhlaví dashboardu. Pokud někdy ukazuje **0.0.0**, něco se při instalaci pokazilo
— uveďte to v [hlášení chyby](Reporting-Bugs-and-Security-cs).

## Mám aktualizovat?

Obecně ano — většina vydání jsou opravy chyb, na které lidé narazili v praxi, a
[seznam změn](Release-History) je psaný srozumitelně, takže vidíte, zda se vás oprava
týká. Hlášení chyb a bezpečnostní opravy jsou podporovány jen pro nejnovější verzi.
