# BO6502 · miniVIC Emulator – instructions for Claude

Web emulator (TypeScript + Vite, no runtime dependencies) of three 65C02 machines by Boogs77:
- **BO6502**: modular computer on a 39-pin backplane — https://github.com/Boogs77/BO6502_65C02-based_modular_computer
- **miniVIC**: the compact version for games — games in https://github.com/Boogs77/miniVIC_games
- **Arcade6502**: the miniVIC cabinet without a keyboard (hardware `../arcade_65c02`, BIOS `../Arcade BIOS`,
  github.com/Boogs77/arcade_bios; how it works: `../Arcade BIOS/ARCADE.md`)

Repository: https://github.com/Boogs77/BO6502-miniVIC-emulator
Online (GitHub Pages, automatic deploy on every push to main): https://boogs77.github.io/BO6502-miniVIC-emulator/

## Language and style
- **Everything in the project is in English**: user interface, code comments, test and script messages,
  workflows, skills, README, commit messages, this file. Do not add Italian text anywhere in the repository.
- Talk to the user in **Italian** (their language) in the conversation.
- README and commit messages in the style of the Boogs77 repositories (sections with emoji, `---` separators,
  signature *Created by Boogs77 - 2026*).
- Code: small classes, a header comment in every file explaining what it emulates and how; no npm runtime dependencies.
- `tsconfig` has `erasableSyntaxOnly`: **no `enum` and no parameter properties** (`constructor(private x)`);
  `noUnusedLocals/Parameters` are on.

## Commands
| Command | What it does |
| :--- | :--- |
| `npm run dev` | development server (http://localhost:5173) |
| `npm run build` | typecheck + static build in `dist/` (relative base, works on GitHub Pages) |
| `npm run typecheck` | `tsc --noEmit` only |
| `npm test` | Node tests (esbuild): CPU, chips, full system; `npm test -- minivic` to filter |

The tests write screenshots to `tests/out/*.png` (ignored by git): **look at them** when you touch the video.
Klaus Dormann's CPU suites (GPL) are downloaded automatically into `tests/fixtures/klaus/` (ignored by git).

## Structure
```
src/                    every file starts with a header comment on what it emulates and how (read it there)
public/roms/minivic.bin miniVIC BIOS 24.10.26 (WozMon + MS BASIC 1977 + SD menu), 'std' in the BIOS selector
public/roms/minivic_keybsd.bin  BIOS 27.10.26 KEYB/SD ('keybsd', **default**): extended keyboard, SDSC v1/v2 + SDHC,
                        sector read/write ($FD18-$FD21). Copied by scripts/sync-bios.mjs from bin/boogs.bin of
                        github.com/Boogs77/miniVIC_bios (local copy ../miniVIC BIOS)
public/roms/arcade.bin  Arcade BIOS ('arcade', default BIOS of the Arcade6502), copied by scripts/sync-bios.mjs from
                        bin/arcade.bin of ../Arcade BIOS (or of github.com/Boogs77/arcade_bios with --github)
public/sd_arcade.img.gz default SD of the Arcade6502: sd_arcade.img of bo6502-SDbuilder (update_sd.py --mode arcade):
                        cabinet games, Jukebox and songs, arcade catalog read by the front-end
public/sd_full.img.gz   **default SD**: sd_full.img of bo6502-SDbuilder (update_sd.py --mode full: games, MiniVIC Apps,
                        songs, sample documents at $00800000), gzipped by scripts/pack-sd-full.mjs, unpacked in the browser
public/games/*.bin      miniVIC games (loaded at $0FD0, started at $1000)
public/sd.img           default SD, copied here by ../bo6502-SDbuilder/update_sd.py (same image as the real card:
                        games in alphabetical order, then songs): the "Games SD" button and the fallback when
                        sd_full.img.gz is missing; without it, loadGamesSd builds the SD from GAMES.
                        Do not edit it here: the SD online must stay identical to the one bo6502-SDbuilder generates
public/apps/*.bin       MiniVIC Apps (github.com/Boogs77/miniVIC_apps, local ../MiniVIC Apps): loaded at $0FD0, started at
                        $1000, need the KEYB/SD BIOS (the Apps panel switches to it). jukebox.bin uses the joystick (JOYSTICK_APPS in Emulator.ts). Sync: node scripts/sync-apps.mjs
                        [--check] [--github] [--prune]; titles, type and description from the README table
public/songs/*.bin      the songs on that SD (loaded at $1000), copied by update_sd.py from bo6502-SDbuilder/songs
public/demos/*.bin      board demos (sources in tests/fixtures/asm, assembled with vasm)
scripts/sync-games.mjs  games sync from miniVIC_games
scripts/sync-apps.mjs   apps sync from miniVIC_apps
scripts/sync-music.mjs  song list of the Music panel (src/machines/music.ts) from the README of miniVIC_music
.github/workflows/      pages.yml (build and deploy on GitHub Pages), sync-games.yml (daily games and BIOS sync)
.claude/                settings.json (SessionStart hook), skills/sync-minivic-games
tests/                  run.mjs (runner), cpu/devices/displays/games/apps/minivic/arcade/serial.test.ts, helpers.ts
_old/                   old emulator (not in git)
```

## Games: sync with miniVIC_games
- The games in `public/games` and the (generated) list `src/machines/games.ts` come from the `miniVIC_games`
  project (local folder `../MiniVIC Games` or GitHub). Script: `node scripts/sync-games.mjs [--check] [--github] [--prune]`.
- Project skill **`sync-minivic-games`** (`.claude/skills/`): checks, syncs, verifies the title screens, publishes.
- `SessionStart` hook (`.claude/settings.json`): at startup it warns if there are games to sync.
- `.github/workflows/sync-games.yml` workflow: every day it syncs from GitHub, tests, commits and republishes Pages.
  The same workflow also syncs the KEYB/SD BIOS from github.com/Boogs77/miniVIC_bios (`sync-bios.mjs --github`)
  and runs the bios, minivic and games tests when it changed, and the apps of github.com/Boogs77/miniVIC_apps
  (`sync-apps.mjs --github`, then the apps test), and the song list of github.com/Boogs77/miniVIC_music
  (`sync-music.mjs --github`, then the music test).
- Titles and player counts come from the table in the games README; do not edit `games.ts` by hand.

## The two machines
Shared hardware: W65C02S, 32 KB RAM `$0000-$7FFF`, 32 KB ROM `$8000-$FFFF` (with the I/O pages
`$B000-$DFFF` excluded, like the multi ROM with J-CS3/4/5 on VCC), VDU, serial, keyboard, joysticks, SD, audio.

| Board | Chip | BO6502 | miniVIC |
| :--- | :--- | :--- | :--- |
| VDU | TMS9918A (A0: 0 data, 1 registers/status) | `$B000`, INT → **IRQ** | `$B000`, INT → **NMI** |
| Serial I/O | W65C51 (`$x000` data, `+1` status, `+2` command, `+3` control) | `$C000` | `$C000` |
| KEYb | W65C22 + PS/2 (port A = scancode, CA1 = KB_INT) | `$D180` | `$D180` |
| Joystick | W65C22 (PA = P1, PB = P2, active low) | `$D1A0` | `$D580` |
| SD Card | W65C22 (PA1 MISO, PA2 MOSI, PA3 SCK, PA4 CS) | `$D1B0` | `$DD80` |
| Audio | 2x AY-3-8910 (+0 latch, +1 write, +2 read; A2: 0 right, 1 left) | `$D1C0` | `$D380` |
| Big LCD | W65C22 + T6963C 160x128 (PB data; PA0 /RD, PA1 /WR, PA2 /CE, PA3 C/D, PA4 /HALT, PA5 /RST) | `$D190` | — |
| Legacy LCD | W65C22 + HD44780 16x2, decodes the whole `$Dxxx` page (off by default) | `$D000` | — |
| LED test | W65C22, 16 LEDs (PA, PB; lit = output at 1), decodes the whole `$Dxxx` page (off by default) | `$D000` | — |

- The BO6502 is configurable in the rack (boards, addresses, INT line, 0.5/1/2 MHz clock) **only with the machine off**; the miniVIC and the Arcade6502 are fixed.
- Joystick: bit 0 up, 1 down, 2 left, 3 right, 4 button 1, 5 button 2 (0 = pressed on the pins).
- PSG clock = CPU clock (1 MHz: period = 1,000,000 / (16 × f)).
- BO6502 audio (confirmed 2026-11-27, rev. 03): two boards with one AY each, right `$D1C0`, left `$D1C4`; latch +0,
  write +1, **read +2**, other accesses do nothing. Same circuit on the miniVIC (schematic v41) and the Arcade6502;
  `AudioBoard` follows it. Source: AUDIO module README of the hardware repository.
- Legacy LCD: '4bit' wiring = BIOS `lcd.s` (PB0-3 → DB4-7, PB4 RS, PB5 RW, PB6 E); '8bit' = LCD_KEYb board
  README (PB data, RS/RW/E on PA5/PA6/PA7, Ben Eater style guess). The keyboard part of that board is not emulated.
- Bus: with overlapping boards the first one in rack order answers (`BO6502_BOARD_ORDER`); the rack shows the conflict.
- Big LCD: the T6963 RAM is random at power-on (`Board.powerOn()`), like on the real display.
- RAM at power-on: **cleared by default** (like `minivic.js`), "random" option in the Rack panel.
  Reason (2026-10-23): some games read variables before initialising them, because they enable the VDP INT
  while the F flag is already set (the BIOS never reads the status) and the NMI fires immediately:
  `centipede.asm` (RESET writes R1=$E6 before TITLE clears `QGO` $79 -> random queue, black screen),
  `the_warriors.asm` (`SAT_BUFFER` $0260 copied by the NMI before being written), `asteroids.asm` (`WAVE` $91).
  To report/fix in the games (the user asked not to fix them for now): initialise the NMI variables
  (or read VREG) before enabling the INT.

## Arcade6502 (built 2026-11-13)
- Profile `arcade`: the miniVIC boards and addresses **without the keyboard**; joystick option `'arcade'` = 8 inputs per
  port (bit 6 button 3, bit 7 START); SD option `'arcade'` = cabinet switches on the SD VIA port A (`$DD81`, active low):
  bit 0 TEST, 5 SERVICE, 6 COIN 1, 7 COIN 2 (`SdCardBoard.setSwitches`). Source: schematic `Arcade6502.sch`.
- Own BIOS setting (`settings.arcadeBios`, default `'arcade'`) and default SD (`sd_arcade.img.gz`): switching to or from
  the Arcade6502 reloads BIOS and, if a bundled SD is in the slot (`Emulator.sdDefault`), the SD.
- Keys always on the control panels (no keyboard): extra keys C/H = button 3, 1/Enter and 2 = START, 5/6 = COIN,
  9 = SERVICE, 0 = TEST; `JOY_COIN` (0x100) is a UI bit routed to the SD switches. Gamepad: A B X = 1 2 3, Start, Back = COIN.
- Games and Jukebox loaded straight into RAM with the Arcade BIOS start through `JT_INIT_CRT` ($FD09, return address
  = entry - 1 on the stack), like the front-end, after the SD has been idle for 30 frames. Test: `tests/arcade.test.ts`.
- Coin/start and button 3 are not used by the games yet (later, user's decision 2026-11-13).

## miniVIC BIOS (source: github.com/Boogs77/miniVIC_bios, local copy `../miniVIC BIOS`)
- Two images, chosen in Media → ROM (setting `bios`, default `'keybsd'`): changing it rebuilds the machine with the
  same SD and powers it on again. KEYB/SD (project `../miniVIC BIOS`, doc `KEYB_SD.md`) keeps the jump table
  `$FD00-$FD15` and adds `$FD18` read sector, `$FD1B` write sector (`SD_LBA` $0316-$0319), `$FD1E` SD init
  (A = card type), `$FD21` keyboard mode. Update it with `node scripts/sync-bios.mjs` (`--check`, `--source`, `--github`); the BIOS project publishes
  it in `bin/boogs.bin` of github.com/Boogs77/miniVIC_bios.
- The standard 24.10.26 has no SD timeout: with an SDHC card (or no card) it waits forever on ACMD41, like the real one.
- SD images are extended in memory to 16 MB (document area of the MiniVIC Apps at sector 16384); writes are lost on
  reload unless the user downloads the image (user's decision 2026-10-27: no browser persistence).
- Exception (user's decision 2026-11-03): the **save area** (sectors 32768-36863, from 16 MB: game records and saved
  games, 256 zones of 16 sectors) lives outside the image in `SaveArea` (`src/devices/SaveArea.ts`), attached to the
  card, and is kept in IndexedDB by `src/app/saveStore.ts`, so it survives reloads and new default SDs. Media panel:
  export/import as `.json` (`format: "minivic-saves"`, same file as `saves.py` of bo6502-SDbuilder), clear.
  Spec shared by all the miniVIC projects (local, not in git): `../SD_SALVATAGGI.md`. Test: `tests/saves.test.ts`.
- 24.10.26 (firmware 024): the SD menu flushes the keyboard after drawing a page, so the release of A/D
  (whose F0 byte is overwritten during the slow SD read) is no longer read as a second page change.
- Vectors: RESET `$E000` (menu), NMI `$A785` → `PHA PHX PHY / JSR $0FD0 / LDA $B001 / PLY PLX PLA / RTI`,
  IRQ `$A9A3` → `JSR $0FA0` (RAM trampolines provided by the program).
- Menu: 1 WozMon (`$FE00`), 2 MS BASIC (`$8000`), 3 SD programs, 4 information.
- `CHRIN`: ACIA, then the keyboard buffer `$0400` (pointers `$0306/$0307`, flags `$0308`); the keyboard is read
  by **polling** the CA1 flag (`IFR $D18D` bit 1) — no IRQ enabled. `CHROUT` writes to the VDP (Text mode 40x24) and the ACIA.
- SD: `$DD81/$DD83` hard-wired in the BIOS. With the BO6502 (SD at `$D1B0`) the SD menu works only with a ROM
  built for that address, or by moving the SD board to `$DD80` in the rack.
- SD format (make_sd.py): program N at `(N-1)*$8000`, data at `+$1000`; directory page P in the first sector
  of block P: `"BOGS"`, version 3, program count, RUN flags, parameters (load, len, entry) at `+16+i*8`, names at `+96+i*32`.
- Loading from SD is as slow as on the real hardware (~6 s for 23 KB): it is bit-banged SPI.

## Timing
- NTSC frame: 262 lines, 59.92 Hz; cycles per line = clock / (59.922743 × 262) (≈ 63.7 at 1 MHz).
- At the end of every line the VDP draws the line; at the end of line 191 it raises F (and INT if enabled).
- Boards with `tick()` (VIA, keyboard) advance after every instruction; the audio syncs to the current cycle
  before every access to the audio board and at the end of the frame.
- In the browser the pace is set by the audio queue (~70 ms); without audio by the browser clock.

## User interface
- Top bar: machine choice (BO6502 / miniVIC / Arcade6502), POWER, RESET, Pause, speed, "Keys → Keyboard/Joystick", mute, fullscreen.
- Virtual PS/2 keyboard (US layout like the BIOS table; Shift/Ctrl/Alt/Caps latched with the mouse;
  Ins/Del/Home/End/PgUp/PgDn for compact keyboards) and two clickable
  SMS joysticks (D-pad draggable diagonally too, multi-touch). They also light up with the physical keyboard and gamepads.
- Keys mode "Keyboard": every mapped key gets preventDefault (Ctrl+S, F5, Tab, Backspace...); in fullscreen the
  Keyboard Lock API (Chromium) also passes Ctrl+W/T/N, Ctrl+Tab and F12 to the emulator.
- Physical keys in joystick mode: P1 arrows + Z/Space (1) + X (2); P2 WASD + F (1) + G (2). Gamepad API: first two pads.
- Panels: Games, Apps (MiniVIC Apps started directly, BIOS switched to KEYB/SD, keys to the keyboard), Music (starts the
  MiniVIC Jukebox, the only way to play the songs; the song list is information only), Media (ROM, .bin program, WozMon dump, SD .img, SD builder, board demos), Rack, Audio (L/R VU,
  registers and notes of the two AYs, per-channel mute), Serial ('crt' or 'ansi' layout), Debug (CPU, disassembly,
  step/frame, breakpoints, CPU/VRAM memory, VDP, VIA).

## To do
- The list of next steps is in `docs/TODO.md` (in order of priority): update it there, not here.

## Rules
- Before changing the CPU, VDP or AY run `npm test` and look at the screenshots in `tests/out/`.
- Undocumented hardware behaviour must be asked to the user, not invented: list it under "To do".
- Commit and push only when the user asks (the sync-minivic-games skill is authorised to publish games).
