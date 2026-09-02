🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Two-Factor Authentication

Two-factor (2FA) is a second lock on the **Toolkit's own sign-in screen**: unlocking the dashboard
takes your app password **plus a 6-digit code** from an authenticator app on your phone. Someone
who learns your password still can't get in without your phone.

It is **optional and off by default**, and it protects the Toolkit only — **your Lymow account
login is unchanged.**

**Any standard authenticator app works:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator, or the iPhone's built-in one (Settings → Passwords).

---

## Scenario 1 — you already run the Toolkit

1. Open **Settings → Security**.
2. Press **Enable Two-Factor Authentication**.
3. **Scan the QR code** with your authenticator app — or type the *setup key* into the app by hand.
4. **Enter the 6-digit code** the app now shows. Two-factor only turns on after this proof, so you
   can never enable it into a lockout.
5. **Save your 8 recovery codes.** They are shown exactly once — put them in a password manager or
   somewhere equally safe.

From then on, signing in asks: password → 6-digit code.

## Scenario 2 — a brand-new install

On the **Create an app password** screen you'll see an **Enable Two-Factor Authentication**
switch. Flip it, set your password, and the same QR setup (steps 3–5 above) runs right there —
before you ever see the dashboard. If you leave the switch off, you can always enable it later
via Scenario 1.

---

## Day to day

- **Remember this device for 30 days** — tick it at sign-in on your own computer or phone and that
  browser skips the code for a month. Never tick it on a shared or public machine.
- **Lost your phone?** Type one of your **recovery codes** instead of the 6-digit code. Each works
  exactly once. You can mint a fresh set of 8 in Settings → Security (which retires the old set).
- **A remembered device was lost or sold?** Settings → Security → **Forget remembered devices**
  signs every remembered browser out at once — each will be asked for a code at its next sign-in.
- **Turning it off** requires a current code (or a recovery code), so it can't be switched off by
  someone who walks up to an unlocked dashboard.

## Good to know

- **Home Assistant users are never asked for a code inside HA** — Home Assistant already signed
  you in before the panel opened. The direct address (`:8787`) keeps its password + code.
- **Completely locked out?** The existing **Forgot password?** reset still works, and it clears
  two-factor along with the password. As always, a reset also signs the Toolkit out of your Lymow
  account — so a reset alone never lets anyone reach the mower.
- Codes are the standard 6-digit / 30-second type (TOTP). Wrong codes count toward the same
  brute-force lockout as wrong passwords.
