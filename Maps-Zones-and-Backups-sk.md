🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Mapy, zóny a zálohy

Vaša mapa — zóny, prechody, zakázané oblasti, nabíjacia stanica a základňa RTK — sa nachádza v kosačke
a vo vašom účte Lymow. Toolkit ju číta naživo, presne ju vykresľuje a poskytuje vám nástroje na
zálohovanie a obnovenie, ktoré oficiálna aplikácia nemá.

> **Toolkit nevytvára ani neupravuje geometriu mapy.** Kreslenie zón, ich rozdeľovanie a zlučovanie,
> a nastavovanie zakázaných oblastí sa stále robí v oficiálnej aplikácii Lymow (to je úloha mapovania cez
> Bluetooth). Toolkit pridáva všetko *okolo* mapy: pomenovanie, zálohovanie,
> obnovenie, kopírovanie medzi kosačkami a kosenie naprieč mapami.

## Výber a kosenie zón ✅

Ťuknutím na zóny na mape ich vyberiete, potom použite plávajúce tlačidlo **Kosiť**.

**Neexistujú žiadne umelé obmedzenia.** Toolkit vám umožní vybrať a pokosiť **ktorúkoľvek** zónu —
vrátane zón vo viacerých mapách a zón, ktoré ste práve zlúčili v oficiálnej aplikácii a ktoré ešte
nemajú názov. Zóny nikdy nie sú zošedené ako „nedosiahnuteľné“. Zóna je kositeľná vždy, keď ju má
**kosačka** povolenú, podľa rovnakého pravidla, aké používa oficiálna aplikácia. Ak sa kosačka niekam
naozaj nedostane, *ona* ohlási „Zóna nie je dosiahnuteľná“ — toto rozhodnutie patrí firmvéru Lymow,
nie Toolkitu.

**Váš výber prežije zatvorenie aplikácie.** Od v1.46.2, ak vyberiete zóny, spustíte kosenie a potom
Toolkit zatvoríte, po jeho opätovnom otvorení sa vybrané zóny vrátia **spolu s číslami poradia
kosenia**, a to po celý čas, kým kosenie beží. Obnovia sa iba zóny, ktoré existujú na práve načítanej
mape, a kosenie, ktoré ste spustili z oficiálnej aplikácie, sa obnoví z vlastného zoznamu zón kosačky.
Keď kosenie skončí, neobnoví sa nič — dokončená úloha nikdy nezobrazí svoj výber znova.

## Premenovanie zóny ✅ — bez Bluetooth

Vyberte **jednu** zónu a stlačte **Premenovať…**. Názov sa odošle kosačke cez cloud — rovnakým
kanálom, aký používa oficiálna aplikácia — a Toolkit potom **spätne načíta mapu** a potvrdí, že sa nový
názov naozaj použil, skôr než vám oznámi, že to fungovalo.

Toto je obzvlášť užitočné pri práve zlúčenej zóne, ktorá ešte nemá názov, aby ste ju neskôr ľahko
našli. Premenovanie sa zobrazí aj v oficiálnej aplikácii.

## 🧩 Použiť viac máp — kosenie naprieč viacerými mapami 🧰

Kosačka má **naraz iba jednu aktívnu mapu**, a preto oficiálna aplikácia nedokáže kosiť naprieč mapami
vôbec. Toolkit to obchádza takto:

1. Zapnite **Použiť viac máp** a preložte zóny inej uloženej mapy cez aktuálnu.
2. Ťuknite na zóny v **oboch** mapách v poradí, v akom ich chcete pokosiť.
3. Spustite kosenie — beží ako **jedna úloha**.

V zákulisí Toolkit zoskupí zóny podľa mapy a zoradí ich: návrat do stanice (bezpečný bod spoločný pre
všetky mapy), prepnutie aktívnej mapy, pokosenie danej skupiny a ďalej na ďalšiu.

> **Podmienka:** obe mapy musia používať **tú istú nabíjaciu stanicu**. Môžu používať **rôzne základne RTK**
> *(v2.6-beta)*: každá uložená mapa má zaznamenanú základňu, s ktorou bola vytvorená, a keď beh prepne na mapu
> vytvorenú s inou základňou, Toolkit spáruje kosačku s touto základňou, počká, kým to kosačka potvrdí,
> a potom pred kosením počká na spojenie RTK. Ak kosačka párovanie odmietne, beh sa zastaví a
> uvedie dôvod. Veľký pozemok s niekoľkými základňami sa dá pokosiť v jednom behu.

Keďže toto riadi Toolkit, musí bežať počas celého behu. Ak ho potrebujete zastaviť v polovici, je k
dispozícii ovládač **prerušenia**.

## 💾 Zálohy mapy ✅

V **[Nastaveniach](Settings-Tab-sk)** → Mapy:

| Akcia | Čo robí |
|---|---|
| **Zálohovať aktuálnu mapu** | Uloží kópiu aktuálnej mapy kosačky |
| **Pomenovať zálohu** | Dajte jej niečo zmysluplné — „Jar, pred zlúčením“ |
| **Obnoviť** | Nahrá uloženú mapu späť do kosačky — a spáruje základňu RTK, s ktorou bola vytvorená, ak sa líši od tej, ktorá je spárovaná teraz |
| **Kopírovať medzi kosačkami** | Presunie mapu do druhej kosačky, ktorá zdieľa tú istú základňu RTK |

Pri obnovovaní si tiež môžete vybrať, ktorý **prechod** záloha použije.

### Kedy zálohovať

- **Predtým, než znova zmapujete alebo zlúčite zóny** v oficiálnej aplikácii. Chyby v mapovaní sa
  ťažko vracajú späť a záloha trvá sekundy.
- **Pred aktualizáciou firmvéru.**
- **Pred odinštalovaním Toolkitu**, ak si chcete ponechať kópie (pozrite si
  **[Odinštalovanie](Uninstalling-sk)**).
- Raz za čas, len tak. Vaša mapa predstavuje skutočné hodiny obchádzania hraníc pozemku.

### Obnovenie

Obnovenie nahradí aktuálnu mapu kosačky. Kosačka by mala byť pri tom **nečinná a zadokovaná**. Po
obnovení nechajte Toolkit znova načítať mapu — uvidíte, ako sa zóny prekreslia — skôr než spustíte
kosenie.

Každá záloha v zozname ukazuje **základňu RTK**, s ktorou bola vytvorená, a či je to základňa, s ktorou
je kosačka spárovaná teraz *(v2.6-beta)*. Obnovenie mapy vytvorenej s inou základňou túto základňu spáruje
automaticky, rovnakým príkazom, aký posiela aplikácia Lymow pri párovaní základne; Toolkit počká, kým
to kosačka potvrdí, a oznámi vám výsledok. Ak kosačka odmietne, zostane na svojej aktuálnej
základni.

> ⚠️ **Kopírovanie mapy do inej kosačky funguje iba vtedy, ak obe kosačky používajú tú istú základňu RTK**, keďže
> súradnice mapy sú vztiahnuté k reálnej polohe tejto základne. Skopírujte mapu do kosačky
> na inej základni a zóny budú na zemi na nesprávnom mieste.

## Kde sa nachádzajú vaše mapové dáta a prečo sú citlivé

Vaša mapa je **GPS hranica vašej nehnuteľnosti**. Toolkit ju uchováva na vašom vlastnom počítači:

| Platforma | Umiestnenie |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | vnútri inštalačného priečinka |
| Docker | priečinok `./data` vedľa `docker-compose.yml` |
| Home Assistant | trvalý dátový priečinok doplnku |

> 🔒 **Nikdy nevkladajte surové mapové ani GPS dáta do verejného hlásenia, príspevku na fóre alebo komentára na Facebooku.**
> Je to poloha vášho domova. Pozrite si
> **[Hlásenie chýb a bezpečnostných problémov](Reporting-Bugs-and-Security-sk)**.

## Zarovnanie satelitnej fotografie 🧰

Satelitné snímky sú zvyčajne o niekoľko stôp mimo miesta, čo spôsobuje, že vaše zóny vyzerajú
nesprávne, aj keď sú úplne v poriadku. Na mape kliknite na **🔓 Zamknúť / zarovnať snímky**, ťahajte
**fotografiu**, kým nebude zodpovedať vašim skutočným zónam, a potom ju znova zamknite.

**Vaše zóny sa nikdy nepohnú — pohne sa iba obrázok na pozadí.** Zarovnanie sa zapamätá pre každú
kosačku.


### 🗺️ Názvy ciest na satelitnej mape *(v1.46)*

Keď sú zapnuté **Satelitná** aj **Uličná mapa**, dostanete hybridné zobrazenie: cesty a názvy miest
zakreslené cez leteckú fotografiu, takže vidíte trávnik a stále rozoznáte, ktorá cesta je ktorá. Keď je
satelitná vypnutá, pozadím je Uličná mapa ako predtým. Keď sú vypnuté obe, dostanete jednoduché pozadie,
ktoré funguje úplne offline.

Popisky nikdy neposúva **🔓 zarovnanie snímok** — to posúva *fotografiu*, aby zodpovedala vašim zónam, a
popisky sú už na správnom mieste.


## Bezpečnosť pri viacerých kosačkách 🔒

Mapa každej kosačky sa udržiava prísne oddelená. **Žiadna zmena mapy ani kosenie sa nedá odoslať, kým
nedorazí vlastná živá mapa danej kosačky** — takže príkaz nikdy nemôže zasiahnuť mapu inej kosačky, čo
by mohlo spôsobiť, že robot stratí svoju polohu.

Od v1.46.2 už oblasť mapy počas toho nezostáva prázdna. Vaša **posledná uložená mapa pre túto kosačku**
sa vykreslí ihneď, s označením *„Zobrazuje sa vaša posledná uložená mapa — pred akýmikoľvek zmenami sa
čaká na aktuálnu mapu kosačky…“*, a nahradí sa v okamihu, keď dorazí živá. Každá mapová akcia zostáva
dovtedy uzamknutá, presne ako predtým — môžete sa pozerať, ale nemôžete nič meniť ani spustiť kosenie
na mape, ktorú kosačka nepotvrdila.

Ak sa tento prenos preruší, Toolkit teraz **požiada znova sám** namiesto toho, aby donekonečna zostal
na „Načítava sa aktuálna mapa tejto kosačky…“. Tento stav býval najčastejší hneď po aktualizácii a na
jeho odstránenie bolo treba otvoriť oficiálnu aplikáciu.
