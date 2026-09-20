# Release History (v2 Beta)

## v2.6.1-beta — 2026-09-20

In **Settings → Home Assistant → Phone notifications**, a phone you tick now stays ticked after Save and after
Send test. A Save made before the Toolkit has read the phone list keeps your selection instead of resetting it
to every phone, and the Toolkit reads the phone list as soon as notifications start, so the list is there
after a restart.

With overlapping zones, "Reached … and started mowing" is now sent only for a zone the mow selected, when the
mower reaches it — not for the zones it drives through on the way, and not again on every turn into the
overlap. The Home Assistant Current zone sensor should no longer flip between overlapping zones while mowing,
and progress milestones are no longer reset by those flips.

## v2.6.0-beta — 2026-09-20

**Lights you can trust.** The light button — on the camera, on every mower's Status card (in Fleet Mode too),
in the camera popup and on each camera tile — shows what that mower itself reports. A tap is held until the
mower's own later report agrees; if the mower drops the command the Toolkit re-sends it, up to three times,
before showing the mower's state and saying so in the event log. Quick taps end where the last tap left it.
Each surface follows its own mower, so a light tapped on one mower should no longer flicker because another
mower's state was painted over it. The mower lights itself on every trip back to the dock; the Toolkit no
longer turns that off. While a mower is charging on the dock it keeps its light off, so a tap then answers
"Lights stay off during charging" instead of flashing the lamp. Camera tiles now show their mower's light.

**The night light lives on the mower.** Drive at night with lights is the mower's own Headlight Mode, written
to the mower and read back, so it runs with the Toolkit closed. A new **Sunset to sunrise** mode computes the
window every day from each mower's own position, with a margin for dusk and dawn. Fixed times are converted
from the mower's time zone to its UTC clock on the day they are written.

**An RTK base per map.** Every saved map records the RTK base it was made with. Restoring a map made with a
different base — by you, or by a multi-map run at each map switch — binds the mower to that base, waits for
the mower to confirm it, then waits for the RTK link before mowing. WiFi and 4G share one status card.

## v2.5.5-beta — 2026-09-19

**The Street map background works again.** OpenStreetMap's volunteer-run tile servers now refuse apps like the
Toolkit, so with **Satellite** off the map showed an "Access blocked" tile instead of your streets. The Street map
is now drawn from Esri's World Street Map, updated monthly, with road names and building outlines sharp at lawn
zoom. The hybrid view with Satellite on is unchanged. The street map needs a browser with WebGL; if a browser has
none, the map says so and shows your zones on a plain background. The imagery alignment saved for the old street
map is kept but not applied to the new one — unlock, drag and lock once more if it needs nudging.

**The add-to-home-screen banner on phones is gone.** The floating buttons already give one-tap access, and on
iPhone the banner could only show instructions. The phone QR window still has the **Add to Home Screen** button.

## v2.5.4-beta — 2026-09-18

**"Address in use by another Toolkit" with only one Toolkit is fixed.** After an update, the away link opened by
the previous version could stay running on the computer and keep your mower-xxxx address, so the new version was
refused its own address and blamed a second Toolkit that did not exist, while the address itself kept working. The
Toolkit now closes its away link before it restarts for an update, takes the address back from any leftover copy
on the same computer, and the relay hands an address to a newer connection from the same Toolkit. The mark beside
the Away access switch says **Address in use by another Toolkit on this account** only when a second Toolkit
actually answered at your address; a leftover of the previous version shows **Taking the address back from an old
copy of this Toolkit** for a few seconds, and a relay that does not know this Toolkit's key yet shows **The relay
refused this address — re-registering**.

## v2.5.3-beta — 2026-09-18

**Your away address can no longer change with how you sign in.** Lymow's cloud treats email+password, Google
and Apple sign-ins to the same account as separate identities, and the link service issued each its own
mower-xxxx address. v2.5.2-beta could switch a Toolkit to the duplicate address of a second identity. The link
service now recognizes the account by its verified email and always returns the account's original address;
the Toolkit refuses any other change, and one that was switched returns to the original on its next start. One limit: Apple's Hide My Email hides the email, so a brand-new install signed in that way receives its own address; sign in the first time with the method you used before, and any method works from then on.

## v2.5.2-beta — 2026-09-18

**Away access heals a dropped key on its own.** The relay now lets a key hold only the address it is
registered for, so a Toolkit whose own key has dropped off its address is refused with the same message as a
genuine second device: **Address in use by another Toolkit on this account**. The Toolkit now registers its
key again at once on that refusal, and then at most every 15 minutes while it lasts, so the away link should
come back by itself within seconds. A real second device is unaffected.

**The camera grid should no longer get stuck after a location change.** When the grid was closed and
reopened for a new location, it could come back ignoring rotation, with its cameras silently stopped and its
own Close button doing nothing.

## v2.5.1-beta — 2026-09-18

**The Away access mark stops flickering.** The mark beside the **Away access** switch should no longer
alternate between ⌛ Starting and ❌ Service not running every few seconds. The relay kept only one key per
Lymow account, so two toolkits signed in to the same account — for example a Home Assistant add-on and a
PC — threw each other off every 30 seconds while the mower-xxxx address kept working from whichever held it.
The relay now keeps every device's key, and the mark names the real cause: **Key rejected by the relay —
re-registering**, **Address in use by another Toolkit on this account** or **Relay unreachable**. Hover the
**?** beside the switch for the full list.

## v2.5.0-beta — 2026-09-18

**Sign in with Apple.** The sign-in screen has a new **Sign in with Apple** button next to Sign in with
Google, for everyone whose Lymow app account is an Apple Account. It works everywhere Google sign-in works —
Windows, macOS, Linux, Docker and the Home Assistant add-on, and from a phone or another computer — and
finishes on its own. Apple asks for your Apple Account email and password, then the 6-digit code it shows on
your iPhone, iPad or Mac; at the computer that runs the toolkit Apple's own **Sign in with iPhone** option is
offered too. Like Google accounts, Apple accounts ask again about once a month. Pressing **✕ Cancel sign-in**
on the in-dashboard sign-in window should now close it for good instead of it reopening a moment later.

## v2.4.0-beta — 2026-09-12

**Plot on Error — see exactly where a mower hit a fault.** Turn on the new **📍 Plot on Error** overlay on
the Map tab, pick the error or warning codes you care about in its ⚙️, and whenever a mower hits one of those
codes a colored, tappable marker drops on the map at the spot it happened — labeled with the mower — so you
can walk straight to the trouble spot on your lawn. It covers your whole fleet at once: the codes and marker
color you pick apply to every mower, and each mower's faults appear on the one shared map, live. Markers show
only for faults after you switch it on. If a mower has no live satellite fix at that moment (idle, docked, or
right as it stopped) it uses that mower's last known position and marks the pin approximate. Every plotted
fault is also written to the Event log with its latitude and longitude. The map's overlay switches (Mowed,
Precision heat, Link heat, Freshness, and now Plot on Error) now sit together on one row under the map
controls.

## v2.3.1-beta — 2026-09-12

**Start any ready mower even while another one is mowing.** In Fleet Mode the Mow button is now always on the
bar: send one mower out and you can still start another that is docked or waiting — on its own zones — right
away or whenever you like. Before, the moment any mower started mowing the button became Pause and there was no
way to send the others out. The mower picker only offers mowers that can actually start now; one that is already
mowing, heading to its dock, or holding an unfinished mow waiting to resume is not listed. As before, pick zones
on the map first and each goes to the mower that owns it, or pick none and choose which mowers mow all their
zones.

## v2.3.0-beta — 2026-09-11

**Adjust cut angle offset — the mower stops laying the same stripes twice.** Turn it on (next to
Multi-pass on the Map tab) and after every completed mow the cut angle shifts by an amount you choose
(1–179°), so the finish evens out over time and ruts are less likely. It works per zone, exactly like
your other cut settings: select zones on the map to set it for just those zones, or select nothing to
set the default for every other zone. A zone set to Optimized rotates from the direction the mower
would pick; Chess Board and Adaptive Zigzag zones are left alone. Reset returns each zone to its
original angle. It runs instead of a Multi-pass catch-up, not alongside it.

**Scheduled mows can rotate the cut angle by the amount you pick.** The scheduler's "Rotate the cut
angle each run" was a fixed 30°; it now has a "Rotation per run" slider (1–179°).

**Removed two dead map tools.** "Download all to this PC" is gone (a map saved to a PC cannot be
restored to a mower — cloud restore points remain the way to back up and restore a map), and so is the
"Merge zones — Coming soon" placeholder (it needs Bluetooth the Toolkit cannot use).

## v2.2.4-beta — 2026-09-10

**Every fault now recovers by default, unless you switch it off.** The fault list under Settings → Warnings &
errors is an exclusion list now: after a stop the Toolkit clears the fault and resumes the mow for every fault the
mower can report — including many codes that were never shown before — up to your Attempts, unless you exclude that
fault. Before, only a short recommended set recovered and everything else stayed off until you turned it on. The
safety-critical faults (lifted, tilted, unsafe drop, out of bounds) are shown locked and are never restarted. A fault
you switch off still stops the mower and alerts you; it is simply not restarted for you.

**RTK and positioning faults recover on their own now.** They used to need a separate "Clear and resume on RTK
faults" switch on the Map tab, off by default. That switch is gone: the RTK and positioning faults are ordinary rows
in the fault list, recovered unless you exclude them. What is special about them is unchanged — a bad fix is a
condition, not an event, so the Toolkit waits for the fix to come back and stay back before each attempt.

## v2.2.3-beta — 2026-09-10

**The mower gets time to free itself before the resistance rule pauses it.** "Stuck — escaping" is the
mower's own maneuver — it backs up, turns and tries again, usually free within seconds — and "Stop the mower
when it hits resistance" paused it the instant that state appeared, cutting the maneuver off. With Auto-resume
off, or that row excluded, the mower then sat Paused with no fault code and no app notification until someone
pressed Resume; poor-RTK spots made it worse, because the mower veers and slips more there. The rule now gives the
mower 30 seconds to work itself free first, the way the official app does, and pauses only if it is still stuck
after that; a blade-stall code is still acted on at once. The event log records the moment it starts: "Mower hit
resistance — letting it free itself".

**Every "Mowing paused" line says who paused the mower.** A pause the Toolkit sent — a button, Home Assistant, a
guard, a safety rule, a recovery clear, leaving remote control — is named with its origin; anything else reads
"not commanded by the Toolkit", meaning the mower paused itself or another app did (the official app, Home
Assistant, or a second Toolkit on the account).

**Leaving remote control pauses only a mower that was under remote control.** Home Assistant's stop, dock and
cancel also step the mower out of remote mode to be sure; that step used to pause a mower that was simply
mowing.

## v2.2.2-beta — 2026-09-08

**The precision guard no longer pauses the mower at the dock for "No fix" while the RTK receiver is Fixed.** After
every dock departure the mower's positioning flag reads "GPS only" for 5 to 30 seconds while the RTK receiver stays
Fixed at centimeter precision, and sometimes mid-mow. The Toolkit judged that flag alone, so with "Also pause on No
fix" on it paused the mower seconds after it left the dock and, standing still, never resumed; the official app, which
reads the receiver, looked fine. The fix verdict now comes from both readings: the flag, raised by the receiver's own
fresh Fixed or Float reading, which the guard asks for every few seconds. The status pin, the GPS / RTK card, the
diagnostics row, the RTK log (a new **Fix** column beside **Fix q**) and the Home Assistant RTK fix sensor all show
the same verdict, with a note when the two disagree, and the event log records when the receiver vouched for a fix.
The precision limit is unchanged and still pauses a real degradation.

**Phone notifications name the cloud link correctly.** "RTK base link dropped / restored" was the Toolkit's cloud
connection to the mower dropping and returning, not the RTK base. The rows now say "Cloud link to the mower dropped /
restored".

## v2.2.1-beta — 2026-09-07

**The mower's own messages have their own rows too.** Rain detected, charging abnormal, geo-fence lock, new firmware, its
own scheduled start, docked due to an error — each has its own row in Choose notifications, in the group it belongs to,
so rain can stay on while firmware news is off. They had no rows and were never pushed. The list holds 66 notifications.

**Notifications no longer depend on event logging.** With Settings → Log events switched off, only the safety guards
reached the phone; every notification is now sent whether or not it is logged.

## v2.2.0-beta — 2026-09-07

**Every phone notification has its own switch.** Settings → Home Assistant → Phone notifications → **Choose
notifications…** opens the full list of the 58 notifications the Toolkit can push — one row per message, not just the
four groups — each with an on/off switch, the exact text the phone will show, and a **Test** button that sends that one
message to your phones right now. All on / All off per group, Defaults, and a search box; the count beside the button
shows how many are on. One list for the whole account, saved on the Toolkit, so every browser sees the same. A
notification is sent only when Push notifications is on, its group is on and its own switch is on; the Home Assistant
event entity still fires for every event.

**Phone notifications arrive in the Toolkit's language.** The message on the phone, the action buttons on it and the
example texts in the list use the language set in Settings, in all 15 translated languages.

## v2.1.8-beta — 2026-09-07

**The WiFi camera "via Toolkit" works again on Home Assistant, on the phone and away from home.** The Toolkit's
camera relay wrote its configuration to the system's temporary folder, and on a Home Assistant machine whose disk
had run out there was none — every relayed picture (the away link, Nabu Casa, the iPhone) failed with "No usable
temporary directory found". The relay now keeps its configuration in the Toolkit's own data folder and, when even
that cannot be written, starts with no file at all. A relay that cannot start says why on every screen, including
the data drive's free space when the disk is the cause.

**iPhone: "Tap to start the live picture" no longer hides a failure.** The phone showed that prompt on every retry
whenever the relay had not started, and the tap did nothing. The phone now asks the Toolkit first and shows its
reason; the tap prompt appears only when the phone itself refuses to autoplay (Low Power Mode).

**The camera grid connects faster away from home.** Through the away link or Nabu Casa each tile waited about 30
seconds on a direct WiFi link that cannot exist there before trying the relay. Away from home the tiles now go
straight to the relay, as the single camera already did.

**A mower command no longer fails because the Toolkit computer's disk cannot be written.** Turning the blades on in
remote control (and other parameter changes) died with "OSError: Read-only file system" on a Home Assistant machine
whose disk had gone read-only after a disk error, because the Toolkit saved a backup of the mower's configuration first.
The command now goes out and the result says that no backup could be kept; the Advanced Data "Toolkit computer" panel
says when the data drive is read-only, what that stops, and what to do.

**Windows on a plain http page gets the WiFi picture.** Through Home Assistant on the local network, or at
`http://<address>:8787`, the second and later cameras showed "Windows can't show the WiFi picture over plain
http" whenever the direct link to that mower did not form. The relay should now play there over WebRTC, the
decoding path the 4G camera uses, through the Toolkit computer's port 8788 (UDP + TCP). The Windows installer
opens that port; Docker Desktop users add the two `8788` mappings from the updated compose file; Linux users with
a firewall allow 8788.

## v2.1.7-beta — 2026-09-06

**The Home Assistant add-on no longer fills your disk.** Every update built the add-on on your Home Assistant machine
from an image it pulled and then never removed, so each version left about half a gigabyte behind. With the beta
updating daily the disk ran out: Home Assistant stopped offering add-on updates (Check for updates did nothing) and
its own database failed with "disk I/O error". The add-on now pulls the ready-made image for your machine and Home
Assistant deletes the previous version on every update; updates are a download, not a build. Reclaim the old images
once from the Home Assistant console (`login`, then `docker image prune -a -f`).

**Advanced Data shows the Toolkit computer's data drive.** Free space on the drive the Toolkit's data lives on, live,
with a red warning under 2 GB and what that stops. On Home Assistant it is the disk the add-on images, the database
and the backups share, and this page still opens when Home Assistant's own Storage and Logs pages will not.

## v2.1.6-beta — 2026-09-06

**The same Toolkit from every browser.** The satellite-imagery alignment looked reset from any other browser or phone:
it was saved per mower and answered for whichever mower the Toolkit happened to have active. The alignment is now one
setting per location (or for the whole account when a mower is not assigned to one), shared by every mower in that
yard, every browser, the camera mini-maps and the phone link. Your existing alignment is carried over on the first start.

**A new browser opens on your mower and goes live.** The away link (mower-xxxx.lymowtk.cc), a phone or a second PC
opened with the mower list but stayed "offline" and never connected, because only the browser that had picked a mower
before remembered which one. Every browser now opens on the mower the Toolkit shows and connects at once, Fleet Mode
included.

**Every setting is on the Toolkit, not in the browser.** Satellite, Street map, imagery provider and custom tiles, the
mowed / precision / fix / link heat overlays, zone freshness, the calendar view, the camera "keep controls visible" and
keep-alive switches, the remote drive speed, joystick size and remembered cut height, the Settings section you were on,
the saved mow order and the multi-pass set-up are saved on the Toolkit itself. A browser that still held one of them
hands it over on its next load.

**"Reconnecting…" says why.** When the live link is refused, the header shows the reason and code (for example: not
signed in on this address) instead of reconnecting for ever, and the Toolkit logs it. The phone link's mini-map can now
read the imagery alignment.

## v2.1.5-beta — 2026-09-05

**Settings → Maps acts on the mower you picked.** In Fleet Mode the Maps panel showed the mower chosen in its
selector, but Restore, Back up connected mower and Download all still went to the mower shown on the Overview, and the
Restore button kept that mower's name. The selector, "Show backups from", the restore-point list, the current-map
thumbnail and every button now move together; the restore lands on the selected mower and the "cancel the current
mow?" check reads that mower's own status.

**Every per-mower view draws its own mower's map.** The Remote tab's mini-map, the Overview camera's mini-map and the
mow-details thumbnail showed the Overview mower's zones under another mower's position. Each now fetches the map,
satellite alignment and coverage of the mower it is showing.

**Copy to other mowers copies from the selected mower.** The section has the same Mower selector as the other Settings
sections; the mower chosen there is the source and is never offered as its own target.

**Camera signal levels are yours to set.** The camera reconnected only once the mower's WiFi read -70 dBm or better,
so a mower that works at -85 to -90 dBm never came back on its own. Settings → Camera holds the levels per mower, saved
on the Toolkit so every browser and device uses the same ones: the WiFi reconnect level (-95 to -65 dBm), an optional
minimum 4G signal before each 4G retry, the rule Auto uses to leave WiFi for 4G (dropped frames per second, or a WiFi
signal level, each with its own slider) and the WiFi level at which Auto returns. A live line shows the mower's current
signal and frame rate while you choose. The defaults are what the Toolkit did before, so nothing changes until you move
a slider. See the Settings Tab and Remote Tab pages.

## v2.1.4-beta — 2026-09-04

**Every camera works on the first open.** On a fresh start, opening the camera grid brought up one mower and showed
"same network / multicast" for the rest until the grid was closed and reopened. The Toolkit was reading the cloud's
stale address for any mower that had not yet reported its own. It now asks each mower for its address and waits for
the answer before it considers the cloud record at all, and a refused picture says exactly why, by mower name.

**One camera link setting per mower, on every screen.** The Auto / WiFi / 4G choice is one setting per mower, shared
by the Remote tab, the Overview camera and the grid, saved on the server so it is the same on every device you sign in
from. It always shows which one is selected and always comes back to your last choice; a mower you never set uses
Auto. Before, the Remote and the grid kept separate settings that could overwrite each other, leaving the Remote with
no selection at all.

## v2.1.3-beta — 2026-09-04

**A camera shows its own mower, or nothing.** With two mowers, one mower's picture could appear under the other's name:
the address came from the cloud's record of the mower, which goes stale (with DHCP that address can belong to the
other mower). The Toolkit now uses the address the mower itself reports,
registers exactly one source per mower and reads it back, refuses two mowers on one address or one 4G channel by name,
and every camera surface refuses a stream the server binds to a different mower. The picture's binding is shown beside it
and written to the event log.

## v2.1.2-beta — 2026-09-04

Safety fixes. **Pause on Float and Pause on No fix now work:** the Toolkit had the mower's fix-quality numbers wrong since
the precision guard first shipped — a real Float read as "RTK fixed" and showed green, so the Float rule never fired, plain
GPS was not caught by the No-fix rule, and RTK fault recovery would resume into a Float; every screen, the heat map, the
Home Assistant RTK sensor and the guard now use the real values (No fix, GPS only, Float fix, RTK fixed). **A guard that is
on works on its own:** no Settings master is needed, and Cancel Task no longer disarms the guards until the next Resume.
**Nothing switches on without what it needs:** dependent options are greyed on the same screen, name the switch they need,
and the Toolkit refuses to store them otherwise; Auto-resume now also sits in the precision window. **Guards act on every
position report** (within a second), confirm each pause by read-back, report an unconfirmed pause, log a withheld pause by
gate and a failed guard by name; the precision window shows live what the guard sees. Skip near the dock is capped at 15 m.

## v2.1.1-beta — 2026-09-04

Fixes and one long-missing piece. **Cross-cut color stays with its zone:** with two or more zones and a cross-cut pass, the
second zone painted both colors at once on its first pass; the crossing color now ends exactly where a zone ends, for any
number of zones, in single-mower and Fleet Mode. **The camera reconnects by itself in every link mode:** WiFi only waits
until the mower's WiFi signal is strong enough again (at least -70 dBm), 4G only retries every 5 seconds — on the Remote
camera, the Overview camera and every grid camera. **Home Assistant push notifications:** with Publish to Home Assistant on,
every move the mower makes and every action the Toolkit takes is pushed to the Home Assistant app on your phone, with
Pause / Resume / Dock / Cancel / Clear error buttons on the notification, and each event also fires a Home Assistant event
entity. See **[Your Mower in Home Assistant](Home-Assistant-Entities)**.

## v2.1.0-beta — 2026-09-03

Resizable Overview map (drag the grip in the lower-left corner; the size is saved on the server), map position, zoom and
overlay toggles saved on the server so they follow you across devices, and the WiFi card showing the quality word alone in
the large value. Includes the 2.0.x beta fixes: the camera follows the selected location (2.0.1), every grid camera's WiFi
picture comes up (2.0.2), grid WiFi on Windows connects directly like the single camera (2.0.3), first-time actions work
the first time and docks merge only within 2 ft (2.0.4).

## v2.0.0-beta — 2026-09-02

First beta of v2: **Fleet Mode** (all mowers on one map with fleet-wide Start mow / Pause / Resume / Dock / Cancel / Clear
Fault, each zone sent to the mower that owns it), **Locations** with their own time zones, per-mower Remote / Advanced
Data / Settings tabs, a zone-based fleet Calendar, a camera selector and a grid of every camera (per-camera link, Keep on,
phone layouts, landscape-only fullscreen), broadcast of cutting parameters, per-mower multi-pass. Auto-resume works on its
own with Attempts per fault and per-fault exclusions; every fault is logged by name. Fixes over v1.54.2: Resume (not
Start mow) for an unfinished mow on a charging mower, Dock hidden while docked, global cutting-parameter saves read back,
perimeter and no-go laps capped at the mower's limit of 3, saved safety settings applied before the mower link opens,
Save buttons refuse a second tap until the outcome is in, confirmations shown inside the fullscreen camera on phones.
See **[Fleet Mode](Fleet-Mode)** and **[Beta](Beta)**.

---

# Earlier (v1 line)

**Current release:** see the
**[latest release page](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** —
it always points at the newest version, with the full plain-English changelog and all
downloads.

**[All releases](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases)** ·
**[How to update](Updating)**

Same download link every time — when you see a new version, just re-download. Your login,
maps, settings, history, and heat maps are always kept.

---

## What's in each release

Every release ships the same **six** files. Pick the one for your platform:

| File | For |
|---|---|
| `LymowToolkitSetup-vX.Y.Z.msi` | **Windows — recommended** |
| `LymowToolkitSetup-vX.Y.Z.exe` | Windows alternative (unsigned; may trip Defender) |
| `lymow-mac-vX.Y.Z.tar.gz` | macOS (Intel + Apple Silicon) |
| `lymow-ubuntu-vX.Y.Z.tar.gz` | Linux / Ubuntu / Raspberry Pi |
| `lymow-docker-vX.Y.Z.tar.gz` | Docker (any OS, NAS, Pi) |
| `lymow-ha-addon-vX.Y.Z.tar.gz` | Home Assistant add-on content |

Home Assistant users don't download anything by hand — the
**[add-on](Install-Home-Assistant)** updates itself from the store.

---

## The story so far

Highlights by version. The **release page for each version** has the full detail.

### v1.54.2 — Your settings now save

A fix for everyone on v1.52.0 or newer. The settings the Toolkit shares across your devices — **language**,
**units**, **time zone**, **map style**, the **trail**, **cross-cut** and **heat-map colors**, and the
**night light** switch — were never reaching the server: the browser you changed them in kept its own
copy, so it looked fine there, but another browser or your phone showed the old value, and the server log
filled with `[state] update aborted, nothing written`. Settings now save, and a save that fails is reported
instead of being called a success. After updating, set anything that didn't stick once more.

### v1.54.1 — Download your mowing history, keep the camera on

Two things owners asked for. **Advanced Data → Mowing history** can now be exported — **Copy**, **CSV**
or **TXT**, for Today, this week, the last 30 days, all of it, or a custom date range — with your
lifetime totals, every mow (date, zones, area, %, time, battery) and a per-zone breakdown. And the
camera you open from the map has a new **Keep camera on** switch: turn it on and the live view stays up
when you click into another window or minimize, instead of stopping to save data (on 4G it keeps using
cellular data while hidden, so turn it off when you're done). It only affects that camera, never remote
control. Also fixed: on **iPhone/Safari** — especially with the Toolkit added to the Home Screen —
tapping **Log in** could do nothing, because Safari auto-filled a hidden field with an invalid value
that silently blocked the form; sign-in now goes through.

### v1.53.1 — Remote control recovers when the camera drops

Driving the mower by hand puts it into remote control, where it ignores Resume until it is told to
leave that mode. If the live camera dropped in that state and could not reconnect, the mower stayed
locked in remote control and the mow was stuck — pressing Resume (or the "Resume mowing" override) did
nothing. Now, when the camera is lost and cannot come back, the Toolkit steps the mower out of remote
control and leaves the mow **paused** (it never cancels it), so **Resume** works normally again. The
same applies if the mower was left in remote control for any other reason: **Resume**, **Dock** and
**Cancel** all take effect instead of being ignored.

### v1.53.0 — Control the mower from the camera

The camera used to be view-only, so if the mower stopped while you were watching you had to close the
camera to do anything about it. Now **Resume / Pause**, **Dock** and **Cancel Task** sit right on the
picture — on the Remote camera and on the pop-up camera you open from the Overview map, in fullscreen
too. When the mower has stopped on a fault (for example out-of-bounds), a banner tells you why and the
Dock button becomes **⚠ Clear Fault**, so you can clear it and carry on without leaving the video. And
when you open the camera to drive by hand, a fault that had stopped the mower is cleared automatically,
so it moves as soon as you steer. Also fixed: on angled or curved zones the mow-order number could be
drawn outside its zone and land on a neighboring one — it is now placed inside the part of the zone you
can see, at any zoom.

### v1.52.1 — Home Assistant time-sync fix

Some Home Assistant users saw the mower connect and then immediately show as offline, and signing
out and back in did not help. The cause was the machine's clock: the cloud connection is
time-stamped, and if the Home Assistant machine's time had drifted far enough from the real time,
the cloud rejected the connection even though the sign-in itself worked. The Toolkit now measures
how far the machine's clock is off and corrects for it when it connects, so a wrong clock should no
longer knock the mower offline. If your machine's time is off by more than a couple of minutes the
add-on log now says so — the connection works either way, but the real fix is to get the machine's
time sync (NTP) working. If you were hitting this, please let me know whether the update clears it.

### v1.52.0 — The Toolkit in your language

The whole Toolkit and user wiki are now available in 17 languages — English (US/UK), Dutch, German,
French, Spanish, Danish, Finnish, Swedish, Czech, Slovak, Hungarian, Estonian, Latvian, Lithuanian,
Italian and Portuguese — chosen on the sign-in screen or under Settings → Language, and saved on the
server so every browser, phone and Home Assistant panel shows the same one. New features and pages
are translated as they ship. Translations are AI-made and community-reviewed — Settings → Language →
Suggest a better wording sends a fix.

### v1.51.7 — Zone settings that hold, shared with the official app

Several zones with custom settings saved or mowed together kept only the last zone's settings —
the others fell back to the global stripe angle. All zones now go to the mower in one write, so
none can undo another. Saving global settings while some zones are customized now asks whether
to keep custom (customized values stay, the rest follows the new global) or override (custom
settings deleted on the mower, with a result box showing what the mower kept). A global cut
height, speed, blade speed or stripe angle saved in the Toolkit now reaches the mower's global
config so the official app shows it, and a global changed in the app is picked up by the
Toolkit from the next map. Resume should now be offered after a mid-mow battery swap.

### v1.51.6 — Multi-pass survives a recharge

On a zone too large for one charge, the mower docking mid-pass to recharge was read as "pass
finished" — the next pass was dispatched to a dead battery, canceled by the low-battery
protection, and the run quietly ended after a single pass. The Toolkit now reads the mower's
own job state, which tells a recharge dock apart from a real finish: the current pass is held,
the mower charges and finishes it, and the next pass goes out only when the pass genuinely
ends. The recharge decision also now uses your own return-to-dock level from Auto-recharge
(Toolkit or official app) instead of a fixed 20%, and the dashboard/event log show
"Pass 1 of 2 on hold — recharging" while it waits.

### v1.51.5 — Your light stays on

Tapping the mower's light in camera or remote view could flash it on and something immediately
turned it back off — the Toolkit's own background cleanup was switching off lights it didn't
realize a person had asked for (a tap from another Toolkit install, the official app, or a tap
it forgot after a restart). It now acts only on the one stale-flag fault it was built for. The
"Drive at night with lights" schedule should now actually keep the lights on during night
mowing, a manual tap wins until the schedule's next change (not just 15 minutes), brief status
flickers can no longer strobe the light, and every light on/off is recorded in the event log
with what sent it — so a surprising light is one log line, not a mystery.

### v1.51.4 — No more green camera on Windows, no shrunken picture

Viewing the Toolkit from a Windows browser over a plain `http://` network address, the WiFi
camera picture could arrive solid green with blocky noise — that path handed the video to a
Windows decoder that corrupts this stream. The Toolkit no longer shows that broken picture:
on the Auto camera link it should now switch to 4G with the reason on screen, and on WiFi-only
it explains how to get the WiFi picture (open the Toolkit on the machine it runs on, or use
the secure remote link). Separately, when the direct WiFi link failed and the camera fell back
to the Toolkit relay, the live picture could appear squeezed into a small box against the right
edge beside a black area — the fallback now cleans up after itself, on every platform.

### v1.51.3 — Fullscreen fixed on computers, Exit that sticks

On a desktop browser the remote camera's ⛶ fullscreen button was hidden underneath the
camera-link (Auto/WiFi/4G) buttons — since v1.47 there was no visible way into fullscreen
without rotating a phone; it is back on top and clickable. Pressing ✕ Exit no longer throws
you straight back into fullscreen — it stays out until you rotate again or tap ⛶ yourself.
Every fullscreen button is now the simple ⛶ symbol, centered on the picture, never covering
other controls.

### v1.51.2 — Remote driving away from home, true phone fullscreen

Remote control away from home works again: through your away link the joystick and the
fullscreen driving controls should now unlock the moment the live picture arrives (they stayed
disabled even with live video in v1.51.0/v1.51.1). On phones the camera now uses true
fullscreen — rotating to landscape hides the browser's own bars, and if the phone drops
fullscreen (keyboard, notification, a swipe) a centered ⛶ button on the picture should bring
you straight back (iPhone may ask for that one tap). If the relayed live picture dies
mid-session, the blades stop, the reason shows on screen, and on the Auto camera link the
camera reconnects by itself.

### v1.51.1 — Previews that match reality

Zone previews now show what the next mow will actually cut — never settings lingering on
the mower. If your mower still stores Chess Board (cross-cut) from an old setup, the Cutting
parameters pattern box now shows it honestly (it used to silently display Zigzag): deselect
all zones, pick Zigzag, Save once, and the leftover cross-cut is gone for good. Windows
installs over the same version no longer break the service (Add/Remove now shows a technical
number like 1.51.199 — normal; the real version is in the app).

### v1.51.0 — Two-Factor Authentication

The Toolkit sign-in can now require a 6-digit code from any authenticator app on top of the
password — optional, off by default, with QR enrollment, 8 one-time recovery codes, a
"Remember this device for 30 days" option, and one-click sign-out of every remembered device.
Enable it in Settings → Security, or right on the Create-a-password screen of a fresh install:
**[the full guide](Two-Factor-Authentication)**.

Also: the live camera now works away from home on iPhone and Android through your away link —
fetched through the Toolkit with the mower on WiFi (no cellular data; the iPhone picture runs a
few seconds behind live, which is how Apple's pipeline works) — every camera failure now says
why on screen and in the event log, and a Home Assistant startup freeze is fixed.

### v1.50.3 — Zone settings that stick, and a cross-cut that shows its colors

Saving a zone stored your settings correctly, but starting a mow could silently erase part of
them off the mower — a zone set to mow at a specific angle would fall back to the global pattern.
Mow-start writes now carry the zone's complete configuration, the event log shows exactly what
was sent, and a read-back confirms what the mower kept. (If a zone has been mowing wrong: open
its settings and press Save once after updating.)

Cross-cut mows should now paint the crossing pass in its own color the moment the angle changes —
small zones included — with the color split at the true boundary. Mowers that went silent after
startup (stuck at "connected (idle)") now stay live, and mows scheduled in the Toolkit fire again
— check your schedules, forgotten ones will now run. And if your Wi-Fi camera always falls back
to 4G, the Toolkit now tells you the usual cause on screen: your router must allow multicast
(multicast routing + IGMP Snooping both ON — see [Troubleshooting](Troubleshooting)).

### v1.50.2 — A much faster camera, in a smaller download

The live camera was reworked for latency: it is much more responsive on every platform, including
inside Home Assistant, and the download is about **137 MB smaller** because the old video converter
is gone. In Home Assistant, the old separate **camera entity** and **Camera switch** are retired —
the live camera lives in the Toolkit panel, and updating removes the old entity for you.

New: if an interrupted mow is still stored on the mower — the reason a mower can "start mowing on
its own" with no command and no schedule — the Toolkit shows a **banner** and lets you cancel the
stored job with one tap, confirmed by the mower. The event log now **names who sent every command**
(you, a schedule, Home Assistant) and flags any mow the mower started by itself. The Remote tab's
cut height now follows the mower's state (mow / channel / docked height), with an optional
**Remember my Remote settings** switch.

Fixed: cross-cut mows should no longer paint the first pass in the cross-cut color; changing one
zone setting should no longer mark every setting as a custom override; mowers stuck at "connected
(idle)" should now go live on their own; and Home Assistant setup should no longer fail on large
installs.

### v1.50.1 — Map icons come back in Home Assistant

Fixed: when the Toolkit runs as a **Home Assistant** panel, the mower, dock, and RTK station icons
were blank on the map — they now show. The same fix also restores the **Download maps** button inside
Home Assistant. Only the Home Assistant panel was affected; every other install already showed them.

### v1.50.0 — Runs inside Home Assistant

The Toolkit now installs as a **Home Assistant sidebar panel** (open it from Home Assistant itself,
with Home Assistant's own login, works through Nabu Casa remote), and every mower on your account is
published for automations. New: an optional **keep-your-stripes** setting so canceling a mow no
longer turns the zones it already cut red, and a **Resume mowing** button that sends a mower back out
even after it has started for the dock. Fixed: with more than one mower, switching to another could
leave it stuck on "Connected — idle" (it now goes live with its own map); the sign-in screen's phone
QR (centered, a real away-from-home link instead of just your local address, and Save-to-Home only
for the permanent link); logging out could leave you signed in; and an in-app update on Windows could
fail. **Home Assistant note:** after updating you may need to run **Clear Data → Set up Home
Assistant** a couple of times until it settles, the automations integration needs a **Long-Lived
Access Token**, and on a low-powered HA box Google sign-in can be slow — use email + password there.

### v1.49.1 — The map stops showing you an old one

Three fixes on top of v1.49.0. When your mower's own map had not arrived, the Toolkit could fall
back to a **backup you saved months ago** and draw it as though it were current, with no date on it.
Backups are for restoring, not displaying, so they are no longer drawn at all — and when there is no
map to show, the Toolkit says **why**: asleep, reconnecting, another app holding your account's
connection, or an expired sign-in.

A mower parked at its map's origin point could also show no mower icon at all; its position is now
read from every source available. And **Stay signed in** could forget your password by itself, about
one time in thirty — fixed, and worth re-ticking the box if it happened to you.

### v1.49.0 — Stay signed in, and a battery log that knows a mow from a nap

Your Lymow sign-in expires about once a month, and until now the Toolkit had no way to say so — it
looked connected while nothing worked, and the only cure anyone found was Log out and back in. It
now says **"Your token has expired, please re-login."** and shows the sign-in screen itself, with
your email and region filled in. **Stay signed in** is new: tick it and the Toolkit signs itself
back in from then on, with a plain statement of what protects your password on that machine.

The fullscreen camera stops covering the picture: Exit can no longer sit on the Eco button, the
controls tuck into the black bars, and they fade while you drive. The battery log now separates
**mowing** from **recharging** from **sitting on the dock** — each mow shows what it cost per hour
and how much lawn that cut, and each recharge is one line instead of dozens.

### v1.48.2 — The map paints only what your mower actually cut
**Finishing a zone used to paint the whole zone green.** That covered ground the mower never
reached — around obstacles, strips it skipped, corners it could not get into. The map now shows only
what the mower reported cutting, so a finished zone can show real gaps, on ordinary and cross-cut
mows alike. Expect a finished zone to look less uniformly green than it did; where it looks patchy,
the lawn is patchy.

**A mower could show as "(offline)" while it was running.** The word beside the name was read once
at startup and never re-checked, so a mower asleep at that moment stayed labeled offline for as long
as the Toolkit ran — with its live data on screen. It is re-checked as you use it now, and comes
from the mower's own data while you are connected.

**"Update check failed — certificate verify failed" is fixed.** On some machines the Toolkit ran
perfectly but could not check for or install updates, with an error that looked like an antivirus or
network problem and usually was not. Every connection now uses the same verified certificate list,
added to what your computer already trusts. Genuinely behind an inspecting proxy? See
**[Troubleshooting](Troubleshooting)** for `LYMOW_CA_BUNDLE`.

**RTK logs record about every 2 seconds instead of every 30**, so the log shows how often your mower
is really reporting rather than how often the Toolkit was asking. Uses more data while recording.

### v1.48.1 — Set the route home, and two settings that never applied
**Return to dock path** is now in Settings -> Mowing options: **Direct Route** straight back across
the lawn, or **Follow Perimeter** round the zone edge. The same setting the official app has; the
Toolkit always respected it, there was just no way to change it here.

**Two settings you already had were never actually applying.** **Mow in rain -> Off** and the
**Charging Handbrake** are both sent to the mower as a value of zero, and zeros were being dropped on
the way — so the mower kept whatever it had and the choice did nothing. Fixed, and read back off the
mower to confirm. **"Charging lock" is now "Charging Handbrake"**, simply On or Off: it locks the
wheels while charging so the mower cannot roll off the dock. The **Mowing options dropdowns** show
your mower's real setting instead of "Select...".

**Fullscreen map buttons** no longer overlap: the X Exit button was covering the camera button, and
reset view was missing from fullscreen entirely.

### v1.47.1 — One settings panel, and no false cross-cut color
**A mow without a cross-cut no longer turns orange.** The cross-cut color added in v1.47.0 could
appear on an ordinary mow — the map painted green as the mower cut, then recolored part of it
orange behind the machine, because a normal pass boundary was being read as the start of a crossing
sweep. Existing wrong orange clears itself when you update.

**Cutting parameters is now Mowing settings: one panel, one Save button.** The old **Apply to
mower** button promised to change a mow already in progress; the mower does not work that way, so
the button and every message that implied it are gone. **Blade speed is four buttons** — Eco,
Standard, Power, Turbo — with your setting highlighted, and **path spacing** moved up beside cut
height and mowing speed while channel travel moved to the bottom.

### v1.47.0 — See what the crossing sweep covered
**The crossing sweep of a cross-cut paints in its own color** (orange by default) on top of the
first, so a strip it has not reached yet still shows as mowed underneath and stands out. Pick the
color and how see-through it is next to the Cross-cut checkbox in either panel. **Both colors stay
on the map after the mow**, and starting a new mow clears the paint only for the zones that mow will
actually cut. **The map remembers where you panned and zoomed to**, with a new 🔄️ button to put the
whole yard back, and there is a **wiki link in the header**.

### v1.46.3 — Away access comes up on Linux and macOS
The away-from-home link and its QR code could fail to appear on **Linux and macOS**, leaving the
phone screen showing only your home-WiFi address with nothing said about why. The link needs a small
helper program that those two platforms download at install time (Windows, Docker and Home Assistant
include it), and if that download did not finish, away access could never start. **The toolkit now
installs that helper itself**, checks it works before using it, and the phone screen says when it is
downloading or why away access cannot start. Nothing to install by hand.

### v1.46.2 — The mower stays where you put it
**The Toolkit no longer sends the mower back out after charging unless "Enable auto-recharge &
resume" is switched on**, and when it is, it goes out at **your** resume level rather than a fixed
80%. Both now come from the mower. **Docking is an instruction too:** send the mower home yourself
and it stays home until you resume it.

Also: **Charging lock** and **Mow in rain** show what the mower is actually set to instead of
"Select…", and a change is checked against the mower before it is reported as saved. **Your last
saved map appears straight away** instead of a blank map area while the current map streams in, and
the map **recovers on its own** if that stream is interrupted — most often after an update. **Weak
RTK signal (#15)** recovery waits for the signal to come back rather than clearing into a bad fix and
giving up. **Selected zones and their mow order come back** when you reopen the app mid-mow. On
Windows the size in **Add or remove programs** is correct, and updates no longer leave the installer
behind — about **143 MB** back per machine.

### v1.46.1 — The light stays on all the way to the dock
The mower's light was switched off the moment it turned for home, so at night its camera could not
see the dock's QR code. It now stays on for the whole drive back.

### v1.46.0 — Every fault has its own restart setting
**Every error and warning the mower can report now has its own switch and its own number of restart
attempts**, grouped by the part of the machine it comes from. Before this, one switch and one cap
covered every fault at once — and anything the toolkit had no rule for was cleared and restarted every
15 seconds with no limit. The clearest case was **Charging Not Detected (#51)**: a mower on the dock
would clear the error, drive off, come back and repeat every few minutes through the night. Those
faults now stop and alert you. **Lifted, tilted, unsafe drop and out of bounds are left completely
alone** — no clearing, no restarting. Also new: a **battery and charging log** showing every connect to
the charger with any fault reported at the time, **Float and No-fix colors** on the precision map
(no-fix spots were never recorded before), and **road names over the satellite photo** when Satellite
and Street map are both on. Settings could previously overwrite each other when saved seconds apart —
which is why map toggles and the satellite alignment came back reset after an update — and help is now
readable and tappable on a phone.

### v1.45.2 — Multi-pass really uses each pass's settings
**Each pass now mows with the settings you gave it.** Set 35 cm, then 30, then 25 and every pass cut at
35 — the same for a different height or angle per pass. The mower only accepts a change to its saved
settings while it is idle, and between passes it sits paused, so the change was refused every time and
the pass carried on with the previous one's settings. Each pass is now set up and confirmed on the mower
before it starts cutting, and **a pass that cannot be set up stops the run and tells you which setting
failed** instead of quietly cutting wrong.

**No more driving home and back between passes.** When a pass finished, the mower returned to the dock,
charged for a moment and drove all the way back out — cutting nothing the whole time, which really adds
up on a distant zone. It now picks up the next pass from where it stands. A genuine low-battery return
to charge is never interrupted.

**Power and Turbo can be chosen for a scheduled mow.** The blade speed list under Scheduled mows was left
on an older numbering, so picking Power scheduled Eco and picking Turbo scheduled Standard. ⚠️ **Please
check the blade speed on any schedule you already have** — the old choice cannot be told apart from a
correct one, so those schedules read as Eco or Standard until you set them again.

**Mowing across maps behaves.** It no longer begins by sending an already-docked mower to the dock, and
it waits for the new map to really load before mowing — it could previously sit on "restoring" and then
mow nothing, because it started against the old map where the zones did not exist. It still returns to
the dock before switching maps, because that is how it reaches the other one. **Changing the map now
clears the zones you had picked**, and both maps stay on screen: the active one solid, the one you left
dotted.

**The mowed paint is drawn at the mower's real 16-inch cut width**, instead of a band about four times
too wide — so missed strips and overlap show up honestly.
See **[Overview Tab](Overview-Tab)**, **[Calendar and Scheduling](Calendar-and-Scheduling)** and
**[Maps, Zones and Backups](Maps-Zones-and-Backups)**.

### v1.45.1 — The map paints what the mower actually cut
**The mowed area finally shows on the map.** A mow at 60% done could leave the map looking almost
untouched, with only the narrow strips filled in. The Toolkit was drawing the mower's report as a thin
trail of points instead of the areas it describes, so nearly all of the cut was invisible. It now paints
the mowed ground the way the Lymow app does — including the **unmowed patches left inside a zone** — and
keeps up while the mow is still running. **Finished zones fill in** as soon as the mower says it has
finished them, instead of waiting for the whole mow to end.

**Remote control no longer hides the status.** The mower can only report one status at a time, so
"Remote control" replaced everything else — you could not see that it was charging, or that a mow was
waiting on hold. It now shows what the mower is really doing while you drive it. A **charging bolt** also
sits next to the battery wherever the battery appears, and stays correct in remote control, on the way to
the dock, and part-way through a mow.

**Resume shows up for a mow you started in the Lymow app.** A mow paused in the app, or one already
running when you opened the Toolkit, offered **"Start mow"** — which began a brand-new mow and threw away
the rest of the cut. The Toolkit now recognizes an unfinished mow it did not watch begin.

**The map lines up with the satellite image.** Zones, paint and the heat maps drifted further from their
true position the further they were from the base station — roughly half a metre per 200 metres. Expect
your zones to shift very slightly and sit better on what is underneath.
See **[Overview Tab](Overview-Tab)**, **[Remote Tab](Remote-Tab)** and **[Maps, Zones and Backups](Maps-Zones-and-Backups)**.

### v1.45.0 — The mower really restarts after an error, and your own time zone
**After an error, the mower actually goes again.** The Toolkit used to send the resume and assume it
had worked — after a raised cutting deck only one mower in four really restarted. It now confirms the
mower is moving and keeps trying until it is, and records whether it worked. **"Wait before restart
(seconds)"** is honored by every fault now, including a bumper jam (E44), which used to clear
instantly whatever you had set. **"Mower returns to dock on an error"** is really sent to the mower,
and no longer disagrees with Safety auto-pause or flips itself back.

**Coverage painting keeps up with no browser open.** With the page closed the mowed path stopped being
collected, so the map filled in wrong after an unattended mow.

**Time zone has its own section in Settings.** It was buried in Night lights, though it sets every time
the Toolkit shows and every time it acts on — the mow calendar, the logs, your schedules and automatic
updates all follow it. **Daylight saving can be switched off**, holding one offset from UTC all year.
Timestamps used to follow whichever browser you were looking at, so a late-evening mow could sit on the
wrong day.

**The Docker image is searchable.** Search "lymow" in Unraid's Apps tab, on a UGREEN NAS or in Docker
Desktop and pull `appguy77/lymow-toolkit` instead of typing a full registry path.
See **[Safety Guards and Auto-Recovery](Safety-Guards-and-Auto-Recovery)**, **[Settings Tab](Settings-Tab)**
and **[Install with Docker](Install-Docker)**.

### v1.44.2 — Lifetime mow time
**Lifetime mow time read 60x too low** — a mower with 120 hours on it showed "2.0 h". The total that
comes from your Lymow account was being read as seconds when it is minutes. Per-mow times were always
correct. Home Assistant's total mow time is fixed with it.

### v1.44.1 — The mower's light, an unfinished mow, and quieter alerts
The **light no longer comes on every time the mower goes out to mow**, and no longer stays on while
it drives home — a mow-pattern setting was being written to the wrong field on the mower, one that
switches the light on. Mowers already stuck that way clear themselves. The **night-light schedule**
no longer runs all day when its From and To times match, and the **camera stops** when you leave the
page or move the window behind another one, instead of quietly using 4G data.

A mow that **broke off part-way to charge** now shows **Resume** instead of Start mow (which began a
brand-new mow and threw the rest of the cut away), with **Cancel Task** beside it, and the mower
**goes back out by itself once charged**. Pressing Start mow with **unsaved cutting settings** now
asks which ones you meant.

**New in the Remote tab:** blade speed — including **Off** — drive speed and cut height are now on
the **Remote tab's fullscreen camera**, so driving by hand no longer means leaving the picture.
(The Overview camera popup is view-only, as before.) The speed shown is
what the blades are actually doing. Also new: the mower's own **return to dock on an error** setting
is in the Toolkit, so both apps agree.

Also new: the **event log is kept on disk**, so you can see what the Toolkit did overnight after a
restart. And the **Overview only interrupts you for errors** and the attempts to recover from them —
routine events go to the log without a pop-up. **Max drive speed** showed the wrong number when you
moved the slider, and the **link heat map** now recolors as soon as you change its thresholds.
See **[Safety Guards and Auto-Recovery](Safety-Guards-and-Auto-Recovery)** and **[Remote Tab](Remote-Tab)**.

### v1.44 — Update notifications, and the camera fixed on Mac and Linux
The Toolkit now tells you when a new version is out: a blinking **⚠️** appears next to the **📖**,
with what changed. On Windows, macOS and Linux one click installs it — it never installs while the
mower is working. Choose how often it checks, or have it install by itself at a time you pick, and
**roll back** if a version causes trouble. Docker and Home Assistant show the notice and are
updated their own way — Watchtower or **Auto update** on the add-on page does it for you.
Fixed: the **Wi-Fi camera never worked on macOS or Linux** (a missing component meant it silently
used 4G); **macOS never ran in the background** and did not survive a reboot; Windows updates could
report success without installing, and the tray icon vanished afterwards; a custom port on Linux
opened the firewall and printed a link the Toolkit did not use; lifetime mow time showed minutes
labeled as hours. Settings is now split into sections instead of one long scroll.
See **[Updating](Updating)**.

### v1.43 — Your mower in Home Assistant, away-access switch, login hardening
The mower now appears in Home Assistant as a device with around **70 entities**, including
**Current zone** and **Current channel**, so the garage can open the moment it enters the dock
channel. **Setup Home Assistant** does the wiring for you in one button — it even
installs the MQTT broker: the broker and its login, the MQTT integration, the live camera, a Lawn
area and a dashboard, with the Toolkit's own **remote control** on it, camera and joystick included.
A **Clear Data** button removes all of it again so you can start over. Also new: a switch to **turn away-from-home access
off** entirely, a **login lockout** after five wrong passwords, and stronger password storage.
See **[Your Mower in Home Assistant](Home-Assistant-Entities)**.

### v1.42 — The mower as a Home Assistant device
The first version to publish the mower to Home Assistant over MQTT — discovered automatically,
no YAML.

### v1.41 — Copy settings between mowers, glossary, RTK log columns
**Copy settings to other mowers** — set one machine up and copy it to one mower or all of them,
choosing what moves. A **📖 glossary** beside the version defining every term by tab, every
abbreviation and all 113 error and warning codes. **More RTK log data** — satellites and
signal-to-noise per band, interference and receiver gain per channel, with exports matching the tab;
every row now opens with the **mower's name and its status** at that moment, in the downloads too.
**Path spacing per pass** in catch-up mowing. Fixed: "Skip near the dock" doing nothing and resetting
itself, leaving remote control cancelling the mow, and the RTK log recording switch resetting.

### v1.40 — Catch-up mowing upgrades, deck rescue, settings fixes
Every pass of a catch-up mow now has its own cut height, **mowing speed and blade speed**, and you can
**cross-cut any pass** — set directly in the Multi-pass panel, with "Last pass only" the usual pick.
New **raise the deck to get unstuck**: on a blade jam, stuck mower or wheel slip it lifts the deck,
resumes and returns to your height, with a cap on attempts. **Save all settings** no longer touches
the mower (it applies at your next mow; "Apply to mower" is the only button that sends now), which
also fixed saving global map settings putting the mower into remote control. Plus a **Forgot
password?** reset that signs out of Lymow for safety, and the toolkit now **opens on the mower you
used last**.

### v1.39 — Per-zone link pausing, wider limits, center on mower
The link (LoRa) pause guard became settable **per zone and per channel** — pause as normal, only on
a full drop, or never pause here — with a "skip near the dock" distance of its own, so a dock in a
garage stops stranding the mower. The precision limit and both dock distances now reach **100 m**
(they stopped at 20 m and 15 m), and the limit set for the spot the mower is actually in now wins
over a stricter one elsewhere. Those limits are typed or stepped rather than dragged on a slider. A
new **🎯 center on the mower** map button, **Cancel** on every settings window, and "accuracy"
renamed to the correct term, **precision**, throughout.

### v1.38 — Live 4G camera
The camera works over cellular as well as Wi-Fi, switching automatically and always telling
you which one you're on. Later v1.38.x releases fixed the camera light toggle, added honest
reporting when another app takes your account's connection, corrected blade speed to the
mower's real Eco/Standard/Power/Turbo levels, made the mowed-area paint a proper overlay with
its own toggle and a permanent clear, kept overlays aligned while zooming, and fixed the Mac
and Ubuntu installers.

### v1.37 — Google sign-in and a permanent phone link
"Sign in with Google" works on every platform, including when you open the dashboard from a
phone. The away-from-home address became **permanent** instead of changing on every restart —
which is what used to make saved QR codes stop working. Also added per-zone RTK precision
limits, per-zone blade speed, and the RTK logs recorder.

### v1.36 — Home Assistant add-on
The toolkit became installable as a Home Assistant add-on, from the same repository you're
reading this in.

### v1.35 — Coverage paint, per-zone settings, self-recovery
The mowed-area paint became true-to-life (mower-width swath following the real path, live zone
fills, correct behavior around channels and no-go areas), per-zone cutting settings arrived,
map-setting writes started being confirmed on the mower — including "off"/zero values that had
been silently dropped — and fault self-recovery was substantially reworked.

### v1.34 — The big one
Scheduler, mow-history calendar, freshness overlay, both heat maps, and the safety guards.

### v1.19 – v1.33
The foundations: live map and telemetry, remote control and camera, diagnostics, map backups,
multi-map mowing, multi-pass catch-up mowing, and steady protocol accuracy work.

---

## Version numbers, briefly

`MAJOR.MINOR.PATCH` — the middle number moves for **new features**, the last for **fixes and
improvements**. Releases labeled with an `-incN` suffix are internal test builds and are never
published here; every version you can download is an official release.

---

## Reporting a problem with a release

Include your **version** (shown in the dashboard header) and a **📋 Copy** of the **Event log**
from **[Advanced Data](Advanced-Data-Tab)**. Details:
**[Reporting Bugs and Security Issues](Reporting-Bugs-and-Security)**.
