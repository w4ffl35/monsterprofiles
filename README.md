# Monster Profiles

Basic symmetrical profile picture and stats generator written in C++.

## Prerequisites

- CMake 3.22 or higher
- C++23 compiler
- `just` (optional, for task runner recipes)

## Build and Run

```bash
cmake -S . -B build
cmake --build build
./build/monsters
```

Or with `just`:

```bash
just setup && just build && just run
```

Example output:

```text
▒▉▒▉▉▒▉▒
▒▉▉▉▉▉▉▒
▉▉▉▉▉▉▉▉
▉▉▒▒▒▒▉▉
▒▉▉▉▉▉▉▒
▒▉▉▉▉▉▉▒
▉▉▉▉▉▉▉▉
▒▉▒▉▉▒▉▒
Stats
LEVEL: 1
XP: 0
HP: 9/9
MP: 8/8
ATTACK: 9
DEFENSE: 5
AGILITY: 10
```

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
