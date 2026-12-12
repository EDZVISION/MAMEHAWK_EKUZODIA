<p align="center">
  <img src="assets/bizhawk-ekuzodia-logo.png" alt="BizHawk Ekuzodia — Round Logo" width="120" style="vertical-align: middle; margin-right: 16px; border-radius: 50%;" />
  <img src="assets/bizhawk-ekuzodia-title.png" alt="BizHawk Ekuzodia — Yu-Gi-Oh Style" width="340" style="vertical-align: middle;" />
</p>

<p align="center">
  <strong>English</strong> | <a href="LEIA-ME.md">Versão em Português (LEIA-ME.md)</a>
</p>

# README — BizHawk Ekuzodia: Changes Over Official BizHawk [r37]

**BizHawk Ekuzodia** (`EmuHawk.exe`) extends `TASEmulators/BizHawk` (`master`)
with a full update of the MAME Waterbox core to MAME master, new deterministic Waterbox cores (`.wbx.zst`),
native Windows x64 OpenGL Libretro DLLs (`.dll`), extended file formats in `RomLoader`/`Database`,
and a complete input overhaul (racing wheels, pedals, shifters, lightguns, stylus pens, and full keyboards).

---

## 1. MAME Waterbox (`dll/libmamearcade.wbx.zst`) — 0.252 → MAME `master` (`master`)

- **C++ Base & Toolchain Update:** Waterbox sysroot (`musl`, `libcxx`, `emulibc`,
  `libco` + headless static SDL2 `2.30.11`) compiled with Clang 18 and Windows release package
  compiled with **.NET 10 SDK** (`Dist/BuildRelease.sh -p:RunStyleCop=false`).
- **Deterministic Bridge & C++20 Shims:** audio bridge in `sound_manager` (`SOUND_DISABLE_THREADING`
  + `m_record_buffer`), thread/futex elimination in Asio/bx/http, `SDL_HINT_NO_SIGNAL_HANDLERS`,
  deterministic entropy (`0x5eed1234u`, `XML_POOR_ENTROPY`), and fixes for `drcbex64`/`asmjit`,
  `exports.cpp`, `osdobj_common.cpp`, `osdlib_unix.cpp`, and `MAME.IVideoProvider.cs`.
- **Driver Database & Filtering:** `gamedb/mame_machines.txt` updated with **+49,678 machines** (100% Arcade + 100% tvgames/ + 100% handheld/); strict filter only removes machines where Graphic + Color + Sound + Protection are all Preliminary.
- **Extra Drivers with Auto-BIOS & Direct Routes:**
  - **Apple Bandai Pippin** (`apple/pippin.cpp`): ENABLED — `.pippin`/`.chd`/`.cue`/`.iso` via `-cdrom` and `Firmware/pippin.zip`.
  - **Philips CD-i** (`philips/cdi.cpp`): ENABLED — `cdimono1`/`cdimono2`/`cdi490a`/`cdi910` (`.cdimono`/`.chd`, `Firmware/cdimono1.zip`).
  - **Monon Color** (`misc/monon_color.cpp`): ENABLED — `.monon`/`.bin` cartridges via `-cart` (`Firmware/mononcol.zip`).
  - **Sega Advanced Pico BEENA / Car Beena / TV Ocha-Ken** (`sega/sega_beena.cpp`): ENABLED — dual 256×256 touch pens (`AddXYPair`), storybook pages 0..6, Car Beena wheel, buttons, `-card` slot, and auto-BIOS `beena.zip`/`tvochken.zip`.
  - **VTech V.Smile & V.Smile Motion** (`vtech/vsmile.cpp`): ENABLED — `.vsm`/`.vsmm`/`.bin`/`.zip` via `-cart` with `vsmile.zip`/`vsmilem.zip`.
  - **Tiger Game.com** (`tiger/gamecom.cpp`): ENABLED — `.tgc`/`.zip`/`.7z` in `-cart1`/`-cart2` (`gamecom.zip`) with 13×10 touch grid mapped to `Touch` + `Touch X/Y`.
- **External Artwork in Waterbox VFS (`MAME/artwork/`):** enabled via `-artpath MAME/artwork` with auto-injection of `.zip` or `.lay`/`.png`/`.svg`.

---

## 2. New Deterministic Waterbox Cores & Extensions

Unlike the original BizHawk, enabled systems run inside the isolated Waterbox sandbox (savestates, rewind, and TAS):

- **Sega Pico (`dll/picodrive.wbx.zst`):** `VSystemID.Raw.Pico` in `PicoDrive` with 320×224 pen (`AddXYPair`), Storyware/Tablet mode, pages 0..6, and `.pico`/`.md`/`.bin`.
- **Sharp X68000 (`dll/px68k.wbx.zst`):** `VSystemID.Raw.X68000` (`PX68k.cs`) with `Main RAM`/`SRAM`/`GVRAM`/`TVRAM`, 60-key keyboard, mouse, dual joysticks, and `.dim`/`.hdm`/`.2hd`/`.dup`/`.88d`/`.cmd`/`.xdf`/`.m3u` (`Firmware/keropi/`).
- **MSX / MSX2 / MSX2+ / MSXturboR (`dll/bluemsx.wbx.zst`):** `BlueMSX.cs` in *Config → Cores → MSX*, `Main RAM`, `MSXCartMapper`, Z80 SCC 64 KB heuristic, `.mx2`, 61-key keyboard, and built-in C-BIOS MSX2/MSX2+ (`Firmware/bluemsx/`).
- **Amiga WHDLoad (UAE Waterbox):** `UAE.cs` extended for `.lha`/`.hdf`/`.hdz` on A1200 + 8 MB Fast RAM with `WHDLoad.hdf`/`WHDSaves.hdf` (`Firmware/amiga/`) and Kickstarts via `RASystem.lha`.
- **Pokémon Mini (`dll/pokemini.wbx.zst`):** `VSystemID.Raw.PokeMini` (`PokeMini.cs`) for `.min` cartridges with `Power` button and `Shake` motion sensor.
- **Bandai Playdia (`dll/playdia.wbx.zst`):** `VSystemID.Raw.Playdia` (`Playdia.cs`, Rust `AloysHF/PlaydiaEmu`) for `.playdia`/`.cue`/`.iso`/`.chd`/`.zip` with infrared QIS controller.
- **Super A'Can (`dll/vbear.wbx.zst`):** `VSystemID.Raw.SuperACan` (`SuperACan.cs`, Rust `PSGM-Romhacking/v-bear`) for `.can`/`.acan`/`.sac`/`.zip` with 2×6 button controllers (`Firmware/supracan/`).
- **Pioneer LaserActive (`dll/laseractive.wbx.zst`):** `VSystemID.Raw.LaserActive` (`LaserActive.cs`, `ares-emulator/ares` + `ares_la_bridge.cpp`) with **64-bit Host Streaming (`OnHostReadMmi`)** for 30+ GB `.mmi`/`.ld` discs directly from SSD (`Firmware/laseractive/`).
- **Amstrad GX4000 (`dll/cap32.wbx.zst`):** `VSystemID.Raw.GX4000` (`Cap32GX4000.cs`, Caprice32 on ASIC `6128+`) for `.cpr` with built-in BIOS.
- **Fujitsu FM Towns / Marty (`dll/geartowns.wbx.zst`):** `VSystemID.Raw.FMTowns` (`Geartowns.cs`) for `.fmt`/`.fdi`/`.hdi`/`.cue`/`.chd`/`.iso` with 6-button gamepad, mouse, and keyboard (`Firmware/geartowns/`).
- **DOSBox Pure MS-DOS (`dll/dosbox-pure.wbx.zst`):** `DOSBoxPure.cs` (`DISABLE_DYNAREC=1`, single-threaded, deterministic RTC) for `.dosz`/`.zip`/`.dos` in *Config → Cores → DOS*.

---

## 3. New Native Windows x64 Cores (`NativeLibretroCore.cs` + OpenGL Core 3.3+)

New native infrastructure (`NativeLibretroCore.cs`) with OpenGL Core 3.3+ rendering,
savestates, full keyboards, analog triggers, mouse, Lightgun, and Pointer devices:

- **Flycast (`dll/flycast_libretro.dll`):** `flyinghead/flycast` for Dreamcast (`.gdi`/`.cdi`/`.chd`, default HLE BIOS) + **NAOMI / NAOMI 2 / Atomiswave / System SP** (`.zip`/`.7z`/`.lst`/`.dat` in *Config → Cores → Arcade*, BIOS in `Firmware/dc/`).
- **Hollycast — Sega Hikaru (`dll/hollycast_libretro.dll`):** built from `nexus382/Hollycast` (MSYS2 MINGW64, OpenGL 3.3+ Valkyrie) exclusively for Sega Hikaru (`airtrix`, `braveff`, `pharrier`, `von4`, `sgnascar`, `swracer`). Requires `hikaru.zip` and `mie.zip` in `Firmware/dc/`.
- **Dolphin (`dll/dolphin_libretro.dll`):** GameCube, Wii, and **Arcade Triforce** (`boot.id` `BTID` + `SP1=6`), `Firmware/dolphin-emu/Sys/`, Wiimote IR, and optional real `IPL.bin` / `segaboot.gcm`.
- **EKA2L1 (`dll/eka2l1_libretro.dll`):** `VSystemID.Raw.NGage` (`WizzardSK/eka2l1-libretro`) for `.n-gage`/`.sis`/`.sisx`/`.eka2l1` with full numeric keypad (`Firmware/eka2l1/firmware/`).
- **Zeebx (`dll/zeebx_libretro.dll`):** `VSystemID.Raw.Zeebo` (`ZeebxTeam/zeebx-emu` Rust MSVC + native BREW 4.0.2) with Central Directory scanner for `.zip`/`.7z`/`.mod`/`.mif` and `Z-Pad` + `Boomerang`.
- **Hypseus Singe (`dll/hypseushw_libretro.dll`):** LaserDisc Arcade & Singe Lua (`.daphne`/`.singe`/`.lframe`/`.bat`/`.txt`) in *Config → Cores → Arcade*.
- **Supermodel (`dll/supermodel_libretro.dll`):** Sega Model 3 (`trzy/Supermodel`, New3D/Legacy3D, `Firmware/supermodel/Games.xml`) in *Config → Cores → Arcade*.
- **Keisho (`dll/keisho_libretro.dll`):** Sega Model 2 via `Keisho-Emu/Keisho` MSVC x64 + C++20 `keisho_libretro.cpp` bridge (`Firmware/keisho/games.xml`).
- **DOSBox Pure 3D (`dll/dosbox_pure_libretro.dll`):** Pentium JIT (`C_DYNREC=1`) + **3dfx Voodoo 12 MB** for Win95/98 (`.vhd`/`.dos3d`/`.img`/`.iso`) in *Config → Cores → DOS*.

---

## 4. Input, Controller, Menu & Routing Overhaul

- **Updated Controls Across All Systems:**
  - **Sega Hikaru (Hollycast):** `Insert Card`, `Coin`, `Start`, `Test`, `Service`, gated `Gear 1..4` + `Neutral` (NASCAR), `Accel`/`Brake` + `Pedals` axis, `Right Stick` Twin-Stick (VO4), analog `Stick`, and `Aim` + `Trigger` + `Fog / Reload` (Brave Firefighters / Planet Harriers).
  - **Flycast / Dolphin Triforce / Model 2 / Model 3:** `Coin`, `Start`, `Test`, `Service`, steering wheel with D-Pad fallback, separate pedals, sequential/H-gate shifters, and Lightguns P1/P2.
  - **Hypseus Singe / Wii / Touch / Keyboards:** `P2 Coin`, `P2 Start`, Lightgun + Pointer, Wii IR, stylus touch pens (`Pico`, `BEENA`, `Game.com`), and full physical keyboards (`X68000`, `FM Towns`, `MSX`, `DOSBox`, `Dreamcast`).
- **Core Pickers in *Config → Cores* (`Config.cs`, `CorePickerUIData.cs`, `MainForm.VSystem.cs`):**
  - **Arcade:** `MAME`, `Flycast`, `Hollycast`, `Supermodel`, `Keisho`, `HypseusSinge`.
  - **DOS:** `DOSBoxPure`, `DOSBoxPure3D`, `DOSBox` | **MSX:** `BlueMSX`, `MSXHawk`.
- **Zero-Copy Routing in `Database.cs` and `RomLoader.cs`:** automatic detection of new extensions and archived files (`.zip`/`.7z`) without loading massive disc images (`.mmi`, `.vhd`, `.iso`, `.rvz`) into RAM.

---

## 5. Upstream Credits & Code Provenance

**BizHawk Ekuzodia** integrates and builds upon world-class open-source emulator projects:

- **BizHawk:** TASEmulators/BizHawk (GPL-2.0 / MIT) — TASEmulators team, adelikat, casualhacks, Ilari, zeromus, feos, and the TAS community.
- **MAME:** mamedev/mame (GPL-2.0+ / BSD-3-Clause) — Nicola Salmoria, Aaron Giles, cuavas, R. Belmont, Vas Crabb, and MAME developers.
- **Flycast:** flyinghead/flycast (GPL-2.0) — flyinghead and Flycast/reicast contributors (Sega Dreamcast / NAOMI / NAOMI 2 / Atomiswave / System SP).
- **Hollycast:** nexus382/Hollycast (GPL-2.0) — nexus382, flyinghead (Sega Hikaru, Valkyrie GPU, MIE).
- **Dolphin:** dolphin-emu/dolphin & libretro/dolphin (GPL-2.0+) — Dolphin team, ector, degasus, libretro (GameCube, Wii, and Arcade Triforce).
- **Keisho:** Keisho-Emu/Keisho (GPL-3.0) — Keisho-Emu, ElSemi (Model 2), Musashi 68k, YM7101/ymfm, SDL.
- **Supermodel:** Bart Trzynadlowski, Nik Henson, Ian Curtis, Harry Tuttle, Spindizzi (GPL-3.0) — Sega Model 3 Arcade Emulator.
- **DOSBox Pure & Pure 3D:** Bernhard Schelling (schellingb/dosbox-pure, GPL-2.0) — MS-DOS, 3dfx Voodoo Glide, Pentium Dynarec.
- **EKA2L1:** pent0, WizzardSK, Carlos (Play-Emu/EKA2L1, WizzardSK/eka2l1-libretro, GPL-2.0) — Nokia N-Gage & Symbian OS.
- **Zeebx:** ZeebxTeam/zeebx-emu (GPL-3.0 / MIT) — Zeebx Team, Tuxality, Henrique Silva (Qualcomm BREW 4.0.2 / Zeebo).
- **Hypseus Singe:** Reznnate, DirtBagXon, Matt Ownby, Scott Duensing (Reznnate/hypseushw, GPL-2.0) — LaserDisc Arcade Daphne & Singe Lua.
- **blueMSX & C-BIOS:** Daniel Vik, NYYRIKKI (GPL-2.0), and C-BIOS Association (C-BIOS MSX2/MSX2+).
- **PX68k:** hissorii, Pu-ri-n, libretro (GPL-2.0) — Sharp X68000 / keropi.
- **PicoDrive:** notaz, MAME Team, Dave (BSD-like) — Sega Pico & Mega Drive.
- **Playdia:** AloysHF (AloysHF/PlaydiaEmu, MIT / GPL) — Bandai Playdia Quick Interactive System.
- **v-bear:** PSGM Romhacking (PSGM-Romhacking/v-bear, GPL-3.0) — Funtech Super A'Can.
- **ares:** Near, Luke Usher, and ares contributors (ISC) — Pioneer LaserActive PAC-S1/PAC-N1.
- **Caprice32:** Colin Phipps, Ulrich Doewich, dantoine (GPL-2.0) — Amstrad GX4000 / CPC.
- **Geartowns:** Ignacio Sanchez (GPL-3.0) — Fujitsu FM Towns Marty.
- **UAE:** Toni Wilen, Frode Solheim (FS-UAE), TASEmulators (GPL-2.0) — Amiga A1200 WHDLoad.
