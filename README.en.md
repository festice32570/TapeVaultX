# TapeVaultX — Magnetic Key Security System

Full v0.8.1-beta is a documentation-only license update; tested binaries are unchanged.

[Third-party licenses and source availability](THIRD-PARTY-LICENSES.md)
ふぇすちんLaboratory | Windows 11 x64 | v0.8.1-beta

[日本語](README.md) | [简体中文](README.zh-CN.md)

An experimental offline password vault that uses recorded stereo audio as a personal cryptographic key. The developer successfully unlocked a vault using a Sony WM-2 cassette player and also verified operation on the original Walkman, Sony TPS-L2.

**BETA: Not security audited. Use dummy account information only, not real or important passwords. Keep separate encrypted backups.**

## What does this software do?

Simply put, **it turns a cassette tape into a safe key or a secret letter.**

### ① Use a cassette as a safe key (Full edition only)

Imagine a locked safe on your computer for storing passwords and other information.
The contents stay on the PC, while one of the keys needed to open the safe is recorded on a cassette.
Play the cassette to read the key, then enter your passphrase (a master password of at least 16 characters) on the registered PC to unlock the safe.

**The cassette holds a key to the safe, not its contents.**

### ② Store a secret letter on a cassette (Full and Lite)

Instead of recording music, turn your typed text into sound and record it on tape.
Play it back into your PC to recover the original text. You can also protect the recording with a passphrase (a password of at least 16 characters).

**In this mode, the text itself is stored on the cassette.** Lite on Windows XP does not support passphrase encryption.

Note: Audio recordings can be copied in either mode. This is an unaudited beta; use dummy text and account information, not real secrets.

## Full or Lite — which should I choose?

| Full edition | [Lite edition](LITE.en.md) |
|---|---|
| **Use a cassette as a key to unlock a password vault on your PC.** Also supports direct text recording. | **Record and read text directly on tape.** A lightweight recorder only. |
| Windows 11 (64-bit) | Windows XP and later (32-bit EXE) |
| Japanese, English, Simplified Chinese | Japanese, English |

**Choose Full for a password vault, or Lite if you only want to store text on tape.**

The Full vault requires TPM 2.0. Lite needs no TPM; XP supports unencrypted recordings only (encryption/decryption requires Vista or later).

## Download

[![Download for Windows 11 x64](https://img.shields.io/badge/Download-v0.8.1--beta-238636?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/festice32570/TapeVaultX/releases/download/v0.8.1-beta/TapeVaultX-v0.8.1-beta-win-x64.zip)

**[Download for Windows 11 x64 — v0.8.1-beta (ZIP)](https://github.com/festice32570/TapeVaultX/releases/download/v0.8.1-beta/TapeVaultX-v0.8.1-beta-win-x64.zip)**

Portable ZIP. Beta: use dummy data only.

[Release details](https://github.com/festice32570/TapeVaultX/releases/tag/v0.8.1-beta) · [SHA-256 checksum](https://github.com/festice32570/TapeVaultX/releases/download/v0.8.1-beta/SHA256SUMS.txt)

### TapeVaultX Lite — Windows XP and later

**[Lite documentation and downloads](LITE.en.md)**

[![Download Lite](https://img.shields.io/badge/Download_Lite-v0.8.1--beta-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/TapeVaultX-Lite-v0.8.1-beta-win-x86.zip)

Single native 32-bit EXE for direct recording only. XP and 7 are target systems; startup and UI display have been confirmed for this build. Windows 98-era systems may work but are not supported targets. Encryption/decryption requires Vista or later.


## Screenshots

**Windows 11 — TapeVaultX (Full edition)**

<img src="screenshots/windows-11-full.png" alt="Windows 11 — TapeVaultX full edition" width="850">

**TapeVaultX Lite**

| Windows XP | Windows 7 | Windows 98 (startup only) |
|---|---|---|
| <img src="screenshots/windows-xp-lite.png" alt="Windows XP — Lite" width="260"> | <img src="screenshots/windows-7-lite.png" alt="Windows 7 — Lite" width="260"> | <img src="screenshots/windows-98-lite.png" alt="Windows 98 — Lite startup only" width="260"> |

> **Windows 98:** Only startup and UI display have been confirmed. Recording, reading, verification and other functions remain untested. Windows 98 is not an officially supported target, and the software may not work correctly.

## Features

The full edition retains the tested binaries; the new Lite build passed Windows 11 self-tests. Input and output can independently select WASAPI or WinMM. Auto uses WASAPI; compatibility mode uses Windows defaults. Added sound settings shortcut, stereo-only notice, audio diagnostics and persisted backend settings. The full edition retains its existing encryption, TPM authentication and recording formats.

## Two modes

| | Vault authentication (PC storage) | Direct recording (audio storage) |
|---|---|---|
| Stored data | Encrypted PC vault; only the audio key on tape | Text itself recorded as audio |
| Password | Master password required | Optional dedicated password (16+ characters) |
| TPM 2.0 | Required for normal unlock | Not used |
| CD recovery | Supported | Not supported |

Switching to the Direct recording tab locks the normal vault. Normal authentication and direct recordings use distinct signal formats.

### Direct write and read

1. Select the **Direct recording** tab and **Direct write**. No vault needs to be created or unlocked.
2. Choose nominal tape length (both sides) and usable recording time in minutes and seconds. Defaults reserve about one third of a side: C-30 10 min, C-46 15 min, C-60 20 min, C-90 30 min, C-120 40 min. Custom is available for MD/DAT. Set the limit below the actual remaining time.
3. Enter text and check the UTF-8 byte count, capacity and estimated recording time, including calibration, delay and reserve. Over-capacity input cannot proceed.
4. Select password protection (recommended) or no password. Protected recordings require a dedicated password of at least 16 characters; unprotected recordings are **not encrypted**.
5. Prepare the recorder and start during the countdown. Record the calibration signal (60 seconds by default) and all data blocks. Avoid overwriting existing recordings.
6. Stop, rewind and play back to verify the entire recording. Do not rely on unverified recordings.
7. Select **Direct read**, set a maximum reading duration in minutes and play from the start. Reading finishes automatically when all blocks are received, regardless of the timeout. Protection mode is detected automatically; only encrypted recordings ask for a password. Reveal the text using the display checkbox.

Recording duration depends on text size, not the full selected time. Each block is recorded three times; duplicates are discarded during reading. With default settings, C-60 at 20 minutes has an estimated capacity of 10,633 UTF-8 bytes (10,633 ASCII characters, or about 3,544 typical three-byte characters). Actual results depend on the equipment.

**Important:** Password protection uses AES-256-GCM and Argon2id. Unprotected recordings use a checksum only, not encryption or malicious-tamper protection; anyone with the recording can read it. Direct recordings are not TPM-bound and can be copied or subjected to offline guessing. Lost passwords or unrecoverable blocks cannot be restored through CD recovery. Use dummy text only.

The developer reported a successful physical direct-recording test. Not all media, durations and protection-mode combinations have been physically tested. Automated checks passed for legacy normal audio/calibration byte identity, vault unlock/recovery/reissue, multi-block decoding, legacy direct reading and optional password detection.

## Requirements and media
- Windows 11 x64 (usable TPM 2.0 for vault authentication only), [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
- Stereo audio input/output, a recorder and player, audio cables and a recordable medium.
- Cassette: verified on Sony WM-2 and TPS-L2 (the original Walkman). MD (MiniDisc): possible in principle, not yet tested; start with SP stereo because ATRAC compression may affect decoding. DAT: possible in principle, not yet tested; use stereo PCM at 44.1/48 kHz.
- CD-R or other offline storage for emergency recovery.

Download the ZIP from Releases, verify its SHA-256, extract all files and run TapeVaultX.exe. The executable is unsigned. Administrator privileges are normally unnecessary. Select Japanese, English or Simplified Chinese from **Language / 言語 / 语言**. Applying the language restarts the application and locks the vault.

## Setup and use
1. Connect PC stereo output to the recorder LINE IN. For playback, connect the player headphone/LINE OUT to a physical stereo input. Disable loopback and mono mixing. Choose input and output devices in the app.
2. Use **Test signal** to adjust the recorder's own level meter. This signal has no secret key. Avoid clipping. For cassette, disable automatic level/noise reduction if possible. OUT shows generated digital levels, not the external recorder's actual level.
3. Use **Input monitor** to check both playback channels. Adjust IN L/R into the green target range of -18 to -6 dBFS peak. Above -3 dBFS is a warning; CLIP means reduce volume. Cancel monitoring and return to the start.
4. On the **Vault authentication** tab, click **New vault**, choose new .tpv vault and .tvr recovery token paths, then set distinct master and emergency recovery passwords of at least 16 characters each.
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
Report player/recorder/interface models, Windows version and symptoms in Issues. Never share key or direct recordings, .tpv/.tvr files, passwords or personal information.

Closed-source binary distribution. Third-party licenses are in THIRD-PARTY-NOTICES.txt. Independent project, not affiliated with Sony or Yamaha.
