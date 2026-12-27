# Search and Destroy

A small Direct3D 9 game in C++, made in 2009 and 2010 for the University of Washington Game Development certificate. Kept for reference.

The player explores a grid-based level while enemies wander and patrol. An enemy that sees the player gives chase. Stun and kill enemies with a particle weapon. The game ends when every enemy is dead or when one touches the player.

It may be useful as an example of enemy behavior built from state machines.

## Layout

| Path | Contents |
| --- | --- |
| `Source/` | Game code |
| `Source/SM*.cpp` | State machines for the player, enemies and projectiles |
| `Source/statemch.*`, `msg*` | State machine and messaging framework by Steve Rabin; see [StateMachineReadme.txt](StateMachineReadme.txt) |
| `Source/unittest*.cpp` | State machines that exercise that framework. They are compiled in, but nothing starts them |
| `Source/DXUT/` | Microsoft's DirectX utility library |
| `Media/` | Models, textures, sounds and the level file |
| `Release/UWGame.exe` | Windows build from the time |

## Build

Requires Windows, Visual Studio 2008 and the legacy Direct3D SDK. Open `UWGame_2008.sln`. It has not been built with current tools, and there is no CI.

## Controls

| Input | Action |
| --- | --- |
| A or Left | Turn left |
| D or Right | Turn right |
| W or Up | Move forward |
| S or Down | Move backward |
| Left mouse | Shoot a small projectile |
| Right mouse | Shoot a large, slower projectile |
| M | Mute |
| L | Debug mode |
| Esc | Exit |

### Debug camera

| Input | Action |
| --- | --- |
| A, D | Strafe left, right |
| W or Up | Move forward |
| S or Down | Move backward |
| Left, Right | Turn left, right |
| Mouse, with any button held | Rotate the view |
| Page Up, Page Down | Pitch up, down |
| Space or Z | Raise the camera |
| X | Lower the camera |

## License and credits

There is no license, because the repository includes other people's work. It uses example code, models and textures from the Direct3D SDK, Steve Rabin's state machine code, and Dan Chang's collision code in `Source/Collision.*`. Keep the copyright notices in those files. Some textures came from cgtextures.com and cannot be sold.
