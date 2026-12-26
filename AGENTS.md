# AGENTS.md

Guidance for coding agents working in this repository.

## Overview

A Direct3D 9 game in C++ from a 2009 certificate course, kept for reference. Don't modernize or reformat the code unless asked.

## Layout

- `Source/WinMain.cpp`, `Game.cpp`, `GameController.cpp`: startup and the main loop.
- `Source/SM*.cpp`: behavior, written with the state machine macros in `statemch.h`. `StateMachineReadme.txt` explains the macros.
- `Source/msgnames.h`: the message names that state machines send each other.
- `Source/*Node.*`, `RenderData.*`: scene objects and rendering.
- `Source/*.vfx`, `*.pfx`: vertex and pixel shaders.
- `Media/level.grd`: the level.
- `Source/DXUT/`: Microsoft code. Don't edit it.

## Building

Needs Windows, Visual Studio 2008 and the legacy Direct3D SDK. There is no CI, so changes can't be verified here. Say so when proposing one. The `unittest*.cpp` files are not a test suite. They are state machines that nothing starts; to run one, push it onto a game object in `Game.cpp` and watch the debug output.

Changes to `master` go through a pull request.
