# PS5 REBORN — Installation & Setup

## What you need

**PlayStation 5**
- A jailbroken PS5 on firmware **13.60** (the relay hook is built for 13.60).
- An **FTP server** running on the console (port `2121`).
- The **ELF loader** (elfldr) running on the console (port `9021`).
- *(Optional)* Payload Manager, so the relay hook can auto-start with the console.

**Windows PC**
- Windows 10 or 11.
- On the **same home network** as your PS5 (same router/subnet).

## Setup

1. Download **`PS5 REBORN.exe`** from the [Releases](../../releases) page.
2. Run it. On first launch, a welcome window explains that the app will send a
   small helper — the **relay hook** — to your PS5, and that **your PlayStation
   sign-in never leaves the app**.
3. Enter your **PS5's address** on your home network (for example `192.168.1.50`),
   then click **OK, send it now**. The app copies the relay hook to your PS5 and
   starts it.
4. Sign in to PlayStation from the app (your login stays on your PC).
5. Your PS5's **Welcome Hub** and native social features come back to life.

> If the PS5 does not connect after sending, allow **PS5 REBORN** through Windows
> Firewall on your **private** network, and make sure FTP and the ELF loader are
> running on the console.

## Keeping it running

- Closing the window keeps the relay running in the system tray (you can turn this
  off in **PS5 relay settings**).
- To have the relay hook start automatically with your PS5, add
  `psn_relay_hook` to **Autoload** in Payload Manager.

## Notes

- PS5 REBORN talks only to your PS5 on your home network and to PlayStation's own
  sign-in servers. It does not phone home.
- Network-dependent features depend on PlayStation Network availability and are not
  guaranteed.
