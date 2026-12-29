# PS5 REBORN relay hook: firmware 6.50 port notes

Derived from the v2.0.0 GPL source (`payloads/psn-relay-hook/psn_relay_hook.c`,
`relay_stubs.h`, `push_stubs.S`) and from decrypted 6.50 modules dumped off the
console: `SceShellCore.elf`, `libSceNpManager.sprx`, `libSceHttp.sprx`,
`libSceHttp2.sprx`, `libcurl.sprx`.

The hook has no kernel offsets of its own. It runs in userland, attaches to the
`SceShellUI` and `SceShellCore` processes, and installs inline hooks in four
shared libraries plus a vtable patch in SceShellCore. Everything firmware
specific is a small set of constants in the two source files above. This is what
changes for 6.50.

## 1. SceShellCore SceNpWsNetImpl vtable (the push redirect)

The source carries one table per firmware (`SC_VTABLE_13_20`, `SC_VTABLE_13_60`)
and the vtable address `SC_WSNET_VTABLE`. On 13.20 and 13.60 the vtable happened
to sit at the same address; on 6.50 both the address and the method offsets are
different.

The modules are built without RTTI, so there is no type_info to key off. The
vtable was located by its structure instead: a run of 39 consecutive relocated
pointers into executable code whose inter-slot gaps match the 13.60 table. The
match is 37 of 38 gaps (one method changed size between firmwares), which is
unique in the binary.

The address was confirmed against the live process with an on-console scan: the
vtable is at RVA `0x1b29b90` (the static dump put it one page early at
`0x1b25b90` because of a file-offset-to-address slip; the 39 method RVAs below
were identical either way).

```c
/* 6.50 */
#define SC_WSNET_VTABLE_6_50  0x1b29b90u   /* vs 0x203c570 on 13.20/13.60 */

static const uint32_t SC_VTABLE_6_50[SC_VTABLE_SLOTS /* 39 */] = {
  0xc0bf30, 0xc0bf50, 0xc0bf80, 0xc0bfc0, 0xc0c000, 0xc0c010, 0xc0c030, 0xc0c040,
  0xc0c060, 0xc0c070, 0xc0c080, 0xc0c0a0, 0xc0c0b0, 0xc0c0c0, 0xc0c0e0, 0xc0c100,
  0xc0c120, 0xc0c160, 0xc0c170, 0xc0c180, 0xc0c190, 0xc0c1a0, 0xc0c1b0, 0xc0c210,
  0xc0c260, 0xc0c2c0, 0xc0c300, 0xc0c330, 0xc0c340, 0xc0c350, 0xc0c360, 0xc0c370,
  0xc0c380, 0xc0c390, 0xc0c3a0, 0xc0c3b0, 0xc0c3c0, 0xc0c3d0, 0xc0c3e0,
};
```

Note the vtable address differs per firmware, so `SC_WSNET_VTABLE` has to become
per-firmware too, not a single `#define`. Register the table the same way the
others are registered:

```c
static const struct { const char *name; uint32_t vt_addr; const uint32_t *vt; }
SC_VTABLES[] = {
  { "13.20", 0x203c570, SC_VTABLE_13_20 },
  { "13.60", 0x203c570, SC_VTABLE_13_60 },
  { "6.50",  0x1b25b90, SC_VTABLE_6_50  },
};
```

The patched range (slots 16..27, the connect and SSL methods) is structural and
unchanged. On 6.50 those slots are `0xc0c120, 0xc0c160, 0xc0c170, 0xc0c180,
0xc0c190, 0xc0c1a0, 0xc0c1b0, 0xc0c210, 0xc0c260, 0xc0c2c0, 0xc0c300, 0xc0c330`.

## 2. Hooked functions resolve by NID, so they carry over

Every hooked function is resolved at runtime by its NID, not by a hardcoded
address, so these do not change between firmwares. All four were confirmed
present in the exports of the 6.50 modules:

| Function | NID | Module |
|---|---|---|
| sceHttpCreateConnectionWithURL | `qgxDBjorUxs` | libSceHttp.sprx |
| http2 hook / sticker fetch | `mmyOCxQMVYQ` | libSceHttp2.sprx |
| NP manager hook | `mBTFixSxTzQ` | libSceNpManager.sprx |
| curl hook | `DiBmbfiH8J4` | libcurl.sprx |

Expected prologues (the hook validates these before patching, and restores them
on uninstall). Confirm at build time against the dumped modules:

```
NP    : 55 48 89 e5 41 57
CURL  : 55 48 89 e5 53
HTTP2 : 55 48 89 e5 41 57
HTTP1 : (verify)
```

## 3. Code caves: this is the blocker, not an offset swap

Each hook copies its stub into the slack between the end of a library's code
segment and the next page boundary. The cave offset is `align_up(PH0.filesz,
0x20)`. The 6.50 modules are smaller and pack tighter against the page boundary,
so two of the four caves no longer have room.

| Module | 6.50 PH0.filesz | Cave offset | Bytes free | Struct it must hold | Fits? |
|---|---|---|---|---|---|
| libSceNpManager | 0x40ee2 | `0x40f00` | 12544 | np_cave_t = 528 | yes |
| libSceHttp2 | 0x26dc2 | `0x26de0` | 4640 | curl_cave_t = 2304 | yes |
| libcurl | 0x77922 | `0x77940` | 1728 | curl_cave_t = 2304 | **no** |
| libSceHttp | 0x2bd62 | `0x2bd80` | 640 | http1_cave_t = 2920 | **no** |

(13.60 for comparison: libSceHttp had 10016 bytes free, libcurl 2688.)

So a straight constant swap gets the vtable push redirect and the NP and HTTP2
hooks working, but the curl hook and the HTTP1/push cave have nowhere to live on
6.50. That is the one real code change the port needs.

Fix in a rebuild, pick one:
- Allocate an RWX region once (jit/mmap) and place the oversized stubs there
  instead of in page padding. This removes the cave size dependency on every
  firmware, not just 6.50. Cleanest option.
- Or point the libcurl and libSceHttp caves at the spare room in the
  libSceNpManager page (12544 bytes free, enough for both at 2304 + 2920). A
  rel32 jump reaches it since the modules share one address space.

## 4. What is not needed

- SceShellUI.elf is not needed. The NP, curl and HTTP2 hooks live in the shared
  libraries loaded into SceShellUI, and the hook finds them at runtime by process
  and module name. There are no hardcoded SceShellUI offsets.

## 5. Build

The payload builds with the free, open `ps5-payload-sdk` (the `prospero`
toolchain the Makefile already expects via `PS5_PAYLOAD_SDK`). No Sony SDK. The
standalone `reborn.elf` is QuickJS plus the JS app bundle plus this hook; the JS
layer is firmware independent.

## License

The Standalone Console Edition (`reborn.elf` and the PS5 app) is GPL v3 or later
per the project LICENSE, and the full source ships in each release's
`*-source.zip`. Modifying and redistributing a 6.50 build is allowed, provided
the build stays GPL and its source is offered. Keep the existing attribution.
