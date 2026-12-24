# PS5 REBORN — Installation & Setup

There are two ways to use PS5 REBORN. **Use one or the other, not both at once.**

- **[Standalone](#standalone-no-pc-needed)** (version 2.0.0): runs on the PS5 itself. Recommended.
- **[With the PC app](#with-the-pc-app)** (version 1.1.2): also gives you messages and voice
  chat on your computer.

---

# Standalone (no PC needed)

## What you need

- A jailbroken PS5 on firmware **13.60**. Other firmwares will not work.
- **kstuff** and **ShadowMountPlus** running, so the PS5 can open homebrew apps.
- **Payload Manager**, or another way to start an ELF file.
- A way to copy files to the PS5, such as an FTP server on the console.
- A phone on the **same Wi-Fi** as your PS5, for signing in.

You need a computer only once, to copy the files.

## Install

1. Download **`PS5-REBORN-v2.0.0-PS5.zip`** from the [Releases](../../../releases) page and unzip it.
2. Copy the whole **`PPSA99175`** folder to **`/data/homebrew/`** on your PS5. ShadowMountPlus
   then adds **PS5 REBORN** to your Home screen.
3. Copy **`reborn.elf`** to your payloads in Payload Manager.
4. Start **`reborn.elf`** from Payload Manager. It keeps running in the background.
5. Open **PS5 REBORN** on the Home screen and choose **Sign in with your phone**.
6. Scan the QR code and follow the three steps on your phone. You sign in on PlayStation's own
   website, and your phone sends the sign-in key to your PS5, encrypted.
7. Go back to the Home screen. Your cards fill in. You can close the app.

## Settings in the app

- **Gaming Hub:** your games, favorites and trophies.
- **News and YouTube cards:** turns the News and video cards on.
- **Remember my sign-in:** keeps you signed in after a restart. It is off until you turn it on,
  because it stores your sign-in on the PS5. Leave it off if others can get into your PS5's files.
- **Keep the Welcome Hub on:** turns the Welcome Hub on, or leaves it as it is.
- **Stop the service:** stops everything until you start `reborn.elf` again.

## After a restart

Start `reborn.elf` from Payload Manager again. If **Remember my sign-in** is off, sign in again too.

## Coming from the PC app

1. Close PS5 REBORN on your PC.
2. Remove `psn_relay_hook` from **Autoload** in Payload Manager. It is built into `reborn.elf`.
3. Restart your PS5, then follow **Install** above.

## Updating

Choose **Stop the service** in the app and close the app. Replace the `PPSA99175` folder and
`reborn.elf`, restart the PS5, then start `reborn.elf`.

## Something not working?

- **"The REBORN service is not running":** start `reborn.elf` in Payload Manager.
- **The phone page does not open:** check that your phone is on the same Wi-Fi as the PS5, not on
  mobile data or a guest network.
- **Live updates stay on "Connecting…":** close PS5 REBORN on your PC and the PlayStation App on
  your phone. PlayStation sends live updates only to the newest connection.
- **Some pictures or videos are missing:** a DNS blocker on your PS5, such as nanoDNS, may block
  them. You can allow `image.api.playstation.com` for pictures and
  `uvp-liteframes.rnps.dl.playstation.net` for YouTube videos. Keep everything else blocked.

## Your privacy

- Your sign-in stays on your PS5. Nothing is sent to us.
- REBORN talks to PlayStation, to the news sites and YouTube channels on your cards, and to
  Cloudflare (`1.1.1.1`) to look up addresses.
- **Never share the files in `/data/reborn-poc` or your sign-in key.** They can open your account.

---

# With the PC app

This is version **1.1.2**. Get it from the [v1.1.2 release](../../../releases/tag/v1.1.2).

## What you need

**PlayStation 5**
- A jailbroken PS5 on firmware **13.60** (the relay hook is built for 13.60).
- An **FTP server** running on the console (port `2121`).
- The **ELF loader** (elfldr) running on the console (port `9021`).
- *(Optional)* Payload Manager, so the relay hook can auto-start with the console.

**A PC**
- Windows 10 or 11, or 64-bit Linux. There is also an untried
  [test version](#mac-test-version) for Macs with macOS 11 or later.
- On the **same home network** as your PS5 (same router/subnet).

## Setup

1. Download the app from the [v1.1.2 release](../../../releases/tag/v1.1.2):
   **`PS5-REBORN-v1.1.2.exe`** for Windows or **`PS5-REBORN-v1.1.2.AppImage`** for
   Linux.
2. Run it. On Linux, make it executable first:
   `chmod +x PS5-REBORN-v1.1.2.AppImage`. If it does not start, install FUSE 2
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
- On the PS5, every card's **Options** menu has **Reload hub**. The News card's menu can
  also add a source or refresh the news.
- News and videos update every hour, friends and Wishlist every 15 minutes, while the
  app is running. The app only writes while the PS5 is on its **Home screen with no
  game or app open**, and it keeps a backup on your PC.
- Open the Welcome Hub once on the PS5 before the first update, so its data exists.
- **Updating from an older version:** open **PS5 relay settings**, choose **Check PS5**, then
  **Update payload on PS5**. The cards and their menus need the new relay hook.
- **Videos do not play?** The PS5's own YouTube player loads from
  `uvp-liteframes.rnps.dl.playstation.net`. If you use a DNS blocker such as nanoDNS
  that blocks PlayStation addresses, allow that one address. Everything else works
  with a stock setup.

## Mac (test version)

The Mac app is new and has not been tried on a real Mac yet. If you run it, please open an
issue and say what worked and what did not.

1. Download the zip for your Mac from the [Releases](../../../releases/tag/v1.1.2) page:
   **`mac-apple-silicon`** for M1 and newer, **`mac-intel`** for older Macs. Open it and
   move **PS5 REBORN** to your **Applications** folder.
2. Open the app. macOS stops it the first time, because it is not registered with Apple.
   Only continue if you got it from this project's Releases page.
   - **macOS 15 or later:** open **System Settings**, then **Privacy & Security**, scroll
     down and click **Open Anyway**.
   - **macOS 11 to 14:** right-click the app, choose **Open**, then **Open** again.
3. Allow it to find devices on your **local network** (it needs that to reach your PS5),
   to use the **microphone** for party voice, and to receive incoming connections if the
   firewall asks. macOS may also ask for your password so the app can keep your sign-in
   encrypted in the Keychain.

Everything else works as described on this page.

## Party voice

Sign in, open **Party**, and start or join a party. There is nothing else to set up: the
app makes its own device ID the first time you sign in and keeps it on your computer. It
is sent only to PlayStation.

- **Signed in with version 1.1.0 or older?** Sign out and sign in again once if the app
  asks you to.
- **Stuck on "Connecting"?** Close every other copy of the app, on this and other PCs.
  PlayStation sends party events only to the newest connection.
- **Already have your own device ID?** It is still used. You can add one with **Import
  device ID**, then sign out and sign in again.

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
