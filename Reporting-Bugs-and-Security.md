🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Reporting Bugs and Security Issues

## 🐞 Found a bug, or want a feature?

**[Open an issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
there's a form that walks you through it.

### What makes a report actually fixable

1. **Your version** — shown in the dashboard header.
2. **Your platform** — Windows `.msi`, macOS, Linux, Docker, or the Home Assistant add-on.
3. **What you expected** vs **what happened**, and roughly when.
4. **The Event log.** Go to **[Advanced Data](Advanced-Data-Tab)** → Event log → **📋 Copy**,
   covering the time it went wrong. This is by far the most useful thing you can attach.
5. For RTK, link, or "it went offline" problems: an **RTK log export** (CSV or TXT) and the
   **drop log** from the Link heat ⚙️ — see
   **[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**.

### ⚠️ Before you paste anything public

> **Never include:**
> - your **Lymow account email or password**
> - **raw map or GPS data** — your map is the **boundary of your property**, and coordinates
>   give away exactly where you live
> - screenshots showing your address, your street, or identifiable surroundings
>
> The issue form has a privacy checkbox as a reminder. Blur or crop map screenshots, and
> describe locations relatively ("the far corner past the shed") rather than by coordinate.

If a maintainer needs coordinate-level data to diagnose something, they'll ask for it
privately.

---

## 🔒 Found a security vulnerability?

**Report it privately. Never in a public issue.**

👉 **[Report a vulnerability](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

That opens a **private security advisory** visible only to the maintainer. Full terms are in
the repository's
**[Security Policy](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**,
which covers:

- **Supported versions** — the latest release
- **A 7-day acknowledgment** target
- **Coordinated disclosure** — time to fix before details go public
- **Safe harbor** for good-faith research
- **Scope** — what counts and what doesn't
- **Operator guidance** — how to run the toolkit safely

**Please don't post working exploits publicly.** This software drives a machine with blades in
people's yards; a public exploit puts real users at risk before a fix can reach them.

---

## 💬 Just have a question?

The **[Facebook group](https://www.facebook.com/share/g/1Jc7YfPStf/)** is the right place —
around 5,400 Lymow owners, and someone has usually hit your problem already. Check
**[Troubleshooting](Troubleshooting)** and the **[FAQ](FAQ)** first; they cover most of it.

---

## 🙏 Feedback that's especially wanted

**Fault recovery needs real-world data.** There are far more error codes in the wild than any
one lawn produces. If your mower throws a code and the toolkit handles it — well or badly —
please say:

- **which code** (the Event log names it in plain English)
- **what the toolkit did** — recovered, looped, gave up?
- **what you expected**

That feedback is what makes **[the safety guards](Safety-Guards-and-Auto-Recovery)** better for
everyone.

---

## What this project can't help with

- **Hardware faults, warranty, and repairs** → contact Lymow. This is an independent community
  project and has no relationship with them.
- **Mapping problems** (drawing, splitting, merging zones) → that's done in the official Lymow
  app over Bluetooth.
- **Firmware bugs** → the toolkit reports what the mower says; it can't change firmware
  behavior.
