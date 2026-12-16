# POOLS Co-op

[![CI](https://github.com/duqisuki/pools-coop/actions/workflows/ci.yml/badge.svg)](https://github.com/duqisuki/pools-coop/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/duqisuki/pools-coop)](https://github.com/duqisuki/pools-coop/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20(Flat%20%2B%20VR)-lightgrey.svg)](#install-windows)

Unofficial online co-op mod for **POOLS** (Steam App `2663530`), supporting both flat-screen and VR builds.
Built as a **BepInEx 6 (IL2CPP)** plugin in C# over **Steamworks P2P** (plus a standalone UDP transport for local/LAN testing) with a custom binary wire protocol and 246 offline network tests.

> **Language:** English · [Русская версия (docs/README.ru.md)](docs/README.ru.md)

## Status

**Version 0.3.2 — live-tested with a second real player, including the VR build with a headset.**
No game assets or binaries are included in this repository: the installer downloads pinned BepInEx 6 IL2CPP build 793 from the official BepInEx server and verifies SHA-256 checksums for both BepInEx and `PoolsCoop.dll`. See [docs/NOTES.md](docs/NOTES.md) for the engineering and test log, and [CHANGELOG.md](CHANGELOG.md) for release history.

## Install (Windows)

Close **POOLS**, open PowerShell, and run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "& ([scriptblock]::Create((irm https://raw.githubusercontent.com/duqisuki/pools-coop/main/install.ps1)))"
```

### Manual install

1. Download the latest release or repository (**Code → Download ZIP**) and extract it.
2. Close POOLS and run **`install.bat`** — it locates POOLS in your Steam libraries and installs into both flat and VR builds automatically.
   - Single build only: `install.bat -Build flat` or `install.bat -Build vr`
   - Custom path: `install.bat -GameDir "D:\Games\Pools"`
3. Launch POOLS through Steam. **The first launch takes ~1 minute** while BepInEx generates IL2CPP interop assemblies.

### Uninstall

Run **`uninstall.bat`**. It removes only the files recorded in `BepInEx\poolscoop-manifest.txt` and never touches your save files.

## How to Play Together

Requirements: both players have the same mod version (`0.3.2`), are Steam friends, and have POOLS open.

- **Flat build:** click **CO-OP (F7)** in the top-right corner of the main menu (or press **F7** / **F8**; also accessible in the pause menu).
- **VR build:** point your controller ray at the **CO-OP** button below `Settings / Exit VR / Quit Game` in the VR main menu and pull the trigger. Inside a chapter, the panel opens beside the VR pause screen.
- **Connect:** one player selects **Host a game**; friends see **Join \<friend name\>** in their list automatically via Steam Rich Presence (no IP or port forwarding needed).
- **Chapters:** start the same chapter, or click **Go to the host's chapter** when the host enters a chapter. **Go to \<name\>** teleports you next to a friend.

If the panel does not open, inspect `BepInEx\LogOutput.log` in the game folder (it should contain `PoolsCoop 0.3.2 loading`) and attach it when [opening a bug report](https://github.com/duqisuki/pools-coop/issues/new?template=bug_report.md).

## What Is Synced

- **Players (60 Hz):** interpolated head and hands using the game's own male/female VR hand models, skin tone, and 5-finger bend values per hand. Flat-screen players get animated swinging/reaching hands. Nameplates appear above remote players.
- **Footsteps & water:** surface-accurate remote footsteps (tile, water, carpet, etc.), water ripples, sprays, and entry/exit/swim hand splashes played through the game's FMOD events.
- **Shared random & scare audio:** `ScatteredOneShotAudioPlayer`, `OffScreenDetectorAudioPlayer`, `PlayOneSoundTrigger`, and `OnStartRandomEvent` share a host-distributed session seed and audio GUID broadcasts so every player hears the same scares in the same spot.
- **Shared physics bodies:** hinged doors and floating props (`BuoyancyObject`) using host-ordered epoch ownership, automatic touch/motion claiming, and VR grab priority.
- **Scripted events & chapter follow:** `UnityEvent` triggers and `Howler`/`Peekaboo` events replay for all players; guests can follow the host into a chapter with one button.

**Not yet synced:** sitting on chairs, ladders, water slides, chapter completion/endings, and player-local world-shift scripts. The mod never modifies your save files.

## Important Notes

- The installer writes into the game directory. Steam's *Verify integrity of game files* may remove it, and some antivirus tools flag `winhttp.dll` (the standard BepInEx Doorstop loader).
- Only your Steam friends can connect: the host maintains a strict Steam ID allowlist based on Steam Rich Presence.
- POOLS has no anti-cheat; this mod does not bypass any anti-cheat or touch other games.

## Architecture

```text
src/PoolsCoop/
  Net/                 Pure .NET 8 networking layer (zero Unity dependencies)
    Wire.cs            Custom binary protocol (magic, version, 14 message types, bounds checks)
    CoopSession.cs     Star-topology host/guest session, relay, epoch body ownership, rate limits
    PoseBuffer.cs      Adaptive jitter-compensated snapshot interpolation & extrapolation
    CoopLobby.cs       Steam Rich Presence discovery & allowlist management
    SteamTransport.cs  Steamworks P2P transport over ITransport
    UdpTransport.cs    Non-blocking UDP transport for local/LAN testing
  Core/BotPose.cs      Deterministic synthetic trajectories for automated testing
  *.cs                 Unity / BepInEx 6 IL2CPP plugin, Harmony patches, VR & flat UI panels
tests/PoolsCoop.Tests/ Pure .NET 8 console harness (25 suites, 246 checks, 30k-packet fuzzer)
dist/                  Prebuilt PoolsCoop.dll and its SHA-256 checksum
docs/                  Engineering notes (NOTES.md) and Russian README (README.ru.md)
```

## Build & Test from Source

### Run the offline network test suite (Windows, Linux, or macOS)

No game installation or NuGet packages required — only **.NET 8 SDK**:

```bash
dotnet run --project tests/PoolsCoop.Tests -c Release
```

Runs 25 test suites (246 checks) covering wire serialization, truncation, 30% packet loss + 20% duplicates + 250 ms jitter, epoch convergence, impersonation checks, 30,000 fuzzed packets, real loopback UDP sockets, and fake-Steam P2P/lobby flows.

### Build `PoolsCoop.dll` (Windows)

Requires **.NET 8 SDK** and a POOLS install with BepInEx run once (to generate `BepInEx\interop`):

```powershell
dotnet build src\PoolsCoop\PoolsCoop.csproj -c Release -p:GameDir="C:\...\steamapps\common\Pools" -o out
```

Flat and VR builds differ in several Unity/game members; verify that changes compile against **both** the VR (`POOLSVR`) and flat `GameDir` paths to avoid runtime `MissingMethodException`. After building, copy `out\PoolsCoop.dll` to `dist\` and update `dist\PoolsCoop.dll.sha256`.

## Contributing & Security

- Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
- Report security issues privately as described in [SECURITY.md](SECURITY.md).
- Check the [pinned roadmap issue](https://github.com/duqisuki/pools-coop/issues) for upcoming milestones and [`good first issue`](https://github.com/duqisuki/pools-coop/labels/good%20first%20issue) tasks.

## License

Mod source code is licensed under the [MIT License](LICENSE). BepInEx 6 is downloaded separately at install time under its own license.
