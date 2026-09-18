🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Inštalácia aplikácie pre Home Assistant (doplnok)

Celý panel Toolkitu bežiaci ako aplikácia v Home Assistant. Je to preň skvelé miesto:
Home Assistant beží nepretržite, takže plánovanie, bezpečnostné ochrany a zaznamenávanie histórie
fungujú nonstop.

> **Potrebujete Home Assistant OS alebo Supervised.** Aplikácie (doplnky) neexistujú na **HA Container**
> ani **HA Core** — na tých použite radšej balík pre **[Docker](Install-Docker-sk)**. Je to tá istá
> aplikácia.

> ### 📛 „Doplnky“ (Add-ons) sa teraz volajú „Aplikácie“ (Apps)
> Home Assistant **2026.2** (február 2026) premenoval **Doplnky** (Add-ons) na **Aplikácie** (Apps) všade v
> rozhraní. Na spôsobe ich fungovania sa nič nezmenilo — iba označenia. Táto stránka používa nové
> názvy, staré sú v zátvorkách. Ak je váš Home Assistant starší ako 2026.2, hľadajte
> **Doplnky** (Add-ons) a **Obchod s doplnkami** (Add-on Store) všade tam, kde nižšie vidíte **Aplikácie** a **Obchod s aplikáciami**.


> **🧪 Beta v2:** pridajte beta repozitár `https://github.com/AppGuy77/lymow-toolkit-v2-beta` v obchode s doplnkami a
> nainštalujte **Lymow Toolkit v2 Beta**. Home Assistant ho berie ako druhý doplnok s vlastnými dátami: znova sa v ňom prihláste
> a **počas behu bety zastavte doplnok v1** (oba používajú hostiteľskú sieť na porte 8787). Pre návrat späť
> zastavte beta doplnok a spustite doplnok v1 — jeho dát sa nikto nedotkol.

## 1. Pridajte repozitár

1. V Home Assistant prejdite na **Nastavenia → Aplikácie** a vyberte **Inštalovať aplikáciu**.
   *(Pred 2026.2: **Nastavenia → Doplnky → Obchod s doplnkami**.)*
2. Otvorte ponuku **⋮** (vpravo hore) → **Repozitáre**.
3. Vložte túto URL a kliknite na **Pridať**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Skratka:** [**otvorte obchod s aplikáciami vo svojom Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— tento odkaz sám zistí adresu vašej inštancie, takže nemusíte nič písať. Funguje
aj vtedy, keď Home Assistant veci presunie, čo sa presne stalo vo verzii
2026.2. Potom pokračujte krokom 2 vyššie.

## 2. Inštalácia

V zozname obchodu nájdite **Lymow Toolkit** — ak sa nezobrazí hneď, obnovte stránku —
a kliknite na **Inštalovať**.

Aplikácia sa **sťahuje hotová pre váš počítač** (od v2.1.7 sa už nezostavuje na zariadení), takže prvá
inštalácia trvá pri dobrom pripojení minútu či dve. Home Assistant pri každej aktualizácii odstráni obraz
predchádzajúcej verzie. Podporované architektúry: `amd64`, `aarch64`, `armv7`.

## 3. Spustite a otvorte

Kliknite na **Spustiť**, potom na **Otvoriť webové rozhranie** a prihláste sa svojím účtom Lymow.

**„Prihlásiť sa cez Google“** a **„Prihlásiť sa cez Apple“** tu fungujú bez ďalšieho nastavovania — otvoria prehliadač bežiaci priamo na zariadení
vnútri panela (aplikácia na to obsahuje Chromium), tam sa prihlásite do Google alebo Apple a
dokončí sa to samo. Žiadne kopírovanie a vkladanie. Pri Apple použite e-mail a heslo k svojmu Apple účtu
a 6-miestny kód. Potom pozrite **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

> **Na slabšom systéme s Home Assistant** (staršie Raspberry Pi, malý virtuálny stroj) môže byť prihlásenie cez Google alebo Apple
> **pomalé alebo problematické** — na zariadení beží skutočný prehliadač a málo pamäte alebo pomalý disk
> mu môžu robiť problémy. Počítač, Mac alebo rýchlejší stroj to zvládne bez problémov. Ak sa prihlásenie cez Google
> na malom zariadení nezobrazí, **prihláste sa radšej e-mailom a heslom** — to nepotrebuje nič z
> toho prehliadača.

> **Prvé nastavenie po aktualizácii na v1.50.0** (vydanie, ktoré pridalo panel v bočnej lište): ak
> panel alebo entity vašej kosačky vyzerajú hneď po aktualizácii nesprávne, otvorte v Toolkite nastavenie **Home
> Assistant**, zvoľte **Vymazať údaje** a potom znova **Nastaviť Home Assistant** — a **v prípade potreby to
> niekoľkokrát zopakujte**, kým sa všetko nenačíta čisto. Je to jednorazové usadenie po zmene
> ingressu, nie porucha vašej kosačky.

## Poznámky, ktoré sa oplatí poznať

- **Dva vstupy, oba fungujú.** Od **v1.50.0** sa Toolkit zobrazuje v bočnej lište Home Assistant
  (ingress): kliknite naň a otvorí sa vnútri HA s vaším prihlásením do Home Assistant — bez portu, bez druhého
  hesla, a funguje to aj cez vzdialený prístup Nabu Casa. Priama adresa nižšie funguje ďalej
  presne ako doteraz a stále ju potrebujete na jednu vec: odkaz cez QR kód pre telefón (telefón, ktorý ho skenuje,
  nie je vnútri Home Assistant). Stará samostatná entita kamery je od v1.50.2 zrušená — živá
  kamera je v paneli Toolkitu a aktualizácia starú entitu odstráni za vás.

- **Port 8787.** Aplikácia beží vo vlastnej sieti hostiteľa Home Assistant, takže čokoľvek vo vašej
  LAN sa dostane priamo na `http://<home-assistant-ip>:8787` — práve vďaka tomu funguje prístup z telefónu
  hneď po inštalácii. Port môžete zmeniť na karte **Konfigurácia** aplikácie. Obraz kamery cez WiFi
  pre počítač s Windowsom, ktorý prehliada na obyčajnej stránke `http://`, prechádza tou istou sieťou
  na porte **8788** (UDP + TCP); na Home Assistant OS netreba nič otvárať.
- **Nechajte ju spustenú.** *Spustiť pri štarte* je predvolene zapnuté. Plánované kosenia a automatické
  obnovenie po poruche bežia z aplikácie, takže ak je zastavená, neprebehnú.
- **Vaše údaje zostávajú.** Prihlásenie, nastavenia a zálohy máp sú v trvalom dátovom priečinku
  aplikácie a prežijú každú aktualizáciu aj opätovné zostavenie.
- **Chcete aj entity?** Táto aplikácia je panel Toolkitu. Toolkit vie vašu kosačku *aj*
  publikovať do Home Assistant ako zariadenie s približne 70 entitami a tlačidlami a zostaviť
  vám k nej panel — pozrite **[Vaša kosačka v Home Assistant](Home-Assistant-Entities-sk)**. Funguje to
  bez ohľadu na to, či Toolkit beží ako táto aplikácia alebo na inom stroji.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** je ďalšia cesta k
  entitám; všetky tieto možnosti fungujú súčasne, s jednou výhradou nižšie.

> ### ⚠️ Jedno pripojenie na účet Lymow
> Cloud Lymow povoľuje **jedno pripojenie na účet**. Ak je súčasne prihlásená oficiálna mobilná aplikácia, druhá
> inštalácia Toolkitu (napríklad NAS *a* táto aplikácia) alebo iná integrácia,
> striedavo sa navzájom odpájajú. Toolkit to rozpozná a jasne to
> oznámi v hlavičke („iná aplikácia používa tento účet“), namiesto toho, aby o pripojenie
> bojoval — riešením však je spúšťať **jeden** Toolkit a oficiálnu aplikáciu zatvoriť, keď ju
> nepoužívate. Pozrite **[Riešenie problémov](Troubleshooting-sk)**.

## Automatické aktualizácie

Home Assistant zobrazí na stránke doplnku tlačidlo **Aktualizovať**, keď vyjde nová verzia, a
Toolkit zobrazí ⚠️ vo svojej hlavičke.

Ak chcete aktualizovať bez stláčania čohokoľvek, zapnite na stránke doplnku **Automatická aktualizácia**. **Watchdog**
vedľa nej doplnok reštartuje, ak sa niekedy zastaví — pri monitorovanej kosačke sa ho oplatí mať zapnutý.

Aktualizácie doplnkov patria Supervisoru, ktorý ich už vie robiť bezpečne, takže Toolkit
sa tu sám neaktualizuje.

## Aktualizácia

Keď vyjde nová verzia Toolkitu, Home Assistant zobrazí na stránke aplikácie tlačidlo
**Aktualizovať**. Kliknite naň — vaše prihlásenie, nastavenia a zálohy zostanú zachované.

## Odinštalovanie

Stránka aplikácie → **Odinštalovať**. Tým sa odstráni aplikácia aj jej údaje. Ak chcete prestať sledovať aj
repozitár: **⋮ → Repozitáre** → odstráňte URL.

## Problémy?

- **Toolkit sa v obchode nezobrazuje** → obnovte stránku, potom znova načítajte prehliadač. Overte,
  že URL repozitára bola pridaná presne tak, ako je uvedené vyššie.
- **Inštalácia alebo aktualizácia zlyhá pri sťahovaní** → obvyklou príčinou je pomalé alebo prerušené
  pripojenie. Skúste to znova a skutočnú chybu nájdete v logu aplikácie.
- **Kontrola aktualizácií nič neukáže a vlastné stránky Home Assistantu Úložisko alebo Logy sa neotvoria**
  → disk Home Assistantu je pravdepodobne plný: pod 2 GB voľného miesta Home Assistant odmieta aktualizácie
  doplnkov. Otvorte Toolkit a pozrite **Rozšírené údaje → Počítač s Toolkitom**, kde vidno voľné miesto na tomto
  disku. Verzie pred v2.1.7 nechávali po každej aktualizácii jeden obraz; jednorazovo ich uvoľnite z konzoly Home
  Assistantu (`login`, potom `docker image prune -a -f`) a Home Assistant reštartujte.
- **Webové rozhranie sa neotvorí** → uistite sa, že aplikácia je **Spustená**, potom skontrolujte jej kartu **Denník**.

Viac v **[Riešenie problémov](Troubleshooting-sk)**.
