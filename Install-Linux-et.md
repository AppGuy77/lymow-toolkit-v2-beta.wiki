🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Paigaldamine Linuxile / Ubuntule / Raspberry Pi-le

Paigaldub **ööpäevaringse taustateenusena** Ubuntule, Debianile, Raspberry Pi OS-ile ja sarnastele.
Töötab Inteli/AMD ja ARM-masinatel. See on ajastamiseks parim lahendus, sest
selline masin on tavaliselt alati sees.

Eelistad konteinerit? Kasuta hoopis **[Dockerit](Install-Docker-et)** — sama rakendus.

## 1. Laadi alla ja paki lahti

**[Uusimast väljalaskest](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Paigalda

```bash
sudo bash install.sh
```

See ongi kogu paigaldus. See seadistab kohaliku Pythoni keskkonna, paigaldab väikese kaameraabilise **go2rtc** (vajalik
WiFi otsekaamera jaoks), paigaldab taustateenuse, avab tulemüüri, hangib soovi korral
kaugjuurdepääsu abiprogrammi ja trükib seejärel välja sinu **kohaliku lingi ja QR-koodi**.

Iga samm teatab, mis tegelikult juhtus — kui midagi ei õnnestunud paigaldada, ütleb ta seda ja
näitab üldise teate asemel päris viga. Trükitud link kontrollitakse enne näitamist üle.

Kaugjuurdepääsu abiprogramm laaditakse alla taustal, nii et see ei saa kunagi paigaldust kinni hoida, ja tehtu
kirjutatakse faili `vendor/cloudflared/install.log`. Kui see allalaadimine ei lõpe, paigaldab Toolkit
abiprogrammi järgmisel käivitumisel ise (v1.46.3 ja uuemad) — sa ei pea uuesti paigaldama.

Seda on ohutu uuesti käivitada — see on idempotentne ja uuesti käivitamine ongi täpselt see, kuidas uuendada.

## 3. Ava see

- Selles masinas: **http://127.0.0.1:8787**
- Telefonist või teisest seadmest samas WiFi-võrgus: link `http://<this-ip>:8787`, mille
  `install.sh` välja trükkis.

Telefonis kasuta **Lisa avakuvale**, et hoida seda rakenduse nupuna. Seejärel järgi juhendit
**[Esmakäivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

## Google'iga sisselogimine — töölaual *ja* ilma töölauata serveris

E-posti/parooliga sisselogimine töötab kõikjal ühtmoodi, ilma lisasammudeta. **"Logi sisse
Google'iga"** vajab päris brauserit, mis püüab kinni Google'i vastuse, ja `install.sh` seadistab selle
vastavalt sinu olukorrale:

- **Ubuntu töölaud** (sellel masinal on graafiline töölaud): registreeritakse sisselogimise käsitleja,
  nii et Google'iga sisselogimine lõpeb iseenesest — klõpsa, vali konto, valmis. Näed teadet
  `[2b] Desktop detected — Google sign-in handler registered`.
  Töölaua avamine **telefonist või teisest arvutist** töötab samuti: Toolkit märkab, et
  vaataja ei ole selles masinas, ja näitab sisselogimisbrauserit otse töölaua sees.
- **Ilma töölauata server** (Ubuntu Server, ilma töölauata Pi): kohalikku brauserit, mis vastuse
  kinni püüaks, pole, seega paigaldab `install.sh` väikese kohaliku brauseri (Chromium) ja "Logi sisse
  Google'iga" avaneb **otse töölaua sees** — logid seal sisse ja see lõpeb
  iseenesest, midagi pole vaja kopeerida ega kleepida. Näed teadet
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Kui Chromiumit ei saa paigaldada, jääb varuvariandiks tagastatud aadressi kleepimine — ja
  **e-posti/parooliga sisselogimine väldib serveris seda kõike**.

## Teenus

Paigaldaja loob systemd teenuse, mis käivitub koos masinaga ja taaskäivitub tõrke korral:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Jäta see tööle.** Ajastatud niitmised, kaitsed ja ajaloo salvestamine käivituvad kõik
sellest masinast — brauseri vahekaart ei pea olema lahti, aga teenus peab töötama.

## Valikud

| Muutuja | Mõju |
|---|---|
| `LYMOW_PORT=8791` | Muudab porti, mida kuulatakse — tulemüüri reegel, trükitud link ja teenus järgivad seda kõik |
| `LYMOW_NO_REMOTE=1` | Jätab paigalduse ajal kaugjuurdepääsu abiprogrammi allalaadimise vahele |

Näiteks: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Uuendamine

Alates versioonist **v1.44.0** ütleb Toolkit sulle, kui uus versioon on väljas, ja oskab selle sinu eest paigaldada —
**Seaded → Uuendused** või ⚠️ päises. Käsitsi uuendamiseks laadi alla uuem
väljalase, paki see lahti vana kausta peale/kõrvale ja käivita uuesti `sudo bash install.sh`. See kasutab
sinu sisselogimist ja varukoopiaid edasi. Vaata **[Uuendamine](Updating-et)**.

## Seiskamine

Kasuta Toolkitis nuppu **Lülita välja**, mis asub nupu Logi välja kõrval. See küsib enne kinnitust, sest kui
Toolkit on väljas, ei jälgi niidukit miski.

Ilma töölauata serveris pea meeles, et uuesti käivitamiseks on vaja terminali või SSH juurdepääsu:

```bash
sudo systemctl start lymow
```

Ka masina taaskäivitamine käivitab selle uuesti — väljalülitamine ei keela teenust.

## Eemaldamine

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Vaata **[Eemaldamine](Uninstalling-et)**.

## Probleeme?

- **Kättesaadav aadressil `localhost`, aga teistest seadmetest keeldutakse** → tulemüür. Kontrolli
  `sudo ufw status verbose`; kui 8787 pole lubatud:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, kannab WiFi-kaamera pilti sinu võrgu teistes arvutites olevatele brauseritele.)
- **Pole üldse kättesaadav** → kontrolli `sudo systemctl status lymow` ja
  `sudo journalctl -u lymow -n 50`.

Rohkem leiad lehelt **[Tõrkeotsing](Troubleshooting-et)**.
