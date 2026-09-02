🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Divpakāpju autentifikācija

Divpakāpju autentifikācija (2FA) ir otra slēdzene uz **paša Toolkit pierakstīšanās ekrāna**: lai atbloķētu
informācijas paneli, ir vajadzīga jūsu lietotnes parole **un 6 ciparu kods** no autentifikatora lietotnes
jūsu tālrunī. Pat ja kāds uzzina jūsu paroli, viņš joprojām netiek iekšā bez jūsu tālruņa.

Tā ir **neobligāta un pēc noklusējuma izslēgta**, un tā aizsargā tikai Toolkit — **jūsu Lymow konta
pierakstīšanās paliek nemainīga.**

**Der jebkura standarta autentifikatora lietotne:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator vai iPhone iebūvētā (Iestatījumi → Paroles).

---

## 1. gadījums — jūs jau lietojat Toolkit

1. Atveriet **Iestatījumi → Drošība**.
2. Nospiediet **Iespējot divpakāpju autentifikāciju**.
3. **Noskenējiet QR kodu** ar savu autentifikatora lietotni — vai ievadiet *iestatīšanas atslēgu* lietotnē manuāli.
4. **Ievadiet 6 ciparu kodu**, ko lietotne tagad rāda. Divpakāpju autentifikācija ieslēdzas tikai pēc šī
   apliecinājuma, tāpēc jūs nekad nevarat to iespējot tā, ka paliekat izslēgts ārā.
5. **Saglabājiet savus 8 atkopšanas kodus.** Tie tiek parādīti tieši vienu reizi — ielieciet tos paroļu
   pārvaldniekā vai kur citur tikpat drošā vietā.

No šī brīža pierakstīšanās prasa: parole → 6 ciparu kods.

## 2. gadījums — pavisam jauna instalācija

Ekrānā **Izveidot lietotnes paroli** redzēsiet slēdzi **Iespējot divpakāpju autentifikāciju**.
Ieslēdziet to, iestatiet paroli, un tā pati QR iestatīšana (iepriekš aprakstītie 3.–5. solis) notiek turpat —
pirms vēl esat redzējis informācijas paneli. Ja atstājat slēdzi izslēgtu, jūs vienmēr varat to iespējot vēlāk
pēc 1. gadījuma.

---

## Ikdienā

- **Atcerēties šo ierīci 30 dienas** — atzīmējiet to pierakstoties savā datorā vai tālrunī, un tas
  pārlūks mēnesi neprasīs kodu. Nekad neatzīmējiet to koplietotā vai publiskā datorā.
- **Pazaudējāt tālruni?** Ievadiet vienu no saviem **atkopšanas kodiem** 6 ciparu koda vietā. Katrs derīgs
  tieši vienu reizi. Jaunu 8 kodu komplektu var izveidot sadaļā Iestatījumi → Drošība (tas anulē veco komplektu).
- **Atcerēta ierīce pazaudēta vai pārdota?** Iestatījumi → Drošība → **Aizmirst atcerētās ierīces**
  vienā reizē izraksta katru atcerēto pārlūku — no katra nākamajā pierakstīšanās reizē tiks prasīts kods.
- **Lai to izslēgtu**, vajadzīgs pašreizējais kods (vai atkopšanas kods), tāpēc to nevar izslēgt kāds, kurš
  pieiet klāt neaizslēgtam informācijas panelim.

## Noderīgi zināt

- **Home Assistant lietotājiem kods HA iekšpusē nekad netiek prasīts** — Home Assistant jūs jau ir
  pierakstījis, pirms panelis atveras. Tiešā adrese (`:8787`) patur savu paroli + kodu.
- **Pilnīgi izslēgts ārā?** Esošā **Aizmirsāt paroli?** atiestatīšana joprojām darbojas, un tā notīra
  divpakāpju autentifikāciju līdz ar paroli. Kā vienmēr, atiestatīšana arī izraksta Toolkit no jūsu Lymow
  konta — tāpēc atiestatīšana vien nekad neļauj nevienam piekļūt pļāvējam.
- Kodi ir standarta 6 ciparu / 30 sekunžu tipa (TOTP). Nepareizi kodi tiek ieskaitīti tajā pašā
  brutālā spēka bloķēšanā kā nepareizas paroles.
