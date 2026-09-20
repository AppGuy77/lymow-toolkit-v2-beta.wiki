🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Mapy, zóny a zálohy

Vaše mapa — zóny, průchody, zakázané zóny, nabíjecí stanice a základnová stanice RTK — je uložena v sekačce a
na vašem účtu Lymow. Toolkit ji čte živě, přesně ji vykresluje a nabízí nástroje pro zálohování a
obnovu, které oficiální aplikace nemá.

> **Toolkit nevytváří ani neupravuje geometrii mapy.** Kreslení zón, jejich dělení a slučování
> a nastavování zakázaných zón se stále dělá v oficiální aplikaci Lymow (to je úloha mapování přes
> Bluetooth). Toolkit přidává všechno *okolo* mapy: pojmenování, zálohování,
> obnovu, kopírování mezi sekačkami a sekání napříč mapami.

## Výběr a sekání zón ✅

Klepnutím na zóny na mapě je vyberete a poté použijete plovoucí tlačítko **Sekat**.

**Žádná umělá omezení.** Toolkit vám umožní vybrat a posekat **libovolnou** zónu — včetně
zón napříč více mapami a zón, které jste právě sloučili v oficiální aplikaci a ještě nemají
název. Zóny nejsou nikdy zašedlé jako „nedostupné“. Zóna se dá sekat vždy, když ji má povolenou
samotná **sekačka** — stejné pravidlo používá oficiální aplikace. Pokud se sekačka někam
opravdu nedostane, ohlásí to *ona* hláškou „Zóna není dostupná“ — o tom rozhoduje firmware
Lymow, ne Toolkit.

**Váš výběr přežije zavření aplikace.** Od verze v1.46.2 platí, že když vyberete zóny, spustíte sekání a pak
Toolkit zavřete, po opětovném otevření se vybrané zóny vrátí **i s čísly pořadí sekání**, a to po
celou dobu, kdy sekání běží. Obnoví se jen zóny, které existují na právě načtené mapě, a sekání,
které jste spustili z oficiální aplikace, se obnoví ze seznamu zón samotné sekačky. Jakmile sekání
skončí, neobnoví se nic — dokončená úloha svůj výběr už nikdy znovu nevykreslí.

## Přejmenování zóny ✅ — bez Bluetooth

Vyberte **jednu** zónu a stiskněte **Přejmenovat…**. Název se odešle do sekačky přes cloud — stejnou
cestou, jakou používá oficiální aplikace — a Toolkit pak **zpětně načte mapu** a ověří, že se nový
název opravdu použil, teprve poté vám oznámí, že akce proběhla.

Zvlášť se to hodí u čerstvě sloučené zóny, která ještě nemá název, abyste ji později snadno
našli. Přejmenování se projeví i v oficiální aplikaci.

## 🧩 Použít více map — sekání napříč více mapami 🧰

Sekačka má **vždy jen jednu aktivní mapu**, a proto oficiální aplikace neumí sekat napříč
mapami vůbec. Toolkit to obchází:

1. Zapněte **Použít více map** a přeložte zóny jiné uložené mapy přes tu aktuální.
2. Klepněte na zóny na **obou** mapách v pořadí, v jakém je chcete posekat.
3. Spusťte sekání — proběhne jako **jedna úloha**.

Na pozadí Toolkit seskupí zóny podle mapy a seřadí je: nájezd do nabíjecí stanice (bezpečný bod
společný všem mapám), přepnutí aktivní mapy, posekání dané skupiny a dál na další.

> **Požadavek:** obě mapy musí používat **stejnou nabíjecí stanici**. Mohou používat **různé základnové stanice RTK**
> *(v2.6-beta)*: každá uložená mapa má zaznamenanou základnu, se kterou byla vytvořena, a když běh přepne na mapu
> vytvořenou s jinou základnou, Toolkit spáruje sekačku s touto základnou, počká, až to sekačka potvrdí,
> a pak před sekáním počká na spojení RTK. Pokud sekačka spárování odmítne, běh se zastaví a
> uvede důvod. Velký pozemek s několika základnami lze posekat v jednom běhu.

Protože tohle řídí Toolkit, musí po celou dobu běhu zůstat spuštěný. Pokud ho potřebujete zastavit
v půlce, je k dispozici ovládací prvek **Přerušit**.

## 💾 Zálohy map ✅

V **[Nastavení](Settings-Tab-cs)** → Mapy:

| Akce | Co dělá |
|---|---|
| **Zálohovat aktuální mapu** | Uloží kopii aktuální mapy sekačky |
| **Pojmenovat zálohu** | Dejte jí smysluplný název — „Jaro, před sloučením“ |
| **Obnovit** | Nahraje uloženou mapu zpět do sekačky — a spáruje základnu RTK, se kterou byla vytvořena, pokud se liší od té právě spárované |
| **Kopírovat mezi sekačkami** | Přenese mapu na druhou sekačku, která sdílí stejnou základnovou stanici RTK |

Při obnově můžete také vybrat, který **průchod** záloha použije.

### Kdy zálohovat

- **Než budete znovu mapovat nebo slučovat zóny** v oficiální aplikaci. Chyby při mapování se
  napravují bolestně a záloha je otázka sekund.
- **Před aktualizací firmwaru.**
- **Před odinstalací Toolkitu**, pokud si chcete kopie ponechat (viz
  **[Odinstalace](Uninstalling-cs)**).
- Čas od času, jen tak. Vaše mapa představuje reálné hodiny obcházení hranice pozemku.

### Obnova

Obnova nahradí aktuální mapu sekačky. Sekačka by přitom měla být **nečinná a ve stanici**. Po
obnově nechte Toolkit mapu znovu načíst — uvidíte, jak se zóny překreslí — a teprve pak spusťte
sekání.

Každá záloha v seznamu ukazuje **základnu RTK**, se kterou byla vytvořena, a zda je to základna, se kterou je
sekačka právě spárována *(v2.6-beta)*. Obnovení mapy vytvořené s jinou základnou tuto základnu spáruje
automaticky, stejným příkazem, jaký posílá aplikace Lymow, když párujete základnu; Toolkit počká, až
to sekačka potvrdí, a oznámí vám výsledek. Pokud sekačka odmítne, zůstane na své současné
základně.

> ⚠️ **Kopírování mapy na jinou sekačku funguje jen tehdy, když obě sekačky používají stejnou základnovou stanici RTK**, protože
> souřadnice mapy jsou vztažené k reálné poloze této základny. Když mapu zkopírujete na sekačku
> na jiné základně, budou zóny na zemi na špatném místě.

## Kde jsou vaše mapová data uložena a proč jsou citlivá

Vaše mapa je **hranice vašeho pozemku podle GPS**. Toolkit ji uchovává na vašem vlastním počítači:

| Platforma | Umístění |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | uvnitř instalační složky |
| Docker | složka `./data` vedle `docker-compose.yml` |
| Home Assistant | trvalá datová složka doplňku |

> 🔒 **Nikdy nevkládejte surová mapová nebo GPS data do veřejného issue, příspěvku na fóru ani komentáře na Facebooku.**
> Je to poloha vašeho domova. Viz
> **[Hlášení chyb a bezpečnostních problémů](Reporting-Bugs-and-Security-cs)**.

## Zarovnání satelitního snímku 🧰

Satelitní snímky bývají obvykle o pár desítek centimetrů posunuté, takže vaše zóny vypadají špatně,
i když jsou naprosto v pořádku. Na mapě klikněte na **🔓 Zamknout / zarovnat snímky**, přetáhněte
**snímek**, dokud nebude sedět na vaše skutečné zóny, a pak jej znovu zamkněte.

**Vaše zóny se nikdy nepohnou — pohne se jen obrázek na pozadí.** Zarovnání se pamatuje pro každou
sekačku zvlášť.


### 🗺️ Názvy ulic na satelitní mapě *(v1.46)*

Když jsou zapnuté **Satelitní** i **Uliční mapa**, získáte hybridní zobrazení: silnice a názvy míst
vykreslené přes letecký snímek, takže vidíte trávník a přitom poznáte, která silnice je která. Když
je satelitní vypnutá, je na pozadí jako dřív Uliční mapa. Když jsou vypnuté obě, dostanete prostý
podklad, který funguje zcela offline.

Popisky nikdy neposune **🔓 zarovnání snímků** — to posouvá *snímek*, aby seděl na vaše zóny, a
popisky už jsou na správném místě.


## Bezpečnost u více sekaček 🔒

Mapa každé sekačky je striktně oddělená. **Dokud nedorazí vlastní živá mapa dané sekačky, nelze
odeslat žádnou změnu mapy ani žádné sekání** — takže příkaz nikdy nemůže zasáhnout mapu jiné
sekačky, což by mohlo způsobit, že robot ztratí svou polohu.

Od verze v1.46.2 už oblast mapy během toho nezůstává prázdná. **Vaše poslední uložená mapa pro
tuto sekačku** se vykreslí okamžitě, s popiskem *„Zobrazuje se vaše poslední uložená mapa — před
jakoukoli změnou se čeká na aktuální mapu sekačky…“*, a v okamžiku, kdy začne proudit ta živá, ji
nahradí. Až do té chvíle zůstávají všechny akce s mapou uzamčené, přesně jako dřív — můžete se
dívat, ale nemůžete nic měnit ani spustit sekání nad mapou, kterou sekačka nepotvrdila.

Pokud se tento přenos přeruší, Toolkit se teď **sám zeptá znovu**, místo aby donekonečna zůstal
viset na „Načítá se aktuální mapa této sekačky…“. Tento stav býval nejčastější hned po aktualizaci a
k jeho odstranění bylo potřeba otevřít oficiální aplikaci.
