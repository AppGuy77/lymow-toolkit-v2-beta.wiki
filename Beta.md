🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**This wiki and its downloads are for the v2 BETA of the Lymow Toolkit.** The stable Toolkit (v1.54.x) lives on its
own pages: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Who the beta is for

v2 is **Fleet Mode**: running two or more mowers as one. It also works with a single mower, but for now it is
recommended to people with **two or more mowers** — they get the new features, and they are the ones who can tell
us whether it holds up. One-mower users lose nothing by staying on the stable Toolkit until v2 becomes the stable Toolkit.

## What "beta" means

- The v2 line is complete and tested on the author's own fleet. It now needs real fleets, real networks and real
  mistakes.
- Beta builds are published on **this** repository and update from inside the Toolkit like any release — but only
  to newer betas. The stable Toolkit never sees a beta, and a beta never sees the stable channel.
- When enough people are happy with it, v2 becomes the stable Toolkit and this beta channel closes. The last beta
  will tell you where to go.

## What changes on your machine

- The beta **installs over** your current Toolkit — same program, same background service, same data folder.
  Your sign-in, maps, settings, schedules, history and heat maps are kept.
- **Going back:** install the stable Toolkit again from
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Your data is kept both ways.
- **Home Assistant:** the beta is a **separate add-on repository**
  (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant treats it as a second add-on with its own
  data, so you sign in again inside it, and you should **stop the v1 add-on** while the beta runs — both use the
  host network on port 8787. See [Install — Home Assistant](Install-Home-Assistant).
- **Docker:** the beta image is `ghcr.io/appguy77/lymow-toolkit-v2-beta`. The compose files in the beta bundle
  already point at it.
- There is **no Google Drive folder** for betas; downloads are on the releases page only.

## Version numbers

Betas are `2.0.0-beta`, then `2.1.0-beta` for new features and `2.0.1-beta` (and so on) for fixes — always with
the `-beta` suffix. The Toolkit's update notice orders them correctly.

## How to report a problem

1. Open **Advanced Data → Event log** and copy the lines around the time it happened — every command the Toolkit
   sent, every fault the mower reported and every write it confirmed or rejected is there by name.
2. Note the mower (name), what you did (which page, which button) and what you expected.
3. Open an issue: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — or post in the
   [Facebook group](https://www.facebook.com/share/g/1Jc7YfPStf/).

Security problems: see [Reporting Bugs and Security](Reporting-Bugs-and-Security).

## Known limits in this beta

- The map camera grid runs one relay per camera on your computer; a very large fleet on a small box (a Pi) may
  struggle with many WiFi cameras at once.
- Mowers at another location are shown only when that location (or "All locations") is selected in the header.
- A schedule created in Fleet Mode is stored per mower; deleting the mower's own copy removes that mower from it.
