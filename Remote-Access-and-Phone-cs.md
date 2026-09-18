🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Vzdálený přístup a váš telefon

Dvě různé věci, které se často zaměňují:

1. **Na vlastní Wi-Fi** — Toolkit otevřete na adrese `http://<computer-IP>:8787`. Funguje
   rovnou, z vaší sítě nic neodchází.
2. **Mimo domov** — bezplatný zabezpečený odkaz, který funguje odkudkoli, **bez zakládání
   účtu, bez nastavování routeru a bez přesměrování portů**.

## Na domácí Wi-Fi

Zjistěte adresu počítače, na kterém Toolkit běží:

| OS | Jak |
|---|---|
| Windows | `ipconfig` v PowerShellu → **IPv4 Address** |
| macOS |  → System Settings → Wi-Fi → Details |
| Linux | `hostname -I` nebo `ip addr` |
| Home Assistant | IP adresa vašeho stroje s Home Assistant |

Pak v telefonu (na stejné Wi-Fi): `http://<that-IP>:8787`.

Pokud se nepřipojí, jde téměř vždy o **firewall** na hostiteli — viz
**[Řešení potíží](Troubleshooting-cs)**.

## Mimo domov — trvalý odkaz

V **[Nastavení](Settings-Tab-cs)** → telefon a vzdálený přístup vám Toolkit dá odkaz, který
funguje odkudkoli přes internet.

- **Trvalý.** Adresa **zůstává stejná** i po restartu sekačky nebo Toolkitu. (Ve starších
  verzích se adresa měnila při každém restartu, a právě proto přestávaly fungovat uložené QR
  kódy. To je opraveno.)
- **Ověřený, než se zobrazí.** Toolkit před zobrazením QR kódu zkontroluje, že se odkaz
  opravdu připojí — takže nikdy nenaskenujete mrtvý odkaz.
- **Bez účtu, bez změn routeru.** Váš počítač volá *ven*; nic se nepřesměrovává přes port.
- **Stále chráněný heslem k dashboardu.** Odkaz neruší ověřování.

## Vypnutí přístupu mimo domov

Někdo dá přednost tomu, aby byl Toolkit dostupný **jen** z vlastní sítě — například když se domů
připojujete přes VPN. Na to slouží přepínač hned vedle tlačítka **QR** v liště v horní části
dashboardu, označený **Vzdálený přístup**. Ve výchozím stavu je **zapnutý**.

**Co „vypnuto“ ve skutečnosti dělá.** Nejen že skryje odkaz — **úplně vypne tunel pro přístup mimo
domov**. Adresa `mower-xxxx.lymowtk.cc` přestane fungovat pro všechny včetně vás a nic z vašeho
není dostupné z internetu. QR pro telefon pak nabídne vaši domácí adresu
(`http://your-ip:8787`) a nic jiného.

**VPN i tak funguje.** I s vypnutým přepínačem se k Toolkitu dostanete přes VPN, protože VPN
zařadí váš telefon do vaší domácí sítě — domácí adresa prostě funguje bez dalšího nastavování.

**Nelze ho vypnout, když jste mimo domov.** Pokud si dashboard prohlížíte *přes* vzdálený odkaz, je
přepínač zašedlý, abyste si omylem nepřerušili vlastní spojení. Udělejte to z domova nebo přes VPN.

**Zapnout ho zpět jde odkudkoli** — vzdálený odkaz se sám vrátí během několika sekund.

**Co znamená značka vedle přepínače.** ✅ vzdálený odkaz běží. ⌛ **Spouští se** — připojuje se. Červený ❌ přichází s krátkým důvodem: **Relay odmítl klíč — registruje se znovu** se během asi 30 sekund napraví sám. **Adresu používá jiný Toolkit na tomto účtu** znamená, že druhý Toolkit přihlášený ke stejnému účtu Lymow — například doplněk Home Assistant a PC — už vaši adresu drží; držet ji může vždy jen jeden a tento to zkouší znovu každých 30 sekund a převezme ji, jakmile ten druhý zmizí. **Přebírá se adresa zpět od staré kopie tohoto Toolkitu** znamená, že tunel, který na tomto počítači zanechala předchozí verze, adresu stále držel a nová verze si ji bere zpět, což trvá několik sekund. **Relay tuto adresu odmítl — registruje se znovu** znamená, že za adresou nikdo není a relay pro ni ještě nezná klíč tohoto Toolkitu; zaregistruje se znovu sám. **Relay není dostupný** znamená, že se tento počítač teď nemůže k relay serveru dostat. **Služba neběží** znamená, že je přístup mimo domov vypnutý nebo na tomto počítači neběží jeho pomocník.

**Pamatuje se.** Nastavení přežije restarty, reboot i aktualizace. Když ho vypnete, zůstane vypnuté,
dokud ho zase nezapnete.

## Přidání na plochu telefonu

1. Otevřete Toolkit v telefonu — naskenujte **QR kód** v Nastavení nebo zadejte adresu.
2. Použijte v prohlížeči **Přidat na plochu**:
   - **iPhone/iPad (Safari):** tlačítko Sdílet → *Přidat na plochu*
   - **Android (Chrome):** nabídka ⋮ → *Přidat na plochu* / *Instalovat aplikaci*
3. Teď se chová jako ikona aplikace — celá obrazovka, žádné ovládací prvky prohlížeče.

Naskenujte QR jednou a uložte si ho. Bude fungovat dál.

## 🔒 Bezpečnost — tuto část si prosím přečtěte

Odkaz pro přístup mimo domov zpřístupní váš dashboard **z internetu**. Je stále chráněn heslem k
dashboardu, ale toto heslo je teď jediné, co stojí mezi internetem a strojem s noži.

- **Použijte silné, jedinečné heslo k dashboardu.** Ne takové, které používáte i jinde.
- **Bezpečnější je jen LAN nebo VPN.** Pokud přístup mimo domov ve skutečnosti nikdy nepotřebujete,
  vzdálený odkaz nezapínejte. Pokud vám vyhovuje VPN do domácí sítě, je to ze všech možností ta
  nejbezpečnější.
- **Vypněte ho, když ho nepotřebujete.** Použijte přepínač **Vzdálený přístup** vedle tlačítka QR
  (viz [výše](#turning-away-from-home-access-off)) — vypnuto úplně zavře tunel a přes VPN se dovnitř
  stejně dostanete.
- **Chybná hesla mají omezenou četnost.** Pět neúspěšných přihlášení uzamkne dané zařízení na 15
  minut. Platí to pro každé zařízení zvlášť, takže někdo, kdo hádá heslo na vašem vzdáleném odkazu,
  nemůže uzamknout *vás*.
- **Kdokoli, kdo má odkaz a vaše heslo, může řídit vaši sekačku.** Podle toho s tím zacházejte.

Neexistuje žádný sdílený účet ani služba třetí strany, která by držela vaše přihlašovací údaje k
Lymow — odkaz jen tuneluje k *vašemu* Toolkitu — ale riziko vystavení je reálné, takže si na heslu
dejte záležet.

### Jak ho vypnout

Vzdálený odkaz vypnete v **[Nastavení](Settings-Tab-cs)**. Na Linuxu a macOS můžete instalaci
pomocníka při instalaci také úplně přeskočit:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Přístup přes LAN to tak jako tak neovlivní.

## Potřebuji to pro plánování?

**Ne.** Plány se spouštějí z počítače, na kterém Toolkit běží, ať už na dashboard vidíte, nebo ne.
Vzdálený přístup slouží čistě k tomu, abyste se na něj *vy* mohli dívat a mačkat tlačítka odjinud.

## Řešení potíží

**QR kód ani odkaz se neobjeví.**
Zobrazí se, jakmile jste přihlášeni k účtu Lymow, a teprve poté, co Toolkit ověří, že se odkaz
připojí. Po spuštění mu dejte chvíli.

Pokud obrazovka pro telefon stále ukazuje jen vaši **adresu na domácí WiFi** (`http://192.168.x.x:8787`),
přečtěte si, co je pod ní — od **v1.46.3** vám řekne, zda se pomocník pro vzdálený přístup ještě
stahuje, nebo proč se vzdálený přístup nemůže spustit.

Tento pomocník je součástí Windows, Dockeru a Home Assistant a na **Linuxu a macOS** se stahuje.
Pokud toto stahování při instalaci nedoběhlo, vzdálený přístup se nikdy nemohl spustit — ve verzích
před v1.46.3 dokonce bez jakékoli zprávy. **Aktualizujte na v1.46.3 nebo novější**: Toolkit si
pomocníka nainstaluje sám při spuštění a pokaždé, když vzdálený přístup zase zapnete. Nic není
třeba instalovat ručně.

Pro přímou kontrolu na stroji s Toolkitem:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` znamená, že pomocník je v pořádku a problém je jinde; `missing`, `broken` nebo `failed`
znamená samotného pomocníka. Instalátor také zapisuje, co udělal, do `vendor/cloudflared/install.log`
ve složce vašeho Toolkitu.

**Fungovalo to, teď ne.**
Zkontrolujte, že Toolkit stále běží a stroj má internet. Pokud vám vypadlo připojení k internetu,
odkaz se po jeho obnovení sám znovu naváže.

**Radši bych to nepoužíval(a) vůbec.**
Viz „Jak ho vypnout“ výše — přístup přes LAN funguje dál bez problémů.

Více v **[Řešení potíží](Troubleshooting-cs)**.
