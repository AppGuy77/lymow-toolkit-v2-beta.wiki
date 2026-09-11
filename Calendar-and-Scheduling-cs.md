🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Kalendář a plánování

Karta, kterou oficiální aplikace nemá: skutečný kalendář historie sekání, mapa čerstvosti, která
vám řekne, co je na řadě, a plánovač s pravidly, která sama sekačka neumí.

> ### 🖥️ Plány se spouštějí z *vašeho počítače*
> Tato pokročilá pravidla — řazení v rámci jednoho dne, sudé/liché dny, nastavení pro jednotlivé
> úlohy, více map, rotace úhlu — na sekačce neexistují, takže Toolkit spouští každé sekání ve správný
> čas ze stroje, na kterém je nainstalovaný. **Webová stránka nemusí být otevřená**, ale program
> běžet musí. Pokud je Toolkit vypnutý (nebo počítač spí) v naplánovaný čas, dané sekání
> se nespustí. Ve Windows a Linuxu to instalátory nastaví jako trvale běžící službu na pozadí;
> Docker a Home Assistant to řeší tím, že běží kontejner.

## Kalendář historie sekání 🧰

Kalendář **Den / Týden / Měsíc** vašich **dokončených sekání**, čerpaný ze skutečné historie sekání
vašeho účtu Lymow — stejná data, jaká používá oficiální aplikace.

Každý den ukazuje, které zóny byly posekány. Klepnutím na den zobrazíte:

- **% dokončení**, **plochu**, **dobu běhu** a **spotřebovanou baterii**
- **náhled přesné dráhy, kterou sekačka projela**, se skutečným **úhlem sekání** každé zóny
  zakresleným na něm

**Vše se sleduje pro jednotlivé zóny.** Každá zóna v sekání dostane svou vlastní zelenou/oranžovou/červenou
barvu čerstvosti — počet dní od posledního posekání *té* zóny k dnešnímu dni — a celková barva položky
sleduje její **nejvíce zpožděnou zónu**. Takže zóna posekaná znovu včera se může uvnitř sekání z minulého
týdne zobrazit zeleně.

Sekání jsou označena jako **Dokončeno** nebo **Přerušeno** a do čerstvosti a historie se počítají
**jen skutečně dokončená sekání**.

## 🌱 Vrstva čerstvosti

Na mapě přepínač **Čerstvost** obarví každou zónu podle toho, **jak dlouho je od jejího posledního
úplného posekání**:

- 🟢 **zelená** — posekáno nedávno
- 🟠 **oranžová** — blíží se termín
- 🔴 **červená** — po termínu, nebo nikdy neposekáno

Prahy ve dnech si nastavíte sami. Je to nejrychlejší způsob, jak zjistit, co je třeba posekat příště.
Najeďte na zónu myší pro datum 🗓 **„Naposledy posekáno“**.

Zapněte **Pokročilá data**, abyste zahrnuli **všechny sekačky na svém účtu**, takže sdílená zóna se
počítá podle toho, která sekačka ji posekala naposledy.

> **Nikdy nehádá.** Čerstvost připisuje jen zóny, jejichž posekání **dokončené** sekání
> skutečně nahlásilo. Sekání, které nenahlásilo žádný seznam zón, neobarví *nic* — Toolkit
> nebude předpokládat „nejspíš to posekalo všechno“. Proto může zóna zůstat červená, dokud ji sekání
> skutečně nepokryje.

Vaše volba zapnuto/vypnuto se pamatuje a znovu se ověří pokaždé, když se připojíte nebo přepnete sekačku.

> ### ⏳ Proč první načtení chvíli trvá
> Kalendář a Čerstvost nejsou předstírané — čtou vaši **skutečnou historii sekání z cloudu Lymow**,
> stránku po stránce, plus podrobnosti o každém sekání zvlášť. Toolkit to dělá tak rychle,
> jak jen to jde (jedno znovupoužité spojení, ukládání do mezipaměti, paralelní načítání), a **zahřívá
> obojí ve chvíli, kdy se připojíte**, takže jsou obvykle připravené dřív, než je otevřete. Právě
> dokončené sekání se objeví okamžitě. Ale při prvním otevření nebo na pomalém internetu počítejte
> s krátkým kolečkem. Když necháte Toolkit běžet, zůstane zahřátý.

## 📅 Plánovač

Začněte tlačítkem **Naplánovat sekání** na kartě Přehled nebo Kalendář.

### Pravidla opakování

- **Jednou**, **týdně**, nebo **sudé/liché dny**.
- **Více sekání ve stejný den**, která běží **jedno po druhém** — další začne, když předchozí
  skončí. (Délka sekání se nedá dopředu zjistit, takže řetězení je jediný způsob, jak to udělat
  správně.)

### Nastavení pro jednotlivé úlohy

Každá naplánovaná úloha může nést vlastní výšku sekání, rychlost sekání, rychlost nožů, vzor, rozestup,
okrajové objezdy obvodu a směr, nastavení překážek a průchodů, úhel sekání a nastavení šachovnice —
nebo může prostě použít vaše uložená nastavení. Viz
**[Vysvětlení nastavení sekání](Cutting-Settings-Explained-cs)**.

> ⚠️ **Zkontrolujte rychlost nožů u plánů vytvořených před verzí v1.45.2.** Seznam rychlostí nožů zde měl
> starší číslování, takže volba **Power** ve skutečnosti naplánovala **Eco** a **Turbo** naplánovalo
> **Standard**. To je opraveno — ale plán uložený se starým seznamem nelze odlišit od
> správného, takže se čte jako Eco nebo Standard, dokud úlohu neotevřete a rychlost nevyberete znovu.

### Milé maličkosti

- **Otáčet úhel sekání každý běh** o hodnotu, kterou zvolíte (1–179°, dříve pevných 30°), aby se
  pokaždé nekladly úplně stejné pruhy — lepší pro trávník a méně nápadné opotřebení.
- **Naplánovat napříč více mapami** v jedné úloze.
- **Přeskočit** jeden výskyt, nebo **Smazat** celou sérii.
- Probíhající naplánované sekání lze **bezpečně zastavit** — nejdřív zajede do stanice, když je to
  ta správná věc.

### Ví i o plánech z oficiální aplikace

Toolkit **čte plány, které jste vytvořili v oficiální aplikaci Lymow**, ukazuje je v
kalendáři, **upozorní vás, když se některý překrývá se sekáním z Toolkitu**, a umí za vás plán
z oficiální aplikace **smazat**. To řeší klasický problém, kdy se dva plánovače perou o stejnou
sekačku.

## 🔁 Sekat znovu

U kteréhokoli sekání v kalendáři tlačítko **Sekat znovu** buď spustí tytéž zóny znovu **hned teď**,
nebo otevře plánovač **předvyplněný** zónami a nastavením daného sekání.

## Řešení potíží s plány

**Naplánované sekání se nespustilo.** V pořadí pravděpodobnosti:

1. **Toolkit v tu chvíli neběžel** — počítač vypnutý, spící, zastavená služba nebo vypnutý
   kontejner. Tohle je zdaleka nejčastější příčina.
2. **Časové pásmo.** Plány se spouštějí ve svém **místním** čase, nastaveném v **Nastavení → Časové
   pásmo** — od verze v1.45.0 vlastní sekce, a stojí za to ji zkontrolovat jako první. To pásmo také
   určuje, pod **který den** se každé sekání v tomto kalendáři zařadí; před verzí v1.45.0 se používalo
   pásmo prohlížeče, takže se sekání pozdě večer mohlo objevit ve špatný den.
3. **Sekačka se nemohla spustit** — v nabíjecí stanici s poruchou, slabá baterie nebo „sekání v dešti“
   vypnuté během deště. Zkontrolujte **Protokol událostí** v **[Pokročilá data](Advanced-Data-Tab-cs)**.
4. **Předchozí úloha ve stejný den neskončila** — zřetězené úlohy čekají na tu předchozí.
5. **Soupeření o spojení** — pokud oficiální aplikace nebo druhá instalace Toolkitu držela jediné
   povolené spojení vašeho účtu. Viz **[Řešení potíží](Troubleshooting-cs)**.

**Protokol událostí** zaznamenává, co se stalo, srozumitelně, a je to to správné místo, kam se
podívat jako první.
