# Third-party licenses / source availability

## TapeVaultX Lite (v0.8.1-beta)
This release incorporates Open Watcom C/C++ 2.0 runtime code, including clib3r.lib and math387r.lib. The corresponding Open Watcom source code is available under the Sybase Open Watcom Public License 1.0 at:
https://github.com/open-watcom/open-watcom-v2/tree/b97dd4e41d5565caf7a114202961235caa070836
Source archive: https://github.com/open-watcom/open-watcom-v2/archive/b97dd4e41d5565caf7a114202961235caa070836.zip
Build: 2026-11-27. The matching upstream binary snapshot SHA-256 is dc49e26e536a19f6ab4ff36372917cba3e4c05966eb0474209ba8b40e414bc90.
The full license is included in the release ZIP as OPEN-WATCOM-LICENSE.txt. Use, reproduction, modification or distribution of the Covered Code constitutes acceptance of its license. If you do not accept all its terms, do not use the Covered Code in any manner. These terms apply to the Open Watcom Covered Code, not independently developed TapeVaultX code.

Argon2 reference 20190702: CC0-1.0 selected (including the upstream CC0 BLAKE2 code); core.c has a compiler-compatibility modification. https://github.com/P-H-C/phc-winner-argon2/releases/tag/20190702 . See ARGON2-LICENSE.txt in the ZIP.
BearSSL 0.6: MIT, Copyright (c) 2016 and 2017 Thomas Pornin. https://bearssl.org/ . See BEARSSL-LICENSE.txt in the ZIP.

## TapeVaultX full (v0.8.1-beta)
NAudio 2.2.1 and its Core, Wasapi, Asio, Midi, WinForms and WinMM packages: MIT. Copyright 2020 Mark Heath; NuGet metadata: c Mark Heath 2023. https://github.com/naudio/NAudio
Konscious.Security.Cryptography.Argon2 1.3.1 and Blake2 1.1.1: MIT, (c) 2024 Keef Aragon. https://github.com/kmaragon/Konscious.Security.Cryptography
The complete MIT notices are included in THIRD-PARTY-NOTICES.txt in the release ZIP.

## Distribution notes
Full: license-document update only; application binaries are unchanged. Lite: source availability notice embedded in the executable and accessible from the Licenses / Source menu. See the release documentation for verification status.
