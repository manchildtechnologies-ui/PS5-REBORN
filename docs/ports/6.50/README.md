# Adding firmware 6.50 support to PS5 REBORN

This folder contains everything needed to add 6.50 support to the standalone
console edition (reborn.elf). It is meant for whoever holds the source tree, since
the public repo ships docs and binaries only and the source lives in the per-release
`PS5-REBORN-v*-source.zip`.

## What this adds

6.50 firmware support in the native hook (`payloads/psn-relay-hook/psn_relay_hook.c`),
kept behind a `REBORN_FW_650` build flag so 13.60 builds are unchanged. It adds the
6.50 SceShellCore vtable layout to the firmware table, so the hook recognizes a 6.50
console instead of skipping it.

## Files

- `reborn-fw650.patch` — the source diff, against the v2.0.0 source tree.
- `porting-6.50.md` — how every 6.50 value was derived (vtable address and slots,
  code-cave offsets, the cave relocation), with the method and the checks.

## The change, in short

- SceShellCore `SceNpWsNetImpl` vtable moves to RVA `0x1b29b90` on 6.50 (39 slots,
  same shape as 13.x). Added as `SC_VTABLE_6_50[39]` and registered as `{"6.50", ...}`
  in `SC_VTABLES`.
- Code caves: two of the four 6.50 caves (libcurl, libSceHttp) are smaller than the
  13.60 stubs need. The patch relocates those two stubs into libSceNpManager's larger
  padding, which is present in both SceShellUI and SceShellCore. The other two caves
  (NpManager, libSceHttp2) are used in place.
- All four hooked-function NIDs are exported on 6.50, so runtime resolution is
  unchanged. No SceShellUI offsets are hardcoded.

## How the values were derived

From a decrypted 6.50 module dump (SceShellCore, libSceNpManager, libSceHttp,
libSceHttp2, libcurl). The vtable was first located by delta-fingerprint against the
13.x layout, then corrected from a live scan on a running 6.50 console (the static
dump was one page early). See `porting-6.50.md` for the full method.

## How it was verified

Built with the open ps5-payload-sdk and tested on a 6.50 console end to end:

- The hook installs: NP, curl and HTTP/2 hooks all report active, and the push
  redirect installs against "SceShellCore vtable is the 6.50 layout".
- After PSN sign-in and turning the hub on, the relay fetched friends, news,
  YouTube and wishlist (all 200), and the Welcome Hub Explore surface filled with
  PlayStation stores and news.

## How to apply

From the v2.0.0 source tree root:

    git apply reborn-fw650.patch

Then build the hook with the 6.50 flag:

    make -C payloads/psn-relay-hook PS5_PAYLOAD_SDK=/path/to/sdk \
      EXTRA="-DREBORN_ONE_FILE -DREBORN_FW_650"

The full service build is the normal console-edition build with this hook embedded as
the addon. Nothing in the PPSA99175 app changes; it is firmware-agnostic.

## License

PS5 REBORN is GPLv3. This change is a derivative of the project's own source and is
offered under the same license, with attribution kept.
