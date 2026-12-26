# Third-Person Shooter (Unreal C++)

> A third-person shooter in Unreal Engine 5 and C++, with behaviour-tree enemies.

Eliminate every enemy to win. Enemies track the player, remember where they last saw them and shoot on sight.

## Features

- Third-person character with health and death
- Line-trace gun with damage
- Enemy AI using a behaviour tree and blackboard
- "Kill 'Em All" game mode with win and lose endings

## Controls

| Action | Input |
| --- | --- |
| Move | WASD |
| Look | Mouse |
| Jump | Space |
| Shoot | Left mouse button |

## Files

- `Source/Shooter/ShooterCharacter.cpp` - character movement, health and shooting
- `Source/Shooter/Gun.cpp` - line trace and damage
- `Source/Shooter/ShooterAIController.cpp` - enemy AI setup
- `Source/Shooter/BTService_PlayerLocation.cpp`, `Source/Shooter/BTService_PlayerLocationIfSeen.cpp` - behaviour-tree services that track the player
- `Source/Shooter/BTTask_Shoot.cpp`, `Source/Shooter/BTTask_ClearBlackboardValue.cpp` - behaviour-tree tasks
- `Source/Shooter/KillEmAllGameMode.cpp` - win and lose rules
- `Source/Shooter/ShooterPlayerController.cpp` - end-of-game handling
- `Content/Level/Test.umap` - game level

## Getting started

```bash
git clone --depth 1 https://github.com/DURKESH-KUMAR/Shooter-Unreal-CPP.git
cd Shooter-Unreal-CPP
```

The repository is large (about 1.8 GB), so `--depth 1` skips the older history.

1. Install Unreal Engine **5.5** and Visual Studio 2022 with the **Game development with C++** workload.
2. Right-click `Shooter.uproject` and choose **Generate Visual Studio project files**.
3. Open `Shooter.uproject`, let Unreal build the `Shooter` module when asked, then press **Play**.

## License

Shared for educational and learning purposes.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
