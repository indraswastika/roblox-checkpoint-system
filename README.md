# 🚀 Roblox Modular Checkpoint System with Advanced Anti-Cheat

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Roblox](https://img.shields.io/badge/Platform-Roblox-blue.svg)](https://www.roblox.com/)

A powerful, modular, and highly configurable checkpoint system for your Roblox game. Designed to separate logic, facilitate customization, provide a smooth player experience, and is equipped with an advanced anti-cheat system to maintain game integrity.

## ✨ Key Features

### 🎮 Gameplay Mechanics
- **💾 Automatic Progress Saving:** Automatically and reliably save the player's last checkpoint using DataStore.
- **⏱️ Integrated Timer System:** Track player time from start to summit, with best time storage.
- **💰 Money & Reward System:** Give money rewards to players who reach the summit.
- **🏆 Dynamic Leaderstats:** Display progress, summit count, best time, and money on the leaderboard.
- **🎨 Visual Feedback:** Change the color of passed checkpoints to provide clear visual indicators.
- **🔊 Interactive Sound Effects:** Play a sound when a player passes a checkpoint, with a configurable sound ID.
- **🪂 Falling Detection & Safe Respawn:** Automatically detects when a player falls and safely returns them to their last checkpoint.

### 🛡️ Advanced Anti-Cheat System
- **🏃 Speed Hack Detection:** Prevents players from moving at unnatural speeds.
- **✈️ Fly Hack Detection:** Detects and stops players who are flying illegally.
- **🌀 Teleport Hack Detection:** Identifies invalid instant movements.
- **⚖️ Punishment System:** Configure the number of offenses before a player is kicked, with custom messages.

### ⚙️ Developer Experience
- **🧩 Modular & Configurable:** Enable/disable features, change DataStore names, adjust anti-cheat sensitivity, and more, all from a single configuration file.
- **📦 Easy Installation (One-Click):** Simply drag the `.rbxm` file into Roblox Studio, and all folders and scripts will be installed neatly.
- **📚 Comprehensive Documentation:** Equipped with detailed documentation to facilitate development and customization.

## 🚀 Quick Start

Installation is incredibly simple and only requires a few steps.

1.  **Download File:** Download the `CheckpointSystem.rbxm` file from the **[Releases](https://github.com/alohazelnut/roblox-checkpoint-system/releases)** page of this repository.
2.  **Drag to Studio:** Open your Roblox place. Drag the downloaded `CheckpointSystem.rbxm` file into the **Explorer** window. All folders and scripts will be created automatically for you.
3.  **Setup World:** In the **Explorer**, you will see a new folder named `Workspace (Folder)`. **Drag and drop** this folder into the **Workspace** service. This folder contains example checkpoints you can modify as needed.
4.  **You're Done!** The system will run automatically when you start the game.

## ⚙️ Configuration

All settings are located in `ReplicatedFirst/CheckpointSystem/Config/Settings.lua`. You can easily adjust almost every aspect of the system without touching the core logic.

Example sound configuration:
```lua
-- Sound Configuration
CONFIG.ENABLE_CHECKPOINT_SOUND = true
CONFIG.SOUND_CONFIG = {
    CHECKPOINT_SOUND_ID = "rbxassetid://6756439613", -- Replace with your sound ID
    CHECKPOINT_SOUND_VOLUME = 0.5
}
```

## 📁 Project Structure

The `.rbxm` file contains a ready-to-use folder structure. Here is a detailed breakdown of each file and its purpose.

### Configuration (`ReplicatedFirst`)

| Location | Type | Description |
| :--- | :--- | :--- |
| `CheckpointSystem/Config/Settings.lua` | `ModuleScript` | The central configuration file. All system settings are stored here and are accessible by both server and client. |

### Server-Side (`ServerScriptService`)

| Location | Type | Description |
| :--- | :--- | :--- |
| `CheckpointSystem/Server/Init.lua` | `Script` | The main entry point of the system on the server. It initializes all other modules and sets up event connections. |
| `CheckpointSystem/Modules/AntiCheat.lua` | `ModuleScript` | **(Key Feature)** Monitors player movement to detect Speed, Fly, and Teleport hacks. |
| `CheckpointSystem/Modules/CheckpointManager.lua` | `ModuleScript` | The core brain of the system. Manages checkpoint logic, player events, and teleportation. |
| `CheckpointSystem/Modules/DataManager.lua` | `ModuleScript` | Handles all DataStore operations (read, write, save queue) with retry logic. |
| `CheckpointSystem/Modules/LeaderboardSystem.lua` | `ModuleScript` | Creates and updates `leaderstats` for each player. |
| `CheckpointSystem/Modules/MoneySystem.lua` | `ModuleScript` | Manages player money, rewards, and number formatting. |
| `CheckpointSystem/Modules/RemoteManager.lua` | `ModuleScript` | Automatically creates and manages all `RemoteEvent` instances used by the system. |
| `CheckpointSystem/Modules/TimerSystem.lua` | `ModuleScript` | Manages the timer logic, time calculation, and best time storage. |
| `CheckpointSystem/Modules/VisualFeedback.lua` | `ModuleScript` | Controls visual effects on the server, such as sending commands to the client to change checkpoint colors. |

### Client-Side (`StarterPlayerScripts`)

| Location | Type | Description |
| :--- | :--- | :--- |
| `CheckpointSystem/Client/CheckpointVisuals.lua` | `LocalScript` | Receives commands from the server to change the color of checkpoints in the game world. |
| `CheckpointSystem/Client/NotificationClient.lua` | `LocalScript` | Displays pop-up notifications to the player (e.g., "Checkpoint Reached!"). |
| `CheckpointSystem/Client/SoundManager.lua` | `LocalScript` | Receives commands from the server to play sound effects. |
| `CheckpointSystem/Client/TimerUI.lua` | `LocalScript` | Creates and manages the Timer UI on the player's screen. |

## 📖 How It Works (Game Flow)

1.  **Player Joins:** The system loads the player's data (checkpoint, money, etc.) and takes them to their last location.
2.  **Start Timer:** Player touches the `TimerTrigger` -> Timer starts, UI appears.
3.  **Pass Checkpoint:** Player touches a checkpoint -> Progress is saved, color changes, sound plays.
4.  **Falling:** If a player falls into the void, the system will automatically detect it and return them to their last safe checkpoint.
5.  **Reach Summit:** Player touches the `SummitTrigger` -> Timer stops, best time is saved, rewards are given.
6.  **Reset:** If a player touches the `BackBasecamp`, they are returned to `BaseCamp`.

## 🤝 Contributing

Your contributions are greatly appreciated! If you find a bug or have suggestions for new features, please feel free to open an issue or submit a pull request.

## 📄 License

This project is licensed under the MIT License. You are free to use, modify, and distribute it.

---

## 💬 Support

If you like this work and want to support the developer, you can do so through the following platforms:

-   **GitHub:** [alohazelnut](https://github.com/indraswastika/roblox-checkpoint-system)
-   **Support:** [saweria.co/alohazelnut](https://saweria.co/alohazelnut)
-   **Discord:** [Join Community](https://discord.gg/mhtxA9KsFf)
