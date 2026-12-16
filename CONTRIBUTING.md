# Contributing to POOLS Co-op

Thank you for your interest in contributing to **POOLS Co-op**.
You can work on the networking layer, binary protocol, interpolation buffer, and test suite **without owning the game** on Windows, Linux, or macOS.

## Prerequisites

- **For networking, protocol, and tests:** [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) only (zero NuGet dependencies, zero Unity dependencies).
- **For the in-game BepInEx plugin:** Windows, .NET 8 SDK, and a local POOLS install with BepInEx 6 IL2CPP run once so `BepInEx\interop` exists.

## Quick Start (Offline Tests)

Run the full 25-suite (246-check) test harness:

```bash
dotnet run --project tests/PoolsCoop.Tests -c Release
```

Expected output ends with `ALL OK (246 checks)` and exit code `0`.

## Building the Game Plugin

Compile against a test copy of the game (never your real save directory):

```powershell
# VR build
dotnet build src\PoolsCoop\PoolsCoop.csproj -c Release -p:GameDir="C:\path\to\Pools\POOLSVR" -o out-vr

# Flat build (required check: flat and VR game assemblies differ in a few members)
dotnet build src\PoolsCoop\PoolsCoop.csproj -c Release -p:GameDir="C:\path\to\Pools" -o out-flat
```

Both builds must compile cleanly to prevent `MissingMethodException` at runtime in the flat build.

## Project Boundaries & Coding Guidelines

1. **Keep `src/PoolsCoop/Net/` and `src/PoolsCoop/Core/` pure .NET:** do not reference `UnityEngine`, `BepInEx`, or `Il2CppInterop` types there. All netcode logic must remain testable via `tests/PoolsCoop.Tests`.
2. **Maintain wire compatibility:** when extending packets in `Wire.cs`, append trailing optional bytes or add a new `MsgType` so older readers fail safely or ignore unknown trailing fields. Every `PacketReader` call must remain bounds-checked.
3. **Never patch `FMODUnity.RuntimeManager.PlayOneShot` with Harmony:** its `Il2CppSystem.Nullable<EventInstance>` return value breaks the native-to-managed trampoline (see [docs/NOTES.md](docs/NOTES.md)).
4. **Locale safety:** format numbers written to logs or network data with `CultureInfo.InvariantCulture`.
5. **No game files:** never commit POOLS binaries, assets, interop dumps, or save files.
6. **Binary checksums:** if a PR intentionally updates `dist/PoolsCoop.dll`, regenerate `dist/PoolsCoop.dll.sha256` with lowercase hex SHA-256. CI enforces this match.

## Pull Request Checklist

- [ ] `dotnet run --project tests/PoolsCoop.Tests -c Release` passes with 0 failures.
- [ ] New protocol or session behavior includes tests in `tests/PoolsCoop.Tests/Program.cs`.
- [ ] Plugin changes were compile-checked against both Flat and VR `GameDir` (or clearly noted if you do not have the game installed).
- [ ] `dist/PoolsCoop.dll.sha256` matches `dist/PoolsCoop.dll` (verified automatically by GitHub Actions).
- [ ] Documentation (`README.md`, `CHANGELOG.md`, or `docs/NOTES.md`) updated when user-facing behavior changes.
