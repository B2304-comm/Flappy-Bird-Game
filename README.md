# Flappy Bird Game

A recreation of the classic Flappy Bird game built with C++ and SFML (Simple and Fast Multimedia Library).

## Overview

This is a fun, interactive Flappy Bird game where you control a bird to navigate through gaps between pipes while avoiding obstacles like cars. The game features a scoring system and high score tracking.

## Features

- 🐦 Smooth bird physics and controls
- 🎮 Challenging obstacle courses (pipes and cars)
- 📊 Score tracking system
- 🏆 High score persistence (saved to file)
- 🎨 Custom sprite assets
- 💪 Responsive gameplay mechanics

## Requirements

- **CMake** 3.10 or higher
- **C++17** compiler
- **SFML** library (automatically downloaded via CMake)
- **Windows**, **macOS**, or **Linux**

## Building the Project

### Prerequisites

1. Install CMake from [cmake.org](https://cmake.org/download/)
2. Install a C++ compiler (Visual Studio, GCC, or Clang)

### Build Instructions

```bash
# Clone the repository
git clone https://github.com/B2304-comm/Flappy-Bird-Game.git
cd Flappy-Bird-Game

# Create build directory
mkdir build
cd build

# Configure and build
cmake ..
cmake --build .

# Run the game
./FlappyBird  # On Linux/macOS
FlappyBird.exe  # On Windows
```

## How to Play

- **Spacebar** - Make the bird jump/flap
- **Avoid** - Pipes and cars that come from the right
- **Score** - Points are awarded for each obstacle successfully passed
- **Game Over** - Collision with any obstacle or screen boundaries

## Controls

| Key | Action |
|-----|--------|
| `Spacebar` | Jump/Flap |
| `Close Window` | Quit Game |

## Project Structure

```
Assets_EndTermProj/
├── CMakeLists.txt          # Build configuration
├── README.md               # This file
├── src/
│   └── main.cpp           # Main game code
├── Assets/
│   ├── Bird.png           # Bird sprite
│   ├── Pipes.png          # Pipe obstacles
│   ├── RedCar1.png        # Car obstacles
│   ├── RedCar2.png
│   ├── WhiteCar.png
│   ├── YellowCar1.png
│   ├── YellowCar2.png
│   └── YellowCar3.png
├── highscore.txt          # High score storage
└── build/                 # Build output directory
```

## Dependencies

- **SFML 2.6.0+** - Automatically fetched via CMake FetchContent

## Game Mechanics

### Scoring
- Survive each obstacle to increase your score
- Your best score is automatically saved to `highscore.txt`
- Challenge yourself to beat your high score!

### Difficulty
- Obstacles appear at increasing speeds
- Various car and pipe combinations create different challenges
- Precise timing and reflexes required

## Troubleshooting

**Build fails with missing SFML**
- Ensure internet connection (SFML is downloaded during build)
- Check CMake version is 3.10 or higher
- Delete `build/` folder and try again

**Game window doesn't appear**
- Ensure all Asset files are in the `Assets/` folder
- Check console for error messages
- Verify your graphics drivers are up to date

## Development

Built with:
- **Language**: C++17
- **Graphics**: SFML (Simple and Fast Multimedia Library)
- **Build System**: CMake

## License

This project is for educational purposes. Flappy Bird is a trademark of Gears for Breakfast.

## Credits

- Sprite assets used for educational demonstration
- SFML Library: https://www.sfml-dev.org/

## Author

Created as an end-of-term project.

---

**Enjoy the game and have fun beating your high score!** 🎮
