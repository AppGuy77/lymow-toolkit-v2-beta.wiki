🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Kalendár a plánovanie

Karta, ktorú oficiálna aplikácia nemá: skutočný kalendár histórie kosenia, mapa čerstvosti, ktorá vám
ukáže, čo treba pokosiť, a plánovač s pravidlami, ktoré samotná kosačka nedokáže.

> ### 🖥️ Plány sa spúšťajú z *vášho počítača*
> Tieto pokročilé pravidlá — postupnosť v rámci jedného dňa, párne/nepárne dni, nastavenia pre každú úlohu, viac máp,
> striedanie uhla — na kosačke neexistujú, takže Toolkit spúšťa každé kosenie v správnom čase
> zo stroja, na ktorom je nainštalovaný. **Webová stránka nemusí byť otvorená**, ale
> program bežať musí. Ak je Toolkit vypnutý (alebo počítač spí) v
> naplánovanom čase, dané kosenie sa nespustí. Na Windows a Linuxe to inštalátory nastavia ako
> stále bežiacu službu na pozadí; Docker a Home Assistant to riešia bežiacim kontajnerom.

## Kalendár histórie kosenia 🧰

Kalendár **Deň / Týždeň / Mesiac** vašich **dokončených kosení**, načítaný zo skutočnej histórie
kosenia vášho účtu Lymow — tie isté dáta, aké používa oficiálna aplikácia.

Každý deň zobrazuje, ktoré zóny boli pokosené. Ťuknutím na jeden zobrazíte:

- **% dokončenia**, **plochu**, **čas behu** a **spotrebovanú batériu**
- **náhľad presnej dráhy, ktorou kosačka prešla**, so skutočným **uhlom kosenia** každej zóny
  zakresleným v ňom

**Všetko sa sleduje pre každú zónu.** Každá zóna v rámci kosenia dostane vlastnú zelenú/oranžovú/červenú
farbu čerstvosti — počet dní odvtedy, čo bola *tá* zóna naposledy pokosená, k dnešnému dňu — a celková
farba položky sa riadi jej **najviac zmeškanou zónou**. Takže zóna pokosená znova včera môže byť v rámci
minulotýždňového kosenia zelená.

Kosenia sú označené ako **Dokončené** alebo **Prerušené** a do čerstvosti a histórie sa **počítajú iba
skutočne dokončené kosenia**.

## 🌱 Vrstva čerstvosti

Na mape prepínač **Čerstvosť** zafarbí každú zónu podľa toho, **ako dlho je odvtedy, čo bola naposledy
úplne pokosená**:

- 🟢 **zelená** — nedávno pokosená
- 🟠 **oranžová** — začína byť načase
- 🔴 **červená** — zmeškaná alebo nikdy nepokosená

Prahy v dňoch si nastavíte vy. Je to najrýchlejší spôsob, ako vidieť, čo treba pokosiť ako ďalšie.
Podržte kurzor nad zónou a zobrazí sa dátum 🗓 **„Naposledy pokosené“**.

Zapnite **Rozšírené**, aby sa zahrnula **každá kosačka na vašom účte**, takže pri zdieľanej zóne sa
počíta tá kosačka, ktorá ju pokosila naposledy.

> **Nikdy neháda.** Čerstvosť pripíše iba tie zóny, ktoré **dokončené** kosenie skutočne
> nahlásilo ako pokosené. Kosenie, ktoré nenahlásilo žiadny zoznam zón, nezafarbí *nič* — Toolkit
> nepredpokladá, že „pravdepodobne pokosilo všetko“. Preto zóna môže zostať červená, kým ju kosenie skutočne
> nepokryje.

Vaša voľba zapnuté/vypnuté sa zapamätá a znova sa overí pri každom pripojení alebo prepnutí kosačky.

> ### ⏳ Prečo prvé načítanie chvíľu trvá
> Kalendár a Čerstvosť nie sú vymyslené — čítajú vašu **skutočnú históriu kosenia z
> cloudu Lymow**, stránku po stránke, plus podrobnosti o každom jednotlivom kosení. Toolkit to robí tak rýchlo,
> ako vie (jedno opätovne použité pripojenie, ukladanie do vyrovnávacej pamäte, paralelné načítanie), a **oboje si pripraví hneď, ako sa
> pripojíte**, takže sú zvyčajne pripravené skôr, než ich otvoríte. Práve dokončené kosenie sa objaví
> okamžite. Ale pri prvom otvorení alebo pri pomalom internetovom pripojení očakávajte krátke načítavanie. Ponechanie
> Toolkitu spusteného ho udržiava pripravený.

## 📅 Plánovač

Začnite tlačidlom **Naplánovať kosenie** na karte Prehľad alebo Kalendár.

### Pravidlá opakovania

- **Jednorazovo**, **týždenne** alebo **párne/nepárne dni**.
- **Viacero kosení v ten istý deň**, ktoré bežia **jedno po druhom** — ďalšie sa spustí, keď
  predchádzajúce skončí. (Dĺžku kosenia nemožno vopred poznať, takže reťazenie je jediný spôsob,
  ako to urobiť správne.)

### Nastavenia pre jednotlivé úlohy

Každá naplánovaná úloha môže niesť vlastnú výšku kosenia, rýchlosť kosenia, rýchlosť nožov, vzor,
rozostup, obvodové kolá a smer, nastavenia prekážok a prechodov, uhol kosenia a nastavenia šachovnice —
alebo môže jednoducho použiť vaše uložené nastavenia. Pozrite si
**[Vysvetlenie nastavení kosenia](Cutting-Settings-Explained-sk)**.

> ⚠️ **Skontrolujte rýchlosť nožov pri plánoch vytvorených pred v1.45.2.** Zoznam rýchlostí nožov tu bol v
> staršom číslovaní, takže výber možnosti **Power** v skutočnosti naplánoval **Eco** a **Turbo** naplánoval
> **Standard**. To je opravené — ale plán uložený so starým zoznamom nemožno odlíšiť od
> správneho, takže sa zobrazuje ako Eco alebo Standard, kým úlohu neotvoríte a rýchlosť nevyberiete znova.

### Príjemné detaily

- **Otáčať uhol kosenia každý beh** o hodnotu, ktorú si zvolíte (1–179°, predtým pevných 30°), aby
  nevytváral vždy presne tie isté pruhy — lepšie pre trávnik a menej viditeľné opotrebenie.
- **Naplánujte kosenie naprieč viacerými mapami** v jednej úlohe.
- **Preskočte** jeden termín alebo **odstráňte** celú sériu.
- Bežiace naplánované kosenie možno **bezpečne zastaviť** — najprv sa vráti do stanice, keď je to
  správne.

### Vie aj o vašich plánoch z oficiálnej aplikácie

Toolkit **číta plány, ktoré ste vytvorili v oficiálnej aplikácii Lymow**, zobrazuje ich v kalendári,
**upozorní vás, keď sa niektorý prekrýva s kosením z Toolkitu**, a dokáže za vás plán z oficiálnej
aplikácie **odstrániť**. To sa vyhne klasickému problému dvoch plánovačov, ktoré bojujú o tú istú kosačku.

## 🔁 Kosiť znova

Pri ktoromkoľvek kosení v kalendári tlačidlo **Kosiť znova** buď spustí tie isté zóny znova **hneď
teraz**, alebo otvorí plánovač **predvyplnený** zónami a nastaveniami daného kosenia.

## Riešenie problémov s plánmi

**Naplánované kosenie sa nespustilo.** V poradí pravdepodobnosti:

1. **Toolkit v tom čase nebežal** — počítač vypnutý, v spánku, zastavená služba alebo vypnutý
   kontajner. Toto je zďaleka najčastejšia príčina.
2. **Časové pásmo.** Plány sa spúšťajú v **miestnom** čase, nastavenom v **Nastavenia → Časové pásmo** —
   od v1.45.0 má vlastnú sekciu a oplatí sa ho skontrolovať ako prvé. Toto pásmo tiež určuje, pod
   **ktorý deň** sa každé kosenie v tomto kalendári zaradí; pred v1.45.0 sa používalo pásmo prehliadača,
   takže neskorovečerné kosenie sa mohlo objaviť v nesprávny deň.
3. **Kosačka sa nemohla spustiť** — zadokovaná s poruchou, nízka batéria alebo počas dažďa vypnuté
   „kosenie v daždi“. Skontrolujte **denník udalostí** v časti **[Rozšírené údaje](Advanced-Data-Tab-sk)**.
4. **Predchádzajúca úloha v ten istý deň neskončila** — reťazené úlohy čakajú na tú predošlú.
5. **Súperenie o pripojenie** — ak oficiálna aplikácia alebo druhá inštalácia Toolkitu držala jediné
   povolené pripojenie vášho účtu. Pozrite si **[Riešenie problémov](Troubleshooting-sk)**.

**Denník udalostí** zaznamenáva, čo sa stalo, zrozumiteľnou rečou, a je to správne miesto, kam sa
pozrieť ako prvé.
