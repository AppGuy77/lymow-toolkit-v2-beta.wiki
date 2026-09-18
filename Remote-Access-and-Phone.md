🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Remote Access and Your Phone

Two different things, often confused:

1. **On your own Wi-Fi** — reach the toolkit at `http://<computer-IP>:8787`. Works out of the
   box, nothing leaves your network.
2. **Away from home** — a free secure link that works from anywhere, with **no account to
   create, no router setup, and no port forwarding**.

## On your home Wi-Fi

Find the address of the computer running the toolkit:

| OS | How |
|---|---|
| Windows | `ipconfig` in PowerShell → **IPv4 Address** |
| macOS |  → System Settings → Wi-Fi → Details |
| Linux | `hostname -I` or `ip addr` |
| Home Assistant | your Home Assistant machine's IP |

Then on your phone (same Wi-Fi): `http://<that-IP>:8787`.

If it won't connect, it's almost always the **firewall** on the host — see
**[Troubleshooting](Troubleshooting)**.

## Away from home — the permanent link

In **[Settings](Settings-Tab)** → phone and remote access, the toolkit gives you a link that
works from anywhere over the internet.

- **Permanent.** The address **stays the same** after the mower or the toolkit restarts. (In
  older versions the address changed on every reboot, which is what made saved QR codes stop
  working. That's fixed.)
- **Verified before it's shown.** The toolkit checks the link actually connects before
  displaying the QR code — so you never scan a dead link.
- **No account, no router changes.** Your computer dials *out*; nothing is port-forwarded.
- **Still behind your dashboard password.** The link doesn't remove authentication.

## Turning away-from-home access off

Some people would rather the toolkit was reachable **only** from their own network — for example if
you already use a VPN to get home. There's a switch for that, right next to the **QR** button in the
bar at the top of the dashboard, labelled **Away access**. It's **on** by default.

**What "off" actually does.** It doesn't just hide the link — it **shuts the away-from-home tunnel
down**. The `mower-xxxx.lymowtk.cc` address stops working for everyone, including you, and nothing of
yours is reachable from the internet. The phone QR then gives your home address
(`http://your-ip:8787`) and nothing else.

**A VPN still works.** With the switch off you can still reach the toolkit over a VPN, because a VPN
puts your phone on your home network — the home address just works, with no extra setup.

**You can't switch it off while you're away.** If you're viewing the dashboard *through* the away
link, the switch is greyed out, so you can't accidentally cut off your own connection. Do it from
home, or over your VPN.

**Turning it back on works from anywhere** — the away link comes back by itself within a few seconds.

**What the mark beside the switch means.** ✅ the away link is up. ⌛ **Starting** — it is connecting. A red
❌ comes with a short reason: **Key rejected by the relay — re-registering** heals itself within about 30
seconds. **Address in use by another Toolkit on this account** means a second toolkit signed in to the same
Lymow account — for example a Home Assistant add-on and a PC — answered at your address; only one can hold
it at a time, and this one checks again every 30 seconds and takes over when the other goes away. **Taking
the address back from an old copy of this Toolkit** means a tunnel left behind by the previous version on
this computer still held the address and the new version is reclaiming it, which takes a few seconds. **The
relay refused this address — re-registering** means nobody is behind the address and the relay does not yet
know this Toolkit's key for it; it re-registers by itself. **Relay unreachable** means this computer cannot
reach the relay server right now. **Service not running** means
away access is off, or its helper is not running on this computer.

**It's remembered.** The setting survives restarts, reboots and updates. If you turn it off, it stays
off until you turn it back on.

## Add it to your phone's home screen

1. Open the toolkit on your phone — scan the **QR code** in Settings, or type the address.
2. Use your browser's **Add to Home Screen**:
   - **iPhone/iPad (Safari):** Share button → *Add to Home Screen*
   - **Android (Chrome):** ⋮ menu → *Add to Home screen* / *Install app*
3. It now behaves like an app icon — full screen, no browser chrome.

Scan the QR once and save it. It'll keep working.

## 🔒 Security — please read this part

The away-from-home link makes your dashboard reachable **from the internet**. It's still
protected by your dashboard password, but that password is now the only thing between the
internet and a machine with blades.

- **Use a strong, unique dashboard password.** Not one you use anywhere else.
- **LAN-only or a VPN is safer.** If you never actually need access away from home, don't turn
  the remote link on. If you're comfortable with a VPN into your home network, that's the
  safest option of all.
- **Turn it off when you don't need it.** Use the **Away access** switch next to the QR
  button (see [above](#turning-away-from-home-access-off)) — off shuts the tunnel down
  completely, and a VPN still gets you in.
- **Wrong passwords are rate-limited.** Five failed logins locks that device out for 15
  minutes. It's per device, so somebody guessing at your away link can't lock *you* out.
- **Anyone with the link and your password can drive your mower.** Treat it accordingly.

There is no shared account and no third-party service holding your Lymow credentials — the
link just tunnels to *your* toolkit — but the exposure is real, so make the password count.

### Turning it off

Turn the remote link off in **[Settings](Settings-Tab)**. On Linux and macOS you can also skip
installing the helper entirely at install time:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

LAN access is unaffected either way.

## Do I need this for scheduling?

**No.** Schedules fire from the computer running the toolkit whether or not you can see the
dashboard. Remote access is purely for *you* to look at it and press buttons from elsewhere.

## Troubleshooting

**The QR code or link doesn't appear.**
It comes up once you're signed in to your Lymow account, and only after the toolkit has
verified the link connects. Give it a moment after startup.

If the phone screen keeps showing only your **home-WiFi address** (`http://192.168.x.x:8787`),
read what it says underneath — from **v1.46.3** it tells you whether the away-access helper is
still downloading or why away access cannot start.

That helper is included on Windows, Docker and Home Assistant, and downloaded on **Linux and
macOS**. If that download did not finish when you installed, away access could never start —
on versions before v1.46.3 with no message at all. **Update to v1.46.3 or newer**: the toolkit
installs the helper itself at startup and each time you switch away access back on. Nothing to
install by hand.

To check directly, on the toolkit machine:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` means the helper is fine and the problem is elsewhere; `missing`, `broken` or `failed` is
the helper itself. The installer also writes what it did to `vendor/cloudflared/install.log`
inside your toolkit folder.

**It worked, now it doesn't.**
Check the toolkit is still running and the machine has internet. If your internet connection
dropped, the link re-establishes on its own once it's back.

**I'd rather not use it at all.**
See "Turning it off" above — LAN access still works fine.

More in **[Troubleshooting](Troubleshooting)**.
