# CLAUDE.md — C64EMU Project Guide

This file provides context for AI assistants working on the C64EMU (Commodore 64 Emulator) project.

## Project Overview

**C64EMU** is a Commodore 64 emulator. The Commodore 64 (C64) was an 8-bit home computer released in 1982, featuring:

- **CPU:** MOS 6510 (variant of 6502), 1.023 MHz (NTSC) / 0.985 MHz (PAL)
- **RAM:** 64 KB main memory + additional chip-specific memory
- **Video:** VIC-II (MOS 6567/6569) — 320x200 resolution, 16 colors, sprites, raster interrupts
- **Audio:** SID (MOS 6581/8580) — 3-voice synthesizer with filters
- **I/O:** CIA chips (MOS 6526) — timers, keyboard scanning, joystick ports, serial bus

## Repository Status

This project is in its initial bootstrapping phase. The repository is currently empty and awaiting implementation.

## Recommended Project Structure

```
C64EMU/
├── CLAUDE.md              # This file — AI assistant guide
├── README.md              # User-facing documentation
├── LICENSE
├── CMakeLists.txt         # Top-level CMake build configuration
├── .gitignore
├── .github/
│   └── workflows/         # CI/CD pipelines
├── src/
│   ├── main.cpp           # Entry point
│   ├── cpu/
│   │   ├── cpu6510.h      # MOS 6510 CPU emulation header
│   │   ├── cpu6510.cpp    # CPU core — opcode execution, addressing modes
│   │   └── opcodes.h      # Opcode table and definitions
│   ├── memory/
│   │   ├── memory.h       # Memory bus and bank switching
│   │   └── memory.cpp
│   ├── video/
│   │   ├── vic_ii.h       # VIC-II video chip emulation
│   │   └── vic_ii.cpp
│   ├── audio/
│   │   ├── sid.h          # SID audio chip emulation
│   │   └── sid.cpp
│   ├── io/
│   │   ├── cia.h          # CIA I/O chip emulation (timers, keyboard, joystick)
│   │   └── cia.cpp
│   ├── system/
│   │   ├── c64.h          # Top-level system integration — connects all chips
│   │   └── c64.cpp
│   └── platform/
│       ├── sdl_backend.h  # SDL2-based rendering and input
│       └── sdl_backend.cpp
├── roms/                  # Placeholder — ROM files NOT committed (see below)
│   └── .gitkeep
├── tests/
│   ├── CMakeLists.txt
│   ├── test_cpu.cpp       # CPU instruction tests
│   ├── test_memory.cpp    # Memory mapping tests
│   ├── test_vic_ii.cpp    # Video chip tests
│   └── test_integration.cpp
├── tools/
│   └── disassembler.cpp   # Optional 6502/6510 disassembler utility
└── docs/
    ├── architecture.md    # System architecture documentation
    └── references.md      # Links to C64 hardware reference material
```

## Build System

### Recommended Toolchain

- **Build system:** CMake (>= 3.16)
- **Compiler:** C++17 or later (GCC, Clang, or MSVC)
- **Graphics/Input:** SDL2
- **Testing:** Google Test (gtest) or Catch2

### Build Commands

```bash
# Configure
cmake -B build -DCMAKE_BUILD_TYPE=Debug

# Build
cmake --build build

# Run tests
cmake --build build --target test
# or
cd build && ctest --output-on-failure

# Run the emulator
./build/c64emu
```

### Build Targets

| Target     | Description                        |
|------------|------------------------------------|
| `c64emu`   | Main emulator executable           |
| `test`     | Run all unit tests                 |
| `clean`    | Remove build artifacts             |

## Development Conventions

### C++ Style

- **Standard:** C++17 minimum
- **Naming:**
  - Classes/structs: `PascalCase` (e.g., `VicII`, `Cpu6510`)
  - Methods/functions: `camelCase` (e.g., `executeInstruction`, `readByte`)
  - Member variables: `m_` prefix with camelCase (e.g., `m_accumulator`, `m_programCounter`)
  - Constants/enums: `UPPER_SNAKE_CASE` (e.g., `SCREEN_WIDTH`, `NUM_SPRITES`)
  - Namespaces: `lowercase` (e.g., `c64`, `c64::cpu`)
- **Files:** lowercase with underscores (e.g., `vic_ii.cpp`, `cpu6510.cpp`)
- **Headers:** Use `#pragma once` as include guard
- **Formatting:** 4-space indentation, braces on same line for functions

### Architecture Principles

1. **Chip-level separation:** Each hardware chip (CPU, VIC-II, SID, CIA) is its own class with a clean interface
2. **Cycle accuracy:** Aim for cycle-accurate emulation where feasible; document deviations
3. **Memory bus abstraction:** All chip communication goes through a centralized memory bus that handles bank switching and I/O mapping
4. **Platform independence:** Core emulation logic has zero platform dependencies; SDL or other backends are isolated in `src/platform/`
5. **Testability:** Each chip can be instantiated and tested independently with mock memory/bus

### Memory Map Reference

The C64 memory map is critical to emulation correctness:

| Address Range    | Description                              |
|------------------|------------------------------------------|
| `$0000–$00FF`    | Zero Page (fast access)                  |
| `$0100–$01FF`    | Stack                                    |
| `$0200–$03FF`    | OS and BASIC working area                |
| `$0400–$07FF`    | Default screen memory (1024 bytes)       |
| `$0800–$9FFF`    | BASIC program area                       |
| `$A000–$BFFF`    | BASIC ROM (switchable to RAM)            |
| `$C000–$CFFF`    | Upper RAM                                |
| `$D000–$D3FF`    | VIC-II registers                         |
| `$D400–$D7FF`    | SID registers                            |
| `$D800–$DBFF`    | Color RAM                                |
| `$DC00–$DCFF`    | CIA 1 (keyboard, joystick, datasette)    |
| `$DD00–$DDFF`    | CIA 2 (serial bus, user port, NMI)       |
| `$E000–$FFFF`    | KERNAL ROM (switchable to RAM)           |

### ROM Files

**Do NOT commit ROM files to the repository.** Original C64 ROMs (BASIC, KERNAL, Character) are copyrighted. The `.gitignore` should exclude them:

```
roms/*.bin
roms/*.rom
```

Users must supply their own ROM dumps. The emulator should print a clear error if ROMs are missing at startup.

## Testing Strategy

### Unit Tests

- **CPU tests:** Verify every 6510 opcode, addressing mode, and flag behavior. Use known test ROMs (e.g., Klaus Dormann's 6502 test suite) as integration validation.
- **Memory tests:** Verify bank switching, ROM/RAM overlay, I/O region mapping.
- **VIC-II tests:** Verify raster counter, sprite collision, screen mode switching.
- **CIA tests:** Verify timer countdown, keyboard matrix scanning, interrupt generation.

### Integration Tests

- Boot the KERNAL and verify the system reaches the READY prompt
- Load and run simple BASIC programs
- Compare emulated output against known-good reference frames

### Running Tests

```bash
cd build && ctest --output-on-failure
```

## Key Technical References

- [C64 Programmer's Reference Guide](https://www.c64-wiki.com/wiki/Programmer%27s_Reference_Guide)
- [MOS 6510 Datasheet / 6502 Instruction Set](http://www.6502.org/tutorials/6502opcodes.html)
- [VIC-II for Beginners](https://dustlayer.com/vic-ii/2013/4/22/when-visibility-matters)
- [Complete VIC-II technical reference (Christian Bauer)](https://www.cebix.net/VIC-article.txt)
- [SID chip documentation](https://www.c64-wiki.com/wiki/SID)
- [CIA chip documentation](https://www.c64-wiki.com/wiki/CIA)
- [C64 memory map](https://sta.c64.org/cbm64mem.html)
- [Ultimate C64 reference (Codebase64)](https://codebase64.org/)

## Git Workflow

- **Branch naming:** Feature branches use `feature/<description>`, bug fixes use `fix/<description>`
- **Commits:** Use concise, imperative-mood messages (e.g., "Add VIC-II sprite rendering", "Fix CPU decimal mode flag handling")
- **PRs:** All changes go through pull requests; CI must pass before merge

## Common Tasks for AI Assistants

### Adding a new CPU opcode
1. Add the opcode constant to `src/cpu/opcodes.h`
2. Implement the handler in `src/cpu/cpu6510.cpp`
3. Wire it into the opcode dispatch table
4. Add unit tests in `tests/test_cpu.cpp`

### Adding a new VIC-II feature
1. Implement register handling in `src/video/vic_ii.cpp`
2. Update the memory bus mapping if new I/O addresses are involved
3. Add rendering logic in the appropriate raster line handler
4. Add tests in `tests/test_vic_ii.cpp`

### Debugging emulation issues
1. Use the CPU's built-in disassembler/trace mode to log executed instructions
2. Compare register states against a known-good reference emulator (e.g., VICE)
3. Check memory bank switching state — many bugs are caused by incorrect ROM/RAM overlay

## Platform Support

| Platform | Graphics Backend | Status   |
|----------|-----------------|----------|
| Linux    | SDL2            | Primary  |
| macOS    | SDL2            | Planned  |
| Windows  | SDL2            | Planned  |
