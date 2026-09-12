🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Fleet Mode

Fleet Mode runs **two or more mowers as one**. It is the reason v2 exists. Everything here needs the 🚜 switch in
the header, which only appears when your Lymow account has more than one mower.

## The switch

🚜 in the header. **On:** every mower at the selected location is shown on one map and the mowing controls act on
the fleet. **Off:** the single-mower Toolkit exactly as before, with the mower picker in the header. The choice is
remembered on the server, so it survives restarts, other browsers and updates.

## Locations

**Settings → Locations.** Create named sites ("Home", "Rental") and assign each mower to one. The header's mower
picker becomes a **location picker** in Fleet Mode: the map, the cameras, the fleet pickers and every mower
selector show only that location's mowers. "All locations" shows every mower. A mower you have not assigned is
shown under "All locations" only.

**Settings → Time zone → Location time zones:** each location can keep its own zone. Scheduled mows, the night
light and the official-app schedules of the mowers at that site run on it. Leave a location on "Toolkit time zone"
to use the zone above; with no locations at all that one zone covers every mower.

## The fleet map

Every mower's zones on one map, each mower's outline in its **own color**, plus its live position while mowing or
its dock when idle. The map zooms to fit the location when you open it. The overlays you switch on — mowed area,
freshness, precision heat, link heat — are drawn for every mower. Mowed area and freshness come from each mower's
own cloud history, so every install shows the same picture.

**Mower colors:** the dot next to a mower's name in the roll-up is a color picker. A color another mower already
uses is refused. The color is saved on the server and used on the map, the legend, the calendar and the camera
grid.

**The status pill** over the map counts the fleet: "1 Mowing · 1 Charging · 0 Paused", plus Waiting, Docking,
Fault or Remote when a mower is in that state.

## Mowing controls in Fleet Mode

The float bar stays. What changes is where a command goes:

- **Start mow:** the Mow button is always on the bar, even while another mower is out mowing or paused, so you
  can send mowers out one at a time. Pick zones on the fleet map — from any mower — and each zone is sent to the
  mower that owns it. Nothing picked = you choose which mowers mow all their zones. Either way the picker offers
  only mowers that can start right now — one that is already mowing, heading to its dock, or holding an
  unfinished mow to resume is not listed.
- **Pause, Resume, Dock, Cancel Task, Clear Fault:** a picker opens listing **only the mowers the action applies
  to right now** — mowing mowers for Pause, paused ones for Resume, faulted ones for Clear Fault. Tap to choose,
  confirm. A paused mower always gets a **Resume** button, on every page, even while another mower is mowing.
- A mower that is charging with an **unfinished mow** is offered **Resume**, never Start mow (Start would throw
  the rest of the cut away). Dock is hidden while a mower is docking, charging or charged.
- **Multi-pass** in Fleet Mode: pick zones, set the passes, Start — each mower runs its own multi-pass with its
  zones.

Every command the fleet sends is logged in that mower's event log: "Command sent: Clear Fault (fleet picker)".

## Per-mower tabs

In Fleet Mode **Remote**, **Advanced Data** and **Settings** get a **Mower** selector at the top, listing the
mowers at the selected location. Pick a mower and everything on the tab reloads for it: Remote reconnects its
socket and camera, Advanced Data reloads every log and panel, Settings reloads its per-mower sections (Warnings &
errors, Auto-recharge, Parameters, Maps). Changing the header location re-lists the selectors and moves each tab
to a mower at that location.

## The Calendar

The Calendar lists every mower's zones. Pick zones from any mower — each mower runs its own — or schedule "all
zones" for every mower at the location. The schedule is stored per mower (one copy each, tied together), so
Enable, Run now, Skip and Delete act on every mower's copy. Multi-map picks are grouped per mower too.

## Cameras

- **Camera selector:** the map camera has a mower dropdown — aim it at any mower.
- **Camera grid:** 📷 on the map in Fleet Mode opens every mower's camera at once. Tap a picture to see only
  that camera fullscreen (the other feeds stop); ⊞ Grid brings the grid back and restarts them. Each tile has its
  own **Auto / WiFi / 4G** link (one setting per mower, shared with the Remote tab and the Overview camera, saved on the server), a red **✕** to drop a feed, a **Keep on** switch (that
  camera stays live when the page is in the background; the others stop and restart when you return), the light
  button, the telemetry pill and the mower's own task buttons.
- **Away from home** (the away link, Nabu Casa) every tile takes the Toolkit relay at once instead of trying a
  direct link that cannot cross the tunnel (v2.1.8) — the pictures arrive in seconds, not after half a minute.
- **Phones:** the grid is one column upright and two columns sideways; swipe for the rest. Fullscreen is
  **landscape-only**: tap ⛶ upright and the picture is presented sideways until you turn the phone; turn back
  upright and fullscreen ends.
- 4G feeds use the mower's own data plan. There is no Toolkit-side limit — every tile decides for itself.

## Broadcast cutting parameters

**Settings → Broadcast** (or a global Save in the cutting panel with no zones picked): the global cutting
parameters go to the mowers you pick — every mower is selected to start with. **Keep custom** leaves each
mower's customized zones alone; **Override zones** drops every custom zone setting on the picked mowers. Each
mower's write is read back and confirmed in its event log. Per-zone settings are never broadcast: every mower has
its own zones on its own map.

## Warnings & errors (per mower)

**Auto-resume after a stop** works on its own now. A fault stops the mower, the Toolkit waits your delay, clears
the fault and sends Resume, up to **Attempts per fault** times. The fault list is where you **switch a fault
off** (the mower then waits for you) or give one its own attempt count. **Enable safety auto-pause** only governs
whether the Toolkit stops the mower itself when a fault or resistance appears mid-mow. Every fault is logged by
name whatever the switches say, with what the Toolkit did about it.
