🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Your Mower in Home Assistant

Two different things share the name "Home Assistant" here, and it's worth knowing which one
you want:

| | What it is |
|---|---|
| **[The app (add-on)](Install-Home-Assistant)** | The whole Toolkit dashboard, running on your Home Assistant machine. |
| **This page** | Publishes your mower **into** Home Assistant as a device with entities you can automate on. |

They work together, and you can run either on its own. This page is about the second one.

---

## What you get

A device with around **70 entities**: battery, status and errors, RTK fix, precision, satellites
and correction age, WiFi or 4G with signal strength, cut height, blade and travel speed, session
area, time and progress, lifetime totals, map inventory, firmware and serial numbers.

**RTK fix** is the Toolkit's verdict, not the raw flag: the mower's positioning flag, raised by the RTK
receiver's own fresh reading when it says Fixed or Float — the same value the precision guard judges on
(v2.2.2). The raw flag is still there as **Position quality**.

The two most useful are **Current zone** and **Current channel**. The mower reports neither — the
Toolkit works them out from its position against your map. Where zones overlap, Current zone is the
zone being mowed — the zone the running mow selected and has not finished — not whichever polygon
happens to contain the mower. **In dock channel** turning on is a clean garage-door trigger, far better
than guessing from status alone.

Turning **control** on (off by default) adds: Dock, Dock & cancel task, Cancel task, Clear error,
Self-check, a WiFi/4G switch, a Lights switch, a Cut height control and drive
buttons. **Factory reset is never exposed.**

> From v1.50.2 there is no separate camera entity or Camera switch — the live camera lives in the
> dashboard's remote-control card (the Toolkit's own Remote tab, embedded below). If you had the old
> camera entity, updating removes it for you.

---

## You need an MQTT broker

Home Assistant talks to devices like this over MQTT, so you need a broker. The usual choice is the
**Mosquitto broker** app, installed from the Home Assistant store the same way as any other app.
Note the username and password you give it.

---

## Setting it up

**Settings → Home Assistant** in the Toolkit.

1. Turn on **Publish to Home Assistant**.
2. Fill in your broker's address, port, username and password.
3. Optionally tick **Allow Home Assistant to control the mower**. Leave it off if you only want
   readings — with it off, the buttons and switches are not published at all.
4. Press **Save**.

That alone gets you the device and its entities: Home Assistant discovers them by itself, and
there is no YAML to write.

### Let the Toolkit do the rest

At the top of the same panel is **Setup Home Assistant**. Paste an access token, press the button,
and it will:

- **install and start the Mosquitto broker** and create its login — you do not need step "You need
  an MQTT broker" above at all
- add the **MQTT integration** to Home Assistant
- file the mower under a **Lawn** area
- build the mower a **dashboard**

It **checks what you already have first** and lists it, then does only what is missing — so pressing
it again on a working install takes seconds. Each step shows the **time remaining**, and the work
runs on the Toolkit itself: you can leave the page, switch tabs or reload and it carries on. On a
Raspberry Pi the first run takes a few minutes, nearly all of it installing the broker.

**Getting a token:** in Home Assistant, click your user name at the bottom of the sidebar, open
the **Security** tab, scroll to **Long-lived access tokens**, and click **Create Token**. Copy it
and paste it into the Toolkit. It is stored on your machine only.

**The address** may be left blank — it uses `homeassistant.local` on port `8123`. Type an IP address instead if
that name doesn't resolve on your network. You do not need to work out whether it uses HTTPS —
the Toolkit tries both and keeps whichever answers.

Press the button again whenever you like. It **updates** what is already there rather than making
copies, so it is safe to re-run after an upgrade — and if you have several mowers, each one gets
its own dashboard, named after the mower.

---

## The dashboard it builds

Sensors, controls, and — at the top — the Toolkit's **Remote tab itself**: the live camera with
the joystick on top of it, the telemetry that matters while you drive, the lights, and the same
cut height and blade controls you get in the Toolkit. Dock and Cancel work while you are driving,
and **Stop** steps out of remote control rather than leaving the mower in it.

> ### ⚠️ Blades and the camera
> As in the Toolkit, remote driving is only unlocked while the live camera picture is arriving,
> and the blades stop by themselves if it stops. See
> **[Safety and Disclaimer](Safety-and-Disclaimer)**.

### If you reach Home Assistant over HTTPS

A browser will not show an `http` page inside an `https` one — there's no way around that, and no
setting that changes it. So when your Home Assistant is published over `https` (a DDNS name, a
reverse proxy, Nabu Casa), the remote-control card uses your **away-from-home link**, which is
`https`. The Toolkit works this out for itself by asking Home Assistant how it is reached.

If **Away access** is switched off there is no `https` address to use, so the card is left out
and the setup report tells you why. Everything else — sensors, buttons, cut height —
carries on working. Turn Away access back on and the card returns by itself.

---

## Phone notifications

With **Publish to Home Assistant** on, the Toolkit pushes every move the mower makes to the Home Assistant app on your
phone: started mowing, reached a zone the mow selected and started mowing it (zones driven through on the way are not announced), zone finished, progress milestones, mow finished with the
totals, heading back to the dock, back on the dock, fully charged, paused, errors with the fault name, stuck, lifted,
offline — plus what the Toolkit itself did (a scheduled start, auto-resume, an RTK or link-guard pause, a low-battery
dock, a safety stop). Every message names the mower, so a fleet reads "Johnny 5: back on the dock, charging (62%)".

They go through Home Assistant itself, to every phone that has the Home Assistant Companion app (on the add-on, no
access token is needed). **Settings → Home Assistant → Phone notifications** lets you pick the phones, switch the four
event groups on or off, set the progress milestones and the fully-charged level, and **Send a test notification** to see
exactly what Home Assistant answered.

**Every notification has its own switch** (v2.2.0). **Choose notifications…** opens the full list of the 66 messages the
Toolkit can push — one row per message, not just the four groups — each with an on/off switch, the exact text the phone
will show, and a **Test** button that sends that one message to your phones now. All on / All off per group, Defaults, and
a search box; the count beside the button shows how many are on. It is one list for the whole account, saved on the
Toolkit, so every browser sees the same. A message is pushed only when Push notifications is on, its group is on and its
own switch is on; the event entity still fires for every event. The messages, their action buttons and the example texts
arrive in the language set in Settings. **Pause, Resume, Dock, Cancel task and Clear error** buttons ride on the
notification and use the same command path as the dashboard's buttons, so they need **Allow Home Assistant to control
the mower**. Each event also fires a Home Assistant **event entity** per mower, for your own automations and speaker
announcements.

The mower's own messages are pushed too — rain detected, charging abnormal, geo-fence lock, new firmware, its own
scheduled start, docked due to an error — each with its own row in the list, in the group it belongs to.

Notifications do not depend on the event log: they are sent even with Log events switched off.

---

## Starting over — Clear Data

Beside Setup is **Clear Data**. It removes everything the Toolkit put into Home Assistant — the MQTT
integration, this mower's dashboard (and its old camera entity, if you still have one), the Lawn area, the login it created and the
Mosquitto add-on — then clears the broker settings, address and token saved on your machine. It asks
first and lists exactly what it will remove.

Your mower, its maps and its history are never touched, and nothing else in Home Assistant is
touched. Connect the mower before using it if you want the dashboard removed too — those
are named after a specific mower, so it can only find them when one is connected.

## Trouble?

**"Home Assistant already has an MQTT integration…"** — Home Assistant allows only one MQTT
integration, and none of your mower's entities arrived through the one it has, so it points at a
different broker. Remove it under **Settings → Devices & Services → MQTT** and press Set up again.
If you only just turned the feed on, wait a few seconds and retry first.

**Nothing appears in Home Assistant** — check **Publish to Home Assistant** is on and the panel
says connected. Broker address, username and password are the usual culprits.

**The buttons and switches are missing** — **Allow Home Assistant to control the mower** is off.
With it off they are not published at all, so there is nothing in Home Assistant to find.

**"Home Assistant rejected the token"** — tokens can be revoked and do not survive some restores.
Create a new one and paste it again.

**"Not connected. Check the address, port, username and password."** — usually the broker login has
been deleted in Home Assistant. Press **Setup Home Assistant** again: it notices the login no longer
works, creates a new one and reconnects. A broker of your own is never touched.

More in **[Troubleshooting](Troubleshooting)**.
