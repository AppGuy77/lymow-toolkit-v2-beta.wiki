🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Dviejų veiksnių autentifikavimas

Dviejų veiksnių autentifikavimas (2FA) — tai antra spyna **paties Toolkit prisijungimo ekrane**: valdymo skydeliui atrakinti
reikia jūsų programėlės slaptažodžio **ir 6 skaitmenų kodo** iš autentifikavimo programėlės jūsų telefone. Tas,
kas sužinos jūsų slaptažodį, vis tiek neįeis be jūsų telefono.

Jis yra **pasirenkamas ir pagal numatymą išjungtas**, ir apsaugo tik Toolkit — **jūsų Lymow paskyros
prisijungimas nesikeičia.**

**Tinka bet kuri standartinė autentifikavimo programėlė:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator arba integruota iPhone programėlė (Settings → Passwords).

---

## 1 atvejis — Toolkit jau naudojate

1. Atidarykite **Nustatymai → Sauga**.
2. Spauskite **Įjungti dviejų veiksnių autentifikavimą**.
3. **Nuskaitykite QR kodą** autentifikavimo programėle — arba įveskite *sąrankos raktą* į programėlę ranka.
4. **Įveskite 6 skaitmenų kodą**, kurį programėlė dabar rodo. Dviejų veiksnių autentifikavimas įsijungia tik po šio patvirtinimo, todėl
   niekada negalėsite jį įjungti taip, kad užsirakintumėte.
5. **Išsaugokite savo 8 atkūrimo kodus.** Jie parodomi lygiai vieną kartą — įrašykite juos į slaptažodžių tvarkyklę arba
   kitą tiek pat saugią vietą.

Nuo tada prisijungiant bus prašoma: slaptažodžio → 6 skaitmenų kodo.

## 2 atvejis — visiškai naujas diegimas

Ekrane **Sukurti programėlės slaptažodį** matysite jungiklį **Įjungti dviejų veiksnių autentifikavimą**.
Perjunkite jį, nustatykite slaptažodį, ir ta pati QR sąranka (3–5 žingsniai aukščiau) vyks čia pat —
dar prieš jums pamatant valdymo skydelį. Jei jungiklį paliksite išjungtą, visada galėsite įjungti vėliau
pagal 1 atvejį.

---

## Kasdienis naudojimas

- **Įsiminti šį įrenginį 30 dienų** — pažymėkite tai prisijungdami savo kompiuteryje ar telefone, ir ta
  naršyklė mėnesį nereikalaus kodo. Niekada nežymėkite to bendrame ar viešame įrenginyje.
- **Pametėte telefoną?** Vietoj 6 skaitmenų kodo įveskite vieną iš savo **atkūrimo kodų**. Kiekvienas veikia
  lygiai vieną kartą. Naują 8 kodų rinkinį galite susikurti skiltyje Nustatymai → Sauga (senas rinkinys tada nustoja galioti).
- **Įsimintas įrenginys pamestas ar parduotas?** Nustatymai → Sauga → **Pamiršti įsimintus įrenginius**
  iš karto atjungia kiekvieną įsimintą naršyklę — kiekvienos jų vėl bus paprašyta kodo kitą kartą prisijungiant.
- **Norint jį išjungti** reikia dabartinio kodo (arba atkūrimo kodo), todėl jo negalės išjungti
  tas, kas priėjo prie atrakinto valdymo skydelio.

## Verta žinoti

- **Home Assistant naudotojų kodo Home Assistant viduje niekada neprašoma** — Home Assistant jus jau prijungė
  prieš atidarant skydelį. Tiesioginis adresas (`:8787`) išlaiko savo slaptažodį + kodą.
- **Visiškai užsirakinote?** Esamas **Pamiršote slaptažodį?** atstatymas vis tiek veikia ir kartu su slaptažodžiu
  panaikina dviejų veiksnių autentifikavimą. Kaip visada, atstatymas taip pat atjungia Toolkit nuo jūsų Lymow
  paskyros — todėl vien atstatymas niekada neleidžia niekam pasiekti vejapjovės.
- Kodai yra standartinio 6 skaitmenų / 30 sekundžių tipo (TOTP). Neteisingi kodai skaičiuojami į tą pačią
  brutalios jėgos užrakinimo ribą kaip ir neteisingi slaptažodžiai.
