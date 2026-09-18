🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Riešenie problémov

Začnite tu. Väčšina problémov spadá do jednej z týchto kategórií.

---

## Mapa vyzerá zle alebo na nej chýba moja kosačka

**Pred verziou v1.49.1** mohol Toolkit v prípade, že vlastná mapa kosačky ešte nedorazila, vykresliť **zálohu,
ktorú ste si uložili skôr** – niekedy aj niekoľko mesiacov starú – bez akéhokoľvek označenia. Už to nerobí:
zálohy sa používajú iba na obnovenie. Ak mapu nemožno zobraziť, Toolkit vám teraz povie prečo
(kosačka spí, znova sa pripája, cloudové spojenie vášho účtu drží iná aplikácia alebo vypršalo prihlásenie),
a keď zobrazí kópiu z vášho účtu Lymow, uvedie, aká stará tá kópia je.

**Chýbajúca ikona kosačky** na inak správnej mape bola samostatná chyba, tiež opravená vo v1.49.1:
kosačka zaparkovaná v počiatočnom bode svojej mapy hlásila polohu spôsobom, ktorý mapa zahodila. Ak ikona
po aktualizácii stále chýba, mapa teraz uvedie, že nebola nahlásená žiadna poloha – niektoré
kosačky ju hlásia iba počas kosenia.

## „Refresh Token has expired“ / Toolkit vyzerá pripojený, ale nič nefunguje

Vaše prihlásenie do Lymow vypršalo. Cloud Lymow dáva každému prihláseniu životnosť približne jeden mesiac a
nič tu ju nedokáže predĺžiť.

**Od verzie v1.49** vám to Toolkit oznámi a sám zobrazí prihlasovaciu obrazovku s vyplneným e-mailom a
regiónom – prihláste sa a je hotovo. Keď už tam budete, začiarknite **Zostať prihlásený** a
už sa nebude pýtať znova ([ako je to chránené](First-Run-and-Sign-In-sk)).

**Vo verzii v1.48.2 a starších** vám to nemal ako oznámiť: zoznam kosačiek zlyhal, tlačidlá nič nerobili
a riešením bolo **Odhlásiť sa** (vpravo hore) a prihlásiť sa znova – jediná akcia, ktorá vymazala uložené
prihlásenie.

Kosačky sa to nijako nedotkne a váš uložený odkaz na prístup mimo domova funguje ďalej, takže sa môžete prihlásiť
odkiaľkoľvek.

## 🌐 Panel sa mi vôbec nedá otvoriť

**1. Naozaj beží?**

| Platforma | Kontrola |
|---|---|
| Windows | `Get-Service LymowToolkit` v PowerShelli – alebo použite ikonu **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | je okno Terminálu s `./lymow` stále otvorené? |
| Docker | `docker compose ps` a `docker compose logs --tail 50` |
| Home Assistant | stránka doplnku musí uvádzať **Started** |

**2. Dostane sa k nemu samotný hostiteľský počítač?**

```bash
curl -v http://localhost:8787
```

- **Lokálne funguje, z iných zariadení zlyháva** → firewall alebo nesprávna IP adresa → pozrite časť nižšie.
- **Zlyháva aj lokálne** → skontrolujte denníky:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / karta **Log** doplnku
  - Hľadajte riadok `Uvicorn running on http://0.0.0.0:8787` – ak chýba, program sa nikdy
    nespustil a chyba nad ním hovorí prečo.

**3. Používate Docker a na `localhost` to funguje, ale z telefónu je spojenie odmietnuté?**
Takmer určite používate nesprávny súbor compose. Linux/NAS/Pi používajú `docker-compose.yml`;
Docker Desktop na macOS/Windows používa `docker-compose.desktop.yml`. Pozrite
**[Inštalácia cez Docker](Install-Docker-sk)**.

---

## 📱 Na počítači funguje, z telefónu nie

1. **Správna adresa?** Použite **IP adresu počítača v sieti LAN**, nie `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Systémové nastavenia → Wi-Fi → Podrobnosti (macOS).
2. **Rovnaká Wi-Fi?** Telefóny sa rady potichu prepínajú na mobilné dáta alebo na sieť pre hostí,
   ktorá je izolovaná od zvyšku LAN.
3. **Firewall** – zvyčajný vinník:
   - **Linux:** `sudo ufw status verbose`; ak port 8787 nie je povolený:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** potvrďte výzvu Dockeru/Windowsu, alebo v PowerShelli spustenom ako správca:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (Inštalátor `.msi` tieto pravidlá pridá za vás – ak ste ich odstránili, týmto ich vrátite späť.
     Port 8788 prenáša obraz kamery cez WiFi do prehliadačov na iných počítačoch vo vašej sieti.)
   - **macOS:** Systémové nastavenia → Sieť → Firewall → povoľte prichádzajúce spojenia.

---

## 🔑 Problémy s prihlásením

**Moja kosačka sa nezobrazuje v zozname.**
V deviatich prípadoch z desiatich je to **nesprávny región**. Použite **Odhlásiť sa** v hlavičke a potom sa
prihláste znova s výberom **US**, **Európa**, **Sydney** alebo **Hong Kong** – podľa toho, kde bol váš účet Lymow
vytvorený.

**Prihlásenie cez Google alebo Apple sa nedokončí.**
- Pozeráte sa z **telefónu alebo iného počítača**? Prihlasovací prehliadač beží na **počítači s
  Toolkitom**, takže správca hesiel vo vašom telefóne ho nemôže vyplniť – heslo raz napíšte ručne.
- **Apple z telefónu alebo iného počítača:** použite e-mail a heslo k svojmu Apple účtu a 6-miestny
  kód. Možnosť Apple **Prihlásiť sa cez iPhone** sa ponúka len vtedy, keď sa prihlasujete priamo
  na počítači s Toolkitom.
- To, že sa prihlasovacie okno **samo zavrie**, je normálne. Vráťte sa na kartu Toolkitu; zvyčajne
  ste už prihlásení.
- Na **linuxovom serveri bez monitora** používa prihlásenie Chromium nainštalované priamo na ňom. Ak sa ho nepodarilo nainštalovať,
  použite namiesto toho **e-mail/heslo** – nič z toho nepotrebuje.
- Pozrite **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

**Zabudol som heslo do panela.**
Použite **Zabudli ste heslo?** na uzamknutej obrazovke. Heslo sa vymaže, aby ste si mohli nastaviť nové, a pre
istotu sa Toolkit zároveň odhlási z vášho účtu Lymow – aby sa nikto nedostal k vašej kosačke len
s novým heslom. Potom sa do Lymow prihlásite znova; vaše mapy, zálohy a nastavenia zostanú zachované.

Kým sa znova neprihlásite do Lymow, plánované kosenia a bezpečnostné ochrany sú zastavené.

---

## 🔌 „Tento účet používa iná aplikácia“ / stále sa odpája

**Cloud Lymow povoľuje jedno spojenie na účet.** Ak je súčasne prihlásená oficiálna aplikácia v telefóne, druhá
inštalácia Toolkitu (napríklad NAS *a* doplnok Home Assistant) alebo iná integrácia, striedavo sa
navzájom vyhadzujú offline.

Toolkit to rozpozná a zvládne to s prehľadom – oznámi to v hlavičke, namiesto boja o spojenie
uberie, a každý výpadok zaznamená do **Denníka udalostí**. Príkazy
ako prepnutie svetla krátky výpadok prečkajú namiesto toho, aby zlyhali.

**Riešenie:** spúšťajte **jednu** inštanciu Toolkitu a oficiálnu aplikáciu Lymow zatvorte, keď ju práve
aktívne nepoužívate.

Hlavička tiež rozlišuje **„znova sa pripája…“** od zdravého nečinného spojenia, takže
rozoznáte skutočný problém od pokojného stavu.

---

## 🎯 Zóna sa kosí s nesprávnym vzorom alebo nastaveniami

Pred verziou v1.50.3 mohlo spustenie kosenia potichu vymazať časť nastavení zóny uložených v
kosačke (kosačka nahrádza nastavenia zóny vcelku a Toolkit zapisoval iba ich podmnožinu) – zóna
s vlastným uhlom sa potom kosila globálnym vzorom. v1.50.3 zápisy opravuje, ale zóna,
ktorá už bola vymazaná, zostane vymazaná, kým sa nezapíše znova: **otvorte nastavenia tej zóny a
raz stlačte Uložiť**. Denník udalostí potom zobrazí „Zone settings sent“ a „Zone settings confirmed on
the mower“ so všetkým, čo zóna naozaj použije.

## 📷 Kamera sa nespustí

1. **Je kosačka prebudená?** Spiaca kosačka v stanici nemôže napájať kameru. Prebuďte ju a skúste to
   s kosačkou **mimo stanice**.
2. **Wi-Fi vs. 4G.** Bezplatná cesta kamery cez Wi-Fi funguje iba vtedy, keď je **Toolkit v rovnakej
   sieti ako kosačka**. Ak je nainštalovaný inde, kamera vždy používa **4G – mobilné dáta**.
   Stavový riadok vám povie, ktorú cestu práve používate.

2b. **VÁŠ ROUTER MUSÍ POVOĽOVAŤ MULTICAST.** Toto je jednoznačne najčastejšia príčina toho, že „kamera cez Wi-Fi
   sa nikdy nepripojí, vždy prepne na 4G“ – a vyzerá to presne ako pokazená kamera, v
   Toolkite **aj** v oficiálnej aplikácii Lymow. Kamera cez Wi-Fi je **priame spojenie medzi vaším
   telefónom/PC a kosačkou** a tie dve sa navzájom nájdu pomocou **multicastu** (mDNS). Ak váš router
   multicast medzi bezdrôtovými zariadeniami blokuje alebo obmedzuje, nikdy sa nestretnú, takže obraz sa nikdy
   nespustí. Skontrolujte na routeri tieto nastavenia (názvy sa líšia podľa značky):

   | Nastavenie | Nastavte na |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Funkčný príklad (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Vypnutie IGMP Snooping kameru cez Wi-Fi
   pokazí** – musí byť ZAPNUTÉ spolu s multicast routingom.

   Uistite sa tiež, že kosačka a váš telefón/PC sú v **rovnakej sieti** – nie v sieti pre hostí alebo IoT
   sieti, ktorú väčšina routerov zámerne izoluje od všetkého ostatného.

   Keď sa to stane, s kosačkou ani s Toolkitom nie je nič v neporiadku: **4G funguje ďalej**, pretože
   ide von cez cloud namiesto cez vašu vlastnú sieť.

2c. **SLABÝ signál Wi-Fi je iný problém.** Ak Toolkit hlási *„Wi-Fi signal too weak for
   video“* s hodnotou **-75 dBm** alebo nižšou, žiadne nastavenie routera nepomôže – vlastná Wi-Fi kosačky
   je z miesta, kde stojí, príliš slabá na prenos videa. Presuňte kosačku bližšie, pridajte
   prístupový bod / extender pri trávniku, alebo použite pre kameru 4G. (Telemetria a príkazy sú
   malé a prežijú slabé spojenie dlho po tom, čo video zlyhá.)
3. **Vynútenie.** Ovládací prvok **Spojenie kamery** (Auto / Wi-Fi / 4G) vám umožní vybrať. Ak vaša
   kosačka beží výhradne na mobilnej sieti, nastavte **4G**. Voľba platí pre každú kosačku zvlášť a je spoločná
   pre kartu Ovládanie, kameru Prehľadu aj mriežku, na každom zariadení, z ktorého sa prihlásite.
3b. **Odmietnutý obraz povie prečo.** Keď Toolkit WiFi obraz nezobrazí, stav uvedie dôvod — napríklad že kosačka
   ešte nenahlásila svoju vlastnú adresu a záznam v cloude pre ňu je adresou inej kosačky — a skúsi to znova sám,
   len čo kosačka odpovie. Všeobecná rada „rovnaká sieť / multicast“ sa objaví len vtedy, keď neodpovedalo vôbec nič.
3c. **„Cez Toolkit“ je relé** (v2.1.8). Mimo domova, cez Home Assistant alebo Nabu Casa, prípadne keď sa priame
   spojenie nepodarilo nadviazať, Toolkit načíta kameru cez vašu domácu sieť a prenesie vám ju.
   Ak stav hovorí *„WiFi cez Toolkit odmietnuté: …“*, slová za tým sú vlastný dôvod Toolkitu — napríklad
   plný dátový disk (Toolkit uvedie, koľko voľného miesta na ňom zostáva). Ak iPhone ukazuje **„Ťuknutím
   spustíte živý obraz“**, automatické prehrávanie zablokoval samotný telefón (režim nízkej spotreby): ťuknite naň.
   Počítač s Windowsom na obyčajnej stránke `http://` prehráva relé cez WebRTC pomocou portu 8788 počítača
   s Toolkitom; *„nedostal sa k video portu počítača s Toolkitom“* znamená, že tento port blokuje firewall
   počítača s Toolkitom (inštalátor pre Windows ho otvorí; Docker Desktop potrebuje mapovania `8788` zo súboru compose).
4. **Na 4G to raz skúsi znova samo** a potom jasne oznámi, že sa kameru nepodarilo spustiť, namiesto
   nekonečného načítavania. Prenos, ktorý vypadne uprostred, hlási **„connection lost“**.
5. **Na macOS alebo Linuxe pred verziou v1.44.0 kamera cez Wi-Fi vôbec nefungovala.** Komponent, ktorý
   potrebuje (ffmpeg), nebol nainštalovaný, takže potichu prepla na **4G – mobilné dáta** v každej
   relácii. Aktualizácia to opraví – a od v1.50.2 sa ffmpeg vôbec nepoužíva: kamera cez Wi-Fi beží na
   oveľa menšom pomocnom programe (go2rtc), ktorý inštalátor nastaví za vás a oznámi vám, ak to nedokáže.
6. **Na macOS inštalujte so `sudo`.** Bez neho beží Toolkit ako bežná aplikácia na pozadí
   a macOS takým aplikáciám bráni v prístupe k zariadeniam vo vašej vlastnej sieti – kamera zlyhá s hlásením
   **„No route to host“**, hoci kosačka je dostupná. Pozrite
   **[Inštalácia na macOS](Install-macOS-sk)**.

Od verzie v1.44.0 Toolkit hovorí, *prečo* kamera zlyhala, namiesto toho, aby vždy vinil Wi-Fi – chýbajúci
komponent, nedostupná kosačka a odmietnutý prenos sa teraz hlásia odlišne.

Pozrite **[Karta Ovládanie](Remote-Tab-sk)**.

---

## 🌍 QR kód zobrazuje iba moju lokálnu IP adresu

Obrazovka pre telefón zobrazuje `http://192.168.x.x:8787` a odkaz na prístup mimo domova sa nikdy neobjaví.

Odkaz na prístup mimo domova potrebuje malý pomocný program. Na Windows, v Dockeri a v Home Assistant je súčasťou balíka
a pri inštalácii na **Linux alebo macOS** sa sťahuje – takže ak sa to sťahovanie nedokončilo, prístup mimo domova
sa nikdy nemohol spustiť. Pred **v1.46.3** to nič neoznámilo, a preto to vyzeralo, že
odkaz je jednoducho pomalý.

**Aktualizujte na v1.46.3 alebo novšiu.** Toolkit si pomocný program nainštaluje sám pri spustení a vždy, keď
prístup mimo domova znova zapnete, pred použitím skontroluje, či funguje, a obrazovka pre telefón vám teraz povie,
či sa sťahuje alebo prečo sa nemôže spustiť. Ručne nie je potrebné nič inštalovať.

Ešte dve veci, ktoré stojí za to skontrolovať: aby sa odkaz vytvoril, musíte byť **prihlásení do svojho účtu Lymow**
a prepínač **Prístup mimo domova** (vedľa tlačidla QR) musí byť zapnutý. Podrobnosti v
**[Vzdialený prístup a telefón](Remote-Access-and-Phone-sk)**.

---

## 🔁 Značka pri Prístupe mimo domova neustále preskakuje medzi Spúšťa sa a Služba nebeží

Značka vedľa prepínača **Prístup mimo domova** každých pár sekúnd preskakuje medzi ⌛ Spúšťa sa a ❌ Služba nebeží — a napriek tomu sa adresa mower-xxxx na vašom telefóne stále otvorí.

Pred verziou **v2.5.1-beta** si relay uchovával iba jeden kľúč na účet Lymow. S dvoma Toolkitmi prihlásenými k rovnakému účtu — doplnok Home Assistant a PC, alebo nové PC, zatiaľ čo staré ešte beží — vyhadzoval každý z nich ten druhý z relay približne každých 30 sekúnd a vaša adresa ďalej fungovala z toho, ktorý ju v tej chvíli držal. Blikajúci Toolkit bol ten odmietnutý.

**Aktualizujte na v2.5.1-beta alebo novšiu.** Oba Toolkity teraz zostávajú zaregistrované a značka hovorí, čo sa skutočne deje: **Relay odmietol kľúč — registruje sa znova** sa do približne 30 sekúnd napraví sám; **Adresu používa iný Toolkit na tomto účte** znamená, že vašu adresu drží ten druhý Toolkit (naraz ju môže držať len jeden a tento to skúša znova každých 30 sekúnd); **Relay je nedostupný** znamená, že sa tento počítač teraz nedostane k relay serveru. Ak ste chceli prevádzkovať len jeden Toolkit, odhláste sa z toho, ktorý už nepoužívate — alebo ho odinštalujte. Podrobnosti v **[Vzdialený prístup a telefón](Remote-Access-and-Phone-sk)**.

---

## 🗓️ Plánované kosenie sa nespustilo

V poradí podľa pravdepodobnosti:

1. **Toolkit nebežal** – počítač vypnutý, uspaný, služba zastavená, kontajner neaktívny.
   Plány sa spúšťajú z *vášho počítača*. Toto je príčina číslo jeden.
2. **Časové pásmo** – **Nastavenia → Časové pásmo** (od v1.45.0 samostatná sekcia); plány sa spúšťajú v
   tomto miestnom čase, nie v časovom pásme prehliadača ani počítača, na ktorom Toolkit beží.
3. **Kosačka sa nemohla spustiť** – v stanici s chybou, slabá batéria alebo dážď s vypnutým „kosením v daždi“.
4. **Nadväzujúca úloha v ten istý deň** ešte čakala na dokončenie predchádzajúceho kosenia.
5. **Súperenie o spojenie** – pozrite časť vyššie.

**Denník udalostí** v **[Rozšírených údajoch](Advanced-Data-Tab-sk)** vám povie, ktorá to bola.

---

## 🌱 Čerstvosť / Kalendár vyzerá zle alebo je pomalý

**Pri prvom otvorení to chvíľu trvá.** Načítava sa vaša **skutočná** história kosenia z cloudu Lymow,
stránku po stránke. Načítavanie začne hneď po pripojení a potom sa výsledok ukladá do medzipamäte. Ak necháte
Toolkit bežať, zostane pripravený.

**Zóna, ktorú som pokosil, je stále červená.** Čerstvosť započíta iba zóny, ktoré **dokončené** kosenie skutočne
nahlásilo ako pokosené – nikdy neháda. Prerušené kosenie alebo kosenie, ktoré nenahlásilo žiadny zoznam zón,
nezafarbí nič. Je to zámer: príliš optimistická zelená je horšia než zastaraná červená.

**Všetko je zelené / všetko je červené.** Skontrolujte svoje prahové hodnoty dní v
**[Nastaveniach](Settings-Tab-sk)** a skúste prepnúť **Rozšírené** (zahrnie všetky kosačky na
účte). Ak je to stále jednoznačne zle, stojí to za
[nahlásenie](Reporting-Bugs-and-Security-sk).

---

## 🖌️ Vyfarbenie pokosenej plochy vyzerá zle

- **Takmer nič nie je vyfarbené, hoci priebeh hlási 50 – 60 %?** To bola chyba, opravená vo
  **v1.45.1** – [aktualizujte](Updating-sk). Predtým Toolkit vykresľoval hlásenie kosačky ako tenkú
  stopu bodov namiesto plôch, ktoré opisuje, takže sa vyplnili iba úzke pásy a
  otvorený trávnik vyzeral nedotknutý.
- **Vyfarbenie vyzerá oveľa tenšie než predtým?** To je zámer, od **v1.45.2**. Predtým sa kreslilo
  približne štyrikrát príliš široko – pás široký zhruba 1,7 m pre kosačku, ktorá kosí 16 palcov – čo
  zakrývalo medzery. Teraz sa kreslí v skutočnej šírke záberu kosačky, takže vynechané pásy a prekrytia sa zobrazujú
  pravdivo. Samotná vyplnená pokosená plocha sa nezmenila; pochádza priamo z kosačky.
- **Všetko zelené okrem niekoľkých miest vnútri zóny?** Tie miesta sú správne – kosačka
  hlási časti, ktoré musela vynechať (prekážky, terén, kam sa nedostala), a Toolkit ich zobrazuje
  namiesto toho, aby predstieral, že zóna je súvislá.
- **Dokončená zóna teraz ukazuje medzery tam, kde bývala súvisle zelená?** To je zámer, od
  **v1.48.2**. Dokončenie zóny predtým vyplnilo celý jej tvar, čo prekreslilo aj zem, na ktorú sa kosačka
  v skutočnosti nikdy nedostala. Mapa teraz zobrazuje iba to, čo kosačka nahlásila ako pokosené, takže
  dokončená zóna môže vyzerať nesúvislo – a tam, kde vyzerá, je nesúvislý aj trávnik.
- Zobrazuje **aktuálnu reláciu kosenia** a **automaticky sa vymaže, keď sa začne nové kosenie** –
  z Toolkitu, z oficiálnej aplikácie alebo podľa plánu.
- Tlačidlo **🗑️** ju vymaže natrvalo, kým znova nekosíte; toto vymazanie prežije aj reštarty.
- Vypnutie prepínača **Pokosené** ju iba **skryje** – zaznamenávanie pokračuje.
- Vyfarbuje sa iba tam, kde kosačka naozaj kosí, takže prechody sú modré a zakázané oblasti
  zostávajú prázdne. To je správne, nie chyba.

---

## ⏸️ Kosačka sa stále pozastavuje (alebo sa nepozastaví nikdy)

**Neustále sa pozastavuje na jednom mieste.** To miesto vám hovorí niečo skutočné – pozrite si ho v
**[Teplotnej mape spojenia a Teplotnej mape presnosti](RTK-and-Link-Heat-Maps-sk)**. Ak sa tam kosačka podľa svojej
kamery naozaj orientuje dobre, nastavte pre tú zónu alebo prechod **Iba pri úplnom výpadku** alebo **Tu nikdy
nepozastaviť** (ochrana spojenia), alebo jej dajte voľnejší limit presnosti. Nastavte to pre *to miesto*, nie globálne.

**Pozastaví sa hneď po spustení kosenia, aj keď je nastavené „Preskočiť blízko stanice“.** Opravené vo v1.41. Dve
samostatné chyby: nastavenie sa pri stanici nikdy nepoužilo a hodnota ochrany presnosti sa nikdy
neuložila, takže sa pri každom opätovnom pripojení a reštarte vynulovala. Aktualizujte a potom skontrolujte, že hodnota
po reštarte stále zostala.

**Neopustí stanicu.** Ak stanica stojí v garáži, v stodole alebo tesne pri dome, fix aj
rádiové spojenie sú práve tam slabé. Zvýšte **Preskočiť blízko stanice** – obe ochrany to majú,
až do 100 m.

**Pár sekúnd po odchode z nabíjacej stanice sa pozastavila s „Len GPS“ na obrazovke a oficiálna aplikácia hlásila Fixed.** Pred v2.2.2 strážca presnosti posudzoval len príznak polohovania kosačky a ten príznak ukazuje Len GPS 5 až 30 sekúnd po každom odchode, kým RTK prijímač zostáva na Fixed s centimetrovou presnosťou. Od v2.2.2 verdikt vychádza z oboch údajov, takže aktualizujte. Ak sa to deje ďalej, otvorte RTK logy: riadok s **Kval. fixu** 1 a **RTK** 2 je práve ten výpadok, za ktorý sa prijímač zaručil; riadok s **Fix** 0 alebo 1 a **RTK** 0 je skutočná strata fixu na tom mieste.

**Nastavil som voľný limit a aj tak sa pozastavuje.** Vo verziách pred v1.39 spôsobila veľmi zlá hodnota, že
Toolkit vyhodnotil väčšinu pozemku naraz a použil najprísnejší limit, ktorý kdekoľvek našiel, takže
voľný limit nastavený presne pre to miesto sa nikdy nemohol uplatniť. Aktualizujte. Skontrolujte tiež, či nič, čo sa
s tým miestom *prekrýva*, nemá prísnejšie nastavenie – najprísnejšie vždy vyhráva.

**Nikdy sa nepozastaví.** Overte, že hlavný vypínač ochrany je v okne ⚙️ zapnutý a že Toolkit
naozaj beží – ochrany fungujú iba vtedy, keď beží.

**Náhodné pauzy, oba RTK strážcovia vypnutí, nič z oficiálnej aplikácie, Pokračovať vždy funguje.** To bolo pravidlo odporu. Kosačka hlási „zaseknutá – uvoľňuje sa“ vždy, keď cúvne a otočí sa, aby niečo obišla, a každá verzia pred v2.2.3 ju pozastavila v okamihu, keď sa tento stav objavil — a prerušila tak manéver, ktorý by kosačka sama dokončila — a pri vypnutom automatickom pokračovaní potom stála pozastavená bez kódu poruchy (teda bez upozornenia v aplikácii). Miesta so zlým RTK to zhoršujú: kosačka tam viac uhýba a prešmykuje. Od v2.2.3 dáva pravidlo kosačke najprv **30 sekúnd**, aby sa uvoľnila sama, ako to robí oficiálna aplikácia. Aktualizujte a potom otvorte protokol udalostí: každý riadok **Kosenie pozastavené** teraz hovorí, **kto pozastavil** — Toolkit (a ktoré pravidlo, strážca alebo tlačidlo), alebo „neprikázané Toolkitom“, čo znamená, že sa kosačka pozastavila sama alebo to urobila iná aplikácia. Tento riadok je prvé, čo si pri každej nečakanej pauze prečítať.

## 🎮 Diaľkové ovládanie ukončilo moje kosenie

Opravené vo v1.41. Opustenie ručného ovládania predtým zrušilo kosenie a zahodilo jeho priebeh. Teraz
kosenie namiesto toho **pozastaví**, takže stlačíte **Pokračovať** a kosačka pokračuje ďalej.

Od v2.2.3 k tejto pauze dochádza len vtedy, keď kosačka skutočne bola diaľkovo ovládaná. Akcie zastaviť, dokovať a zrušiť z Home Assistantu tiež pre istotu vyvedú kosačku z režimu diaľkového ovládania, a pred v2.2.3 tento krok pozastavil kosačku, ktorá jednoducho len kosila. Protokol udalostí hovorí buď **Diaľkové ovládanie opustené — kosenie pozastavené**, alebo **Diaľkové ovládanie opustené — kosenie nebolo pozastavené**.

## 🔒 „Update check failed — certificate verify failed“

Opravené vo **v1.48.2**. Ak máte staršiu verziu, budete musieť raz aktualizovať ručne (stiahnite si
inštalátor z [najnovšieho vydania](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
potom už aktualizácie v aplikácii fungujú normálne.

Toolkit sa dokázal prihlásiť, zobraziť kosačku a bežať bezchybne, a napriek tomu zlyhal pri kontrole alebo inštalácii
aktualizácií s chybou certifikátu – a jeho vlastné hlásenie nepomocne naznačovalo, že na vine je antivírus alebo proxy.
Zvyčajne nebol ani jeden. Rôzne časti Toolkitu overovali internetové certifikáty
voči rôznym zoznamom a časť, ktorá spracúva aktualizácie, používala zoznam, ktorý je na niektorých inštaláciách prázdny.
Každé spojenie teraz používa ten istý overený zoznam, **pridaný k tomu, čomu váš počítač už
dôveruje**, takže nič, čo fungovalo predtým, neprestane fungovať.

Ak vaše pracovisko alebo antivírus naozaj kontroluje zabezpečené spojenia, jeho certifikát nie je v
žiadnom štandardnom zozname. Uložte ten certifikát do súboru a nastavte **`LYMOW_CA_BUNDLE`** na jeho cestu:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` a potom reštartujte
  službu Lymow.
- **Linux/macOS:** pridajte `LYMOW_CA_BUNDLE=/path/to/root.pem` do prostredia služby a reštartujte ju.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` so súborom vo vašom pripojenom adresári `./data`.

Ak sa súbor nedá prečítať, Toolkit to oznámi, namiesto toho, aby ho potichu ignoroval.

---

## ⚙️ Nastavenie sa neuloží

- **Nastavenia mapy vyžadujú nečinnú kosačku.** Uhol kosenia, rozostup, poradie kosenia, obvodové kolá a
  podobné sa zapisujú do mapy a kosačka pritom nesmie kosiť.
- **Skontrolujte pravidlo pre jednotlivé zóny.** Nič nevybrané = **globálne**. Vybrané zóny = iba hodnoty,
  ktoré sa líšia od globálnych, sa stanú vlastnými nastaveniami **tých zón**. Ak sa zdá, že sa nastavenie
  „vrátilo“, možno sa pozeráte na iný rozsah, než ste uložili, alebo globálne uloženie zvolilo
  **Prepísať zóny**. Pozrite **[Nastavenia kosenia](Cutting-Settings-Explained-sk)**.
- **Nastavenia jednotlivých zón sú uložené v kosačke**, takže platia bez ohľadu na to, či Toolkit
  beží. **Sken konfigurácie mapy** (Nastavenia → Rozšírené) uvádza pre každú zónu, čo má uložené
  sama a s čím bude kosiť.
- Každý zápis do mapy sa **spätne prečíta a potvrdí**. Ak sa neuplatnil, Toolkit vám to povie,
  namiesto toho, aby hlásil úspech.

---

## 🪟 Windows Defender označil inštalátor

Nepodpísaný **`.exe`** môže vyvolať falošný poplach (často `Trojan:Script/Wacatac.H!ml`). Je to
známa zvláštnosť strojového učenia, ktorá postihuje nepodpísané inštalátory v celom odvetví. **Použite `.msi`**
– presne preto je predvolený. Pozrite **[Inštalácia na Windows](Install-Windows-sk)**.

---

## Verzia ukazuje 0.0.0

Niečo sa pokazilo pri inštalácii alebo pri zostavení kontajnera. Preinštalujte z
[najnovšieho vydania](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), a ak
to pretrváva, [nahláste to](Reporting-Bugs-and-Security-sk).

---

## Stále nič?

1. Zistite svoju **verziu** (hlavička) a urobte **📋 Kopírovať** **Denníka udalostí** v
   **[Rozšírených údajoch](Advanced-Data-Tab-sk)**.
2. Opýtajte sa v [skupine na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) alebo otvorte
   [hlásenie](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Nevkladajte** svoje prihlasovacie údaje k účtu ani surové údaje mapy/GPS nikam na verejnosť.
