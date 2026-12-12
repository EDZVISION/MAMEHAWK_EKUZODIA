<p align="center">
  <img src="assets/bizhawk-ekuzodia-logo.png" alt="BizHawk Ekuzodia — Exódia Redondo" width="120" style="vertical-align: middle; margin-right: 16px; border-radius: 50%;" />
  <img src="assets/bizhawk-ekuzodia-title.png" alt="BizHawk Ekuzodia — Estilo Yu-Gi-Oh!" width="340" style="vertical-align: middle;" />
</p>

<p align="center">
  <strong>Português (Brasil)</strong> | <a href="README.md">English Version (README.md)</a>
</p>

# LEIA-ME — BizHawk Ekuzodia: Mudanças em Relação ao BizHawk Original [r37]

O **BizHawk Ekuzodia** (`EmuHawk.exe`) estende o `TASEmulators/BizHawk` (`master`)
com atualização completa do MAME Waterbox, novos núcleos determinísticos (`.wbx.zst`),
novas DLLs nativas OpenGL/Win64 (`.dll`), suporte estendido de formatos em `RomLoader`/`Database`
e revisão completa de entradas (volantes, pedais, marchas, lightguns, canetas e teclados).

---

## 1. MAME Waterbox (`dll/libmamearcade.wbx.zst`) — 0.252 → MAME `master` (`master`)

- **Atualização da base C++ e toolchain:** sysroot Waterbox (`musl`, `libcxx`, `emulibc`,
  `libco` + SDL2 `2.30.11` headless estático) compilado com Clang 18 e pacote Windows
  compilado com **.NET 10 SDK** (`Dist/BuildRelease.sh -p:RunStyleCop=false`).
- **Ponte determinística & shims C++20:** ajuste no `sound_manager` (`SOUND_DISABLE_THREADING`
  + `m_record_buffer`), remoção de futex/threads em Asio/bx/http, `SDL_HINT_NO_SIGNAL_HANDLERS`,
  entropia determinística (`0x5eed1234u`, `XML_POOR_ENTROPY`), correções de `drcbex64`/`asmjit`,
  `exports.cpp`, `osdobj_common.cpp`, `osdlib_unix.cpp` e `MAME.IVideoProvider.cs`.
- **Banco e filtro de drivers:** `gamedb/mame_machines.txt` atualizado com **+49.678 máquinas** (100% Arcade + 100% tvgames/ + 100% handheld/); filtro estrito remove somente máquinas com Graphic + Color + Sound + Protection todos Preliminary.
- **Drivers extras com auto-BIOS e rotas diretas:**
  - **Apple Bandai Pippin** (`apple/pippin.cpp`): ATIVADO — `.pippin`/`.chd`/`.cue`/`.iso` via `-cdrom` e `Firmware/pippin.zip`.
  - **Philips CD-i** (`philips/cdi.cpp`): ATIVADO — `cdimono1`/`cdimono2`/`cdi490a`/`cdi910` (`.cdimono`/`.chd`, `Firmware/cdimono1.zip`).
  - **Monon Color** (`misc/monon_color.cpp`): ATIVADO — cartuchos `.monon`/`.bin` via `-cart` (`Firmware/mononcol.zip`).
  - **Sega Advanced Pico BEENA / Car Beena / TV Ocha-Ken** (`sega/sega_beena.cpp`): ATIVADO — canetas duplas 256×256 (`AddXYPair`), páginas 0..6, volante Car Beena, botões + `-card` e auto-BIOS `beena.zip`/`tvochken.zip`.
  - **VTech V.Smile & V.Smile Motion** (`vtech/vsmile.cpp`): ATIVADO — `.vsm`/`.vsmm`/`.bin`/`.zip` via `-cart` com `vsmile.zip`/`vsmilem.zip`.
  - **Tiger Game.com** (`tiger/gamecom.cpp`): ATIVADO — `.tgc`/`.zip`/`.7z` em `-cart1`/`-cart2` (`gamecom.zip`) e tela tátil 13×10 mapeada em `Touch` + `Touch X/Y`.
- **Artwork externa no Waterbox VFS (`MAME/artwork/`):** ativada via `-artpath MAME/artwork` com injeção automática de `.zip` ou `.lay`/`.png`/`.svg`.

---

## 2. Novos Núcleos e Extensões Waterbox Determinísticos

Diferente do BizHawk original, os sistemas habilitados executam na sandbox Waterbox (savestates, rewind e TAS):

- **Sega Pico (`dll/picodrive.wbx.zst`):** `VSystemID.Raw.Pico` no `PicoDrive` com caneta 320×224 (`AddXYPair`), modo Storyware/Tablet, páginas 0..6 e `.pico`/`.md`/`.bin`.
- **Sharp X68000 (`dll/px68k.wbx.zst`):** `VSystemID.Raw.X68000` (`PX68k.cs`) com `Main RAM`/`SRAM`/`GVRAM`/`TVRAM`, teclado 60 teclas, mouse, 2 joysticks e `.dim`/`.hdm`/`.2hd`/`.dup`/`.88d`/`.cmd`/`.xdf`/`.m3u` (`Firmware/keropi/`).
- **MSX / MSX2 / MSX2+ / MSXturboR (`dll/bluemsx.wbx.zst`):** `BlueMSX.cs` em *Config → Cores → MSX*, `Main RAM`, `MSXCartMapper`, heurística Z80 SCC 64 KB, `.mx2`, teclado 61 teclas e C-BIOS MSX2/MSX2+ embutida (`Firmware/bluemsx/`).
- **Amiga WHDLoad (UAE Waterbox):** `UAE.cs` estendido para `.lha`/`.hdf`/`.hdz` em A1200 + 8 MB Fast RAM com `WHDLoad.hdf`/`WHDSaves.hdf` (`Firmware/amiga/`) e Kickstarts via `RASystem.lha`.
- **Pokémon Mini (`dll/pokemini.wbx.zst`):** `VSystemID.Raw.PokeMini` (`PokeMini.cs`) para cartuchos `.min` com botão `Power` e sensor `Shake`.
- **Bandai Playdia (`dll/playdia.wbx.zst`):** `VSystemID.Raw.Playdia` (`Playdia.cs`, Rust `AloysHF/PlaydiaEmu`) para `.playdia`/`.cue`/`.iso`/`.chd`/`.zip` com controle IR QIS.
- **Super A'Can (`dll/vbear.wbx.zst`):** `VSystemID.Raw.SuperACan` (`SuperACan.cs`, Rust `PSGM-Romhacking/v-bear`) para `.can`/`.acan`/`.sac`/`.zip` com controles 2×6 botões (`Firmware/supracan/`).
- **Pioneer LaserActive (`dll/laseractive.wbx.zst`):** `VSystemID.Raw.LaserActive` (`LaserActive.cs`, `ares-emulator/ares` + `ares_la_bridge.cpp`) com **Host Streaming 64-bit (`OnHostReadMmi`)** para discos `.mmi`/`.ld` de 30+ GB direto do SSD (`Firmware/laseractive/`).
- **Amstrad GX4000 (`dll/cap32.wbx.zst`):** `VSystemID.Raw.GX4000` (`Cap32GX4000.cs`, Caprice32 em ASIC `6128+`) para `.cpr` com BIOS embutida.
- **Fujitsu FM Towns / Marty (`dll/geartowns.wbx.zst`):** `VSystemID.Raw.FMTowns` (`Geartowns.cs`) para `.fmt`/`.fdi`/`.hdi`/`.cue`/`.chd`/`.iso` com gamepad 6 botões, mouse e teclado (`Firmware/geartowns/`).
- **DOSBox Pure MS-DOS (`dll/dosbox-pure.wbx.zst`):** `DOSBoxPure.cs` (`DISABLE_DYNAREC=1`, mono-thread, RTC determinístico) para `.dosz`/`.zip`/`.dos` em *Config → Cores → DOS*.

---

## 3. Novos Núcleos Nativos Windows x64 (`NativeLibretroCore.cs` + OpenGL Core 3.3+)

Infraestrutura inédita (`NativeLibretroCore.cs`) adicionada ao BizHawk com renderização OpenGL Core 3.3+,
savestates, teclado completo, triggers analógicos, mouse, Lightgun e Pointer:

- **Flycast (`dll/flycast_libretro.dll`):** `flyinghead/flycast` para Dreamcast (`.gdi`/`.cdi`/`.chd`, BIOS HLE padrão) + **NAOMI / NAOMI 2 / Atomiswave / System SP** (`.zip`/`.7z`/`.lst`/`.dat` em *Config → Cores → Arcade*, BIOS em `Firmware/dc/`).
- **Hollycast — Sega Hikaru (`dll/hollycast_libretro.dll`):** compilado de `nexus382/Hollycast` (MSYS2 MINGW64, OpenGL 3.3+ Valkyrie) exclusivamente para Sega Hikaru (`airtrix`, `braveff`, `pharrier`, `von4`, `sgnascar`, `swracer`). Exige `hikaru.zip` e `mie.zip` em `Firmware/dc/`.
- **Dolphin (`dll/dolphin_libretro.dll`):** GameCube, Wii e **Arcade Triforce** (detecção `boot.id` `BTID` + `SP1=6`), `Firmware/dolphin-emu/Sys/`, Wiimote IR e opção de BIOS real `IPL.bin` / `segaboot.gcm`.
- **EKA2L1 (`dll/eka2l1_libretro.dll`):** `VSystemID.Raw.NGage` (`WizzardSK/eka2l1-libretro`) para `.n-gage`/`.sis`/`.sisx`/`.eka2l1` com keypad completo (`Firmware/eka2l1/firmware/`).
- **Zeebx (`dll/zeebx_libretro.dll`):** `VSystemID.Raw.Zeebo` (`ZeebxTeam/zeebx-emu` Rust MSVC + BREW 4.0.2 nativo) com scanner de Central Directory para `.zip`/`.7z`/`.mod`/`.mif` e `Z-Pad` + `Boomerang`.
- **Hypseus Singe (`dll/hypseushw_libretro.dll`):** LaserDisc Arcade & Singe Lua (`.daphne`/`.singe`/`.lframe`/`.bat`/`.txt`) em *Config → Cores → Arcade*.
- **Supermodel (`dll/supermodel_libretro.dll`):** Sega Model 3 (`trzy/Supermodel`, New3D/Legacy3D, `Firmware/supermodel/Games.xml`) em *Config → Cores → Arcade*.
- **Keisho (`dll/keisho_libretro.dll`):** Sega Model 2 exclusivamente via `Keisho-Emu/Keisho` MSVC x64 + ponte C++20 `keisho_libretro.cpp` (`Firmware/keisho/games.xml`).
- **DOSBox Pure 3D (`dll/dosbox_pure_libretro.dll`):** Pentium JIT (`C_DYNREC=1`) + **3dfx Voodoo 12 MB** para Win95/98 (`.vhd`/`.dos3d`/`.img`/`.iso`) em *Config → Cores → DOS*.

---

## 4. Revisão Geral de Entradas, Menus e Carregamento no BizHawk

- **Controles revisados em todos os sistemas:**
  - **Sega Hikaru (Hollycast):** `Insert Card`, `Coin`, `Start`, `Test`, `Service`, marchas travadas `Gear 1..4` + `Neutral` (NASCAR), `Accel`/`Brake` + eixo `Pedals`, `Right Stick` Twin-Stick (VO4), `Stick` analógico e mira `Aim` + `Trigger` + `Fog / Reload` (Brave Firefighters / Planet Harriers).
  - **Flycast / Dolphin Triforce / Model 2 / Model 3:** `Coin`, `Start`, `Test`, `Service`, volante com fallback de D-Pad, pedais separados, marchas sequenciais/H-gate e pistolas Lightgun P1/P2.
  - **Hypseus Singe / Wii / Touch / Teclados:** `P2 Coin`, `P2 Start`, Lightgun + Pointer, Wii IR, canetas tátil (`Pico`, `BEENA`, `Game.com`) e teclados completos (`X68000`, `FM Towns`, `MSX`, `DOSBox`, `Dreamcast`).
- **Seletores em *Config → Cores* (`Config.cs`, `CorePickerUIData.cs`, `MainForm.VSystem.cs`):**
  - **Arcade:** `MAME`, `Flycast`, `Hollycast`, `Supermodel`, `Keisho`, `HypseusSinge`.
  - **DOS:** `DOSBoxPure`, `DOSBoxPure3D`, `DOSBox` | **MSX:** `BlueMSX`, `MSXHawk`.
- **Roteamento zero-copy em `Database.cs` e `RomLoader.cs`:** reconhecimento automático de novas extensões e arquivos `.zip`/`.7z` sem carregar imagens gigantes (`.mmi`, `.vhd`, `.iso`, `.rvz`) na RAM.

---

## 5. Créditos e Origem dos Códigos e Projetos Upstream

O **BizHawk Ekuzodia** integra e estende códigos de emuladores e projetos de código aberto de padrão mundial:

- **BizHawk:** TASEmulators/BizHawk (GPL-2.0 / MIT) — equipe TASEmulators, adelikat, casualhacks, Ilari, zeromus, feos e comunidade TAS.
- **MAME:** mamedev/mame (GPL-2.0+ / BSD-3-Clause) — Nicola Salmoria, Aaron Giles, cuavas, R. Belmont, Vas Crabb e desenvolvedores MAME.
- **Flycast:** flyinghead/flycast (GPL-2.0) — flyinghead e colaboradores Flycast/reicast (Sega Dreamcast / NAOMI / NAOMI 2 / Atomiswave / System SP).
- **Hollycast:** nexus382/Hollycast (GPL-2.0) — nexus382, flyinghead (Sega Hikaru, Valkyrie GPU, MIE).
- **Dolphin:** dolphin-emu/dolphin e libretro/dolphin (GPL-2.0+) — Equipe Dolphin, ector, degasus, libretro (GameCube, Wii e Arcade Triforce).
- **Keisho:** Keisho-Emu/Keisho (GPL-3.0) — Keisho-Emu, ElSemi (Model 2), Musashi 68k, YM7101/ymfm, SDL.
- **Supermodel:** Bart Trzynadlowski, Nik Henson, Ian Curtis, Harry Tuttle, Spindizzi (GPL-3.0) — Sega Model 3 Arcade Emulator.
- **DOSBox Pure & Pure 3D:** Bernhard Schelling (schellingb/dosbox-pure, GPL-2.0) — MS-DOS, 3dfx Voodoo Glide, Pentium Dynarec.
- **EKA2L1:** pent0, WizzardSK, Carlos (Play-Emu/EKA2L1, WizzardSK/eka2l1-libretro, GPL-2.0) — Nokia N-Gage & Symbian OS.
- **Zeebx:** ZeebxTeam/zeebx-emu (GPL-3.0 / MIT) — Zeebx Team, Tuxality, Henrique Silva (Qualcomm BREW 4.0.2 / Zeebo).
- **Hypseus Singe:** Reznnate, DirtBagXon, Matt Ownby, Scott Duensing (Reznnate/hypseushw, GPL-2.0) — LaserDisc Arcade Daphne & Singe Lua.
- **blueMSX & C-BIOS:** Daniel Vik, NYYRIKKI (GPL-2.0) e C-BIOS Association (C-BIOS MSX2/MSX2+).
- **PX68k:** hissorii, Pu-ri-n, libretro (GPL-2.0) — Sharp X68000 / keropi.
- **PicoDrive:** notaz, MAME Team, Dave (BSD-like) — Sega Pico & Mega Drive.
- **Playdia:** AloysHF (AloysHF/PlaydiaEmu, MIT / GPL) — Bandai Playdia Quick Interactive System.
- **v-bear:** PSGM Romhacking (PSGM-Romhacking/v-bear, GPL-3.0) — Funtech Super A'Can.
- **ares:** Near, Luke Usher e colaboradores ares (ISC) — Pioneer LaserActive PAC-S1/PAC-N1.
- **Caprice32:** Colin Phipps, Ulrich Doewich, dantoine (GPL-2.0) — Amstrad GX4000 / CPC.
- **Geartowns:** Ignacio Sanchez (GPL-3.0) — Fujitsu FM Towns Marty.
- **UAE:** Toni Wilen, Frode Solheim (FS-UAE), TASEmulators (GPL-2.0) — Amiga A1200 WHDLoad.
