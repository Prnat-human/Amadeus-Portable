# Amadeus Portable · Windows x64

**最新版本：v1.1.0（2026-12-18）** · Gitee 说明页：https://gitee.com/natural-birth/amedeus-installation-package

Amadeus 桌面版整合包的公开下载仓库。仓库只提供经检查的安装包与使用说明，不包含任何个人配置、账号数据、API Key、聊天记录或记忆。

## 下载

安装包在 **[Releases](../../releases/latest)** 中。完整压缩包约 5.93 GB，超过 GitHub 单个文件的限制，因此按 1.6 GB 分成 4 个分卷：

- `Amadeus-Portable-Windows-x64.zip.part1`
- `Amadeus-Portable-Windows-x64.zip.part2`
- `Amadeus-Portable-Windows-x64.zip.part3`
- `Amadeus-Portable-Windows-x64.zip.part4`
- `SHA256SUMS.txt`（完整 zip 与各分卷的校验值）

请把 4 个分卷下载到**同一个文件夹**。

## 合并与解压

在 Windows 中打开该文件夹的命令提示符（CMD），执行：

```bat
copy /b Amadeus-Portable-Windows-x64.zip.part1+Amadeus-Portable-Windows-x64.zip.part2+Amadeus-Portable-Windows-x64.zip.part3+Amadeus-Portable-Windows-x64.zip.part4 Amadeus-Portable-Windows-x64.zip
```

然后校验完整文件（PowerShell）：

```powershell
Get-FileHash .\Amadeus-Portable-Windows-x64.zip -Algorithm SHA256
```

结果应与 `SHA256SUMS.txt` 中完整 zip 的 SHA-256 一致。确认后使用 **7-Zip** 解压，得到 `Amadeus-Portable-Windows-x64` 文件夹。

## 首次运行

1. 进入解压后的文件夹，双击 **`配置向导.bat`**；
2. 按向导填写自己的模型与语音配置（API Key 只保存在本机）；
3. 完成后双击 **`启动 Amadeus.bat`**，或使用向导创建的桌面快捷方式。

系统要求：Windows 10/11 x64；建议 16 GB 以上内存、至少预留 15 GB 磁盘空间（含解压后的程序）。不需要安装 Python、Node 或 Electron。

## 包含的功能

- 角色桌面伙伴与聊天；
- 本地 GPT-SoVITS 语音（可选）与云端 TTS/ASR（可选）；
- 陪伴小卡片中的 **C 学习（Dev-C++ 伴学）**：需要本机另行安装 Embarcadero Dev-C++ 6.3；可一键接入/恢复；
- 陪伴小卡片中的 **B 站陪看**：内嵌窗口，读取标题/简介、可见字幕、弹幕、评论，并可选择“看画面”；只读，不会自动发弹幕/评论；
- 快捷小卡片与壁纸输入栏均可调节 AI 语音音量；
- 其他整合包原有功能。

## 隐私说明

- 安装包不包含 API Key、登录 Cookie、聊天记录、长期记忆、个人设置、日志或账号资产；
- 包内的 `.env.starter` 只是通用空白配置示例，首次运行必须填写使用者自己的 Key；
- 使用云端语音/ASR 时，相关服务（例如 SiliconFlow）是第三方付费 API，按量计费，**不是本项目的必需项**；不开启云端语音时无需充值；
- 本仓库不提供任何人的账号、密钥或额度。

## 说明

- 安装包内置的第三方组件与其许可文件随包提供；
- 如遇到启动、路径或依赖问题，请先阅读安装包中的 `README-使用说明.md`；
- 本仓库仅分发安装包，不包含 Amadeus 开发源码。
