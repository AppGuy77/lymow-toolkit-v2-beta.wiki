🌐 **🇬🇧 English** · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# First Run and Sign-In

There are **two separate logins**, and mixing them up is the most common first-run confusion:

1. **A dashboard password** — you invent this on first launch. It protects the toolkit's own
   web page, because the page is reachable from your network.
2. **Your Lymow account** — the same email and password (or Google or Apple account) you use in the
   official Lymow app. This is what lets the toolkit see and control your mower.

## Step 1 — Open the dashboard

| Where you installed it | Address |
|---|---|
| Windows | `http://localhost:8787` (or the desktop shortcut) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, or the link `install.sh` printed |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** on the add-on page |

From a phone or another computer, use `http://<that-computer's-IP>:8787`.

## Step 2 — Set your dashboard password

On first launch it asks you to create a password. Pick a **strong** one — this is the only
thing standing between your mower and anyone else who can reach that address, and it's also
what protects the away-from-home link if you turn that on later.

You stay signed in on that browser afterward; you're not typing it constantly.

**How it's stored.** Your password is never saved as text. It's put through 600,000 rounds of
PBKDF2-HMAC-SHA256 with a random salt, and only that result is kept — on your own machine, in a file
the installer never ships. Upgrading from an older version keeps your existing password working; it's
re-secured automatically the next time you sign in.

**Wrong-password lockout.** Five failed attempts locks that device out for 15 minutes, and the login
screen counts down the attempts you have left. It's **per device**, on purpose: if someone starts
guessing at your away-from-home link, they get locked out while you can still sign in normally from
home. The lockout survives a restart of the toolkit, so it can't be cleared by turning it off and on.

**Forgot it?** Use *Forgot password?* on the sign-in screen — see [Troubleshooting](Troubleshooting).
It clears the dashboard password and signs the toolkit out of your Lymow account, so a stranger can't
get to your mower with just a new password.

## Step 3 — Sign in with your Lymow account

Pick your **region** and sign in. The region has to match the one your Lymow account was
created in:

- **US**
- **Europe**
- **Sydney**
- **Hong Kong**

> **Mower not showing up?** Nine times out of ten it's the wrong region. Use **Log out** in
> the header and sign in again with a different one.

### Email and password

Works everywhere with no extra steps. Simplest option, especially on a headless server.

### Sign in with Google

Supported on Windows, macOS, Linux, Docker, and the Home Assistant add-on. How it completes
depends on where you're sitting:

- **At the computer that runs the toolkit** — a sign-in window opens, you pick your Google
  account, and it finishes on its own. The window may **close by itself** the moment Google
  hands control back; that's normal. Return to the toolkit tab and you're signed in.
- **Viewing from your phone or another computer** — the sign-in browser runs **on the toolkit
  computer** and is streamed into the dashboard. Two things to expect:
  - Your phone's **password manager won't autofill**, because the browser isn't on your
    phone. Have your Google password ready to type once.
  - Everything else finishes on its own — nothing to copy or paste.

### Sign in with Apple *(v2.5)*

For Lymow app accounts that are Apple Accounts. It works everywhere Google sign-in works — Windows,
macOS, Linux, Docker and the Home Assistant add-on — and completes the same way:

- **At the computer that runs the toolkit** — Apple's sign-in page opens in your own browser. Enter
  your Apple Account email and password, then the 6-digit code Apple shows on your iPhone, iPad or
  Mac. Apple's own **Sign in with iPhone** option is available here too.
- **Viewing from your phone or another computer** — the sign-in page runs **on the toolkit
  computer** and is streamed into the dashboard. Sign in with your Apple Account email and password
  and the 6-digit code; **Sign in with iPhone is not offered there**, because that option needs the
  browser to be the device next to your iPhone, and this one is not. Your phone's password manager
  won't autofill either — have the password ready to type once.

### Stay signed in *(v1.49)*

Your Lymow sign-in has a lifetime set by Lymow's own cloud — about a month — and nothing in the
Toolkit can extend it. When it runs out the Toolkit says **"Your token has expired, please
re-login."** and shows this screen again, with your email and region already filled in. Your mower,
its map, your zones and every setting are untouched, and your saved away-from-home link keeps
working, so you can sign in from wherever you are.

To stop it happening at all, tick **Stay signed in** before you sign in. The Toolkit then signs
itself back in from then on. It saves your Lymow password on that computer to do that, so it asks
you to confirm first and tells you what protects it there:

- **Windows and macOS** hand it to the operating system's own protection.
- **Everything else, including every Raspberry Pi**, ties it to that machine's hardware — a copied
  SD card, a copied folder or a backup opens nothing on another machine.

It is off by default. Untick it the next time you sign in, or use **Log out**, to remove the saved
password. **Google and Apple accounts cannot use it** — there is no password to save, so Google and
Apple ask again about once a month.

Whatever anyone with full access to that computer can read, they can read while it is running; that
is true of any app that signs itself in, including the official Lymow app. What this stops is a copy
of your files being useful somewhere else.

Platform specifics are in each install guide: **[Windows](Install-Windows)** ·
**[macOS](Install-macOS)** · **[Linux](Install-Linux)** · **[Docker](Install-Docker)** ·
**[Home Assistant](Install-Home-Assistant)**.

## Step 4 — Pick your mower

If your account has only **one** mower, the toolkit connects to it automatically. With more than one,
choose it in the header — and next time it opens on **the mower you used last**.

> **Multi-mower safety:** when you switch mowers, the toolkit shows *"Loading this mower's
> current map…"* until that mower's own live map has arrived. That's deliberate — it makes it
> impossible to send a command against the wrong mower's map, which could make a robot lose
> its position.

## Step 5 — Let it warm up

The **Calendar** and **Freshness** map read your *real* mow history from the Lymow cloud, page
by page, plus the per-mow detail for each cut. The toolkit starts warming both the moment you
connect, so they're usually ready by the time you open them — but on a first open, or over a
slow connection, expect a short spinner. After that it's cached, and leaving the toolkit
running keeps it warm.

## Step 6 — Set it up for real use

A sensible first pass:

1. **[Settings](Settings-Tab)** → set your units (Imperial/Metric), then **Time zone** (its own
   section) — set it to the zone the **mower** is in. It governs every time the Toolkit shows and
   every time it acts on: logs, the mow calendar, schedules, night lights and automatic updates.
2. **[Settings](Settings-Tab)** → turn on the **[safety guards](Safety-Guards-and-Auto-Recovery)**
   you want. This is the feature most people install the toolkit for.
3. **[Overview](Overview-Tab)** → open **Mowing settings** and check your
   **[cutting settings](Cutting-Settings-Explained)**.
4. **[Calendar](Calendar-and-Scheduling)** → set up a schedule.
5. **[Remote Access and Your Phone](Remote-Access-and-Phone)** → scan the QR and add it to
   your home screen.

## The one rule to remember

**The toolkit only works while it's running.** Scheduling, safety auto-pause and error
recovery, the heat maps, and history capture all happen on *your computer*, not on the mower.
The browser tab does **not** need to be open — but the program does need to be running. On
Windows and Linux the installers set that up as an always-on background service; on macOS
you leave `./lymow` running; with Docker and Home Assistant the container handles it.

## Stuck?

**[Troubleshooting](Troubleshooting)** covers can't-reach-the-page, wrong region, mower not
listed, and the "another app is using this account" message.


## Two-Factor Authentication at first run

The **Create an app password** screen has an **Enable Two-Factor Authentication** switch (v1.51.0). Flip it and the QR setup for your authenticator app runs right after you set the password — see **[Two-Factor Authentication](Two-Factor-Authentication)** for the full guide, recovery codes included.
