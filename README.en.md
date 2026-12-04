# TapeVaultX — Magnetic Key Security System
Festice Laboratory | Windows 11 x64 | v0.3.0-beta (Preview 03)

[日本語](README.md) | [简体中文](README.zh-CN.md)

An experimental offline password vault that uses recorded stereo audio as a personal cryptographic key. The developer successfully unlocked a vault using a Sony WM-2 cassette player and also verified operation on the original Walkman, Sony TPS-L2.

**BETA: Not security audited. Use dummy account information only, not real or important passwords. Keep separate encrypted backups.**

## Download

[![Download for Windows 11 x64](https://img.shields.io/badge/Download-v0.3.0--beta-238636?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/festice32570/TapeVaultX/releases/download/v0.3.0-beta/TapeVaultX-v0.3.0-beta-win-x64.zip)

**[Download for Windows 11 x64 — v0.3.0-beta (ZIP)](https://github.com/festice32570/TapeVaultX/releases/download/v0.3.0-beta/TapeVaultX-v0.3.0-beta-win-x64.zip)**

Approx. 390 KiB, portable ZIP. Beta: use dummy data only.

[Release details](https://github.com/festice32570/TapeVaultX/releases/tag/v0.3.0-beta) · [SHA-256 checksum](https://github.com/festice32570/TapeVaultX/releases/download/v0.3.0-beta/SHA256SUMS.txt)

## Requirements and media
- Windows 11 x64, usable TPM 2.0, [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
- Stereo audio input/output, a recorder and player, audio cables and a recordable medium.
- Cassette: verified on Sony WM-2 and TPS-L2 (the original Walkman). MD (MiniDisc): possible in principle, not yet tested; start with SP stereo because ATRAC compression may affect decoding. DAT: possible in principle, not yet tested; use stereo PCM at 44.1/48 kHz.
- CD-R or other offline storage for emergency recovery.

Download the ZIP from Releases, verify its SHA-256, extract all files and run TapeVaultX.exe. The executable is unsigned. Administrator privileges are normally unnecessary. Select Japanese, English or Simplified Chinese from **Language / 言語 / 语言**. Applying the language restarts the application and locks the vault.

## Setup and use
1. Connect PC stereo output to the recorder LINE IN. For playback, connect the player headphone/LINE OUT to a physical stereo input. Disable loopback and mono mixing. Choose input and output devices in the app.
2. Use **Test signal** to adjust the recorder's own level meter. This signal has no secret key. Avoid clipping. For cassette, disable automatic level/noise reduction if possible. OUT shows generated digital levels, not the external recorder's actual level.
3. Use **Input monitor** to check both playback channels. Adjust IN L/R into the green target range of -18 to -6 dBFS peak. Above -3 dBFS is a warning; CLIP means reduce volume. Cancel monitoring and return to the start.
4. Click **New vault**, choose new .tpv vault and .tvr recovery token paths, then set distinct master and emergency recovery passwords of at least 16 characters each.
5. Prepare your recorder. Start recording during the countdown. Record the entire calibration signal (60 seconds by default) and the following ~10.4 seconds of secret key data. Do not adjust levels during key data.
6. Stop recording and return to the start. Connect your player and follow the PLAY prompt. Adjust input during the calibration signal. Successful verification creates and unlocks the vault.
7. Click **Add** to register service, user ID, password and notes. Changes are encrypted automatically. Add/Edit are disabled while locked.
8. To unlock later, select **Audio key unlock**, choose the .tpv file, play your recording and enter the master password. Stop playback when the key is received.

## Recovery
Burn the .tpv vault and .tvr recovery token to a **data CD-R** using Windows or other disc-writing software. Verify the disc and test recovery with dummy data. Keep the recovery password separate. The token is secret; do not leave it in cloud storage or on an unprotected PC. Use **CD recovery** with the two files and recovery password if the original TPM or recording is lost. **Reissue key** enrolls a new recording and the current TPM. Old backups may remain accessible using old keys. Keep current encrypted backups; discs may deteriorate. Audio CD and direct burning are not implemented.

## Audio settings
| Setting | Default | Range |
|---|---:|---:|
| Calibration | 60 s | 5–120 s |
| Recording delay | 5 s | 0–60 s |
| Playback delay | 3 s | 0–60 s |
| Authentication timeout | 130 s | 30–300 s |

Allow at least calibration duration / 0.8 + 25 seconds for slow playback. Existing longer recordings may need a longer timeout.

## Security and limitations
A new vault or key reissue generates a random 256-bit audio key. L: 1200/2400 Hz FSK; R: 3150 Hz pilot for speed correction. The app repeats the key frame eight times. Normal unlocking requires the audio key, TPM and master password. AES-256-GCM, Argon2id and HKDF-SHA-256 are used; every save generates a new data key. Recovery has an independent token/password path. Vault entries are encrypted at rest.

Synthetic speed tests at 80–120% with periodic variation and noise passed; real-world tolerance varies. MD/DAT are untested. Mono and advanced error correction are not supported.

Recorded audio can be copied. The app has no direct WAV/MP3 import and rejects some known virtual devices, but cannot prove physical media origin or prevent replay. TPM does not authenticate the audio source. Malware on the same PC may steal keys or decrypted data. Memory, page files and clipboard history may retain sensitive information. Not a substitute for online MFA or passkeys. No independent security audit.

## Feedback and distribution
Report player/recorder/interface models, Windows version and symptoms in Issues. Never share key recordings, .tpv/.tvr files, passwords or personal information.

Closed-source binary distribution. Third-party licenses are in THIRD-PARTY-NOTICES.txt. Independent project, not affiliated with Sony or Yamaha.
