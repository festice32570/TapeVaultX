# TapeVaultX Lite — 音频介质直接记录

**ふぇすちんLaboratory | Windows XP 及以上（x86）| v0.8.1-beta**

[完整版主页](README.zh-CN.md) | [日本語](LITE.md) | [English](LITE.en.md)

## 这款软件是做什么的？

**它可以像在磁带上写信一样，将文字保存在磁带中。**
不录音乐，而是将文字转换成声音进行录制，再播放磁带，就能在电脑上恢复原文。
在 Windows Vista 及以上系统中，还可以设置口令（至少16个字符的密码）对录音进行加密。Windows XP 不支持加密。

Lite 版将文字本身保存在磁带上。如果想用磁带作为钥匙打开电脑里的保险箱，请选择[完整版](README.zh-CN.md)。

注意：录音可以被复制。本软件是未经安全审计的测试版，请仅使用测试文字，不要存储真实秘密。

[![Download Lite](https://img.shields.io/badge/Download_Lite-v0.8.1--beta-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/TapeVaultX-Lite-v0.8.1-beta-win-x86.zip)

**[下载 Lite ZIP](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/TapeVaultX-Lite-v0.8.1-beta-win-x86.zip)** · [发布说明](https://github.com/festice32570/TapeVaultX/releases/tag/lite-v0.8.1-beta) · [SHA-256](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/LITE-SHA256SUMS.txt)

轻量版专注于直接录制、读取和验证文字。单个原生32位 EXE（206 KiB），无需 .NET、TPM 或额外运行库。兼容完整版的 v2 加密和 v3 未加密直接记录格式，不含电脑密码库、TPM 认证及 CD 恢复。

## 系统兼容性

| 系统 | 音频方式 | 加密及解密 | 验证状态 |
|---|---|---|---|
| XP | WinMM，默认设备 | 不支持 | 本构建已确认启动及界面显示 |
| Vista | WASAPI / WinMM | 支持 | 目标系统，未实测 |
| 7 | WASAPI / WinMM | 支持 | 本构建已确认启动及界面显示 |
| 8 / 8.1 / 10 | WASAPI / WinMM | 支持 | 目标系统，尚未逐一验证 |
| 11 | WASAPI / WinMM | 支持 | 新版自检通过；界面与音频尚待复测 |
| 98 / 98 SE / Me / 2000 | WinMM | 不支持 | 不在支持范围，可能运行但不保证 |

Windows 98 仅确认启动及界面显示，录制、读取、校验等功能尚未验证。Windows 98/Me/2000 不属于正式支持范围。Windows 95 不在目标范围。

## 音频设置和使用

**必须使用立体声输入输出，禁止单声道混合。** 左声道为 1200/2400 Hz、300 bps FSK，右声道为 3150 Hz 导频，补偿速度波动。输入和输出可分别设置，方式保存于 INI。自动模式在 Vista 及以上优先使用 WASAPI，否则使用 WinMM。WASAPI 可单独选择设备；WinMM 仅使用 Windows 默认设备，灰色设备栏属正常。点击 Windows 声音设置按钮，按系统提示设置默认设备。XP：控制面板 > 声音和音频设备 > 音频。

1. 连接物理立体声输出与录音机、播放器与立体声输入；麦克风输入需适当衰减及隔直。
2. 使用测试信号和输入监测，调整至绿色区域 −18 至 −6 dBFS，避免削波。
3. 设置可用录音时间、校准信号时长及文字，选择密码保护（若可用）。
4. 点击写入，在五秒倒计时内开始录音。完成后停止、倒带并验证或读取。
5. 加密记录需要 Vista 及以上系统，接收后输入专用密码并解密。

## 加密和限制

AES-256-GCM、Argon2id（64 MiB、3次迭代、2通道），密码至少16字符，需至少80 MiB 可用内存。未加密录音可被任何人读取和修改。音频可复制，无法防止离线密码猜测，忘记密码无法恢复。旧 v1 加密直接记录请使用完整版。支持日语和英语界面（日语需要 CP932）。MD/DAT 尚未实测。

**未经安全审计的测试版，只使用虚拟文字，不要存储真实秘密。** 避免覆盖重要录音并单独备份。

通过 [Issues](https://github.com/festice32570/TapeVaultX/issues) 提交系统、设备、音频方式及故障信息。音频诊断可保存 audio-devices.txt，audio-log.txt 记录操作结果。附带 WASAPITEST.BAT（Vista 及以上）与 SELFTEST.BAT（XP 及以上）。分享日志前请检查设备名称。

仅发布编译后的程序及文档，附带 Open Watcom、Argon2、BearSSL 许可证。


通过 Licenses / Source 菜单查看许可证及对应源代码信息。[第三方许可证](THIRD-PARTY-LICENSES.md)


[各系统运行截图](README.zh-CN.md#运行截图)
