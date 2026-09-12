🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Režim flotily

Režim flotily provozuje **dvě a více sekaček jako jednu**. Je důvodem, proč v2 existuje. Všechno zde vyžaduje přepínač 🚜 v záhlaví, který se zobrazí, jen když má váš účet Lymow více než jednu sekačku.

## Přepínač

🚜 v záhlaví. **Zapnuto:** každá sekačka ve zvolené lokalitě je na jedné mapě a ovládání sečení působí na flotilu. **Vypnuto:** Toolkit pro jednu sekačku přesně jako dřív, s výběrem sekačky v záhlaví. Volba se pamatuje na serveru, takže přežije restarty, jiné prohlížeče i aktualizace.

## Lokality

**Nastavení → Lokality.** Vytvořte pojmenovaná místa ("Doma", "Chata") a přiřaďte každou sekačku k jednomu. Výběr sekačky v záhlaví se v režimu flotily stane **výběrem lokality**: mapa, kamery, výběry flotily i každý výběr sekačky zobrazují jen sekačky této lokality. "Všechny lokality" zobrazí každou sekačku. Nepřiřazená sekačka se ukáže jen pod "Všechny lokality".

**Nastavení → Časové pásmo → Časová pásma lokalit:** každá lokalita může mít vlastní pásmo. Naplánovaná sečení, noční světlo a plány oficiální aplikace sekaček v této lokalitě se jím řídí. Ponechte lokalitu na "Časové pásmo toolkitu", chcete-li použít pásmo výše; bez lokalit toto jedno pásmo platí pro každou sekačku.

## Mapa flotily

Zóny každé sekačky na jedné mapě, obrys každé sekačky ve **vlastní barvě**, plus její živá poloha při sečení nebo dok v klidu. Mapa se při otevření přiblíží na lokalitu. Překryvy, které zapnete — posečená plocha, čerstvost, teplotní mapa přesnosti, teplotní mapa spojení — se kreslí pro každou sekačku. Posečená plocha a čerstvost pocházejí z vlastní cloudové historie každé sekačky, takže každá instalace ukazuje stejný obraz.

**Barvy sekaček:** tečka vedle názvu sekačky v přehledu je výběr barvy. Barva, kterou už používá jiná sekačka, je odmítnuta. Barva se ukládá na serveru a používá se na mapě, v legendě, v kalendáři a v mřížce kamer.

**Stavová pilulka** nad mapou počítá flotilu: "1 Seče · 1 Nabíjí se · 0 Pozastaveno", plus Čeká, Dokuje, Závada nebo Dálkové ovládání, když je některá sekačka v tomto stavu.

## Ovládání sečení v režimu flotily

Plovoucí lišta zůstává. Mění se to, kam příkaz míří:

- **Spustit sečení:** tlačítko Sekat je vždy v liště, i když je jiná sekačka venku nebo pozastavená, takže můžete sekačky posílat ven jednu po druhé. Vyberte zóny na mapě flotily — od kterékoli sekačky — a každá zóna se pošle sekačce, které patří. Nic nevybráno = vyberete, které sekačky posekají všechny své zóny. Tak či tak nabídne výběr jen sekačky, které mohou právě teď začít — ta, která už seká, míří do stanice nebo má nedokončené sečení k pokračování, se neuvádí.
- **Pozastavit, Pokračovat, Dok, Zrušit úlohu, Vymazat závadu:** otevře se výběr se **jen těmi sekačkami, na které se akce právě vztahuje** — sekající pro Pozastavit, pozastavené pro Pokračovat, se závadou pro Vymazat závadu. Klepnutím vyberte, potvrďte. Pozastavená sekačka má vždy tlačítko **Pokračovat**, na každé stránce, i když jiná sekačka seče.
- Nabíjející se sekačce s **nedokončeným sečením** je nabídnuto **Pokračovat**, nikdy Spustit sečení (Spuštění by zbytek sečení zahodilo). Dok je skrytý, dokud sekačka dokuje, nabíjí se nebo je nabitá.
- **Vícefázové sečení** v režimu flotily: vyberte zóny, nastavte fáze, Spustit — každá sekačka provede vlastní vícefázové sečení se svými zónami.

Každý příkaz, který flotila pošle, se zapíše do protokolu událostí dané sekačky: "Příkaz odeslán: Vymazat závadu (výběr flotily)".

## Karty pro jednotlivé sekačky

V režimu flotily získají **Dálkové ovládání**, **Pokročilá data** a **Nastavení** nahoře výběr **Sekačka** se sekačkami ve zvolené lokalitě. Vyberte sekačku a vše na kartě se pro ni znovu načte: Dálkové ovládání znovu připojí socket a kameru, Pokročilá data znovu načtou každý protokol a panel, Nastavení znovu načte své sekce pro danou sekačku (Varování a chyby, Automatické dobíjení, Parametry, Mapy). Změna lokality v záhlaví znovu naplní výběry a přepne každou kartu na sekačku z této lokality.

## Kalendář

Kalendář uvádí zóny každé sekačky. Vyberte zóny kterékoli sekačky — každá seče své vlastní — nebo naplánujte "všechny zóny" pro každou sekačku v lokalitě. Plán se ukládá pro každou sekačku (jedna kopie pro každou, svázané dohromady), takže Povolit, Spustit nyní, Přeskočit a Smazat působí na kopii každé sekačky. Výběry přes více map se také seskupují podle sekaček.

## Kamery

- **Výběr kamery:** kamera na mapě má rozbalovací seznam sekaček — namiřte ji na kteroukoli sekačku.
- **Mřížka kamer:** 📷 na mapě v režimu flotily otevře kamery všech sekaček najednou. Klepnutím na obraz uvidíte jen tuto kameru na celé obrazovce (ostatní přenosy se zastaví); ⊞ Mřížka vrátí mřížku a znovu je spustí. Každá dlaždice má vlastní spojení **Auto / WiFi / 4G** (jedno nastavení pro každou sekačku, společné se záložkou Ovládání a kamerou Přehledu, uložené na serveru), červené **✕** k odebrání přenosu, přepínač **Ponechat zapnuté** (tato kamera zůstane živě, když je stránka na pozadí; ostatní se zastaví a po návratu znovu spustí), tlačítko světla, telemetrickou pilulku a vlastní tlačítka úloh sekačky.
- **Mimo domov** (odkaz pro přístup mimo domov, Nabu Casa) použije každá dlaždice rovnou relé Toolkitu místo toho, aby
  zkoušela přímé spojení, které tunelem projít nedokáže (v2.1.8) — obraz dorazí během několika sekund, ne až po půl minutě.
- **Telefony:** mřížka je na výšku v jednom sloupci a na šířku ve dvou; zbytek posouvejte. Celá obrazovka je **jen na šířku**: klepněte na ⛶ na výšku a obraz se zobrazí bokem, dokud telefon neotočíte; otočte zpět na výšku a celá obrazovka skončí.
- Přenosy přes 4G využívají vlastní datový tarif sekačky. Na straně Toolkitu žádný limit není — každá dlaždice rozhoduje sama.

## Rozeslání parametrů sečení

**Nastavení → Rozeslat** (nebo globální Uložit v panelu sečení bez vybraných zón): globální parametry sečení jdou sekačkám, které vyberete — na začátku jsou vybrány všechny. **Zachovat vlastní** ponechá vlastní zóny každé sekačky na pokoji; **Přepsat zóny** zahodí každé vlastní nastavení zón na vybraných sekačkách. Zápis každé sekačky se zpětně přečte a potvrdí v jejím protokolu událostí. Nastavení zón se nikdy nerozesílají: každá sekačka má vlastní zóny na vlastní mapě.

## Varování a chyby (pro každou sekačku)

**Automatické pokračování po zastavení** nyní funguje samostatně. Závada sekačku zastaví, Toolkit počká vaši prodlevu, vymaže závadu a pošle Pokračovat, až **Pokusů na závadu**krát. V seznamu závad **závadu vypnete** (sekačka pak na vás čeká) nebo jí dáte vlastní počet pokusů. **Povolit bezpečnostní auto-pauzu** určuje jen to, zda Toolkit sekačku sám zastaví, když se uprostřed sečení objeví závada nebo odpor. Každá závada se zaznamená jménem bez ohledu na přepínače, spolu s tím, co Toolkit udělal.
