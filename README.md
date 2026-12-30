# CHIP-8 Interpreter

Chip8 is a single-file, simple and minimalist implementation of the CHIP-8 virtual machine written in modern C++ with minimal dependencies.

## Features
- **Single-file:** The interpreter is implemented in a single source file.
- **Modern C++:** Written in portable C++17.
- **Minimalist:** Focused on essential functionality.
- **Low Dependency:** SDL3 is the only dependency.

## Getting Started

### Prerequisites

- Git
- CMake 3.15+
- C++17 compiler

### Building

1. Clone the repository.

   ```bash
   git clone https://github.com/mZake/Chip8.git
   cd Chip8
   ```

2. Configure and build.

   ```bash
   cmake -S . -B build
   cmake --build build
   ```

### Running

```bash
./build/bin/Chip8 /path/to/rom.ch8
```

Demo ROMs can be found in the `roms` directory.

## How To Use

### Shortcuts

| Keybind | Shortcut |
| --- | --- |
| Ctrl+S | Save snapshot |
| Ctrl+L | Load snapshot |
| Ctrl+P | Pause/resume |

### Keymap

| CHIP-8 Key | Host Key |
| --- | --- |
| 0 | X |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | Q |
| 5 | W |
| 6 | E |
| 7 | A |
| 8 | S |
| 9 | D |
| A | Z |
| B | C |
| C | 4 |
| D | R |
| E | F |
| F | V |

## References

- [Cowgod's CHIP-8 Technical Reference](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM)
- [CHIP-8 Wikipedia](https://en.wikipedia.org/wiki/CHIP-8)
