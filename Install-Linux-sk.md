🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Inštalácia na Linux / Ubuntu / Raspberry Pi

Inštaluje sa ako **služba na pozadí bežiaca 24/7** na Ubuntu, Debiane, Raspberry Pi OS a podobných
systémoch. Funguje na počítačoch Intel/AMD aj ARM. Toto je najlepšie riešenie pre plánovanie,
pretože takýto počítač je zvyčajne stále zapnutý.

Dávate prednosť kontajneru? Použite namiesto toho **[Docker](Install-Docker-sk)** — je to tá istá aplikácia.

## 1. Stiahnutie a rozbalenie

Z **[najnovšieho vydania](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Inštalácia

```bash
sudo bash install.sh
```

To je celá inštalácia. Vytvorí lokálne prostredie Pythonu, nainštaluje malého pomocníka pre kameru **go2rtc** (potrebný pre
živú kameru cez Wi-Fi), nainštaluje službu na pozadí, otvorí firewall, voliteľne stiahne
pomocníka pre vzdialený prístup a nakoniec vypíše váš **lokálny odkaz a QR kód**.

Každý krok hlási, čo sa skutočne stalo — ak sa niečo nepodarilo nainštalovať, povie to a zobrazí
skutočnú chybu namiesto všeobecnej správy. Odkaz, ktorý vypíše, sa pred zobrazením overí.

Pomocník pre vzdialený prístup sa sťahuje na pozadí, takže nikdy nemôže zdržať inštaláciu, a čo
urobil, sa zapíše do `vendor/cloudflared/install.log`. Ak sa toto sťahovanie nedokončí, Toolkit
si pomocníka nainštaluje sám pri ďalšom spustení (v1.46.3 a novšie) — nemusíte nič preinštalovať.

Je bezpečné ho spustiť znova — je idempotentný a opakované spustenie je presne spôsob, ako sa aktualizuje.

## 3. Otvorenie

- Na tomto počítači: **http://127.0.0.1:8787**
- Z telefónu alebo iného zariadenia v tej istej Wi-Fi: odkaz `http://<this-ip>:8787`, ktorý
  vypísal `install.sh`.

Na telefóne použite **Pridať na plochu**, aby ste ho mali ako tlačidlo aplikácie. Potom pokračujte
podľa **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

## Prihlásenie cez Google — desktop *aj* server bez grafického rozhrania

Prihlásenie e-mailom/heslom funguje všade rovnako, bez ďalších krokov. **„Prihlásiť sa cez
Google“** potrebuje skutočný prehliadač, ktorý zachytí odpoveď od Googlu, a `install.sh` nastaví
ten variant, ktorý sa vás týka:

- **Ubuntu desktop** (tento počítač má grafické prostredie): zaregistruje obsluhu prihlásenia,
  takže prihlásenie cez Google sa dokončí samo — kliknete, vyberiete účet, hotovo. Uvidíte
  `[2b] Desktop detected — Google sign-in handler registered`.
  Otvorenie panela z **telefónu alebo iného PC** funguje tiež: Toolkit si všimne, že
  používateľ nie je na tomto počítači, a zobrazí prihlasovací prehliadač priamo v paneli.
- **Server bez grafického rozhrania** (Ubuntu Server, Pi bez desktopu): nie je tu lokálny prehliadač,
  ktorý by odpoveď zachytil, preto `install.sh` nainštaluje malý prehliadač priamo na server (Chromium)
  a „Prihlásiť sa cez Google“ sa otvorí **priamo v paneli** — prihlásite sa tam a dokončí sa to
  samo, nič netreba kopírovať ani vkladať. Uvidíte
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Ak sa Chromium nedá nainštalovať, prejde na vloženie vrátenej adresy — a
  **prihlásenie e-mailom/heslom sa tomu všetkému na serveri vyhne**.

## Služba

Inštalátor vytvorí službu systemd, ktorá sa spúšťa pri štarte systému a po zlyhaní sa reštartuje:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Nechajte ju bežať.** Plánované kosenia, bezpečnostné ochrany aj zaznamenávanie histórie sa
spúšťajú z tohto počítača — karta prehliadača nemusí byť otvorená, ale služba musí bežať.

## Možnosti

| Premenná | Účinok |
|---|---|
| `LYMOW_PORT=8791` | Zmení port, na ktorom počúva — pravidlo firewallu, vypísaný odkaz aj služba sa mu prispôsobia |
| `LYMOW_NO_REMOTE=1` | Preskočí sťahovanie pomocníka pre vzdialený prístup počas inštalácie |

Napríklad: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Aktualizácia

Od verzie **v1.44.0** vám Toolkit oznámi, keď vyjde nová verzia, a dokáže ju nainštalovať za vás —
**Nastavenia → Aktualizácie** alebo ⚠️ v hlavičke. Ak chcete radšej aktualizovať ručne, stiahnite
novšie vydanie, rozbaľte ho cez starý priečinok alebo vedľa neho a znova spustite `sudo bash install.sh`.
Použije vaše prihlásenie a zálohy. Pozrite **[Aktualizácia](Updating-sk)**.

## Zastavenie

Použite tlačidlo **Vypnúť** v Toolkite, vedľa tlačidla Odhlásiť sa. Najprv sa opýta, pretože kým
je Toolkit vypnutý, kosačku nič nesleduje.

Na serveri bez grafického rozhrania nezabudnite, že na opätovné spustenie budete potrebovať prístup k terminálu alebo cez SSH:

```bash
sudo systemctl start lymow
```

Reštart počítača ho tiež spustí znova — vypnutie službu nedeaktivuje.

## Odinštalovanie

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Pozrite **[Odinštalovanie](Uninstalling-sk)**.

## Problémy?

- **Dostupný na `localhost`, ale z iných zariadení odmietnutý** → firewall. Skontrolujte
  `sudo ufw status verbose`; ak port 8787 nie je povolený:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (Port 8788, UDP + TCP, prenáša obraz kamery cez WiFi do prehliadačov na iných počítačoch vo vašej sieti.)
- **Vôbec nedostupný** → skontrolujte `sudo systemctl status lymow` a
  `sudo journalctl -u lymow -n 50`.

Viac v **[Riešení problémov](Troubleshooting-sk)**.
