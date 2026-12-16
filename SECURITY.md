# Security Policy

## Supported Versions

Only the latest `0.3.x` release is actively supported with security fixes.

| Version | Supported |
| ------- | --------- |
| 0.3.x   | Yes       |
| < 0.3.0 | No        |

## Security Model

POOLS Co-op handles untrusted network packets over Steam P2P / UDP and downloads BepInEx during installation. Its current safeguards are:

- **Installer integrity (`install.ps1`):** pins BepInEx 6 IL2CPP build 793 (`6.0.0-be.793+dbc82f0`) and verifies the SHA-256 hash of both the BepInEx archive and `PoolsCoop.dll` before copying any files.
- **Peer access control (`SteamTransport.cs`, `CoopLobby.cs`):** Steam sessions accept packets only from explicitly allowlisted Steam friends discovered via Steam Rich Presence. Strangers are dropped and counted separately.
- **Sender impersonation checks (`CoopSession.cs`):** the host enforces that relayed poses, events, effects, sounds, and body updates match the authenticated peer's assigned player ID.
- **Bounds-checked binary parsing (`Wire.cs`):** every packet read is bounds-checked and validated against finite world-space/quaternion ranges (`IsSane`) and per-second rate limits, exercised by a 30,000-packet fuzz test in CI.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities (such as remote crashes, packet parsing bugs, allowlist bypasses, or installer supply-chain issues).

Instead:

1. Use **GitHub Private Vulnerability Reporting** on this repository (**Security → Advisories → Report a vulnerability**).
2. Include the affected version (`PoolsCoop.dll` version or commit hash), reproduction steps or a minimal packet/input sample, and impact.

You can expect an initial acknowledgement within **7 days** and a coordinated fix/advisory before public disclosure.
