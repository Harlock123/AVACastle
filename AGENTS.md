# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` covers playing the game, its controls and
downloads; this file covers how the code is put together and the rules that keep it working.

## What this is

A recreation of Cinematronics' 1980 vector arcade game Star Castle, in C# on .NET 9 and Avalonia 11. One
self-contained executable per platform (Windows, macOS and Linux, x64 and ARM). The graphics are glowing lines
drawn in code, and the sound effects and the background drone are synthesised by `tools/make_sounds.py`.

This is an older, simpler project than the later AVA games: a single project at the repo root, a small test
project in `tests/` (packaging only), no `global.json` and no `Directory.Build.props`.

## Commands

```bash
dotnet build AVACastle.sln              # needs the .NET 10 SDK (the game targets net9.0, the tests net10.0)
dotnet test AVACastle.sln               # tests/AVACastle.Tests: the desktop entry and the icon
dotnet run --project AVACastle.csproj   # play it; --version, install-desktop and uninstall-desktop are its only arguments
python3 tools/make_sounds.py            # rebuild Sounds/ (standard-library Python only)
```

The tests cover only the packaging (desktop entry, icon, version), not the game.

## Layout

- `Engine/`: the game logic.
  - `GameEngine.cs` runs the states, the game loop, collisions, scoring, high scores and the attract cycle.
  - `AttractPilot.cs` is the computer pilot that flies the attract-mode demo.
  - `InputHandler.cs` (keys and mouse) and `ControllerManager.cs` (SDL2 gamepads) answer questions such as
    `IsThrusting` and `IsShooting`.
  - `HighScoreTable.cs`, `InitialsEntry.cs` and `SoundManager.cs` do what their names say.
- `Models/`: `GameObject` and its kinds (`Ship`, `Bullet`, `Fireball`, `Mine`), plus `Ring`, `Castle` (the three
  rings and the tracking cannon) and `Explosion`.
- `Views/GameCanvas.cs`: scales the fixed 1024x768 playfield to the window, draws it, and runs the game from a
  `DispatcherTimer` (about 60 Hz). Ctrl+S saves a screenshot to the Pictures folder.
- `Sounds/`: the generated WAV effects and the four drone loops, copied next to the executable.
- `Images/`: the README's screenshots.
- `tools/`: the sound generator, and `check_single_file.py` (CI's check of the published file).
- `Desktop/DesktopEntry.cs`: the Linux `install-desktop` entry. `Assets/`: the icon. `packaging/`: the macOS
  Info.plist and the release notes' install section. The root project leaves out `tests/**`.

## Rules that keep it working

- **Variable time step.** `GameEngine.Update(deltaTime)` takes the real time since the last tick, capped at
  0.1 s. Everything that moves must scale by `deltaTime`. Random numbers come from unseeded `Random` instances
  and `Random.Shared`, so play is not repeatable.
- **Input goes through `InputHandler`.** On the stick, negative Y is up (thrust). Add new controls there, so keys,
  mouse and gamepad stay in step.
- **SDL under one lock.** `ControllerManager` starts, polls and stops SDL only inside `lock (Sdl)`. Keep it that
  way: unlocked SDL calls from two threads corrupt its heap.
- **Audio.** `SoundManager` plays the WAV files from `Sounds/` through NetCoreAudio, which calls the system's
  player (`aplay` from alsa-utils on Linux). Without one the game still runs, silently. The attract mode
  silences it with `IsSilenced`, leaving the player's mute setting alone.
- **High scores** live in `highscores.txt` in the app-data folder (`AVACastle`), one `INITIALS|score|castle` line
  per entry, written to a temporary file and swapped in.
- **Line endings.** Keep each file's existing line endings (some files, such as `Program.cs` and
  `Engine/ControllerManager.cs`, are CRLF) so diffs show only real changes.
- **The icon** is drawn in `Assets/AppIcon.svg` (and `AppIcon-small.svg`, simpler shapes for 16 to 24 px).
  `Assets/make-icons.sh` renders them into `AppIcon.ico` (the .exe's `ApplicationIcon`, and the window's `Icon`),
  `AppIcon.png` and `AppIcon.icns`; commit what it writes. A new window needs `Icon="/Assets/AppIcon.ico"`. On macOS
  the build (`build.yml`, on a `macos-15` runner; the rest on Linux) puts the program in `AVACastle.app` with
  `AppIcon.icns` and `packaging/macos/Info.plist`, then `codesign --force --sign -` seals the whole bundle ad hoc and
  `codesign --verify --deep --strict` checks it; the arm64 build must start there (`--version`). There's no developer
  ID or notarization, so users click **Open Anyway** in System Settings › Privacy & Security, with
  `xattr -dr com.apple.quarantine AVACastle.app` as the fallback (README, `packaging/release-install.md`). On Linux,
  `install-desktop` (`Desktop/DesktopEntry.cs`, run by `Program` before any window) writes
  `~/.local/share/applications/avacastle.desktop` and the PNG; its `StartupWMClass` is the window's X11 class, the
  assembly name `AVACastle`. The icon is original art: never the original game's logo, lettering or characters.
- **One self-extracting file.** Publish with both `IncludeNativeLibrariesForSelfExtract` and
  `IncludeAllContentForSelfExtract`: the second makes `AppContext.BaseDirectory` the folder it unpacks to, where
  SDL2 is found and the sounds are read. CI checks with `tools/check_single_file.py`.
- **The version** is `<Version>` in `AVACastle.csproj`; `--version` (or `-v`) prints `AVACastle <version>` and CI checks it, and
  the macOS build writes it into `Info.plist`.

## Making a change

- Build with no new warnings, and play the change by hand: the tests don't cover the game.
- Update `README.md` (features, controls, project structure) to match.
- New sounds go into `tools/make_sounds.py`, not as hand-edited WAV files.

## CI and releases

`.github/workflows/build.yml` builds and tests every push with the .NET 10 SDK (10.0.401). It then publishes
self-contained single-file builds for win-x64/x86/arm64, linux-x64/arm64/arm and osx-x64/arm64 (the macOS ones on
a `macos-15` runner, as a sealed `.app`), checks each is one file and that it starts (`--version`), and keeps them
as workflow artifacts for a day. A tagged release's notes start with `packaging/release-install.md`. Only pushes to `main` replace the assets of the `latest` pre-release, and a
`v*` tag makes a proper release.
