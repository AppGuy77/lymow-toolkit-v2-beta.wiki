🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Zwei-Faktor-Authentifizierung

Zwei-Faktor (2FA) ist ein zweites Schloss am **eigenen Anmeldebildschirm des Toolkits**: Zum Entsperren des Dashboards
brauchst du dein App-Passwort **plus einen 6-stelligen Code** aus einer Authenticator-App auf deinem Handy. Wer
dein Passwort kennt, kommt ohne dein Handy trotzdem nicht hinein.

Sie ist **optional und standardmäßig aus** und schützt nur das Toolkit — **die Anmeldung bei deinem Lymow-Konto
bleibt unverändert.**

**Jede gängige Authenticator-App funktioniert:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator oder die eingebaute des iPhones (Einstellungen → Passwörter).

---

## Szenario 1 — du nutzt das Toolkit bereits

1. Öffne **Einstellungen → Sicherheit**.
2. Drücke **Zwei-Faktor-Authentifizierung aktivieren**.
3. **Scanne den QR-Code** mit deiner Authenticator-App — oder tippe den *Einrichtungsschlüssel* von Hand in die App.
4. **Gib den 6-stelligen Code ein**, den die App jetzt anzeigt. Zwei-Faktor wird erst nach diesem Nachweis eingeschaltet, du
   kannst dich also nie damit aussperren.
5. **Sichere deine 8 Wiederherstellungscodes.** Sie werden genau einmal angezeigt — leg sie in einen Passwort-Manager oder
   an einen ebenso sicheren Ort.

Ab dann fragt die Anmeldung: Passwort → 6-stelliger Code.

## Szenario 2 — eine ganz neue Installation

Auf dem Bildschirm **App-Passwort erstellen** siehst du einen Schalter **Zwei-Faktor-Authentifizierung aktivieren**.
Schalte ihn um, lege dein Passwort fest, und dieselbe QR-Einrichtung (Schritte 3–5 oben) läuft direkt dort ab —
noch bevor du das Dashboard überhaupt siehst. Lässt du den Schalter aus, kannst du sie später jederzeit
über Szenario 1 aktivieren.

---

## Im Alltag

- **Dieses Gerät 30 Tage merken** — setze den Haken bei der Anmeldung auf deinem eigenen Computer oder Handy, und dieser
  Browser überspringt den Code einen Monat lang. Setze ihn nie auf einem geteilten oder öffentlichen Gerät.
- **Handy verloren?** Gib statt des 6-stelligen Codes einen deiner **Wiederherstellungscodes** ein. Jeder funktioniert
  genau einmal. Einen frischen Satz von 8 kannst du unter Einstellungen → Sicherheit erzeugen (das macht den alten Satz ungültig).
- **Ein gemerktes Gerät ist verloren oder verkauft?** Einstellungen → Sicherheit → **Gemerkte Geräte vergessen**
  meldet alle gemerkten Browser auf einmal ab — jeder wird bei seiner nächsten Anmeldung nach einem Code gefragt.
- **Zum Ausschalten** ist ein aktueller Code (oder ein Wiederherstellungscode) nötig, es kann also nicht von
  jemandem abgeschaltet werden, der an ein entsperrtes Dashboard tritt.

## Gut zu wissen

- **Home Assistant-Nutzer werden innerhalb von HA nie nach einem Code gefragt** — Home Assistant hat dich
  schon angemeldet, bevor das Panel geöffnet wurde. Die direkte Adresse (`:8787`) behält Passwort + Code.
- **Komplett ausgesperrt?** Das bestehende Zurücksetzen über **Passwort vergessen?** funktioniert weiterhin und löscht
  Zwei-Faktor zusammen mit dem Passwort. Wie immer meldet ein Zurücksetzen das Toolkit auch von deinem Lymow-Konto
  ab — ein Zurücksetzen allein lässt also nie jemanden an den Mäher.
- Die Codes sind der übliche 6-stellige / 30-Sekunden-Typ (TOTP). Falsche Codes zählen zur selben
  Brute-Force-Sperre wie falsche Passwörter.
