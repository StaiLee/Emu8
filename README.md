<div align="center">

<img src="assets/readme-banner.svg" alt="Emu8 — CHIP-8 emulator written in Go with Ebiten v2" width="100%"/>

<p><em>Classic CHIP-8 ROMs, reborn pixel by pixel — a 4 KB virtual machine in pure Go on Ebiten.</em></p>

<p>
  <img src="https://img.shields.io/badge/Go-1.19-38BDF8?style=flat-square&logo=go&logoColor=white&labelColor=0D0D12" alt="Go 1.19"/>
  <img src="https://img.shields.io/badge/Ebiten-v2.6.0-38BDF8?style=flat-square&labelColor=0D0D12" alt="Ebiten v2.6.0"/>
  <img src="https://img.shields.io/badge/CHIP--8-4_KB_RAM-38BDF8?style=flat-square&labelColor=0D0D12" alt="CHIP-8 · 4 KB RAM"/>
  <img src="https://img.shields.io/badge/Display-64%C3%9732_%E2%86%92_640%C3%97320-38BDF8?style=flat-square&labelColor=0D0D12" alt="Display 64x32 scaled to 640x320"/>
  <img src="https://img.shields.io/badge/License-MIT-38BDF8?style=flat-square&labelColor=0D0D12" alt="License MIT"/>
</p>

**`.ch8` ROM interpreter · 4 KB RAM · 16 registers · XOR sprite graphics · 16-key hex keypad · MIT licensed**

[Overview](#sec-overview) · [Features](#sec-features) · [Architecture](#sec-arch) · [Quick Start](#sec-start) · [Keypad](#sec-keypad) · [CPU & Opcodes](#sec-opcodes) · [Previews](#sec-previews) · [Limitations](#sec-limits)

</div>

<a id="sec-overview"></a>
## 🕹️ Overview

**Emu8** is a compact [CHIP-8](https://en.wikipedia.org/wiki/CHIP-8) emulator written in **Go**, built on **[Ebiten v2](https://ebitengine.org/)** (`v2.6.0`) for window management, keyboard polling and pixel rendering. Pass a `.ch8` ROM path on the command line and it opens a **640×320** window running the program on an emulated CHIP-8 virtual machine.

CHIP-8 is the classic 1970s interpreted VM — 4 KB of RAM, sixteen 8-bit registers, a 64×32 monochrome display and two 60 Hz-style timers — and the perfect sandbox to understand fetch-decode-execute loops without low-level hardware complexity. Emu8 keeps everything readable in **two Go files**: a thin launcher (`main.go`) and the complete machine (`emul8/emul8.go`).

Six classic and test ROMs ship in `roms8/` (including `Tetris.ch8`, `octojam1title.ch8`, `Particle.ch8` and `chip8-logo.ch8`), so you can boot something immediately after building.

---
<a id="sec-features"></a>
## 🧩 Key features

Everything below maps directly to fields and functions in `emul8/emul8.go`:

| Capability | Implementation in Emu8 |
|:---|:---|
| **4 KB memory & ROM loader** | `Memory [4096]uint8`; `LoadGUI(filename)` reads the ROM with `ioutil.ReadFile` and writes its bytes starting at `Memory[512]` (`0x200`). |
| **CPU registers & program counter** | 16 registers `V [16]uint8` (`V0`–`VF`, with `VF` used as carry / collision flag), 16-bit index register `I`, `PC` initialized to **`0x200`** in `InitiateChip8()`. |
| **Call stack** | `Stack [16]uint16` and `SP` stack pointer; `2nnn` pushes `PC` and jumps, `00EE` pops and returns. |
| **Fetch–decode–execute** | `opCoding()` combines `Memory[PC]` and `Memory[PC+1]` into a 16-bit big-endian `Opcode`; `emulateOpcode()` switches on `Opcode & 0xF000`. |
| **64×32 XOR framebuffer** | `GFX [64*32]uint8` (2 048 pixels, each `0` or `1`). `DXYN` XOR-draws sprites and sets `V[0xF] = 1` on erased pixels (collision detection). |
| **Delay & sound timers** | `Delay` and `Sound` (`uint8`) decremented by 1 per tick in `timerRefresh()`; exposed to ROMs via `FX07`, `FX15` and `FX18`. |
| **16-key hex input** | `Key [16]bool` refreshed every tick by `input()` from 16 host keyboard keys; `EX9E`/`EXA1` skip on key state and `FX0A` waits for a key press. |
| **Scaled monochrome display** | `Draw()` paints each on-pixel as white and off-pixel as black on a 10×10 block; `Layout()` reports `640×320` (`64*10` by `32*10`). |
| **Bundled ROM library** | 6 ready-to-run `.ch8` binaries in `roms8/` — no downloads needed to try graphics, particles, title screens and Tetris. |

---
<a id="sec-arch"></a>
## 🗺️ Architecture & execution loop

<div align="center"><img src="assets/readme-pipeline.svg" alt="Emu8 pipeline: ROM and keypad input into CHIP-8 CPU core, GFX framebuffer and Ebiten loop" width="100%"/></div>

Emu8 plugs straight into Ebiten's game interface (`Update()`, `Draw(screen)`, `Layout()`):

1. **Boot (`main.go`)** — `main()` requires `os.Args[1]` (the ROM path; without it the process exits with `log.Fatal("roms8/file.ch8")`). It builds a fresh machine via `emul8.InitiateChip8()`, loads the ROM through `chip.LoadGUI(programName)`, sets the window size (`64*10 × 32*10`) and title (the ROM path), then hands `&chip` to `ebiten.RunGame`.
2. **Per-tick update (`Update()`)** — every Ebiten tick runs `input()` to refresh `Key[16]bool`, then `Emulation()` which fetches one opcode, executes it (`emulateOpcode()`) and calls `timerRefresh()`. When `FX0A` has no key pressed, `emulateOpcode()` returns `true` early so `PC` stays put and the instruction re-runs next tick.
3. **Frame render (`Draw()`)** — loops over the `640×320` logical screen coordinates and maps `(col/10, row/10)` into `GFX`. There is no sprite scaling library involved: each CHIP-8 pixel is literally ten pixels wide and ten pixels tall via `screen.Set`.

| File | Role |
|:---|:---|
| `main.go` | CLI entry point, ROM argument check, `InitiateChip8()`, `LoadGUI`, window setup, `ebiten.RunGame`. |
| `emul8/emul8.go` | `Chip8` struct, hex font data (`fontSet`), keypad mapping, opcode interpreter, timers, `GFX` rasterizer and Ebiten callbacks. |

---
<a id="sec-start"></a>
## ⚡ Quick start

### Prerequisites

- **Go** toolchain matching `go.mod` (`go 1.19` directive; newer Go toolchains also work).
- **Ebiten v2 system libraries** on Linux. These are the exact packages installed by `.github/workflows/ci.yml` on Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y libgl1-mesa-dev xorg-dev libasound2-dev libxxf86vm-dev pkg-config
```

On macOS or Windows, Ebiten runs natively with Go installed (on Windows cross-terminals you can run `go run .\main.go .\roms8\Tetris.ch8` as well).

### Build & vet (same checks as CI)

The repository's GitHub Actions workflow (`CI` → `Build · Vet`) runs `go build -v ./...` and `go vet ./...`:

```bash
go build -v ./...
go vet ./...
```

### Run a ROM

Pass the ROM file path as the **first positional argument** (there are no flags or config files):

```bash
# Directly with go run
go run main.go roms8/chip8-logo.ch8
go run main.go roms8/Tetris.ch8

# Or build a binary into bin/ (already covered by .gitignore)
go build -o bin/emu8 .
./bin/emu8 roms8/octojam1title.ch8
```

The window title is set to the exact ROM path you pass. Close the window to stop the emulator.

### Bundled ROMs (`roms8/`)

| ROM | Size | Run command |
|:---|---:|:---|
| `chip8-logo.ch8` | 260 B | `go run main.go roms8/chip8-logo.ch8` |
| `filter.ch8` | 198 B | `go run main.go roms8/filter.ch8` |
| `octojam1title.ch8` | 426 B | `go run main.go roms8/octojam1title.ch8` |
| `Particle.ch8` | 353 B | `go run main.go roms8/Particle.ch8` |
| `Tetris.ch8` | 494 B | `go run main.go roms8/Tetris.ch8` |
| `c8_test.ch8` | 463 B | `go run main.go roms8/c8_test.ch8` |

---
<a id="sec-keypad"></a>
## ⌨️ Keypad mapping

CHIP-8 programs expect a 4×4 hexadecimal keypad (`0`–`F`). `input()` maps host keys to `Key[0..15]` in a specific order — on a physical keyboard it forms the classic left-hand 4×4 block:

```text
   CHIP-8 logical keypad          Host keyboard keys
    ┌───┬───┬───┬───┐              ┌───┬───┬───┬───┐
    │ 1 │ 2 │ 3 │ C │              │ 1 │ 2 │ 3 │ 4 │
    ├───┼───┼───┼───┤              ├───┼───┼───┼───┤
    │ 4 │ 5 │ 6 │ D │              │ Q │ W │ E │ R │
    ├───┼───┼───┼───┤              ├───┼───┼───┼───┤
    │ 7 │ 8 │ 9 │ E │              │ A │ S │ D │ F │
    ├───┼───┼───┼───┤              ├───┼───┼───┼───┤
    │ A │ 0 │ B │ F │              │ Z │ X │ C │ V │
    └───┴───┴───┴───┘              └───┴───┴───┴───┘
```

For example, a ROM checking CHIP-8 key `0x0` reacts to your keyboard's **`X`** key, and key `0xA` reacts to **`Z`**.

---
<a id="sec-opcodes"></a>
## 🔢 Memory layout & opcode support

### Memory map

| Address range | Contents |
|:---|:---|
| `0x000`–`0x009` | First 10 bytes of `fontSet` copied by `InitiateChip8()` (the rest of the 80-byte font array stays in RAM at zero). |
| `0x00A`–`0x1FF` | Interpreter reserved area — zero-initialized. |
| `0x200`–`0xFFF` | Program / data space — `LoadGUI` loads the ROM starting at byte `512`, `PC` starts at `0x200`. |

### Implemented instruction set

`emulateOpcode()` decodes on the high nibble (`Opcode & 0xF000`); unhandled sub-opcodes call `panicUnknownOpcode` (`log.Panicf`) and halt execution.

| Family | Supported opcodes | Behavior |
|:---|:---|:---|
| `0x0000` | `00E0`, `00EE` | Clear `GFX` screen / return from subroutine (`SP--`, `PC = Stack[SP]`). |
| `0x1000`–`0x7000` | `1nnn`, `2nnn`, `3xkk`, `4xkk`, `5xy0`, `6xkk`, `7xkk` | Jump, call, conditional skips, register immediate load and add. |
| `0x8000` | `8xy0`, `8xy1`, `8xy2`, `8xy3`, `8xy4`, `8xy5`, `8xy6`, `8xy7`, `8xyE` | Register move, `OR`/`AND`/`XOR`, add/subtract with carry/borrow in `VF`, right/left shifts with `VF`. |
| `0x9000`–`0xC000` | `9xy0`, `Annn`, `Bnnn`, `Cxkk` | Skip if `Vx != Vy`, load `I`, jump to `nnn + V0`, random byte masked with `kk`. |
| `0xD000` | `Dxyn` | Draw 8-pixel-wide sprite of `n` rows at `(Vx, Vy)` via XOR into `GFX`, collision → `VF = 1`. |
| `0xE000` | `Ex9E`, `ExA1` | Skip next instruction if key `Vx` is pressed / not pressed. |
| `0xF000` | `Fx07`, `Fx0A`, `Fx15`, `Fx18`, `Fx1E`, `Fx29`, `Fx33`, `Fx55`, `Fx65` | Delay timer read/write, key wait, sound timer set, `I += Vx` (sets carry `VF` above `0xFFF`), font address, BCD digits, register dump/load (increments `I` by `x + 1`). |

---
<a id="sec-previews"></a>
## 🖼️ Previews

Real runs of Emu8 on the bundled ROMs (original project captures preserved):

### `chip8-logo.ch8`

```bash
go run main.go roms8/chip8-logo.ch8
```

<p align="center"><img src="https://github.com/StaiLee/SpaceHangMan/assets/112949836/d6cf4afe-fe68-4b2e-b1f0-cd7a9cd28910" alt="Emu8 running chip8-logo.ch8" width="75%"/></p>

### `filter.ch8`

```bash
go run main.go roms8/filter.ch8
```

<p align="center"><img src="https://github.com/StaiLee/Emu8/assets/112949836/aecc2eff-e949-48ca-a455-7442dbcd9192" alt="Emu8 running filter.ch8" width="75%"/></p>

### `octojam1title.ch8`

```bash
go run main.go roms8/octojam1title.ch8
```

<p align="center"><img src="https://github.com/StaiLee/Emu8/assets/112949836/fcabdca8-91f8-4ba0-8c85-964203bd6a74" alt="Emu8 running octojam1title.ch8" width="75%"/></p>

### `Particle.ch8`

```bash
go run main.go roms8/Particle.ch8
```

<p align="center"><img src="https://github.com/StaiLee/Emu8/assets/112949836/90356528-4e05-4d10-a0cd-bc21ada1dfc3" alt="Emu8 running Particle.ch8" width="75%"/></p>

### `Tetris.ch8`

```bash
go run main.go roms8/Tetris.ch8
```

<p align="center"><img src="https://github.com/StaiLee/Emu8/assets/112949836/94c7600d-b21d-4af1-96f0-66eedc365795" alt="Emu8 running Tetris.ch8" width="75%"/></p>

---

## 🗂️ Project layout

```text
.
├── main.go                      # Entry point: ROM arg check, window setup, ebiten.RunGame
├── go.mod                       # Module emu8, go 1.19, Ebiten v2.6.0 dependency
├── go.sum                       # Go module checksums
├── emul8/
│   └── emul8.go                 # Full CHIP-8 machine: Chip8 struct, opcodes, timers, Draw, Update, Layout
├── roms8/                       # 6 bundled .ch8 ROMs (logo, filter, OctoJam title, Particle, Tetris, test)
│   ├── chip8-logo.ch8
│   ├── filter.ch8
│   ├── octojam1title.ch8
│   ├── Particle.ch8
│   ├── Tetris.ch8
│   └── c8_test.ch8
├── notes/
│   ├── data.txt                 # Author notes on CHIP-8 RAM map and hex font bytes
│   └── struct.txt               # Author notes on registers, stack and display array
├── .github/workflows/
│   └── ci.yml                   # CI: Go setup + Ebiten system libs + go build -v ./... + go vet ./...
├── assets/
│   ├── banner.svg               # Original project banner (preserved)
│   ├── readme-banner.svg        # README hero banner (animated SMIL microchip & sprite emblem)
│   └── readme-pipeline.svg      # README architecture diagram (animated SMIL corridors)
└── LICENSE                      # MIT License
```

---
<a id="sec-limits"></a>
## ⚖️ Technical limits & known quirks

Emu8 is an educational interpreter and works great on many classic ROMs, with honest quirks straight from the source code worth knowing before debugging a program:

- **One instruction per Ebiten tick** — `Update()` calls `Emulation()` once, so execution speed is tied to Ebiten's default tick rate (~60 instructions/second) rather than the ~500–700 Hz typically targeted by CHIP-8 programs. Timing-sensitive games can run slower than on faster interpreters.
- **Sound register tracked, no audio output** — `Sound` is set by `FX18` and decremented in `timerRefresh()`, but no sound is played.
- **Font handling is minimal** — `InitiateChip8()` copies only the first 10 bytes of `fontSet` into `Memory[0..9]`, and `Fx29` sets `I = Vx * 5` directly without a font base offset. Programs drawing hex font glyphs beyond `0`/`1` or expecting standard `0x50` font placement may render unexpected pixels.
- **`5xy0` comparison quirk** — in `case 0x5000`, `PC += 4` is taken when `Vx != Vy` (the same branch condition as `9xy0`), whereas canonical CHIP-8 skips on `Vx == Vy`.
- **No display wrap or bounds guard on `Dxyn`** — pixel writes index `GFX[x+xline+(y+yline)*64]` directly without modulo 64/32 wrapping or clipping, so sprites near the right or bottom edge can spill into adjacent rows or panic on out-of-range slice indices.
- **ROM size & argument limits** — `LoadGUI` writes into `Memory[512+i]` with no size check: a ROM larger than **3 584 bytes** (`0xFFF - 0x200 + 1`) can panic on write. Only one positional argument is read; there are no speed, scale or volume CLI options.
- **Hard fail on unknown opcodes** — unimplemented instructions panic via `log.Panicf` instead of being ignored, which is useful for spotting unsupported features immediately.

## 📄 License

Released under the **MIT License** — see [`LICENSE`](LICENSE) for the full text.

<div align="center">
<br/>

**StaiLee** — low-level curiosities, built from scratch<br/>
<sub>Emu8 — CHIP-8 interpreter in Go & Ebiten · 4 KB RAM · 64×32 pixels · 16 keys</sub>

</div>
