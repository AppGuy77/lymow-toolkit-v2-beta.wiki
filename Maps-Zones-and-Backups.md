🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Maps, Zones and Backups

Your map — zones, channels, no-go areas, the dock and RTK base — lives on the mower and in your
Lymow account. The toolkit reads it live, draws it accurately, and gives you backup and
restore tools the official app doesn't.

> **The toolkit does not create or edit map geometry.** Drawing zones, splitting and merging
> them, and setting no-go areas is still done in the official Lymow app (that's a Bluetooth
> mapping job). What the toolkit adds is everything *around* the map: naming, backing up,
> restoring, copying between mowers, and mowing across maps.

## Selecting and mowing zones ✅

Tap zones on the map to select them, then use the floating **Mow** button.

**There are no artificial limits.** The toolkit lets you select and mow **any** zone — including
zones across more than one map, and zones you just merged in the official app that don't have a
name yet. Zones are never grayed out as "unreachable". A zone is mowable whenever the **mower**
has it enabled, the same rule the official app uses. If the mower genuinely can't reach
somewhere, *it* reports "Zone not reachable" — that determination belongs to the Lymow
firmware, not the toolkit.

**Your selection survives closing the app.** From v1.46.2, if you pick zones, start the mow and then
close the Toolkit, reopening it brings the selected zones back **with their mow-order numbers**, for
as long as the mow is running. Only zones that exist on the map currently loaded are restored, and a
mow you started from the official app restores from the mower's own zone list. Once the mow finishes,
nothing is restored — a finished task never repaints its selection.

## Rename a zone ✅ — no Bluetooth needed

Select **one** zone and press **Rename…**. The name is sent to the mower over the cloud — the
same channel the official app uses — and the toolkit then **reads the map back** and confirms
the new name actually applied before telling you it worked.

This is especially handy for a freshly merged zone that has no name yet, so you can pick it
easily later. The rename shows up in the official app too.

## 🧩 Use Multiple Maps — mow across more than one map 🧰

The mower holds **one active map at a time**, which is why the official app can't mow across
maps at all. The toolkit works around that:

1. Turn on **Use Multiple Maps** and lay another saved map's zones over the current one.
2. Tap zones across **both** maps, in the order you want them cut.
3. Start the mow — it runs as **one job**.

Behind the scenes the toolkit groups the zones by map and sequences them: dock (a safe point
common to all maps), switch the active map, mow that group, and on to the next.

> **Requirement:** both maps must use the **same dock**. They may use **different RTK bases**
> *(v2.6-beta)*: every saved map records the base it was made with, and when the run switches to a map
> made with another base, the Toolkit binds the mower to that base, waits for the mower to confirm
> it, then waits for the RTK link before mowing. If the mower refuses the bind, the run stops and
> says why. A large property with several bases can be mowed in one run.

Because this is toolkit-orchestrated, the toolkit must stay running for the whole run. There's
an **abort** control if you need to stop it partway.

## 💾 Map backups ✅

In **[Settings](Settings-Tab)** → Maps:

| Action | What it does |
|---|---|
| **Back up current map** | Saves a copy of the mower's current map |
| **Name a backup** | Give it something meaningful — "Spring, before merge" |
| **Restore** | Push a saved map back onto the mower — and bind the RTK base it was made with, if that differs from the one bound now |
| **Copy between mowers** | Move a map to a second mower that shares the same RTK base |

You can also pick which **channel** a backup uses when restoring.

### When to back up

- **Before you re-map or merge zones** in the official app. Mapping mistakes are painful to
  undo, and a backup is seconds.
- **Before a firmware update.**
- **Before uninstalling the toolkit**, if you'd like to keep copies (see
  **[Uninstalling](Uninstalling)**).
- Every so often, just because. Your map represents real hours of walking the boundary.

### Restoring

Restoring replaces the mower's current map. The mower should be **idle and docked** when you do
it. After a restore, let the toolkit re-read the map — you'll see the zones redraw — before
starting a mow.

Each backup in the list shows the **RTK base** it was made with and whether that is the base the
mower is bound to now *(v2.6-beta)*. Restoring a map made with a different base binds that base
automatically, the same command the Lymow app sends when you pair a base; the Toolkit waits for
the mower to confirm it and tells you the result. If the mower refuses, it stays on its current
base.

> ⚠️ **Copying a map to another mower only works if both mowers use the same RTK base**, since
> the map's coordinates are relative to that base's real-world position. Copy a map to a mower
> on a different base and the zones will be in the wrong place on the ground.

## Where your map data lives, and why it's sensitive

Your map is the **GPS boundary of your property**. The toolkit keeps it on your own computer:

| Platform | Location |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | inside the install folder |
| Docker | the `./data` folder next to `docker-compose.yml` |
| Home Assistant | the add-on's persistent data folder |

> 🔒 **Never paste raw map or GPS data into a public issue, forum post, or Facebook comment.**
> It's your home's location. See
> **[Reporting Bugs and Security Issues](Reporting-Bugs-and-Security)**.

## Aligning the satellite photo 🧰

Satellite imagery is usually a few feet out of place, which makes your zones look wrong even
when they're perfect. On the map, click **🔓 Lock / align imagery**, drag the **photo** until
it matches your real zones, then lock it again.

**Your zones never move — only the background image does.** The alignment is remembered per
mower.


### 🗺️ Road names on the satellite map *(v1.46)*

With **Satellite** and **Street map** both switched on you get a hybrid view: roads and place names
drawn over the aerial photo, so you can see the lawn and still tell which road is which. With
satellite off, Street map is the background as before. With both off you get a plain backdrop that
works fully offline.

The labels are never moved by the **🔓 imagery alignment** — that shifts the *photo* to match your
zones, and the labels are already in the right place.


## Multi-mower safety 🔒

Each mower's map is kept strictly isolated. **No map change, and no mow, can be sent until that
mower's own live map has arrived** — so a command can never act on another mower's map, which could
make a robot lose its position.

From v1.46.2 the map area no longer sits blank while that happens. Your **last saved map for this
mower** is drawn straight away, labelled *"Showing your last saved map — waiting for the mower's
current map before any changes…"*, and is replaced the moment the live one streams in. Every map
action stays locked until then, exactly as before — you can look, but you can't change anything or
start a mow against a map the mower hasn't confirmed.

If that stream is interrupted, the Toolkit now **asks again on its own** instead of sitting on
"Loading this mower's current map…" indefinitely. That state used to be most common straight after
an update, and needed the official app opened to break it.
