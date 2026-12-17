# Dragon Ball Zenkai Battle Royale: static recompilation workspace

<img width="500" height="226" alt="image" src="https://github.com/user-attachments/assets/550194f8-5a22-4d16-92bf-082757eac2cf" />

Target: **Dragon Ball Zenkai Battle Royale v3.26.01 (2017-12-25)**, Namco System 357 (PS3-based arcade board).
Goal: turn the PS3 PPU/SPU code into a native Windows x64 executable with **ps3recomp**.

## Layout

| Path | What it is |
|---|---|
| `Dragon Ball Zenkai Battle Royale (...)[TP]/` | Original game dump (`dev_hdd0`, `dev_hdd1`, `dev_usb000`). Never modify it. |
| `work/elf/` | Decrypted binaries: `game.elf` (v26.01, the main target), `game_bak.elf` (previous build), `EBOOT.elf` (boot stub), `prx/*.prx` (49 per-character modules). Encrypted originals are in `encrypted/` and `prx_encrypted/`. |
| `work/analysis/` | ps3recomp stage-1 output for `game.elf`: functions, image, loader and imports JSON. |
| `ps3recomp/` | ps3recomp source (git clone), with `.venv/` Python env and `build/ps3recomp_runtime.lib` built with clang-cl. |
| `reference/XenonRecomp/` | Xbox 360 PPC recompiler, kept for reference on lifting patterns. |
| `tools/rpcs3/` | RPCS3 (portable, firmware 4.93 installed). Used for decryption and as the behaviour reference. |
| `tools/ghidra_12.2_PUBLIC/` | Ghidra (pinned to Temurin JDK 21). Run `ghidraRun.bat`. |
| `tools/ps3recomp-sdk/` | Prebuilt ps3recomp v0.20.0 SDK bundle (alternative to the source build). |
| `tools/teknoparrot/` | TeknoParrot installer 2.0.0.11 (not run yet: it's an interactive GUI installer). |
| `tools/firmware/` | Official Sony PS3 firmware 4.93 PUP. |
| `scripts/devenv.cmd` | Loads MSVC x64 + LLVM clang-cl + env vars (`PS3RECOMP_DIR`, `RPCS3_DIR`, `GHIDRA_DIR`, `JAVA_HOME`). |
| `scripts/build_runtime.cmd` | Configures and builds the ps3recomp runtime (Ninja, clang-cl, Release). |

## Installed toolchain

Visual Studio 2026 Community (MSVC), LLVM 23 (clang-cl), CMake 4.3, Ninja 1.13, Python 3.14 (venv: capstone, pycryptodome, construct),
Temurin JDK 21, Ghidra 12.2, ImHex, 7-Zip, VC++ 2015+ redists (x64/x86), DirectX June 2010 runtime, RPCS3 0.0.44-20683.

## What the first pass found (`game.elf`)

- Two load segments: code at `0x10000` (15.2 MB) and data at `0xF50000`. Entry OPD `0xF71B78`, TOC `0xFCEE08`.
- **33,243 functions** (43,604 OPD entries).
- **528 imports across 70 libraries.** The ones that drive the work:
  - `cellSpurs` (35) + `cellFiber`: SPU job system. The embedded SPU images need extracting and lifting.
  - `cellGcmSys` (26): RSX graphics through ps3recomp's D3D12 backend.
  - `cellUsbd` (12) + `sys_io`: **arcade I/O**. The Namco USIO board (buttons, coins, card reader) talks over USB. It needs a custom HLE device that maps to keyboard/pad. `dev_hdd1/caches/usiobackup.bin` belongs to it.
  - `sys_net`, `cellHttp`, `cellSsl`, `sceNp`, `cellNetCtl`: network/ALL.Net. Stub these so the game runs offline.
  - `cellAtrac`, `cellAudio`, `libvdec`: audio and video (ATRAC3plus music, movies).
  - The 49 `_NN_<character>` libraries are the game's own PRX modules (`work/elf/prx`). Lift them too (`tools/lift_prx.py`).

## Next steps

1. **Analysis**: import `work/elf/game.elf` into Ghidra (language PowerPC:BE:64 Cell / default), and use `ps3recomp/tools/ghidra/ExportAnalysisJson.java` to feed names back.
2. **Lift**:
   ```bat
   call scripts\devenv.cmd
   cd ps3recomp
   .venv\Scripts\python tools\ppu_lifter.py ..\work\elf\game.elf --functions ..\work\analysis\game.functions.json --hle-stubs ..\work\analysis\game.imports.json --output ..\port\recompiled
   .venv\Scripts\python tools\gen_hle_nids.py --all --out ..\port\recompiled\ppu_hle_nids.cpp
   ```
3. **Port project**: copy `ps3recomp/templates/project` to `port/`, point `RECOMP_DIR` at `port/recompiled`, then `cmake -B build -G Ninja -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl`.
4. **Arcade layer**: write USIO (`cellUsbd`) device emulation, stub out the network/ALL.Net checks, and map `dev_hdd0`/`dev_hdd1`/`dev_usb000` in cellFs.
5. **Reference runs**: compare behaviour against RPCS3 (or TeknoParrot's System 357 support) whenever recompiled code diverges.

Docs to read first: `ps3recomp/docs/GAME_PORTING_GUIDE.md`, `docs/TOOLS.md`, `docs/SPU_LIFTER.md`, `docs/CUSTOM_MODULES.md`.
