# Metropolis Street Racer — bring-up notes (in progress)

Live scratchpad while bringing up an **MSR** port on **Linux** with dreamcomp, to answer one
question first: *does a port actually run (window + Vulkan + audio) on Linux, or is that 0%?*
The framework has only ever run headless on Linux; the renderer has only been proven on
Windows/Iris Xe and macOS/MoltenVK (`docs/PLATFORMS.md`).

> When the port repo `ports/msr-recomp/` is created, much of this moves into its
> `docs/findings/phase-00.md` and `docs/GAME-INTERNALS.md`. This file is the running record.

## Disc / identity (from `dcdisc` survey 2026-12-22)

| Field | Value |
|---|---|
| Title | METROPOLIS STREET RACER |
| Product | **MK-5102250** V1.002 (2000-10-20) |
| Region | **Europe** (`area_symbols "  E"`) — EU build, not the JP *Project Dream* re-release |
| Company | SEGA ENTERPRISES |
| Device | GD-ROM1/1, IP.BIN CRC ok |
| WinCE | **no** — in scope |
| Boot file | `1ST_READ.BIN`, **500,644 bytes, stored plain** (`boot_was_scrambled=false`, pointer ratio 0.9) |
| Peripherals | VGA box, Puru Puru, VMU, light gun, analog L/R triggers, XY |

- Disc image: `ports/discs/msr_dreamcast.chd`, SHA‑1 `2215c3df58aa1c08433c14e39be7cb65eeac1c76`.
- `sha1_1st_read` (the boot file's SHA‑1, what the port TOML pins) still TBD — `dc.py setup`
  computes it at extraction; record it then.
- **Widescreen**: check Flycast's `core/cheats.cpp` table by product number `MK-5102250` (not checked yet).

## SDK / toolchain (banner hits in the boot file, via `dcdisc inspect`)

`Shinobi`, `KAMUI`, `Katana`, `AICA`, `ADX` (x36), `Ver.`/`Version`. Exact SDK versions not yet
extracted — `dcdisc scan` of the extracted `1ST_READ.BIN` (not the whole CHD) will pin them. MSR is
a **Sega** in-house title (Proel-developed), so expect Sega SDK + ADX/CRI audio, possibly a
**GCC/SHC** compiler signature.

## Code layout — heavier than the two reference ports

`dcdisc inspect` flagged **5 code files**. Known ones:

| File | Size | Role |
|---|---|---|
| `1ST_READ.BIN` | 500,644 | boot executable (translated at build) |
| `2_DP.BIN` | 2,845,252 | DreamPassport 2 browser (same deferral as Jet Grind Radio's `2_DP.BIN`) |
| `MAIGO.BIN` | 14,856 | small extra code (follow up) |
| `MSR.BIN` | 1,309,692 | **the main game code** — not flagged as code by `inspect` (likely packed/compressed); the big overlay |

**Implication:** unlike the current Soulcalibur / Jet Grind Radio ports (which translate only the
boot file and reach gameplay), MSR likely needs **`[[relocations]]`/overlay handling for
`MSR.BIN`** to get in-game. Boot-file-only may still boot to title/attract — enough to settle the
Linux-window question.

## Streaming volume (runtime risk)

`streaming_bytes ≈ 514 MB`. Per-city Redbook/ADX streamed via **AFS** (`LONDON` 114 MB, `TOKYO`
118 MB, `SANFRAN` 92 MB, `VOICE` 123 MB) + MPB banks, and `MOVIES/MSR.SFD` (63 MB, CRI SFD).
AFS/SFD are read off the disc at run time → GD-ROM reader must handle these; streaming was not
exercised by the existing ports to this scale.

## Gotcha found: don't scan the CHD, scan the extracted file

`dcdisc scan <chd>` reads the whole container (compressed hunks), so it reported garbage
(`SHC x34` = a `SH-4` substring across hunks; PC-relative loads 20,677,211 — nonsense). Only
`dcdisc scan` of the **extracted `1ST_READ.BIN`** is meaningful. Record the extracted file's SHA-1 +
banners from there.

## Environment on this Linux box (Arch)

| Need | Status |
|---|---|
| CHD backend | **chdman** (`mame-tools`, yay-installed 2026-12-22). `libchdr` is AUR-only (build); not needed. |
| Compiler | gcc 16.2 / clang 23 |
| Build | cmake 4.5, ninja 1.13 |
| SDL3 | 3.4.22 (pkg-config) |
| Shaderc/glslang | `glslangValidator`, `glslc`-equivalent, `spirv-opt` present |
| Vulkan | loader 1.4.370, ICDs: **Radeon** (loaded) + **NVIDIA**; `vulkaninfo` runs |
| Display | **Wayland** (`wayland-1`) + X (`:0`) |
| sudo | passwordless (yay ok) |
| Disc folder | `ports/discs/` (gitignored via `/ports/` + inner `*`) |

**Open question** the whole exercise answers: does the engine's Vulkan renderer + SDL3 window come
up on this GPU + Wayland, when the framework has only built headless (`-DDREAM_RENDERER=OFF`) on
Linux? That is the windowed `tools/build_linux.sh` (renderer **on**) test — not yet run.

## Where this is going (next steps)

1. Scaffold `ports/msr-recomp/` from `templates/port/` (shape = reference port; `game/<id>.toml`
   modelled on `engine/games/crazytaxi/crazytaxi.toml` since the soulcalibur repo isn't cloned here).
2. `dc.py setup` → extracts `1ST_READ.BIN`, prints its SHA‑1 → pin `sha1_1st_read` in the TOML.
3. `tools/build_linux.sh ports/msr-recomp` **with the renderer on** — the window test.
4. Run, capture report + screenshot. If a frame appears → "not 0%" is settled, for real.
5. `[[relocations]]`/`MSR.BIN` overlay loop until `untranslated targets: 0`, then enhance.

## Windowed Linux build — RESULT (2026-12-22)

**The windowed (renderer-on) Linux build compiles and links.** `build-linux/game/msr-recomp`
(13 MB ELF). The renderer's Vulkan backend + SDL3 window + RmlUi frontend all built here.

Path to that, in order:

1. `mame-tools` installed (chdman) — CHD extraction needs a backend; `libchdr` is AUR-only.
2. Engine needs its `third_party/libchdr` submodule (`git submodule update --init --recursive`).
3. **`find_package(Vulkan)` silently skips the renderer when Vulkan dev is missing.** Arch has the
   ICD loader but **not** `vulkan-headers` → no `/usr/include/vulkan/vulkan.h` → `dream_render_vk`
   not built → `DREAM_WITH_RENDERER` undefined on `<id>_boot` → the *launcher* compiled headless,
   not windowed. Installed `vulkan-headers` via yay → renderer built. **This is the real "windowed
   Linux" gate:** it's a packaging gap, not a code wall.
4. One engine compile bug in `engine/runtime/boot/boot_main.cpp` only exposed by the windowed
   (renderer-on) build: display-sync `snap` multiplied the refresh period by a hardcoded `long
   long`; gcc16/libstdc++16 make `steady_clock`'s duration rep `long`, so that widened the result
   to a different `time_point` and the `?:` chose between two types ("operands to '?' have
   different types"). Fixed to multiply by `steady_clock::duration::rep`. Logged in
   `docs/engine-changes.md` (2026-12-22).

Gotcha: `tools/dc.py run/report/shots` look for the exe under `build/`, but `build_linux.sh` builds
`build-linux/`. On Linux run the binary directly, or symlink `build -> build-linux`.

### It runs. (windowed screenshot 2026-12-22)

Windowed run (`--window --present-mode immediate --screenshot-at 120,300,600,900`) on
Wayland+X, Radeon/NVIDIA Vulkan: exit 0, a window opened, and the captures are **real frames**.
`screenshot-000/001` (frames 120/300) show the **Dreamcast boot green-screen** — the green lower
band is the framebuffer the Katana boot code paints (the same "green tile background" the
Soulcalibur roadmap documents); frame 300 also has the video-memory-decoded band on top.
Frames 600/900 are black because MSR isn't past boot yet (no `MSR.BIN` overlay).
Headless `report` over the same disc: `PVR 220 renders (220 done)`, `GD-ROM 2058 sectors`,
`AICA ARM7 … 441807 samples / DSP work-reg writes`, maple pad polls — the whole hardware stack runs.
**So the answer to "0% chance it runs on Linux?" is no: it builds windowed and draws boot graphics.**
Contact sheet: `ports/msr-recomp/shots/sheet.png`.

Next (normal bring-up, not Linux-specific): paste the `[[relocations]]` and `[functions] extra`
the report emits, translate/wire `MSR.BIN`, iterate to `untranslated targets: 0`.

Paths, precisely (the notes above elided these): the build dir lives **inside the port** —
exe `ports/msr-recomp/build-linux/game/msr-recomp`, config
`ports/msr-recomp/game/msr.toml`, disc `ports/discs/msr_dreamcast.chd`. `--screenshot-at` writes
`screenshot-NNN.ppm` to the **current working directory**; run from the repo root and clean up,
or convert with `magick in.ppm out.png`.

### Locked screen still screenshots (2026-12-22)

Daniel asked whether locking the desktop would break evidence-gathering. It does not: screenshots
are captured by the engine from its **own presented frames**, not from the compositor/desktop.
Verified empirically: `loginctl lock-session 2` (KDE/Wayland, `LockedHint=yes`), then a windowed
140-frame run created its own window, presented through the Vulkan swapchain, and wrote
`screenshot-000.ppm` — the boot green-screen, identical to the unlocked capture
(`ports/msr-recomp/shots/locktest.png`). The window opening while locked was fine too; headless
`report` never touches the display at all.

### Repo ownership (clarified with Daniel? no — corrected by the user, 2026-12-22)

- Framework clone: origin `https://github.com/cherryduck/dreamcomp.git` — **not the user's repo**;
  we cloned it to get the framework. Commits here stack on someone else's history.
- `danielgomesvieira2000/*` (CLAUDE.md's push rule) is **not the current user's namespace** — it
  belongs to the framework's world (author/maintainer per CLAUDE.md's workflow; whether it's the
  same account as cherryduck is unverified — inference). Treat "push only to
  danielgomesvieira2000/*, and only when asked" as a framework-maintainer rule, not a standing
  obligation of the MSR work.
- MSR port repo `ports/msr-recomp/`: **no remote**, brand-new, the user's own. Any push is the
  user's choice; nothing forces one.
- Working decision: no commits anywhere unless the user asks; the engine fix + its ledger row stay
  as working-tree changes until the user wants them in a history that exists.

**Standing rule (user, 2026-12-22): NEVER involve the `punderhill_ATVI` GitHub account in this
project** — not as push identity, not as collaborator. The machine's *default* ssh identity
(`id_ed25519`, host alias `github-work`) authenticates there, so a naive
`git@github.com:...` URL resolves to the work account and GitHub answers "Repository not found"
for `Underphil1212`'s private repos. Correct remote: `git@github-personal:Underphil1212/msr-recomp.git`
(user's ssh alias + `id_ed25519_github`; pinned in the port repo's git config). Effective git
authorship is the personal identity (`Phil Underhill`, `~/.gitconfig-personal`) — also not ATVI.
`gh` CLI is authenticated as `Underphil1212`.

---

## 2026-12-22 (later session): Katana "Lib Handle" format — the overlay key

`find_msr_bin.py` / `msr_bin_head.py` (ports/msr-recomp/traces/) read the CHD via dcdisc.
All three program files on the disc (`1ST_READ.BIN`, `MSR.BIN`, `2_DP.BIN`) begin with an
identical 0x80-byte header containing the ASCII markers "Lib Handle Start" / "Lib Handle End".
This is the **Katana SDK lib/FLT format** (what `flt_build`/`lib_read` consume):

| field        | bytes                                   | meaning |
|--------------|-----------------------------------------|---------|
| +0x00..0x2B  | template constants, identical per file  | SDK/header constants (`0009`×6, `05d00261...`, `0x800`, `0xff00001c`, `0x89af`) |
| +0x2C u32    | 1ST: `0x8C043440`  MSR: `0x8C1177C0`  2DP: `0x8C1E54C0` | **RAM destination the loader copies this file to** |
| +0x30/0x70   | "Lib Handle Start" / "Lib Handle End"   | markers |
| +0x50 16B    | `000a7eba a9bdd111 8aeb0060 0895625f` (same in all 3)   | lib GUID |
| +0x80...     | real SH-4 code (prologue = `mov rN,@-r15` pushes) | payload |

- Sizes on disc: 1ST_READ 500,644 B; MSR.BIN 1,309,692 B; 2_DP.BIN 2,845,252 B; MSR.SFD 62 MB (assets).
- The extracted `game/extracted/fs/1ST_READ.BIN` (the boot binary, sha f369...) **includes the
  0x80-byte header** — so guest RAM at 0x8C010000 begins with these header bytes, matching what
  the BIOS would load raw. (Relocation candidates sourced from the image may therefore describe
  header bytes too — harmless.)
- Consequence: MSR.BIN's code belongs at **0x8C1177C0**; the earlier "search RAM for the overlay"
  must look there (+P4 alias 0x8C9177C0). Relocation #7 (0x0C083D72→0x8CFD2000, 9290 zero-bytes)
  reverted — false positive, BSS-vs-BSS.
- traces/dis.py renamed **sh4dis.py** (stdlib `dis` shadowing crashed python imports).

---

## 2026-12-22 (same session, later): Lib Handle format + overlay mechanism

Discovered from the CHD (traces/find_msr_bin.py, msr_bin_head.py, dump_cmp.py):

- `1ST_READ.BIN`, `MSR.BIN`, `2_DP.BIN` all begin with an identical 0x80-byte **Katana "Lib Handle"**
  header (ASCII "Lib Handle Start/End" at +0x30/+0x70; same 16-byte GUID `000a7eba…625f` in all three).
  Payload = SH-4 code starting at file offset **0x80**. The header's first 0x2C bytes are template
  constants; the only per-file-varying word is at **+0x2C: a u32 pointer**:
  1ST_READ → `0x8C043440`, MSR.BIN → `0x8C1177C0`, 2_DP.BIN → `0x8C1E54C0` (= load base + offset of
  that file's *own* lib entry / data section: RAM = file + 0x8C010000, verified by dump_cmp).
- **MSR.BIN is loaded RAW (header included) at 0x8C010000 — directly over 1ST_READ.BIN** (proven:
  RAM[0x8C1177C0+n] == MSR.BIN file[0x1077C0+n] for an entire 256-byte dump window). The +0x2C header
  word is not a load destination; it is a pointer to the file's own entry/data.
- The boot entry at 0x8C010000 is **header-as-code**: a nop sled (0x0009) then PC-relative
  mov.l/mov.w reading the pointer slot, then a jump to the lib entry (for 1ST_READ: 0x8C043440).
  `rts`-style words inside the header are the Katana loader idiom.
- MSR's overlay therefore **breaks the AOT model**: the game overwrites already-translated RAM.
  The engine's answer is `overlay = true` — function-table entries carry up-to-32-word instruction
  **signatures**, `find_function` only dispatches while RAM still holds them (abi_bare.cpp), and the
  miss goes to devinterp (interpreter.cpp) which executes the live RAM bytes.
- **Engine change (uncommitted): `[binary] overlay = true`** — wires the existing relocation-only
  option to the main image view:
  - `engine/translator/include/dream/translator/config/game_config.h`: `GameConfig::binary_overlay`.
  - `engine/translator/src/config/game_config.cpp`: parse `[binary] overlay`.
  - `engine/translator/src/main.cpp`: `main_opt.overlay = cfg.binary_overlay` for the main view;
    [hooks] gate relaxed from `!opt.overlay` to the stem check (hooks still apply to main view).
  - `engine/runtime/boot/boot_main.cpp`: `find_function(cfg.entry, &sys.memory)` — with m=nullptr a
    signature-checked entry cannot dispatch ("no translated function at entry" was the symptom).
  - msr.toml sets `overlay = true`. Verified: 5338 kSig_ tables emitted in gen/msr.cpp.
- The dev-interp (`DREAM_DEV_INTERPRETER=ON`, framework default per D-003) is compiled in, so
  untranslated targets interpret. `DREAM_INTERP_RANGE=0x8c010080:0x8c160000` confirmed the
  interpreter runs the stub at 0x8CFD2000 (a dword copy loop — the MSR.BIN relocation copy).
- **Run results with signatures (2500-frame run, no input): stop=frame limit, 41.7 guest s, 0
  untranslated targets, only the frame-87 benign unmapped access.** Screenshots show the boot
  splash video decoding (band rows at f500–2000) and f2500 = a rendered textured scene (brown/orange,
  MSR-like). At 10000 frames: fault at frame 5851 — a jump to 0x8C043440 (1ST_READ's own lib entry,
  the header's old +0x2C value) from inside the entry function (0x0c01001c): after MSR.BIN overwrote
  the header region, RAM at 0x8C043440 holds MSR bytes → garbage → pc 0 → fault.
  suggest-config says `extra = [0x0C043440]`. NEXT: add that seed, rerun 10k, and see whether the
  lib-reset jump lands on MSR's main (0x0C1177C0) once translated.

  ## 2026-12-22 (later same session): black title + video banding = framebuffer/YUV gap, not the overlay

  Symptom after the overlay fix: boot video shows as thin horizontal bands at the top (rest green/
  black clear), then pure black from ~f7500 (title). 18000+ frames, 0 faults.

  Evidence via --window --capture-at N (capture only fires in the windowed present loop; headless
  never increments presented, so --capture-at does nothing headless). Captured
  .capt-000.{ppm,ta,vram,vram.regs,txt} at f2500 and f8000. (See ports/msr-recomp/shots/cap*/)

  - Report PVR line is the smoking gun: across 9200 frames / 5727 renders, 57121 TA chunks arrive
    but the parser resolves only 4 polygons total, 0 vertices, 1 end-of-list per list. The chunks
    arrive at the right rate (~10/frame, 2 list-inits/render) so they ARE reaching the FIFO; they
    are not being parsed as a parameter stream. The 4 polygons are the engine-synthesised
    background planes (add_background), not game geometry.
  - The captured .ta (the list that drew to screen) is genuine and tiny: f2500 = ~4 vertices +
    1 sprite (boot splash); f8000 = 3 background-plane headers, 0 vertices (title). So the TA
    parser is NOT broken: MSR just submits almost no PVR geometry here.
  - Registers (engine framebuffer.cpp map: ctrl @0x044, sof1 @0x050, size @0x05C -- its own layout,
    not raw hardware 0x030/0x040/0x048): at f8000 the display address 0x11dcc0 EQUALS FB_W_SOF1
    (the PVR write target) -- ordinary double-buffering, exactly the case the render doc warns
    about (a write address equal to the display address does not mean render-to-texture).
  - Capture .txt says source: the renderer at both frames: the engine presents its own render (one
    background plane = flat clear = black) over the game's pixels because rendered_into(display)
    is true (the double-buffer target coincides with the display buffer).

  ROOT CAUSE: MSR's boot video (YUV; report yuv words ~125M) and its title art are framebuffer /
  YUV direct writes, not PVR display-list geometry. docs/runtime-pvr.md:43 lists framebuffer
  presentation AND the YUV converter under "Not done" ("the YUV converter input ... is counted and
  otherwise dropped"). That gap is why the title is black and the video bands: the engine does not
  rasterise MSR's framebuffer/YUV path.

  EXPERIMENT (REVERTED, kept as a negative result): gated from_renderer in present() on the list
  carrying real geometry (polygon_count - bg + sprites + modifiers > 0). Result: title STILL black
  (the displayed buffer's VRAM pixels are black there too -- the title art is not in the PVR write
  target at all) AND it REGRESSED f3000, whose visible brown/orange scene is a TEXTURED background
  plane (1 polygon, textured) that the gate demoted to a black VRAM decode. So "geometry-less list"
  is NOT the same as "present VRAM": a textured bg plane can legitimately be the whole scene.
  Reverted; boot_main.cpp back to the 3 overlay edits only (verified: rebuild clean, EXIT 0).

  NEXT (real work, engine feature not a patch): implement framebuffer presentation + YUV
  rasterisation so MSR's direct writes are scanned out; likely title + boot video then appear with
  no PVR geometry. Cross-check Flycast sw_yuv + framebuffer V1/V2 modes. Mark the register-map
  offsets above as the ENGINE's layout (verified), the framebuffer/YUV gap as the diagnosis (strong,
  from capture + docs), and the textured-bg-plane regression as observed (f3000).

---

## 2026-12-23 (session resumed; image-vision available): why the YUV gate did nothing

Rebuilt windowed Linux, ran MSR to f9000 with `DREAM_PRESENT_TRACE` (a temporary env-gated line in
boot_main.cpp present()). Findings, all observed from the trace + VRAM probes:

- The previous session's YUV code is wired but its gate never fires. `present()` chooses
  `from_renderer` whenever `rendered_into(fb.address)` — which MSR's display buffer always satisfies
  (it double-buffers into the same target the renderer draws). So `show_yuv_texels` needs
  `!game_geometry_this_render`, and that is **false during the boot video**: the splash submits a PVR
  textured background plane, so geometry IS present. Result: the video's YUV texels are never shown.
- **Boot video (f500–4000): the image lives entirely in the YUV texel region.** VRAM probe of the
  f2500 capture: display buffer RGB888 @0x11f000 reads all black, but the converter's texel range
  (trace `tbn=420000 tend=46B000`, ~320×288) is **76800/76800 words nonzero**. The renderer draws only
  its background plane over black and ignores the texels → thin bands + green. This is a compositing
  gap, not a missing decode: the texels are real, populated, and sit in VRAM.
- **Title (f6000/8000): display buffer RGB565 @0x11dcc0 AND the YUV region read all zero** in the
  capture. `geom=0`, so no game geometry is submitted; the report shows only 4 polygons / 0 vertices
  across 57k TA chunks (the engine's own background planes). The title art is not in VRAM at f8016 —
  MSR's PVR display list isn't being parsed into geometry here. **Separate problem from YUV.**
- Guest state: the late-frame log shows the tail settling from ~frame 5851–5905 at a fixed cadence;
  guest pc settles at `0x8c02e390`. Whether that is the title idle or a stall (the frame-87 unmapped
  access, area-3 streaming) is not yet established — inference.

NEXT: this is an engine feature with design choices, so confirm scope before building:
1. Boot-video YUV compositing (concrete, texels verified): composite the converter's 4:2:2 texel
   region over the renderer's RGBA output at present() time (scale texels→display box; YUV→RGB is
   already in framebuffer.cpp). Drop the `!game_geometry_this_render` gate.
2. Title black + TA-parser gap (only 4 polygons/57k chunks) — its own investigation.

## 2026-12-23 (same session): boot video YUV compositing — DONE, verified

Implemented the compositing path (scope confirmed with Daniel: boot-video YUV only). What it took:

- `decode_yuv_texels` in framebuffer.cpp: BT.601 decode of the converter's 4:2:2 texels to RGBA,
  nearest-scaled to the display size. Unit test added (`framebuffer: the YUV converter's texels
  decode to RGB, scaled`).
- `pvr::Core` records the last converter output as `texel_begin/end/width/pitch`; reprogramming the
  base invalidates it.
- `present()` now **composites** the texels over the renderer's image (keep texels where opaque, fall
  back to the renderer elsewhere; forces the CPU present path for those frames). This replaced the
  old all-or-nothing gate, which never fired for two reasons: the splash submits a background plane
  so geometry is present, and MSR keeps its texels in a VRAM region separate from the scan-out buffer
  so an overlap test was wrong.

Verified on MSR EU V1.002 (Linux, Vulkan/NVIDIA, Wayland): the boot video plays as real footage —
the "A NEW WAY OF THINKING / AND PRECISION / IT SEEKS AMBITION" attract sequence, the red S30K, and a
live in-game HUD (This Lap / Lap Record / speedo 78 MPH). Contact sheet `shots/yuv_sheet.png`. Note:
`--screenshot-at` reads *presented* frames; add `--screenshot-presented` so the screenshot buffer
holds the composited image, not just the game's own VRAM.

Engine tests green (render 97, runtime 75). `tools/audit.py all` passes after logging the change rows
(YUV decode, texel tracking, present composite, `[binary] overlay/no_fold`). Temporary debug blocks
(`DREAM_PRESENT_TRACE`, `DREAM_CH2_LOG`) removed.

STILL OPEN (not this scope): title screen black — MSR's PVR display list parses to only 4 polygons /
0 vertices across 57k TA chunks (the engine's own background planes); the game's geometry isn't being
parsed here, and its art isn't in VRAM at f8016. Separate investigation. Also unconfirmed whether the
~frame-5851 settle is the title idle or a stall.

Standing rule honoured: engine changes left **uncommitted** (working tree), no commits made.
