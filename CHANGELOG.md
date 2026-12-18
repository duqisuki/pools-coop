# Changelog

All notable changes to **POOLS Co-op** are documented in this file.
Detailed engineering measurements and test logs live in [docs/NOTES.md](docs/NOTES.md).

## [Unreleased]

### Fixed
- Player names longer than 24 bytes in UTF-8 (for example Cyrillic, CJK or emoji) are now cut at a character boundary instead of inside a character, so other players no longer see a `�` at the end of the name.

## [0.3.2] - 2026-11-10

### Fixed
- Fixed mod loading when the VR build (`POOLSVR\POOLS.exe`) is launched as a child process from the flat build: cleared inherited `DOORSTOP_DISABLE` in `Plugin.Load()` and set `ignore_disable_switch = true` in `doorstop_config.ini` during installation.

### Verified
- Completed live end-to-end playtesting with a second real player over Steam P2P, including the VR build with a headset.

## [0.3.1] - 2026-11-08

### Added
- Shared random and scare audio sync (`Sound` message type 14): host-driven `ScatteredOneShotAudioPlayer`, `OffScreenDetectorAudioPlayer`, `PlayOneSoundTrigger`, and shared session seed for `OnStartRandomEvent`.
- Water slosh and splash audio when remote players move hands or swim across water surfaces.
- Installer now reports install / update / up-to-date status with DLL file versions and bypasses GitHub raw cache on updates.

### Fixed
- Fixed idle client timeout under packet loss by increasing keep-alive pings to 500 ms and having the host respond with `Bye` to unknown connections so clients rejoin immediately (246 offline checks passing).

## [0.3.0] - 2026-11-08

### Added
- Real in-game male/female VR hand models with per-finger bend syncing (12-byte backward-compatible `Pose` packet extension) and skin tone matching.
- Footstep and water splash synchronization (`Fx` message type 13) with rate limiting and sender-ID enforcement.
- In-game **CO-OP** buttons in both flat-screen (`F7`/`F8` + corner button) and VR world-space main/pause menus.
- VR hand-held physics object priority (`Hand.holdingObj.body`) and automatic claiming of moving doors/props.
- One-line PowerShell installer (`install.ps1`) with SHA-256 verification and manifest-based `uninstall.bat`.

### Fixed
- Resolved `MissingMethodException` in the flat build caused by VR-only `RigidbodyRippleSpawner.vrHandWaterDetector`.
