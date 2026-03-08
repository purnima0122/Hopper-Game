# Hopper (SDL2 Platform Jumper)

Hopper is a small 2D arcade game written in C using SDL2.  
You control a hopper that moves left/right and keeps jumping on platforms.  
If it falls to the bottom, the game ends.

## Project Files

- `test.c`: main game source (initialization, game loop, input, update, render)
- `constants.h`: game constants (window size, gravity, jump speed, platform config)
- `makefile`: build/run commands
- `SDL2.dll`: SDL2 runtime needed by the executable on Windows
- `test.exe`: prebuilt executable

## Quick Run (No Build Needed)

From `Hopper\Hopper`:

```powershell
.\test.exe
```

Controls:
- Left arrow: move left
- Right arrow: move right
- Esc: quit

## Build From Source (Windows + MinGW)

You need SDL2 development headers and libraries installed.

From `Hopper\Hopper`:

```powershell
mingw32-make
mingw32-make run
```

If SDL2 is not in your default compiler paths, pass paths explicitly:

```powershell
mingw32-make SDL2_CFLAGS="-IC:/path/to/SDL2/include" SDL2_LIBS="-LC:/path/to/SDL2/lib -lmingw32 -lSDL2main -lSDL2"
```

## What The Code Does

- Initializes SDL, creates a window + renderer.
- Randomly generates multiple platforms on screen while trying to avoid overlap/crowding.
- Spawns a base platform at the bottom and places the hopper on it.
- Runs the main loop:
  - `process_input()`: reads keyboard/quit events.
  - `update()`: frame timing, platform scrolling, hopper jump/fall state, collision handling.
  - `render()`: draws platforms, base platform, hopper each frame.
- Ends when hopper reaches/falls below the bottom.
- Cleans up SDL resources (`destroy()`).

## Current Notes / Limitations

- Game loop currently polls a single event each frame (`SDL_PollEvent` once), so rapid inputs may be missed.
- No score display yet.
- No audio yet.
- Rebuild requires SDL2 *development* package, while running `test.exe` only needs `SDL2.dll`.
