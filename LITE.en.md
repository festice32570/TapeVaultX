# TapeVaultX Lite — Direct audio recording

**ふぇすちんLaboratory | Windows XP and later (x86) | v0.8.1-beta**

[Main edition](README.en.md) | [日本語](LITE.md) | [简体中文](LITE.zh-CN.md)

## What does this software do?

**It lets you store text on a cassette, like writing a letter on tape.**
Instead of music, record your text as sound, then play it back into your PC to recover the original message.
On Windows Vista and later, you can also encrypt the recording with a passphrase (a password of at least 16 characters). Windows XP does not support encryption.

Lite stores the text itself on tape. If you want to use a cassette as a key to unlock a safe on your PC, choose the [Full edition](README.en.md).

Note: Audio recordings can be copied. This is an unaudited beta; use dummy text, not real secrets.

[![Download Lite](https://img.shields.io/badge/Download_Lite-v0.8.1--beta-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/TapeVaultX-Lite-v0.8.1-beta-win-x86.zip)

**[Download Lite ZIP](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/TapeVaultX-Lite-v0.8.1-beta-win-x86.zip)** · [Release notes](https://github.com/festice32570/TapeVaultX/releases/tag/lite-v0.8.1-beta) · [SHA-256](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/LITE-SHA256SUMS.txt)

Lite records, reads and verifies text directly on audio media. A single native 32-bit EXE (206 KiB), no .NET, TPM or additional runtime. Compatible with the full edition's v2 encrypted and v3 unencrypted direct recordings. PC vault, TPM authentication and CD recovery are not included.

## Windows support

| OS | Audio backend | Encryption/decryption | Test status |
|---|---|---|---|
| XP | WinMM, default devices | No | Startup/UI confirmed for this build |
| Vista | WASAPI / WinMM | Yes | Target, not physically verified |
| 7 | WASAPI / WinMM | Yes | Startup/UI confirmed for this build |
| 8 / 8.1 / 10 | WASAPI / WinMM | Yes | Target, individually unverified |
| 11 | WASAPI / WinMM | Yes | New build self-tests passed; GUI/audio retest pending |
| 98 / 98 SE / Me / 2000 | WinMM | No | Outside supported targets; may work, not guaranteed |

Windows 98 startup/UI only has been confirmed; recording, reading, verification and other functions are untested. Windows 98/Me/2000 are not supported targets. Windows 95 is outside the target.

## Audio settings and use

**Stereo input/output required. No mono mixing.** Left: FSK 1200/2400 Hz, 300 bps; right: 3150 Hz pilot for timebase compensation. Input and output modes are independent and saved in the INI file. Auto selects WASAPI on Vista+ when available, otherwise WinMM. WASAPI allows individual selection; WinMM uses Windows defaults only (grey selectors are intentional). Open Windows sound settings with the button and follow the OS-specific guide. For XP use Control Panel > Sounds and Audio Devices > Audio.

1. Connect physical stereo output to the recorder and the player to stereo input. Use appropriate attenuation/DC blocking for microphone inputs.
2. Use Test signal and Input monitor; aim for the green −18 to −6 dBFS range without clipping.
3. Set usable tape time and calibration seconds, enter text, then choose protection if available.
4. Click Write; start the recorder during the five-second countdown. Stop, rewind and Verify or Read.
5. Encrypted recordings require Vista or later; enter the dedicated password and click Decrypt.

## Encryption and limitations

AES-256-GCM with Argon2id (64 MiB, 3 iterations, 2 lanes). Minimum 16-character password; at least 80 MiB available memory required. Unencrypted recordings can be read or modified by anyone. Audio copies and offline password guessing remain possible; forgotten passwords cannot be recovered. Legacy v1 encrypted direct recordings require the full edition. Japanese/English UI (Japanese requires CP932). MD/DAT are not physically verified.

**Unaudited beta: use dummy text only, not real secrets.** Keep separate backups and avoid overwriting important recordings.

Report results at [Issues](https://github.com/festice32570/TapeVaultX/issues) with OS, device, backend and symptoms. Audio diagnostics exports audio-devices.txt; audio-log.txt contains operation results. WASAPITEST.BAT (Vista+) and SELFTEST.BAT (XP+) are included. Review device names before sharing logs.

Compiled binaries and documentation only; Open Watcom, Argon2 and BearSSL license notices are included.


Open Licenses / Source to view license and corresponding source information. [Third-party licenses](THIRD-PARTY-LICENSES.md)


[Screenshots by OS](README.en.md#screenshots)
