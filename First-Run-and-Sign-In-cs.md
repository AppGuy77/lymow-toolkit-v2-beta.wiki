🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# První spuštění a přihlášení

Existují **dvě samostatná přihlášení** a jejich záměna je nejčastější zmatek při prvním spuštění:

1. **Heslo k dashboardu** — to si vymyslíte při prvním spuštění. Chrání vlastní webovou stránku
   Toolkitu, protože je dostupná z vaší sítě.
2. **Váš účet Lymow** — stejný e-mail a heslo (nebo účet Google či Apple), jaké používáte v
   oficiální aplikaci Lymow. Díky němu Toolkit vidí a ovládá vaši sekačku.

## Krok 1 — Otevřete dashboard

| Kde jste jej nainstalovali | Adresa |
|---|---|
| Windows | `http://localhost:8787` (nebo zástupce na ploše) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, nebo odkaz, který vypsal `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** na stránce doplňku |

Z telefonu nebo jiného počítače použijte `http://<that-computer's-IP>:8787`.

## Krok 2 — Nastavte heslo k dashboardu

Při prvním spuštění vás požádá o vytvoření hesla. Zvolte **silné** — je to jediná
věc, která stojí mezi vaší sekačkou a kýmkoli dalším, kdo se na tu adresu dostane, a zároveň
chrání odkaz pro přístup mimo domov, pokud jej později zapnete.

V tom prohlížeči pak zůstáváte přihlášeni; nezadáváte ho pořád dokola.

**Jak se ukládá.** Vaše heslo se nikdy neukládá jako text. Prochází 600 000 koly
PBKDF2-HMAC-SHA256 s náhodnou solí a uchovává se jen výsledek — na vašem vlastním stroji, v souboru,
který instalátor nikdy nikam neposílá. Při přechodu ze starší verze vaše stávající heslo funguje dál;
při příštím přihlášení se automaticky znovu zabezpečí.

**Zámek po chybném hesle.** Pět neúspěšných pokusů zamkne dané zařízení na 15 minut a přihlašovací
obrazovka odpočítává zbývající pokusy. Platí to **pro každé zařízení zvlášť**, a to záměrně: pokud někdo začne
hádat heslo na vašem odkazu pro přístup mimo domov, zamkne se on, zatímco vy se z domova stále normálně
přihlásíte. Zámek přežije i restart Toolkitu, takže ho nelze zrušit vypnutím a zapnutím.

**Zapomněli jste ho?** Použijte *Zapomněli jste heslo?* na přihlašovací obrazovce — viz [Řešení potíží](Troubleshooting-cs).
Vymaže heslo k dashboardu a odhlásí Toolkit z vašeho účtu Lymow, takže se cizí člověk nedostane
k vaší sekačce jen s novým heslem.

## Krok 3 — Přihlaste se účtem Lymow

Vyberte **oblast** a přihlaste se. Oblast musí odpovídat té, ve které byl váš účet Lymow
vytvořen:

- **USA**
- **Evropa**
- **Sydney**
- **Hongkong**

> **Sekačka se nezobrazuje?** V devíti případech z deseti je to špatná oblast. Použijte **Odhlásit se** v
> záhlaví a přihlaste se znovu s jinou.

### E-mail a heslo

Funguje všude bez dalších kroků. Nejjednodušší možnost, zvlášť na serveru bez grafického prostředí.

### Přihlásit se přes Google

Podporováno na Windows, macOS, Linuxu, v Dockeru i v doplňku pro Home Assistant. Jak se dokončí,
záleží na tom, kde právě sedíte:

- **U počítače, na kterém Toolkit běží** — otevře se přihlašovací okno, vyberete svůj účet
  Google a dokončí se to samo. Okno se může **samo zavřít** v okamžiku, kdy Google
  předá řízení zpět; to je normální. Vraťte se na kartu Toolkitu a jste přihlášeni.
- **Při prohlížení z telefonu nebo jiného počítače** — přihlašovací prohlížeč běží **na počítači s
  Toolkitem** a přenáší se do dashboardu. Počítejte se dvěma věcmi:
  - **Správce hesel** ve vašem telefonu **nic nedoplní**, protože prohlížeč neběží ve vašem
    telefonu. Mějte heslo ke Googlu připravené k jednorázovému napsání.
  - Vše ostatní se dokončí samo — nic se nekopíruje ani nevkládá.

### Přihlásit se přes Apple *(v2.5)*

Pro účty aplikace Lymow, které jsou účty Apple. Funguje všude tam, kde funguje přihlášení přes Google — na Windows,
macOS, Linuxu, v Dockeru i v doplňku pro Home Assistant — a dokončí se stejným způsobem:

- **U počítače, na kterém Toolkit běží** — přihlašovací stránka Applu se otevře ve vašem vlastním prohlížeči. Zadejte
  e-mail a heslo ke svému účtu Apple a pak šestimístný kód, který Apple zobrazí na vašem iPhonu, iPadu
  nebo Macu. K dispozici je tu i vlastní možnost Applu **Přihlásit se přes iPhone**.
- **Při prohlížení z telefonu nebo jiného počítače** — přihlašovací stránka běží **na počítači s
  Toolkitem** a přenáší se do dashboardu. Přihlaste se e-mailem a heslem ke svému účtu Apple a šestimístným
  kódem; **„Přihlásit se přes iPhone“ se tam nenabízí**, protože tato možnost vyžaduje, aby prohlížeč byl
  zařízením vedle vašeho iPhonu, a tento jím není. Správce hesel ve vašem telefonu také nic nedoplní —
  mějte heslo připravené k jednorázovému napsání.

### Zůstat přihlášen *(v1.49)*

Vaše přihlášení k Lymow má životnost danou vlastním cloudem Lymow — zhruba měsíc — a nic v
Toolkitu ji nedokáže prodloužit. Když vyprší, Toolkit hlásí **„Váš token vypršel, přihlaste se prosím
znovu.“** a znovu zobrazí tuto obrazovku s předvyplněným e-mailem a oblastí. Vaše sekačka,
její mapa, vaše zóny i všechna nastavení zůstávají nedotčené a uložený odkaz pro přístup mimo domov
funguje dál, takže se můžete přihlásit odkudkoli.

Aby k tomu vůbec nedocházelo, zaškrtněte před přihlášením **Zůstat přihlášen**. Toolkit se pak
od té chvíle přihlašuje sám. Kvůli tomu si na daném počítači uloží vaše heslo Lymow, proto vás nejprve
požádá o potvrzení a řekne vám, co ho tam chrání:

- **Windows a macOS** ho svěří vlastní ochraně operačního systému.
- **Vše ostatní, včetně každého Raspberry Pi**, ho váže na hardware daného stroje — zkopírovaná
  SD karta, zkopírovaná složka ani záloha na jiném stroji nic neotevřou.

Ve výchozím stavu je to vypnuté. Uložené heslo odstraníte tak, že to při příštím přihlášení odškrtnete, nebo
použijete **Odhlásit se**. **Účty Google a Apple to nemohou použít** — není žádné heslo k uložení, takže se Google
a Apple ptají znovu zhruba jednou za měsíc.

Cokoli, co si může přečíst kdokoli s plným přístupem k tomu počítači, si může přečíst, dokud Toolkit běží; to
platí o každé aplikaci, která se přihlašuje sama, včetně oficiální aplikace Lymow. Čemu to brání, je aby byla kopie
vašich souborů k něčemu jinde.

Podrobnosti pro jednotlivé platformy jsou v každém instalačním návodu: **[Windows](Install-Windows-cs)** ·
**[macOS](Install-macOS-cs)** · **[Linux](Install-Linux-cs)** · **[Docker](Install-Docker-cs)** ·
**[Home Assistant](Install-Home-Assistant-cs)**.

## Krok 4 — Vyberte sekačku

Pokud má váš účet jen **jednu** sekačku, Toolkit se k ní připojí automaticky. Máte-li jich víc,
vyberte ji v záhlaví — a příště se otevře na **sekačce, kterou jste použili naposledy**.

> **Bezpečnost při více sekačkách:** když přepnete sekačku, Toolkit zobrazuje *„Načítá se aktuální mapa
> této sekačky…“*, dokud nedorazí vlastní živá mapa dané sekačky. Je to záměr — znemožňuje to
> poslat příkaz proti mapě jiné sekačky, což by mohlo způsobit, že robot ztratí
> svou polohu.

## Krok 5 — Nechte ho zahřát

**Kalendář** a mapa **Čerstvost** čtou vaši *skutečnou* historii sekání z cloudu Lymow, stránku
po stránce, plus podrobnosti o každém jednotlivém sekání. Toolkit obojí začne načítat v okamžiku, kdy se
připojíte, takže obvykle jsou hotové, než je otevřete — při prvním otevření nebo přes
pomalé připojení ale počítejte s krátkým točícím se kolečkem. Poté je to v mezipaměti a dokud Toolkit
běží, zůstává to připravené.

## Krok 6 — Nastavte ho pro skutečné používání

Rozumný první průchod:

1. **[Nastavení](Settings-Tab-cs)** → nastavte jednotky (Imperiální/Metrické), poté **Časové pásmo** (má vlastní
   sekci) — nastavte pásmo, ve kterém je **sekačka**. Řídí každý čas, který Toolkit zobrazuje, i
každý čas, podle kterého jedná: protokoly, kalendář sekání, plány, noční světla a automatické aktualizace.
2. **[Nastavení](Settings-Tab-cs)** → zapněte **[bezpečnostní pojistky](Safety-Guards-and-Auto-Recovery-cs)**,
   které chcete. Kvůli této funkci si většina lidí Toolkit instaluje.
3. **[Přehled](Overview-Tab-cs)** → otevřete **Nastavení sekání** a zkontrolujte svá
   **[nastavení sekání](Cutting-Settings-Explained-cs)**.
4. **[Kalendář](Calendar-and-Scheduling-cs)** → nastavte plán.
5. **[Vzdálený přístup a váš telefon](Remote-Access-and-Phone-cs)** → naskenujte QR kód a přidejte si ho na
   plochu telefonu.

## Jediné pravidlo, které si zapamatujte

**Toolkit funguje jen tehdy, když běží.** Plánování, bezpečnostní automatická pauza a obnovení po chybě,
teplotní mapy i záznam historie se všechny odehrávají na *vašem počítači*, ne v sekačce.
Karta prohlížeče otevřená být **nemusí** — program ale běžet musí. Na
Windows a Linuxu to instalátory nastaví jako stále běžící službu na pozadí; na macOS
necháte běžet `./lymow`; u Dockeru a Home Assistantu se o to stará kontejner.

## Zasekli jste se?

**[Řešení potíží](Troubleshooting-cs)** pokrývá nedostupnou stránku, špatnou oblast, chybějící sekačku v seznamu
a hlášku „tento účet používá jiná aplikace“.


## Dvoufázové ověření při prvním spuštění

Obrazovka **Vytvořit heslo aplikace** má přepínač **Zapnout dvoufázové ověření** (v1.51.0). Přepněte jej a nastavení přes QR kód pro vaši ověřovací aplikaci proběhne hned po nastavení hesla — úplný návod včetně záložních kódů najdete v **[Dvoufázovém ověření](Two-Factor-Authentication-cs)**.
