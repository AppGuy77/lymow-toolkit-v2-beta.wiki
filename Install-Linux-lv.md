🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Instalēšana Linux / Ubuntu / Raspberry Pi

Instalējas kā **24/7 fona pakalpojums** uz Ubuntu, Debian, Raspberry Pi OS un līdzīgām sistēmām.
Darbojas uz Intel/AMD un ARM ierīcēm. Šī ir labākā konfigurācija plānošanai, jo šāda
ierīce parasti ir pastāvīgi ieslēgta.

Dodat priekšroku konteineram? Tā vietā lietojiet **[Docker](Install-Docker-lv)** — tā pati lietotne.

## 1. Lejupielādējiet un izpakojiet

No **[jaunākā laidiena](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Instalējiet

```bash
sudo bash install.sh
```

Tā ir visa instalēšana. Tas iestata lokālu Python vidi, instalē mazo kameras palīgu **go2rtc** (vajadzīgs
tiešraides Wi-Fi kamerai), instalē fona pakalpojumu, atver ugunsmūri, pēc izvēles lejupielādē
attālās piekļuves palīgu un pēc tam izdrukā jūsu **lokālo saiti un QR kodu**.

Katrs solis ziņo, kas patiešām notika — ja kaut ko nevarēja instalēt, tas to pasaka un
parāda īsto kļūdu, nevis vispārīgu ziņojumu. Izdrukātā saite pirms parādīšanas tiek
pārbaudīta.

Attālās piekļuves palīgs lejupielādējas fonā, lai nekad neaizkavētu instalēšanu, un
paveiktais tiek ierakstīts failā `vendor/cloudflared/install.log`. Ja šī lejupielāde nepabeidzas, Toolkit
instalē palīgu pats nākamajā startēšanas reizē (v1.46.3 un jaunāks) — pārinstalēt nav nepieciešams.

To ir droši palaist atkārtoti — tas ir idempotents, un atkārtota palaišana ir tieši tas, kā notiek atjaunināšana.

## 3. Atveriet

- Šajā ierīcē: **http://127.0.0.1:8787**
- No tālruņa vai citas ierīces tajā pašā Wi-Fi tīklā: saite `http://<šī-ip>:8787`, ko
  izdrukāja `install.sh`.

Tālrunī izmantojiet **Add to Home Screen** (Pievienot sākuma ekrānam), lai paturētu to kā lietotnes pogu. Pēc tam sekojiet
**[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

## Pierakstīšanās ar Google — darbvirsma *un* serveris bez ekrāna

Pierakstīšanās ar e-pastu/paroli visur darbojas vienādi, bez papildu soļiem. **„Pierakstīties ar
Google”** vajadzīga īsta pārlūkprogramma, kas uztver Google atbildi, un `install.sh` iestata to
variantu, kurš atbilst jūsu gadījumam:

- **Ubuntu darbvirsma** (šai ierīcei ir grafiskā darbvirsma): tas reģistrē pierakstīšanās apstrādātāju,
  tāpēc Google pierakstīšanās pabeidzas pati — klikšķis, konta izvēle, gatavs. Jūs redzēsiet
  `[2b] Desktop detected — Google sign-in handler registered`.
  Informācijas paneļa atvēršana no **tālruņa vai cita datora** arī strādā: Toolkit pamana, ka
  skatītājs nav šajā ierīcē, un parāda pierakstīšanās pārlūkprogrammu tieši panelī.
- **Serveris bez ekrāna** (Ubuntu Server, Pi bez darbvirsmas): nav lokālas pārlūkprogrammas, kas
  uztvertu atbildi, tāpēc `install.sh` instalē mazu iebūvētu pārlūkprogrammu (Chromium), un „Pierakstīties
  ar Google” atveras **tieši informācijas panelī** — jūs pierakstāties tur, un tas pabeidzas
  pats, nekas nav jākopē vai jāielīmē. Jūs redzēsiet
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Ja Chromium nevar instalēt, tas pāriet uz atgrieztās adreses ielīmēšanu — un
  **pierakstīšanās ar e-pastu/paroli to visu apiet** uz servera.

## Pakalpojums

Instalētājs izveido systemd pakalpojumu, kas startē līdz ar sistēmu un restartējas pēc kļūmes:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Atstājiet to darbojamies.** Plānotās pļaušanas, drošības aizsargi un vēstures ierakstīšana tiek izpildīti no
šīs ierīces — pārlūkprogrammas cilnei nav jābūt atvērtai, bet pakalpojumam ir jādarbojas.

## Opcijas

| Mainīgais | Ietekme |
|---|---|
| `LYMOW_PORT=8791` | Maina portu, kurā tas klausās — ugunsmūra kārtula, izdrukātā saite un pakalpojums seko tam līdzi |
| `LYMOW_NO_REMOTE=1` | Instalēšanas laikā izlaiž attālās piekļuves palīga lejupielādi |

Piemēram: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Atjaunināšana

Kopš **v1.44.0** Toolkit paziņo, kad iznākusi jauna versija, un var to instalēt jūsu vietā —
**Iestatījumi → Atjauninājumi** vai ⚠️ galvenē. Lai tā vietā atjauninātu manuāli, lejupielādējiet jaunāko
laidienu, izpakojiet to pāri vecajai mapei vai blakus tai un vēlreiz palaidiet `sudo bash install.sh`. Tas atkārtoti izmanto
jūsu pieteikšanās datus un rezerves kopijas. Skatiet **[Atjaunināšana](Updating-lv)**.

## Apturēšana

Lietojiet pogu **Izslēgt** Toolkit lietotnē, blakus pogai Izrakstīties. Tā vispirms pajautā, jo, kamēr
Toolkit ir izslēgts, neviens neuzrauga pļāvēju.

Uz servera bez ekrāna atcerieties, ka, lai to palaistu no jauna, būs vajadzīga termināļa vai SSH piekļuve:

```bash
sudo systemctl start lymow
```

Ierīces pārstartēšana arī to palaiž no jauna — izslēgšana pakalpojumu neatspējo.

## Atinstalēšana

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Skatiet **[Atinstalēšana](Uninstalling-lv)**.

## Problēmas?

- **Sasniedzams uz `localhost`, bet no citām ierīcēm noraidīts** → ugunsmūris. Pārbaudiet
  `sudo ufw status verbose`; ja 8787 nav atļauts:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, pārnes WiFi kameras attēlu uz pārlūkiem citos jūsu tīkla datoros.)
- **Nav sasniedzams vispār** → pārbaudiet `sudo systemctl status lymow` un
  `sudo journalctl -u lymow -n 50`.

Vairāk sadaļā **[Problēmu novēršana](Troubleshooting-lv)**.
