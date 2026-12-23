# PS5 REBORN — Installation & Setup

## What you need

**PlayStation 5**
- A jailbroken PS5 on firmware **13.60** (the relay hook is built for 13.60).
- An **FTP server** running on the console (port `2121`).
- The **ELF loader** (elfldr) running on the console (port `9021`).
- *(Optional)* Payload Manager, so the relay hook can auto-start with the console.

**A PC**
- Windows 10 or 11, or 64-bit Linux.
- On the **same home network** as your PS5 (same router/subnet).

## Setup

1. Download the app from the [Releases](../../releases) page:
   **`PS5-REBORN-v1.1.0.exe`** for Windows or **`PS5-REBORN-v1.1.0.AppImage`** for
   Linux.
2. Run it. On Linux, make it executable first:
   `chmod +x PS5-REBORN-v1.1.0.AppImage`. If it does not start, install FUSE 2
   (`libfuse2`), or run it with `--appimage-extract-and-run`. On first launch, a welcome window explains that the app will send a
   small helper — the **relay hook** — to your PS5, and that **your PlayStation
   sign-in never leaves the app**.
3. Enter your **PS5's address** on your home network (for example `192.168.1.50`),
   then click **OK, send it now**. The app copies the relay hook to your PS5 and
   starts it.
4. Sign in to PlayStation from the app (your login stays on your PC).
5. Your PS5's **Welcome Hub** and native social features come back to life.

> If the PS5 does not connect after sending, allow **PS5 REBORN** through your
> firewall on your **private** network (TCP ports `8741` and `8743`), and make sure FTP and the ELF loader are
> running on the console.

## Welcome Hub cards (news, videos, friends, Wishlist)

The app fills these cards itself. There is nothing else to install.

- Open **Welcome Hub cards** in the app to add or remove news sites and YouTube
  channels, to update right away, or to turn the feature off. PS5 Scene Wire and
  Modded Warfare are there from the start.
- On the PS5, the News card's **Options** menu has the same: add a source, refresh, or
  reload the hub.
- News and videos update every hour, friends and Wishlist every 15 minutes, while the
  app is running. The app only writes while the PS5 is on its **Home screen with no
  game or app open**, and it keeps a backup on your PC.
- Open the Welcome Hub once on the PS5 before the first update, so its data exists.
- **Updating from 1.0.0:** open **PS5 relay settings**, choose **Check PS5**, then
  **Update payload on PS5**. The cards need the new relay hook.
- **Videos do not play?** The PS5's own YouTube player loads from
  `uvp-liteframes.rnps.dl.playstation.net`. If you use a DNS blocker such as nanoDNS
  that blocks PlayStation addresses, allow that one address. Everything else works
  with a stock setup.

## Getting your device ID (for party voice)

Most of PS5 REBORN works the moment you sign in — **messaging, friends, and
presence need nothing extra**. Only **party voice** needs one more thing: your
PlayStation **device ID** (duid). Without it, PlayStation hands the app a basic
token that the party/voice service turns away, so voice won't connect.

Your device ID is personal — it belongs to **your** PlayStation App and your
account. The app can't invent one for you, and you should never use someone
else's. You capture your own once, from a real PlayStation App sign-in:

1. Install a network inspector on a phone or PC that has the official
   **PlayStation App** — for example [mitmproxy](https://mitmproxy.org),
   Fiddler, or Charles — and route the PlayStation App through it.
   *(On Android you can skip the proxy and read it from `logcat` instead.)*
2. Sign in to the **PlayStation App** while it's being watched.
3. In the captured traffic, find the sign-in request to a PlayStation
   `.../authorize?...` address. Its web address contains **`duid=`** followed by
   a long value. That value is your device ID — copy it.

Then give it to PS5 REBORN in **any one** of these ways:

- **Easiest:** in the app's PSN area, click **Import device ID** and pick a text
  file that contains a line like `duid: 'your-value-here'`. The app stores it
  privately on your own PC.
- Set an environment variable **`PSN_DUID`** to your value before starting the app.
- On Windows, put the value in the file
  `%LOCALAPPDATA%\PS5-SPRX-Explorer\psn-duid.txt`.

Your device ID is stored only on your own computer and sent only to PlayStation's
sign-in.

> If party voice still won't connect after this, sign out and back in so the app
> picks up a fresh token with the device ID attached.

## Keeping it running

- Closing the window keeps the relay running in the system tray (you can turn this
  off in **PS5 relay settings**).
- To have the relay hook start automatically with your PS5, add
  `psn_relay_hook` to **Autoload** in Payload Manager.

## Notes

- PS5 REBORN talks to your PS5 on your home network, to PlayStation's servers, and to
  the news sites and YouTube channels you choose. It does not phone home.
- Network-dependent features depend on PlayStation Network availability and are not
  guaranteed.
