# Flappy Bird Game

A C++ recreation of Flappy Bird built with SFML and CMake. The game includes player movement, obstacle collision, scoring, and persistent high score tracking.

## Features

- Smooth jump/flap controls
- Moving obstacles with collision detection
- Score and high score tracking
- Custom sprite assets
- CMake-based build setup
- SFML dependency fetched during configuration

## Requirements

- CMake 3.10 or newer
- C++17 compiler
- Internet connection during first configure step so CMake can fetch SFML

## Build and Run

```bash
git clone https://github.com/B2304-comm/Flappy-Bird-Game.git
cd Flappy-Bird-Game
cmake -S . -B build
cmake --build build
```

Run the generated executable from the `build/` folder.

On Windows, the executable is typically:

```powershell
.\build\FlappyBird.exe
```

## Controls

| Key | Action |
| --- | --- |
| Spacebar | Jump / flap |
| Close window | Quit game |

## Project Structure

```text
.
|-- Assets/             # Game sprites and visual assets
|-- src/                # C++ source files
|-- CMakeLists.txt      # Build configuration
|-- highscore.txt       # Saved high score
`-- README.md
```

## Troubleshooting

- If SFML fails to download, check your internet connection and rerun CMake.
- If assets are missing, keep the `Assets/` folder beside the executable or run from the expected project path.
- If the build folder becomes inconsistent, delete `build/` and configure again.

## Status

Educational desktop game project built to practice C++ programming, SFML graphics, collision logic, and game state management.
