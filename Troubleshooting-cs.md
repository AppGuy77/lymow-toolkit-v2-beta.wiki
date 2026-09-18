🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Řešení potíží

Začněte tady. Většina problémů spadá do jedné z těchto kategorií.

---

## Mapa vypadá špatně nebo na ní chybí moje sekačka

**Před verzí v1.49.1** mohl Toolkit, pokud vlastní mapa vaší sekačky ještě nedorazila, vykreslit **zálohu,
kterou jste uložili dříve** — někdy i měsíce starou — a nijak to neoznačit. To už nedělá:
zálohy se používají jen k obnovení. Pokud mapu nelze zobrazit, Toolkit vám nyní řekne proč
(spí, znovu se připojuje, cloudové spojení vašeho účtu drží jiná aplikace, nebo vypršelo přihlášení),
a když zobrazuje kopii z vašeho účtu Lymow, uvede, jak je tato kopie stará.

**Chybějící ikona sekačky** na jinak správné mapě byla samostatná chyba, opravená také ve v1.49.1:
sekačka zaparkovaná v počátečním bodě své mapy hlásila polohu způsobem, který mapa zahazovala. Pokud ikona
chybí i po aktualizaci, mapa nyní uvede, že žádná poloha nebyla nahlášena — některé
sekačky ji hlásí jen během sekání.

## „Refresh Token has expired“ / Toolkit vypadá připojený, ale nic nefunguje

Vaše přihlášení k Lymow vypršelo. Cloud Lymow dává každému přihlášení životnost zhruba měsíc a
nic zde ji nedokáže prodloužit.

**Od verze v1.49** to Toolkit řekne a sám zobrazí přihlašovací obrazovku s vyplněným e-mailem a
oblastí — přihlaste se a je hotovo. Zaškrtněte přitom **Zůstat přihlášen** a už se
znovu neptá ([jak je to chráněno](First-Run-and-Sign-In-cs)).

**Na verzi v1.48.2 a starší** vám to neměl jak sdělit: seznam sekaček selhal, tlačítka nic nedělala
a řešením bylo **Odhlásit se** (vpravo nahoře) a znovu se přihlásit — jediná akce, která uložené
přihlášení vymazala.

Na sekačce se nic nemění a váš uložený odkaz pro přístup mimo domov funguje dál, takže se můžete
přihlásit odkudkoli.

## 🌐 Dashboard se mi vůbec nedaří otevřít

**1. Opravdu běží?**

| Platforma | Kontrola |
|---|---|
| Windows | `Get-Service LymowToolkit` v PowerShellu — nebo použijte ikonu **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | je okno Terminálu s `./lymow` stále otevřené? |
| Docker | `docker compose ps` a `docker compose logs --tail 50` |
| Home Assistant | stránka doplňku musí hlásit **Started** |

**2. Dostane se k němu samotný hostitel?**

```bash
curl -v http://localhost:8787
```

- **Místně funguje, z jiných zařízení selhává** → firewall nebo špatná IP → sekce níže.
- **Selhává i místně** → zkontrolujte protokoly:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / karta **Log** doplňku
  - Hledejte `Uvicorn running on http://0.0.0.0:8787` — pokud tento řádek chybí, nikdy se
    nespustil a chyba nad ním říká proč.

**3. Používáte Docker a na `localhost` to funguje, ale z telefonu je spojení odmítnuto?**
Téměř jistě používáte špatný soubor compose. Linux/NAS/Pi používají `docker-compose.yml`;
Docker Desktop na macOS/Windows používá `docker-compose.desktop.yml`. Viz
**[Instalace s Dockerem](Install-Docker-cs)**.

---

## 📱 Na počítači funguje, z telefonu ne

1. **Správná adresa?** Použijte **IP adresu počítače v LAN**, ne `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · System Settings → Wi-Fi → Details (macOS).
2. **Stejná Wi-Fi?** Telefony se rády tiše přepnou na mobilní síť nebo na síť pro hosty, která je
   od zbytku LAN izolovaná.
3. **Firewall** — obvyklý viník:
   - **Linux:** `sudo ufw status verbose`; pokud port 8787 není povolen:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** potvrďte výzvu Dockeru/Windows, nebo v PowerShellu spuštěném jako správce:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (Instalátor `.msi` tato pravidla přidává za vás — pokud jste je odstranili, tímto je vrátíte.
     8788 přenáší obraz WiFi kamery do prohlížečů na dalších počítačích ve vaší síti.)
   - **macOS:** System Settings → Network → Firewall → povolte příchozí spojení.

---

## 🔑 Problémy s přihlášením

**Moje sekačka se nezobrazuje v seznamu.**
V devíti případech z deseti jde o **špatnou oblast**. Použijte **Odhlásit se** v záhlaví a poté se přihlaste
znovu s volbou **USA**, **Evropa**, **Sydney** nebo **Hongkong** — podle toho, kde byl váš účet Lymow
vytvořen.

**Přihlášení přes Google nebo Apple se nedokončí.**
- Prohlížíte z **telefonu nebo jiného počítače**? Přihlašovací prohlížeč běží na **počítači s
  Toolkitem**, takže správce hesel ve vašem telefonu nemůže nic doplnit — napište heslo jednou ručně.
- **Apple z telefonu nebo jiného počítače:** použijte e-mail a heslo ke svému účtu Apple a šestimístný
  kód. Možnost Applu **Přihlásit se přes iPhone** se nabízí jen tehdy, když se přihlašujete přímo
  na počítači s Toolkitem.
- Přihlašovací okno, které se **samo zavře**, je normální. Vraťte se na kartu Toolkitu; obvykle
  už jste přihlášeni.
- Na **linuxovém serveru bez grafického prostředí** používá přihlášení Chromium přímo na stroji. Pokud ho nebylo možné nainstalovat,
  použijte místo toho **e-mail/heslo** — nic z toho nepotřebuje.
- Viz **[První spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

**Zapomněl(a) jsem heslo k dashboardu.**
Použijte **Zapomněli jste heslo?** na zamykací obrazovce. Vymaže heslo, abyste mohli nastavit nové, a pro
jistotu také odhlásí Toolkit z vašeho účtu Lymow — aby se nikdo nedostal k vaší sekačce jen
s novým heslem. Poté se znovu přihlásíte k Lymow; mapy, zálohy i nastavení zůstávají zachovány.

Dokud se znovu nepřihlásíte k Lymow, plánovaná sekání a bezpečnostní pojistky jsou zastaveny.

---

## 🔌 „Tento účet používá jiná aplikace“ / stále se odpojuje

**Cloud Lymow povoluje jedno spojení na účet.** Pokud je zároveň přihlášená oficiální aplikace v telefonu, druhá
instalace Toolkitu (třeba NAS *a* doplněk pro Home Assistant) nebo jiná integrace,
střídavě se navzájem vyhazují offline.

Toolkit to rozpozná a zachová se rozumně — oznámí to v záhlaví, uvolní tempo
místo boje o spojení a každý výpadek zaznamená do **Protokolu událostí**. Příkazy
jako přepnutí světla krátký výpadek přečkají, místo aby selhaly.

**Řešení:** provozujte **jednu** instanci Toolkitu a oficiální aplikaci Lymow zavírejte, když ji
zrovna aktivně nepoužíváte.

Záhlaví také rozlišuje **„znovu se připojuje…“** od zdravého nečinného spojení, takže
poznáte rozdíl mezi skutečným problémem a pouhým klidem.

---

## 🎯 Zóna se seká špatným vzorem nebo nastavením

Před verzí v1.50.3 mohlo spuštění sekání tiše smazat část nastavení zóny uložených v
sekačce (sekačka nahrazuje nastavení zóny jako celek a Toolkit zapisoval jen jejich část) — zóna
s vlastním úhlem se pak sekala globálním vzorem. v1.50.3 zápisy opravuje, ale zóna,
která už byla smazána, zůstane smazaná, dokud se znovu nezapíše: **otevřete nastavení té zóny a
jednou stiskněte Uložit**. Protokol událostí pak ukáže „Zone settings sent“ a „Zone settings confirmed on
the mower“ se vším, co zóna skutečně použije.

## 📷 Kamera se nespustí

1. **Je sekačka vzhůru?** Spící sekačka ve stanici nemůže kameru napájet. Probuďte ji a zkuste to
   se sekačkou **mimo stanici**.
2. **Wi-Fi vs. 4G.** Bezplatná cesta Wi-Fi kamery funguje jen tehdy, když je **Toolkit ve stejné
   síti jako sekačka**. Pokud je nainstalován jinde, kamera vždy používá **4G — mobilní data**.
   Stavový řádek vám říká, kterou z nich právě používáte.

2b. **VÁŠ ROUTER MUSÍ POVOLOVAT MULTICAST.** To je zdaleka nejčastější příčina toho, že „Wi-Fi kamera
   se nikdy nepřipojí, vždy spadne na 4G“ — a vypadá to přesně jako rozbitá kamera, v
   Toolkitu **i** v oficiální aplikaci Lymow. Wi-Fi kamera je **přímé spojení mezi vaším
   telefonem/PC a sekačkou** a obě strany se navzájem hledají pomocí **multicastu** (mDNS). Pokud váš router
   multicast mezi bezdrátovými zařízeními blokuje nebo ořezává, nikdy se nemohou potkat, takže obraz nikdy
   nenaběhne. Zkontrolujte na routeru toto (názvy se liší podle značky):

   | Nastavení | Nastavte na |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Funkční příklad (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **VYPNUTÍ IGMP Snooping Wi-Fi kameru
   rozbije** — musí být ZAPNUTÝ, spolu s multicast routingem.

   Také se ujistěte, že sekačka a váš telefon/PC jsou ve **stejné síti** — ne v síti pro hosty nebo IoT
   síti, které většina routerů záměrně izoluje od všeho ostatního.

   Když se to stane, s vaší sekačkou ani s Toolkitem není nic v nepořádku: **4G funguje dál**, protože
   jde ven přes cloud místo přes vaši vlastní síť.

2c. **SLABÝ signál Wi-Fi je jiný problém.** Pokud Toolkit hlásí *„Wi-Fi signal too weak for
   video“* s hodnotou **-75 dBm** nebo nižší, žádné nastavení routeru nepomůže — vlastní Wi-Fi
   sekačky je z místa, kde stojí, příliš slabá na přenos videa. Přesuňte sekačku blíž, přidejte
   přístupový bod / opakovač poblíž trávníku, nebo použijte pro kameru 4G. (Telemetrie a příkazy jsou
   drobné a slabé spojení přežijí dlouho poté, co video přestane fungovat.)
3. **Vynucení.** Ovládací prvek **Spojení kamery** (Auto / Wi-Fi / 4G) vám umožní vybrat. Pokud vaše
   sekačka běží vždy jen na mobilní síti, nastavte **4G**. Volba platí pro každou sekačku zvlášť a je společná
   pro záložku Ovládání, kameru Přehledu i mřížku, na každém zařízení, ze kterého se přihlásíte.
3b. **Odmítnutý obraz řekne proč.** Když Toolkit WiFi obraz nezobrazí, stav uvede důvod — například že sekačka
   ještě nenahlásila svou vlastní adresu a záznam v cloudu pro ni je adresou jiné sekačky — a zkusí to znovu sám,
   jakmile sekačka odpoví. Obecná rada „stejná síť / multicast“ se objeví jen tehdy, když neodpovědělo vůbec nic.
3c. **„Přes Toolkit“ je relé** (v2.1.8). Mimo domov, přes Home Assistant nebo Nabu Casa a také tehdy, když se
   přímé spojení nepodařilo navázat, si Toolkit vyzvedne obraz z kamery přes vaši domácí síť a přepošle vám ho.
   Pokud stav hlásí *„WiFi přes Toolkit odmítnuto: …“*, slova za dvojtečkou jsou vlastní důvod Toolkitu —
   například zaplněný datový disk (Toolkit uvede, kolik na něm zbývá místa). Když iPhone ukazuje **„Klepnutím
   spustíte živý obraz“**, automatické přehrávání zablokoval sám telefon (režim nízké spotřeby): klepněte na něj.
   Počítač s Windows na běžné stránce `http://` přehrává relé přes WebRTC skrz port 8788 počítače s Toolkitem;
   *„nedostal se k video portu počítače s Toolkitem“* znamená, že je tento port blokovaný firewallem počítače
   s Toolkitem (instalátor pro Windows ho otevírá; Docker Desktop potřebuje mapování `8788` ze souboru compose).
4. **Na 4G to jednou samo zopakuje** a poté jasně řekne, že se nepodařilo spustit, místo aby se
   točilo donekonečna. Přenos, který vypadne uprostřed streamu, hlásí **„spojení ztraceno“**.
5. **Na macOS nebo Linuxu před verzí v1.44.0 Wi-Fi kamera nikdy vůbec nefungovala.** Nebyla nainstalována
   potřebná součást (ffmpeg), takže při každé relaci tiše spadla na **4G — mobilní data**.
   Aktualizace to opravuje — a od v1.50.2 se ffmpeg nepoužívá vůbec: Wi-Fi kamera běží na
   mnohem menším pomocníkovi (go2rtc), kterého za vás nastaví instalátor a oznámí vám, pokud to nejde.
6. **Na macOS instalujte s `sudo`.** Bez něj Toolkit běží jako běžná aplikace na pozadí
   a macOS takovým aplikacím brání v přístupu k zařízením ve vaší vlastní síti — kamera selže s
   **„No route to host“**, přestože sekačka je dostupná. Viz
   **[Instalace na macOS](Install-macOS-cs)**.

Od v1.44.0 Toolkit říká, *proč* kamera selhala, místo aby vždy vinil Wi-Fi — chybějící
součást, nedostupná sekačka a odmítnutý stream se nyní hlásí odlišně.

Viz karta **[Ovládání](Remote-Tab-cs)**.

---

## 🌍 QR kód ukazuje jen mou místní IP adresu

Obrazovka pro telefon ukazuje `http://192.168.x.x:8787` a odkaz pro přístup mimo domov se nikdy neobjeví.

Odkaz pro přístup mimo domov potřebuje malý pomocný program. Na Windows, v Dockeru a v Home Assistantu je součástí balíčku
a při instalaci na **Linuxu nebo macOS** se stahuje — takže pokud se stahování nedokončilo, vzdálený
přístup se nikdy nemohl spustit. Před verzí **v1.46.3** to nic neoznámilo, a proto to vypadalo, jako by
odkaz byl prostě jen pomalý.

**Aktualizujte na v1.46.3 nebo novější.** Toolkit si pomocníka nainstaluje sám při spuštění a pokaždé, když
vzdálený přístup znovu zapnete, před použitím ověří, že funguje, a obrazovka pro telefon nyní říká,
zda se stahuje nebo proč se nemůže spustit. Ručně není třeba nic instalovat.

Dvě další věci, které stojí za kontrolu: aby se odkaz vytvořil, musíte být **přihlášeni ke svému účtu Lymow**,
a přepínač **Vzdálený přístup** (vedle tlačítka QR) musí být zapnutý. Podrobnosti v
**[Vzdáleném přístupu a telefonu](Remote-Access-and-Phone-cs)**.

---

## 🔁 Značka u Přístupu mimo domov neustále přeskakuje mezi Spouští se a Služba neběží

Značka vedle přepínače **Přístup mimo domov** každých pár sekund přeskakuje mezi ⌛ Spouští se a ❌ Služba neběží — a přesto se adresa mower-xxxx na vašem telefonu stále otevře.

Před verzí **v2.5.1-beta** si relay uchovával jen jeden klíč na účet Lymow. Se dvěma Toolkity přihlášenými ke stejnému účtu — doplněk Home Assistant a PC, nebo nové PC, zatímco to staré ještě běží — vyhazoval každý z nich ten druhý z relay přibližně každých 30 sekund a vaše adresa dál fungovala z toho, který ji v tu chvíli držel. Blikající Toolkit byl ten odmítnutý.

**Aktualizujte na v2.5.1-beta nebo novější.** Oba Toolkity teď zůstávají zaregistrované a značka říká, co se skutečně děje: **Relay odmítl klíč — registruje se znovu** se během asi 30 sekund napraví sám; **Adresu používá jiný Toolkit na tomto účtu** znamená, že vaši adresu drží ten druhý Toolkit (držet ji může vždy jen jeden a tento to zkouší znovu každých 30 sekund); **Relay není dostupný** znamená, že se tento počítač teď nemůže k relay serveru dostat. Pokud jste chtěli provozovat jen jeden Toolkit, odhlaste se z toho, který už nepoužíváte — nebo ho odinstalujte. Podrobnosti v **[Vzdálený přístup a telefon](Remote-Access-and-Phone-cs)**.

---

## 🗓️ Plánované sekání neproběhlo

V pořadí podle pravděpodobnosti:

1. **Toolkit neběžel** — počítač vypnutý, uspaný, služba zastavená, kontejner mimo provoz.
   Plány se spouštějí z *vašeho počítače*. To je příčina číslo jedna.
2. **Časové pásmo** — **Nastavení → Časové pásmo** (od v1.45.0 vlastní sekce); plány se spouštějí v
   tomto místním čase, ne v časovém pásmu prohlížeče ani stroje, na kterém Toolkit běží.
3. **Sekačka nemohla vyjet** — ve stanici s poruchou, slabá baterie, nebo déšť s vypnutým „sekáním v dešti“.
4. **Navazující úloha téhož dne** stále čekala, až skončí předchozí sekání.
5. **Souběh spojení** — viz sekce výše.

**Protokol událostí** v **[Pokročilých datech](Advanced-Data-Tab-cs)** říká, co z toho to bylo.

---

## 🌱 Čerstvost / Kalendář vypadá špatně nebo je pomalý

**Při prvním otevření to chvíli trvá.** Čte vaši **skutečnou** historii sekání z cloudu
Lymow, stránku po stránce. Načítat začne, jakmile se připojíte, a poté si data ukládá do mezipaměti. Dokud
Toolkit běží, zůstávají připravená.

**Zóna, kterou jsem posekal(a), je stále červená.** Čerstvost započítává jen zóny, které **dokončené** sekání skutečně
nahlásilo jako posekané — nikdy nehádá. Přerušené sekání nebo sekání, které nenahlásilo žádný seznam zón,
neobarví nic. Je to záměr: příliš optimistická zelená je horší než zastaralá červená.

**Všechno je zelené / všechno je červené.** Zkontrolujte své prahové hodnoty ve dnech v
**[Nastavení](Settings-Tab-cs)** a zkuste přepnout **Pokročilé** (které zahrne každou sekačku na
účtu). Pokud je to i pak zjevně špatně, stojí to za
[nahlášení](Reporting-Bugs-and-Security-cs).

---

## 🖌️ Vybarvení posekané plochy vypadá špatně

- **Téměř nic není vybarveno, přestože průběh ukazuje 50–60 %?** To byla chyba, opravená ve
  **v1.45.1** — [aktualizujte](Updating-cs). Předtím Toolkit vykresloval hlášení sekačky jako tenkou
  stopu bodů místo ploch, které popisuje, takže se vyplňovaly jen úzké pruhy a otevřený
  trávník vypadal nedotčený.
- **Vybarvení vypadá mnohem tenčí než dřív?** To je záměr, od **v1.45.2**. Dříve se kreslilo
  zhruba čtyřikrát příliš široké — pás přibližně 1,7 m široký u sekačky, která seká 16 palců — což
  zakrývalo mezery. Nyní se kreslí ve skutečné šířce záběru sekačky, takže se vynechané pruhy a překryvy ukážou
  poctivě. Samotná vyplněná posekaná plocha se nezměnila; pochází přímo ze sekačky.
- **Všude zeleno kromě pár míst uvnitř zóny?** Ta místa jsou správně — sekačka
  hlásí části, které musela vynechat (překážky, terén, kam se nedostala), a Toolkit je zobrazuje,
  místo aby předstíral, že je zóna souvislá.
- **Dokončená zóna nyní ukazuje mezery tam, kde dřív byla souvisle zelená?** To je záměr, od
  **v1.48.2**. Dokončení zóny dříve vyplnilo celý její tvar, což přemalovalo i terén, na který
  se sekačka nikdy nedostala. Mapa nyní ukazuje jen to, co sekačka nahlásila jako posekané, takže
  dokončená zóna může vypadat děravě — a kde tak vypadá, je děravý i trávník.
- Ukazuje **aktuální relaci sekání** a **automaticky se smaže, když začne nové sekání** —
  z Toolkitu, z oficiální aplikace nebo z plánu.
- **Tlačítko 🗑️** ji trvale smaže, dokud znovu nezačnete sekat; toto smazání přežije restarty.
- Vypnutí přepínače **Posekáno** ji pouze **skryje** — záznam pokračuje.
- Vybarvuje se jen tam, kde sekačka skutečně seká, takže průchody jsou modré a zakázané zóny
  zůstávají prázdné. To je správně, ne chyba.

---

## ⏸️ Sekačka se pořád pozastavuje (nebo se nepozastaví nikdy)

**Neustále se pozastavuje na jednom místě.** To místo vám říká něco skutečného — podívejte se na něj v
**[Teplotní mapě spojení a Teplotní mapě přesnosti](RTK-and-Link-Heat-Maps-cs)**. Pokud tam sekačka na kameru
opravdu jede dobře, nastavte pro tu zónu nebo průchod **Jen při úplném výpadku** nebo **Zde nikdy
nepozastavovat** (pojistka spojení), nebo jí dejte volnější limit přesnosti. Nastavte to pro *to místo*, ne globálně.

**Pozastaví se hned při startu sekání, i když je nastaveno „Přeskočit u stanice“.** Opraveno ve v1.41. Dvě
samostatné chyby: nastavení se u stanice nikdy nepoužilo a hodnota pojistky přesnosti se nikdy
neuložila, takže se při každém opětovném připojení a restartu vynulovala. Aktualizujte a poté zkontrolujte, že hodnota
po restartu stále platí.

**Neopustí stanici.** Pokud stanice stojí v garáži, stodole nebo těsně u domu, fix i
rádiové spojení jsou právě tam špatné. Zvyšte **Přeskočit u stanice** — obě pojistky ho mají,
až do 100 m.

**Pár sekund po odjezdu z nabíjecí stanice se pozastavila s „Jen GPS“ na obrazovce a oficiální aplikace hlásila Fixed.** Před v2.2.2 hlídač přesnosti posuzoval jen příznak polohování sekačky a ten příznak ukazuje Jen GPS 5 až 30 sekund po každém odjezdu, zatímco RTK přijímač zůstává na Fixed s centimetrovou přesností. Od v2.2.2 verdikt vychází z obou údajů, takže aktualizujte. Pokud se to děje dál, otevřete RTK logy: řádek s **Kval. fixu** 1 a **RTK** 2 je právě ten výpadek, za který se přijímač zaručil; řádek s **Fix** 0 nebo 1 a **RTK** 0 je skutečná ztráta fixu na tom místě.

**Nastavil(a) jsem volný limit a stále se pozastavuje.** Ve verzích před v1.39 velmi špatné čtení přimělo
Toolkit vyhodnotit většinu pozemku naráz a použít nejpřísnější limit, jaký kdekoli našel, takže
volný limit nastavený pro to přesné místo nemohl nikdy platit. Aktualizujte. Také zkontrolujte, zda nic, co se s tím místem
*překrývá*, nemá přísnější nastavení — nejpřísnější vždy vítězí.

**Nikdy se nepozastaví.** Ověřte, že hlavní přepínač pojistky je v okně ⚙️ zapnutý a že Toolkit
skutečně běží — pojistky fungují jen tehdy, když běží.

**Náhodné pauzy, oba RTK hlídače vypnuté, nic z oficiální aplikace, Pokračovat vždy funguje.** To bylo pravidlo odporu. Sekačka hlásí „zaseknutá – uvolňuje se“ pokaždé, když couvne a otočí se, aby něco objela, a každá verze před v2.2.3 ji pozastavila v okamžiku, kdy se tento stav objevil — a přerušila tak manévr, který by sekačka sama dokončila — a při vypnutém automatickém pokračování pak stála pozastavená bez kódu poruchy (tedy bez upozornění v aplikaci). Místa se špatným RTK to zhoršují: sekačka tam více uhýbá a prokluzuje. Od v2.2.3 dává pravidlo sekačce nejprve **30 sekund**, aby se uvolnila sama, jako to dělá oficiální aplikace. Aktualizujte a pak otevřete protokol událostí: každý řádek **Sekání pozastaveno** nyní říká, **kdo pozastavil** — Toolkit (a které pravidlo, hlídač nebo tlačítko), nebo „nepříkázáno Toolkitem“, což znamená, že se sekačka pozastavila sama nebo to udělala jiná aplikace. Tento řádek je první, co si u každé nečekané pauzy přečíst.

## 🎮 Dálkové ovládání mi ukončilo sekání

Opraveno ve v1.41. Opuštění ručního ovládání dříve sekání zrušilo a zahodilo jeho průběh. Nyní
sekání místo toho **pozastaví**, takže stisknete **Pokračovat** a pokračuje dál.

Od v2.2.3 k této pauze dochází jen tehdy, když sekačka skutečně byla dálkově ovládána. Akce zastavit, dokovat a zrušit z Home Assistantu také pro jistotu vyvedou sekačku z režimu dálkového ovládání, a před v2.2.3 tento krok pozastavil sekačku, která prostě jen sekala. Protokol událostí říká buď **Dálkové ovládání opuštěno — sekání pozastaveno**, nebo **Dálkové ovládání opuštěno — sekání nebylo pozastaveno**.

## 🔒 „Update check failed — certificate verify failed“

Opraveno ve **v1.48.2**. Pokud máte dřívější verzi, budete muset jednou aktualizovat ručně (stáhněte
instalátor z [nejnovějšího vydání](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
poté už aktualizace v aplikaci fungují normálně.

Toolkit se mohl přihlásit, zobrazit vaši sekačku a bezvadně běžet, a přesto selhat při kontrole nebo instalaci
aktualizací s chybou certifikátu — a jeho vlastní hláška neužitečně naznačovala, že za to může antivirus nebo proxy.
Obvykle nemohl ani jeden. Různé části Toolkitu ověřovaly internetové certifikáty
proti různým seznamům a část, která má na starosti aktualizace, používala takový, který je na některých instalacích prázdný.
Každé spojení nyní používá stejný ověřený seznam, **přidaný k tomu, čemu váš počítač už
důvěřuje**, takže nic, co fungovalo dříve, nepřestane fungovat.

Pokud vaše pracoviště nebo antivirus zabezpečená spojení skutečně kontroluje, jeho certifikát není
v žádném standardním seznamu. Uložte ten certifikát do souboru a nastavte **`LYMOW_CA_BUNDLE`** na jeho cestu:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` a poté restartujte
  službu Lymow.
- **Linux/macOS:** přidejte `LYMOW_CA_BUNDLE=/path/to/root.pem` do prostředí služby a restartujte ji.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` se souborem uvnitř vašeho připojeného `./data`.

Pokud soubor nelze přečíst, Toolkit to oznámí, místo aby ho tiše ignoroval.

---

## ⚙️ Nastavení nedrží

- **Nastavení mapy vyžadují nečinnou sekačku.** Úhel sekání, rozestup, pořadí sekání, objezdy obvodu a
  podobné se zapisují do mapy a sekačka nesmí zrovna sekat.
- **Zkontrolujte pravidlo pro zóny.** Nic nevybráno = **globální**. Vybrané zóny = jen hodnoty,
  které se liší od globálních, se stanou vlastním nastavením **těchto zón**. Pokud se zdá, že se nastavení
  „vrací“, možná se díváte na jiný rozsah, než jste uložili, nebo globální uložení zvolilo
  **Přepsat zóny**. Viz **[Nastavení sekání](Cutting-Settings-Explained-cs)**.
- **Nastavení jednotlivých zón jsou uložena v sekačce**, takže platí bez ohledu na to, zda Toolkit
  běží. **Sken konfigurace mapy** (Nastavení → Pokročilé) vypíše pro každou zónu, co si sama ukládá
  a s čím bude sekat.
- Každý zápis do mapy se **zpětně načte a ověří**. Pokud se nepoužil, Toolkit vám to řekne,
  místo aby hlásil úspěch.

---

## 🪟 Windows Defender označil instalátor

Nepodepsaný **`.exe`** může vyvolat falešný poplach (často `Trojan:Script/Wacatac.H!ml`). Jde o
známou zvláštnost strojového učení, která postihuje nepodepsané instalátory napříč celým oborem. **Použijte `.msi`**
— přesně proto je výchozí. Viz **[Instalace na Windows](Install-Windows-cs)**.

---

## Verze ukazuje 0.0.0

Něco se pokazilo při instalaci nebo sestavení kontejneru. Přeinstalujte z
[nejnovějšího vydání](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), a pokud
to přetrvává, [nahlaste to](Reporting-Bugs-and-Security-cs).

---

## Stále nic?

1. Poznamenejte si svou **verzi** (záhlaví) a pomocí **📋 Kopírovat** zkopírujte **Protokol událostí** z
   **[Pokročilých dat](Advanced-Data-Tab-cs)**.
2. Zeptejte se ve [skupině na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/), nebo založte
   [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Nevkládejte** své přihlašovací údaje k účtu ani surová data mapy/GPS nikam veřejně.
