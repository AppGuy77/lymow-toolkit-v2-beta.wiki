🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Vzdialený prístup a váš telefón

Dve rôzne veci, ktoré sa často zamieňajú:

1. **Na vlastnej Wi-Fi** — Toolkit dosiahnete na `http://<computer-IP>:8787`. Funguje hneď
   po inštalácii, nič neopúšťa vašu sieť.
2. **Mimo domova** — bezplatný zabezpečený odkaz, ktorý funguje odkiaľkoľvek, **bez účtu,
   ktorý by ste museli vytvárať, bez nastavovania routera a bez presmerovania portov**.

## Na domácej Wi-Fi

Zistite adresu počítača, na ktorom beží Toolkit:

| OS | Ako |
|---|---|
| Windows | `ipconfig` v PowerShell → **IPv4 Address** |
| macOS |  → System Settings → Wi-Fi → Details |
| Linux | `hostname -I` alebo `ip addr` |
| Home Assistant | IP adresa vášho počítača s Home Assistant |

Potom v telefóne (rovnaká Wi-Fi): `http://<that-IP>:8787`.

Ak sa nepripojí, takmer vždy je na vine **brána firewall** na hostiteľovi — pozri
**[Riešenie problémov](Troubleshooting-sk)**.

## Mimo domova — trvalý odkaz

V **[Nastaveniach](Settings-Tab-sk)** → telefón a vzdialený prístup vám Toolkit poskytne odkaz, ktorý
funguje odkiaľkoľvek cez internet.

- **Trvalý.** Adresa **zostáva rovnaká** aj po reštarte kosačky alebo Toolkitu. (V
  starších verziách sa adresa menila pri každom reštarte, čo bolo príčinou toho, že uložené QR kódy prestali
  fungovať. To je opravené.)
- **Overený, skôr než sa zobrazí.** Toolkit skontroluje, či sa odkaz naozaj pripojí, ešte pred
  zobrazením QR kódu — takže nikdy nenaskenujete mŕtvy odkaz.
- **Bez účtu, bez zmien routera.** Váš počítač volá *von*; nič sa nepresmerúva na porty.
- **Stále za heslom vášho panela.** Odkaz neodstraňuje overovanie.

## Vypnutie prístupu mimo domova

Niektorí ľudia by radšej, aby bol Toolkit dosiahnuteľný **iba** z ich vlastnej siete — napríklad ak
sa domov už dostávate cez VPN. Na to slúži prepínač hneď vedľa tlačidla **QR** v
lište v hornej časti panela, s označením **Prístup mimo domova**. Predvolene je **zapnutý**.

**Čo „vypnuté" naozaj robí.** Nielenže odkaz skryje — **vypne tunel mimo domova**.
Adresa `mower-xxxx.lymowtk.cc` prestane fungovať pre všetkých vrátane vás a nič vaše
nie je dosiahnuteľné z internetu. QR pre telefón potom poskytne vašu domácu adresu
(`http://your-ip:8787`) a nič viac.

**VPN stále funguje.** Aj s vypnutým prepínačom sa k Toolkitu dostanete cez VPN, pretože VPN
umiestni váš telefón do vašej domácej siete — domáca adresa jednoducho funguje, bez ďalšieho nastavovania.

**Nemôžete ho vypnúť, kým ste mimo domova.** Ak si panel prezeráte *cez* odkaz mimo
domova, prepínač je zošednutý, takže si nechtiac neodrežete vlastné pripojenie. Urobte to z
domova alebo cez svoju VPN.

**Opätovné zapnutie funguje odkiaľkoľvek** — odkaz mimo domova sa sám vráti do niekoľkých sekúnd.

**Čo znamená značka vedľa prepínača.** ✅ odkaz mimo domova beží. ⌛ **Spúšťa sa** — pripája sa. Červený ❌ prichádza s krátkym dôvodom: **Relay odmietol kľúč — registruje sa znova** sa do približne 30 sekúnd napraví sám. **Adresu používa iný Toolkit na tomto účte** znamená, že druhý Toolkit prihlásený k rovnakému účtu Lymow — napríklad doplnok Home Assistant a PC — už vašu adresu drží; naraz ju môže držať len jeden a tento to skúša znova každých 30 sekúnd a prevezme ju, len čo ten druhý zmizne. **Adresa sa preberá späť od starej kópie tohto Toolkitu** znamená, že tunel, ktorý na tomto počítači zanechala predchádzajúca verzia, adresu stále držal a nová verzia si ju berie späť, čo trvá niekoľko sekúnd. **Relay túto adresu odmietol — registruje sa znova** znamená, že za adresou nikto nie je a relay pre ňu ešte nepozná kľúč tohto Toolkitu; zaregistruje sa znova sám. **Relay je nedostupný** znamená, že sa tento počítač teraz nedostane k relay serveru. **Služba nebeží** znamená, že je prístup mimo domova vypnutý alebo na tomto počítači nebeží jeho pomocník.

**Je zapamätané.** Nastavenie prežije reštarty, opätovné spustenia aj aktualizácie. Ak ho vypnete, zostane
vypnuté, kým ho znova nezapnete.

## Pridajte si to na domovskú obrazovku telefónu

1. Otvorte Toolkit v telefóne — naskenujte **QR kód** v Nastaveniach alebo napíšte adresu.
2. Použite funkciu prehliadača **Add to Home Screen**:
   - **iPhone/iPad (Safari):** tlačidlo Zdieľať → *Add to Home Screen*
   - **Android (Chrome):** ponuka ⋮ → *Add to Home screen* / *Install app*
3. Odteraz sa správa ako ikona aplikácie — na celú obrazovku, bez ovládacích prvkov prehliadača.

Naskenujte QR raz a uložte si ho. Bude fungovať aj naďalej.

## 🔒 Bezpečnosť — túto časť si, prosím, prečítajte

Odkaz mimo domova sprístupní váš panel **z internetu**. Stále je
chránený heslom vášho panela, no toto heslo je teraz jedinou vecou medzi
internetom a strojom s nožmi.

- **Použite silné, jedinečné heslo panela.** Nie také, ktoré používate kdekoľvek inde.
- **Iba LAN alebo VPN je bezpečnejšie.** Ak vzdialený prístup mimo domova naozaj nikdy nepotrebujete, vzdialený
  odkaz nezapínajte. Ak vám vyhovuje VPN do vašej domácej siete, je to zo všetkého
  najbezpečnejšia možnosť.
- **Vypnite ho, keď ho nepotrebujete.** Použite prepínač **Prístup mimo domova** vedľa tlačidla
  QR (pozri [vyššie](#turning-away-from-home-access-off)) — vypnutie tunel úplne
  vypne a cez VPN sa dnu aj tak dostanete.
- **Nesprávne heslá majú obmedzenú frekvenciu.** Päť neúspešných prihlásení uzamkne dané zariadenie na 15
  minút. Je to na jednotlivé zariadenie, takže niekto, kto háda pri vašom odkaze mimo domova, nedokáže uzamknúť *vás*.
- **Ktokoľvek s odkazom a vaším heslom môže riadiť vašu kosačku.** Podľa toho s tým narábajte.

Neexistuje žiadny zdieľaný účet ani služba tretej strany, ktorá by držala vaše prihlasovacie údaje Lymow —
odkaz len tuneluje do *vášho* Toolkitu — no vystavenie je reálne, takže z hesla urobte niečo poriadne.

### Vypnutie

Vzdialený odkaz vypnite v **[Nastaveniach](Settings-Tab-sk)**. Na Linuxe a macOS môžete pri inštalácii aj
úplne preskočiť inštaláciu pomocníka:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Prístup cez LAN to v oboch prípadoch neovplyvní.

## Potrebujem toto na plánovanie?

**Nie.** Plány sa spúšťajú z počítača, na ktorom beží Toolkit, bez ohľadu na to, či na panel
vidíte alebo nie. Vzdialený prístup je čisto na to, aby ste sa naň *vy* mohli pozrieť a stláčať tlačidlá odinakiaľ.

## Riešenie problémov

**QR kód alebo odkaz sa nezobrazí.**
Objaví sa, keď ste prihlásený do svojho účtu Lymow, a až potom, čo Toolkit
overil, že sa odkaz pripája. Po spustení mu dajte chvíľu.

Ak obrazovka telefónu stále zobrazuje iba vašu **adresu domácej WiFi** (`http://192.168.x.x:8787`),
prečítajte si, čo píše pod ňou — od **v1.46.3** vám povie, či sa pomocník pre prístup mimo domova
ešte sťahuje alebo prečo sa prístup mimo domova nedá spustiť.

Tento pomocník je súčasťou Windows, Dockeru a Home Assistant a sťahuje sa na **Linuxe a
macOS**. Ak sa toto sťahovanie pri inštalácii nedokončilo, prístup mimo domova sa nikdy nemohol spustiť —
na verziách pred v1.46.3 úplne bez akejkoľvek správy. **Aktualizujte na v1.46.3 alebo novšiu**: Toolkit
si pomocníka nainštaluje sám pri spustení a zakaždým, keď prístup mimo domova znova zapnete. Nič netreba
inštalovať ručne.

Ak to chcete overiť priamo, na počítači s Toolkitom:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` znamená, že pomocník je v poriadku a problém je inde; `missing`, `broken` alebo `failed` je
sám pomocník. Inštalátor tiež zapíše, čo urobil, do `vendor/cloudflared/install.log`
vnútri vášho priečinka Toolkitu.

**Fungovalo to, teraz nie.**
Skontrolujte, či Toolkit stále beží a či má počítač internet. Ak vám vypadlo internetové pripojenie,
odkaz sa po jeho obnovení nadviaže sám.

**Radšej by som to vôbec nepoužíval.**
Pozri „Vypnutie" vyššie — prístup cez LAN aj naďalej funguje bez problémov.

Viac v **[Riešení problémov](Troubleshooting-sk)**.
