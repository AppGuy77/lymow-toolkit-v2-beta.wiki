🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Prvé spustenie a prihlásenie

Existujú **dve samostatné prihlásenia** a ich zámena je najčastejšou zmätočnou situáciou pri prvom spustení:

1. **Heslo panela** — vymyslíte si ho pri prvom spustení. Chráni vlastnú webovú stránku
   Toolkitu, pretože táto stránka je dostupná z vašej siete.
2. **Váš účet Lymow** — ten istý e-mail a heslo (alebo účet Google či Apple), ktoré používate
   v oficiálnej aplikácii Lymow. Vďaka nemu Toolkit vidí a ovláda vašu kosačku.

## Krok 1 — Otvorte panel

| Kde ste ho nainštalovali | Adresa |
|---|---|
| Windows | `http://localhost:8787` (alebo odkaz na pracovnej ploche) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` alebo odkaz, ktorý vypísal `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** na stránke doplnku |

Z telefónu alebo iného počítača použite `http://<that-computer's-IP>:8787`.

## Krok 2 — Nastavte heslo panela

Pri prvom spustení vás požiada o vytvorenie hesla. Zvoľte **silné** — je to jediná
vec, ktorá stojí medzi vašou kosačkou a kýmkoľvek, kto sa dostane na túto adresu, a zároveň
chráni aj odkaz na prístup mimo domova, ak ho neskôr zapnete.

V tomto prehliadači potom zostanete prihlásení; nebudete ho zadávať stále dokola.

**Ako je uložené.** Vaše heslo sa nikdy neukladá ako text. Prejde 600 000 kolami
PBKDF2-HMAC-SHA256 s náhodnou soľou a uchová sa iba tento výsledok — na vašom vlastnom počítači, v súbore,
ktorý inštalátor nikdy neobsahuje. Pri aktualizácii zo staršej verzie vaše existujúce heslo funguje ďalej;
pri najbližšom prihlásení sa automaticky znova zabezpečí.

**Blokovanie pri nesprávnom hesle.** Päť neúspešných pokusov zablokuje dané zariadenie na 15 minút a prihlasovacia
obrazovka odpočítava zostávajúce pokusy. Je to zámerne **na každé zariadenie zvlášť**: ak niekto začne
hádať heslo na vašom odkaze mimo domova, zablokuje sa on, zatiaľ čo vy sa z domu môžete ďalej normálne
prihlásiť. Blokovanie prežije aj reštart Toolkitu, takže sa nedá zrušiť jeho vypnutím a zapnutím.

**Zabudli ste ho?** Použite *Zabudli ste heslo?* na prihlasovacej obrazovke — pozrite [Riešenie problémov](Troubleshooting-sk).
Vymaže heslo panela a odhlási Toolkit z vášho účtu Lymow, takže sa cudzí človek k vašej kosačke
nedostane iba pomocou nového hesla.

## Krok 3 — Prihláste sa účtom Lymow

Vyberte svoj **región** a prihláste sa. Región musí zodpovedať tomu, v ktorom bol váš účet Lymow
vytvorený:

- **US**
- **Európa**
- **Sydney**
- **Hongkong**

> **Kosačka sa nezobrazuje?** V deviatich prípadoch z desiatich ide o nesprávny región. Použite **Odhlásiť sa**
> v hlavičke a prihláste sa znova s iným regiónom.

### E-mail a heslo

Funguje všade bez ďalších krokov. Najjednoduchšia možnosť, najmä na serveri bez obrazovky.

### Prihlásiť sa cez Google

Podporované na Windows, macOS, Linuxe, v Dockeri a v doplnku Home Assistant. Ako sa prihlásenie dokončí,
závisí od toho, kde práve sedíte:

- **Pri počítači, na ktorom beží Toolkit** — otvorí sa prihlasovacie okno, vyberiete svoj účet
  Google a prihlásenie sa dokončí samo. Okno sa môže **samo zavrieť** v okamihu, keď Google
  odovzdá riadenie späť; to je normálne. Vráťte sa na kartu Toolkitu a ste prihlásení.
- **Pri prezeraní z telefónu alebo iného počítača** — prihlasovací prehliadač beží **na počítači
  s Toolkitom** a prenáša sa do panela. Počítajte s dvoma vecami:
  - **Správca hesiel** vo vašom telefóne **nič nevyplní automaticky**, pretože prehliadač nie je vo vašom
    telefóne. Majte heslo Google pripravené na jedno zadanie.
  - Všetko ostatné sa dokončí samo — nič netreba kopírovať ani vkladať.

### Prihlásiť sa cez Apple *(v2.5)*

Pre účty aplikácie Lymow, ktoré sú Apple účtami. Funguje všade tam, kde funguje prihlásenie cez Google — na Windows,
macOS, Linuxe, v Dockeri a v doplnku Home Assistant — a dokončí sa rovnako:

- **Pri počítači, na ktorom beží Toolkit** — prihlasovacia stránka Apple sa otvorí vo vašom vlastnom prehliadači. Zadajte
  e-mail a heslo k svojmu Apple účtu a potom 6-miestny kód, ktorý Apple zobrazí na vašom iPhone, iPade
  alebo Macu. K dispozícii je tu aj vlastná možnosť Apple **Prihlásiť sa cez iPhone**.
- **Pri prezeraní z telefónu alebo iného počítača** — prihlasovacia stránka beží **na počítači
  s Toolkitom** a prenáša sa do panela. Prihláste sa e-mailom a heslom k svojmu Apple účtu a 6-miestnym
  kódom; **„Prihlásiť sa cez iPhone“ sa tam neponúka**, pretože táto možnosť vyžaduje, aby prehliadač bol
  zariadením vedľa vášho iPhonu, a tento ním nie je. Ani správca hesiel vo vašom telefóne nič nevyplní —
  majte heslo pripravené na jedno zadanie.

### Zostať prihlásený *(v1.49)*

Vaše prihlásenie do Lymow má životnosť určenú samotným cloudom Lymow — približne mesiac — a nič
v Toolkite ju nedokáže predĺžiť. Keď vyprší, Toolkit oznámi **„Váš token vypršal, prihláste sa
znova.“** a znova zobrazí túto obrazovku s už vyplneným e-mailom a regiónom. Vaša kosačka,
jej mapa, vaše zóny a všetky nastavenia zostávajú nedotknuté a váš uložený odkaz na prístup mimo domova
funguje ďalej, takže sa môžete prihlásiť odkiaľkoľvek.

Aby sa to vôbec nestávalo, pred prihlásením zaškrtnite **Zostať prihlásený**. Toolkit sa potom
odvtedy prihlasuje sám. Na to si na danom počítači ukladá vaše heslo Lymow, preto vás najprv požiada
o potvrdenie a povie vám, čo ho tam chráni:

- **Windows a macOS** ho zveria vlastnej ochrane operačného systému.
- **Všetko ostatné vrátane každého Raspberry Pi** ho viaže na hardvér daného počítača — skopírovaná
  karta SD, skopírovaný priečinok ani záloha na inom počítači nič neotvoria.

V predvolenom stave je vypnuté. Pri najbližšom prihlásení ho odškrtnite alebo použite **Odhlásiť sa**, aby sa uložené
heslo odstránilo. **Účty Google a Apple ho nemôžu použiť** — nie je čo uložiť, takže Google a Apple sa pýtajú znova
približne raz za mesiac.

Čokoľvek dokáže prečítať človek s plným prístupom k danému počítaču, prečíta aj počas jeho behu; to
platí pre každú aplikáciu, ktorá sa prihlasuje sama, vrátane oficiálnej aplikácie Lymow. Táto ochrana bráni tomu, aby bola kópia
vašich súborov použiteľná niekde inde.

Podrobnosti pre jednotlivé platformy nájdete v príslušnom návode na inštaláciu: **[Windows](Install-Windows-sk)** ·
**[macOS](Install-macOS-sk)** · **[Linux](Install-Linux-sk)** · **[Docker](Install-Docker-sk)** ·
**[Home Assistant](Install-Home-Assistant-sk)**.

## Krok 4 — Vyberte kosačku

Ak má váš účet iba **jednu** kosačku, Toolkit sa k nej pripojí automaticky. Ak ich máte viac,
vyberte ju v hlavičke — a nabudúce sa otvorí na **kosačke, ktorú ste použili naposledy**.

> **Bezpečnosť pri viacerých kosačkách:** keď prepnete kosačku, Toolkit zobrazuje *„Načítava sa aktuálna
> mapa tejto kosačky…“*, kým nepríde vlastná živá mapa danej kosačky. Je to zámerné — vďaka tomu je
> nemožné poslať príkaz proti mape nesprávnej kosačky, čo by mohlo spôsobiť, že robot stratí
> svoju polohu.

## Krok 5 — Nechajte ho zahriať sa

**Kalendár** a mapa **Čerstvosť** načítavajú vašu *skutočnú* históriu kosenia z cloudu Lymow, stránku
po stránke, plus podrobnosti každého jednotlivého kosenia. Toolkit začne obe pripravovať hneď po
pripojení, takže sú zvyčajne hotové, kým ich otvoríte — no pri prvom otvorení alebo na pomalom
pripojení počítajte s krátkym načítavaním. Potom sú uložené vo vyrovnávacej pamäti a spustený Toolkit
ich udržiava pripravené.

## Krok 6 — Nastavte ho na skutočné používanie

Rozumný prvý prechod:

1. **[Nastavenia](Settings-Tab-sk)** → nastavte jednotky (Imperiálne/Metrické), potom **Časové pásmo** (má vlastnú
   sekciu) — nastavte pásmo, v ktorom sa nachádza **kosačka**. Riadi každý čas, ktorý Toolkit zobrazuje,
   aj každý čas, podľa ktorého koná: denníky, kalendár kosenia, plány, nočné svetlá a automatické aktualizácie.
2. **[Nastavenia](Settings-Tab-sk)** → zapnite **[bezpečnostné ochrany](Safety-Guards-and-Auto-Recovery-sk)**,
   ktoré chcete. Práve pre túto funkciu si väčšina ľudí Toolkit inštaluje.
3. **[Prehľad](Overview-Tab-sk)** → otvorte **Nastavenia kosenia** a skontrolujte svoje
   **[nastavenia kosenia](Cutting-Settings-Explained-sk)**.
4. **[Kalendár](Calendar-and-Scheduling-sk)** → nastavte plán.
5. **[Vzdialený prístup a váš telefón](Remote-Access-and-Phone-sk)** → naskenujte QR kód a pridajte ho na
   domovskú obrazovku.

## Jediné pravidlo, ktoré si treba zapamätať

**Toolkit funguje iba vtedy, keď beží.** Plánovanie, bezpečnostné automatické pozastavenie a obnovenie
po chybe, teplotné mapy aj zaznamenávanie histórie sa dejú na *vašom počítači*, nie v kosačke.
Karta prehliadača **nemusí** byť otvorená — program však musí bežať. Na
Windows a Linuxe to inštalátory nastavia ako stále bežiacu službu na pozadí; na macOS
necháte bežať `./lymow`; v Dockeri a Home Assistante sa o to stará kontajner.

## Nedarí sa?

**[Riešenie problémov](Troubleshooting-sk)** pokrýva nedostupnú stránku, nesprávny región, kosačku, ktorá nie je
v zozname, a hlásenie „iná aplikácia používa tento účet“.


## Dvojfaktorové overenie pri prvom spustení

Obrazovka **Vytvoriť heslo aplikácie** má prepínač **Zapnúť dvojfaktorové overenie** (v1.51.0). Prepnite ho a nastavenie cez QR kód pre vašu overovaciu aplikáciu sa spustí hneď po nastavení hesla — úplný návod vrátane obnovovacích kódov nájdete v **[Dvojfaktorové overenie](Two-Factor-Authentication-sk)**.
