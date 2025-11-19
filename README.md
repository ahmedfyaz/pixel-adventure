# Pixel Adventure 🎮

A retro-style 2D platformer game built with Flutter and the Flame game engine, featuring classic pixel art aesthetics and engaging platformer gameplay mechanics.

## 🎯 About The Project

Pixel Adventure is an action-packed platformer that brings nostalgic pixel art gaming to modern devices. Navigate through challenging levels, collect fruits, avoid obstacles, and defeat enemies in this exciting adventure game. The project demonstrates the powerful capabilities of Flutter for cross-platform game development.

## ✨ Features

- **Multiple Playable Characters**: Choose from different character skins including Mask Dude, Ninja Frog, Pink Man, and Virtual Guy
- **Dynamic Gameplay**: Smooth character movement, jumping mechanics, and collision detection
- **Enemy AI**: Intelligent chicken enemies with patrol behavior
- **Collectibles**: Fruit collection system with scoring mechanics
- **Checkpoint System**: Save your progress throughout the game
- **Level Design**: Custom-designed levels using Tiled map editor
- **Sound Effects**: Immersive audio feedback for game actions
- **Cross-Platform**: Runs on Android, iOS, Web, Windows, macOS, and Linux

## 🛠️ Built With

- **[Flutter](https://flutter.dev/)** - UI framework for cross-platform development
- **[Flame](https://flame-engine.org/)** - 2D game engine for Flutter
- **[Flame Tiled](https://pub.dev/packages/flame_tiled)** - Integration with Tiled map editor
- **[Flame Audio](https://pub.dev/packages/flame_audio)** - Audio system for sound effects and music

## 📋 Prerequisites

Before running this project, ensure you have the following installed:

- Flutter SDK (3.0.2 or higher)
- Dart SDK
- An IDE (VS Code, Android Studio, or IntelliJ IDEA)
- For mobile development: Android SDK or Xcode

## 🚀 Getting Started

Follow these steps to get the game running on your local machine:

1. **Clone the repository**
   ```bash
   git clone git@github.com:ahmedfyaz/pixel-adventure.git
   cd pixel_adventure
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the game**
   ```bash
   # For desktop
   flutter run -d windows  # or macos, linux
   
   # For mobile
   flutter run -d android  # or ios
   
   # For web
   flutter run -d chrome
   ```

## 🎮 How to Play

- **Movement**: Use arrow keys or on-screen controls to move left and right
- **Jump**: Press up arrow or jump button to leap over obstacles
- **Objective**: Collect all fruits, avoid traps and enemies, and reach the checkpoint
- **Characters**: Each character has unique visual style but similar abilities

## 📁 Project Structure

```
pixel_adventure/
├── lib/
│   ├── components/          # Game entities (player, enemies, collectibles)
│   │   ├── fruit.dart
│   │   ├── chicken.dart
│   │   ├── level.dart
│   │   └── ...
│   ├── pixel_adventure.dart # Main game class
│   └── main.dart           # Entry point
├── assets/
│   ├── audio/              # Sound effects and music
│   ├── images/             # Sprites and animations
│   │   ├── Main Characters/
│   │   ├── Enemies/
│   │   ├── Items/
│   │   └── ...
│   └── tiles/              # Map tiles and level data
└── pubspec.yaml            # Project dependencies
```

## 🎨 Game Components

### Player System
The game features four different character sprites, each with animations for:
- Idle state
- Running
- Jumping
- Double jumping
- Hit/damage
- Appearing/disappearing

### Enemy System
- **Chicken**: Patrol-based enemy with simple AI
- Collision detection with player
- Animation states for movement and attack

### Collectibles & Items
- **Fruits**: Various fruit types for scoring
- **Checkpoints**: Progress save points with custom animations
- **Traps**: Hazards like spinning saws

## 🎯 Development

This project is structured following Flutter best practices with a component-based architecture:

- **Game Loop**: Managed by Flame engine
- **Collision System**: Built-in Flame collision detection
- **Asset Management**: Organized sprite sheets and sound files
- **State Management**: Component-based state handling

## 📱 Platform Support

| Platform | Status |
|----------|--------|
| Android  | ✅ Supported |
| iOS      | ✅ Supported |
| Web      | ✅ Supported |
| Windows  | ✅ Supported |
| macOS    | ✅ Supported |
| Linux    | ✅ Supported |

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is created for educational and entertainment purposes.

## 👤 Author

**Ahmed Fyaz**
- GitHub: [@ahmedfyaz](https://github.com/ahmedfyaz)

## 🙏 Acknowledgments

- Pixel art assets from community resources
- Flame engine community for excellent documentation
- Flutter team for the amazing framework

---

Made with ❤️ using Flutter and Flame
# pixel-adventure
