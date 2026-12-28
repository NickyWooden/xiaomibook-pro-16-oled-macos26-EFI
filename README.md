# 小米 Book Pro 16 2022 OLED 黑苹果 EFI

在 **Xiaomi Book Pro 16 2022 OLED**（主板 TM2121 / i5-1240P / Iris Xe `8086:46A6` / 16 GB）上运行 macOS Tahoe 26 的 **OpenCore 1.0.8** EFI。  
基于 [duzizoulai/TM2117-Hackintosh](https://github.com/duzizoulai/TM2117-Hackintosh)（14 寸同平台工程）适配，针对 16 寸的 ACPI（FADT OEM Table ID = `XMCC2121`）与 OLED 屏做了修正。

> **English** — A working OpenCore 1.0.8 EFI for the Xiaomi Book Pro 16 2022 OLED (TM2121: i5-1240P, Iris Xe `8086:46A6`, 16 GB). Tested on macOS Tahoe 26.7.3 (25G342). Based on [TM2117-Hackintosh](https://github.com/duzizoulai/TM2117-Hackintosh). The SMBIOS identifiers have been replaced; Windows boot files and debug backups are not included. Generate your own SMBIOS before using iCloud/iMessage.
>
> 状态更新：**2026-12-26**。本仓库的 EFI 取自 16 寸实机 ESP，已整理为可分享版本。
>
> 状态更新：**2026-12-28**。新增 WhateverXe same-context detail-4 CSB 修复补丁与可选构建，见 [patches/WhateverXe-detail4](patches/WhateverXe-detail4/)。

---

## 使用前必读

### 1. SMBIOS 三码

本仓库 `EFI/OC/config.plist` 的 `PlatformInfo → Generic` 中，`MLB`、`SystemSerialNumber`、`SystemUUID` 和 `ROM` 已从原机值替换为一套新生成值（原机三码不包含在仓库中）。

- **公开仓库不建议多人共用同一套三码**：如果登录 iCloud / iMessage，请用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 按机型 **`MacBookPro16,1`** 重新生成 `Serial`、`MLB`，再生成新的 `SystemUUID` 和 `ROM` 并填入 `PlatformInfo → Generic`。
- 替换后可用 OpenCore 的 `ocvalidate` 校验（本仓库 `config.plist` 已用 OpenCore 1.0.8 校验通过）。
- 系统型号保持 **`MacBookPro16,1`**；不同型号不要直接套用本 EFI。

### 2. Windows 引导文件夹

本仓库的 EFI 只保留 **macOS 引导文件**：

- 已移除 `EFI/Microsoft`（Windows Boot Manager），只保留 `EFI/Boot`（OpenCore 自己的 `BOOTx64.EFI`）和 `EFI/OC`。
- 需要双系统的用户，请保留或恢复自己 ESP 里的 `EFI/Microsoft`；`.gitignore` 已忽略该目录，避免误提交。
- `EFI/OC/backup` 调试备份和 macOS 的 `._*` 残留文件也已清理。

### 3. HDR

**内置 OLED 的 HDR 目前不可用。**  
在系统设置中打开「高动态范围」会出现颜色发白或黑屏；本 EFI 不包含 HDR 相关 boot-args，请保持「高动态范围」关闭。

---

## 硬件与验收环境

| 项 | 配置 |
|---|---|
| 机型 | Xiaomi Book Pro 16 2022 OLED，主板 TM2121 |
| CPU | 12th Gen Intel Core i5-1240P |
| 核显 | Intel Iris Xe（设备 ID `46A6`） |
| 内存 | 16 GB |
| 内置屏 | Samsung SDC4173 / ATNA60YV06-0，3840×2400 OLED，60 Hz |
| 存储 | 内置 NVMe（macOS 位于 `disk0s4`） |
| Wi-Fi | Intel AX211 |
| 触控 | Goodix I2C HID 触控板 + 触摸屏 |
| BIOS | XMAAD6B0P1717（2022-12-13） |
| macOS | 26.7.3（25G342），Tahoe |
| OpenCore | 1.0.8，`SecureBootModel=Disabled` |

## EFI 内容

- **Bootloader**：OpenCore 1.0.8；`UEFI > Drivers` 为 `OpenRuntime.efi`、`OpenCanopy.efi`、`OpenHfsPlus.efi`。
- **启动菜单**：OpenCanopy + `Acidanthera\GoldenGate` 主题（macOS 11 风格），资源在 `EFI/OC/Resources`；默认隐藏 OpenShell、acpidump 和恢复项，**按空格**显示。
- **Kexts**：25 个，包含 WhateverXe、Lilu、VirtualSMC、VoodooI2C/VoodooI2CHID、VoodooPS2Controller、VoodooHDA_BL、ForbiddenItlwm、IntelBluetoothFirmware 等。
- **ACPI**：16 寸 FADT 复位补丁，以及 `SSDT-AWAC-DISABLE`、`SSDT-DEEPIDLE`、`SSDT-EC-TM2117`、`SSDT-LIDWAKE`、`SSDT-PEPFWD`、`SSDT-PLUG-ALT`、`SSDT-TM2117-HOTKEY`、`SSDT-TM2117-PNLF`、`SSDT-TM2117-TPD0-GPIO`、`SSDT-TM2117-TPL1`。
- **Tools**：`acpidump.efi`、`OpenShell.efi`。
- **未包含**：WhateverXe-Graphics 的 `.pkg`（需系统内单独安装）、TGLDmic CoreAudio HAL、安装期 `config-install*.plist`、Windows 引导文件夹、调试备份。

当前 boot-args：

```text
-allow3d -disablegfxfirmware -igfxdvmt msgbuf=1048576 -ibtcompatbeta lilucpu=16
-wex-d13-dc9-pwroff -wex-s0-csb-resync -s0ixwifipm -s0ixpwrbtnwake -s0ixecwake
-btleadv -tgldmic itlwm_he=1
```

| 参数 | 作用 |
|---|---|
| `-allow3d -disablegfxfirmware -igfxdvmt` | WhateverXe 核显加速；`-disablegfxfirmware` 不可去掉，否则加速失效 |
| `-wex-d13-dc9-pwroff -wex-s0-csb-resync` | WhateverXe 三星 OLED / Display13 Deep Idle 电源链路 |
| `-s0ix*` | S0ix 睡眠唤醒链路（S0ixStandby / DeepIdleInputWake） |
| `-ibtcompatbeta -btleadv` | Intel 蓝牙 / AirDrop / 低功耗广播兼容 |
| `-tgldmic` | 内置麦克风 TGLDmic 驱动开关 |
| `itlwm_he=1` | ForbiddenItlwm 开启 HE PHY |
| `lilucpu=16` | SMCProcessor 识别 CPU 温度键 |
| `msgbuf=1048576` | 加大内核日志缓冲 |

### 已修复：主动重启卡死

16 寸 ACPI FADT 的 OEM Table ID 是 **`XMCC2121`**（14 寸是 `XMCC2117`）。原 14 寸 config 中的 ACPI 复位补丁限定了 `XMCC2117`，在 16 寸上从未生效，导致「重新启动」卡在 `IOPlatformHaltRestartAction -> AppleSMC`。

本仓库 config 已把该补丁的 `OemTableId` 改为 `XMCC2121`（复位寄存器 `0xB2/0xFB` → `0xCF9/0x06`）。**不要用 14 寸的 config 直接替换**，否则该问题会回来。

## 支持状态

| 部件 | 状态 | 说明 |
|---|---|---|
| 核显 Iris Xe | ✅ Metal 2 | WhateverXe 0.9.0-s0ix + GPU 利用率上报；**需单独安装 WhateverXe-Graphics 0.4.6 pkg** |
| 内置 OLED | ✅ 3360×2100 / HiDPI | 原生 3840×2400；HDR 保持关闭 |
| 触控板 | ✅ | VoodooI2C + VoodooI2CHID，GPIO 中断；支持轻点、手势 |
| 触摸屏 | ✅ | VoodooI2CHID 轮询 |
| Wi-Fi AX211 | ⚠️ 5 GHz | ForbiddenItlwm 0.8.0；无 6 GHz |
| 蓝牙 | ✅ | IntelBluetoothFirmware + BlueToolFixup + BTLEAdvFixup |
| 音频 | ⚠️ | VoodooHDA_BL；16 寸四扬声器未逐一验收；麦克风需安装 TGLDmic HAL |
| 电池 / EC | ✅ | SMCBatteryManager |
| 睡眠 | ⚠️ | S0ix 唤醒可用；耗电约 9.5–14.5%/h（已知未解） |
| 主动重启 | ✅ | FADT 补丁见上文 |
| 启动菜单 | ✅ | OpenCanopy + GoldenGate 主题 |
| 外接显示 | ⚠️ | 直连 USB-C→DP/HDMI（SST）可用；MST 扩展坞无画面 |
| HDR | ❌ | 开启会发白/黑屏，保持关闭 |
| DRM | ❌ | FairPlay 不可用（本地硬解正常） |
| 指纹 / Touch ID / 原彩 | ❌ | 无 T2 / 无 ALS |
| 键盘热键 | ⚠️ | `SSDT-TM2117-HOTKEY` 已包含；F6~F11 / 小爱键需按上游脚本配置并自行验收 |

## 快速开始

> 仅适用于 **16 寸 TM2121** 或硬件高度一致的机器。14 寸 TM2117 请使用上游工程；不同机型不要直接套用。

1. **生成自己的 SMBIOS**：用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 选择机型 `MacBookPro16,1`，生成 Serial / MLB，填入 `PlatformInfo → Generic`；再生成新的 `SystemUUID` 和 `ROM`。修改后用 `ocvalidate` 检查。
2. **制作安装 U 盘**：用 Apple 官方安装器 + `createinstallmedia` 制盘，把本仓库 `EFI/` 整个替换 U 盘 ESP 内的 EFI 分区。若安装时需要详细日志，可临时在 boot-args 加 `-v keepsyms=1 debug=0x100`；本仓库未单独附带安装期 config。
3. **BIOS**：关闭 Secure Boot（本机 BIOS 其余相关项按默认）；开机连按 **F12** 选择 U 盘，进 BIOS 用 **F2**（部分批次需 `Fn+F2`），**F10** 保存退出。
4. **安装 macOS**：完成后把本仓库 `EFI/` 拷入内置硬盘 ESP（`diskutil mount disk0s1` 挂载），删除旧 `._*` 残留，`ocvalidate` 校验。小米 BIOS 不一定显示未注册条目，可用 Windows 下 DiskGenius「系统 → 设置UEFI BIOS启动项」添加 `\EFI\BOOT\BOOTX64.EFI` 并置顶。
5. **安装 WhateverXe-Graphics 0.4.6**：首次进桌面时如果没有 Metal、关于本机显示 19 MB、画面卡顿，这是正常的。安装 [WhateverXe-Graphics 0.4.6 pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6) 后重启：
   ```bash
   sudo installer -pkg WhateverXe-Graphics-0.4.6.pkg -target /
   ```
   验收：关于本机显示 Iris Xe、显存 1536 MB、Metal 2。
6. **可选**：
   - 内置麦克风需安装 TGLDmic CoreAudio HAL，可参考上游 14 寸仓库的 `tools/TGLDmic-HAL`（本仓库不含）。
   - 触控板拖移：系统设置 → 辅助功能 → 指针控制 → 触控板选项 → 启用拖移；或选择三指拖移 / 拖移锁定（三者互斥）。
   - Wi-Fi 重启后若拿不到 IP，先关闭再打开 Wi-Fi 一次；如频繁出现可自行增加开机重连的 LaunchDaemon。

## 已知问题

- **HDR 不可用（必须关闭）**：开启「高动态范围」会颜色发白或黑屏；目前需要 WhateverXe 对内置 eDP HDR 的进一步支持。
- **睡眠耗电**：S0ix 可用，但耗电约 9.5–14.5%/h，仍偏高；长时不用建议关机。
- **Wi-Fi 无 6 GHz**：itlwm / AX211 的限制；5 GHz 可用。
- **Wi-Fi 重启后偶发无 IP**：可关闭再打开 Wi-Fi 恢复；如频繁出现可自行增加开机重连的 LaunchDaemon。
- **外接 MST 扩展坞无画面**：WhateverXe 不支持 MST；请使用直连 USB-C→DP/HDMI（SST）。
- **FairPlay DRM**：Netflix 等受限，本地硬解正常。
- **内置麦克风**：需要额外安装 TGLDmic HAL（EFI 内只有 TGLDmic.kext）。
- **四扬声器**：VoodooHDA_BL 可用，但 16 寸四单元未逐一验收；无声时可先禁用 VoodooHDA_BL 排查。
- **指纹 / Touch ID / 原彩** 等不在本 EFI 的支持范围。
- **WhateverXe GPU 利用率**：EFI 内 `0.9.0-s0ix` 二进制（`6d4e31d5`）带利用率上报；公开源码版没有该补丁，重编后可能丢失。
- **WhateverXe detail-4 CSB 修复**：2026-12-28 的 `9cae0366` 构建修复了 same-context detail-4 CSB 分类并已在本机验证；它由本地源码构建，**不含**上一条的 GPU 利用率补丁。为避免静默丢失利用率，主 EFI 的 `WhateverXe.kext` 保留 `6d4e31d5`；修复补丁与可选新 kext 放在 [patches/WhateverXe-detail4](patches/WhateverXe-detail4/)。

## 目录结构

```text
.
├── EFI/
│   ├── Boot/
│   │   └── BOOTx64.EFI
│   └── OC/
│       ├── ACPI/
│       ├── Drivers/
│       ├── Kexts/
│       ├── Resources/
│       ├── Tools/
│       ├── OpenCore.efi
│       └── config.plist
├── patches/
│   └── WhateverXe-detail4/
├── README.md
├── LICENSE
└── .gitignore
```

说明：`EFI/Microsoft`、`EFI/OC/backup` 和 `._*` 均不在仓库中；`EFI/OC/Resources` 为 OpenCanopy GoldenGate 主题资源。

## 致谢

- **基础工程**：[duzizoulai/TM2117-Hackintosh](https://github.com/duzizoulai/TM2117-Hackintosh)（14 寸 TM2117 的配置、ACPI、补丁与排障文档）。
- **OpenCore 生态**：[Acidanthera](https://github.com/acidanthera)（OpenCorePkg、Lilu、VirtualSMC、WhateverGreen、RestrictEvents、NVMeFix、BrightnessKeys 等）与 [CorpNewt](https://github.com/corpnewt)（GenSMBIOS）。
- **核显**：[b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)、[WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics)、AMFIAnchor、CpuTopologyRebuild 等作者。
- **无线/蓝牙**：[OpenIntelWireless](https://github.com/OpenIntelWireless) 及 ForbiddenItlwm、BTLEAdvFixup、IntelBluetoothFirmware 的作者。
- **输入/音频/电源**：[VoodooI2C](https://github.com/VoodooI2C)、VoodooPS2Controller、VoodooHDA_BL、S0ixStandby、DeepIdleInputWake、TGLDmic 等作者。
- **启动主题**：Acidanthera/OcBinaryData 的 `Acidanthera\GoldenGate` 资源。

第三方 kext、固件与工具的版权及许可归各自作者所有；使用前请遵守其许可证。

## 许可

本仓库的根目录许可为 **Apache License 2.0**，见 [LICENSE](LICENSE)；本仓库中由 16 寸适配产生的配置、文档与补丁按 Apache-2.0 发布。

本仓库基于 [duzizoulai/TM2117-Hackintosh](https://github.com/duzizoulai/TM2117-Hackintosh)，该工程采用 **BSD-3-Clause**；其原始许可全文见 [LICENSE-TM2117](LICENSE-TM2117)。EFI 内第三方 kext 与工具保留各自许可证。

## 免责声明

- 本项目仅供同型号设备用户研究、学习与自行构建，**不提供任何 Apple 安装镜像或系统文件**。
- 黑苹果违反 Apple 最终用户许可协议；用于日常主力机存在数据与稳定性风险，请自行评估并做好备份。
- 使用本仓库的 SMBIOS 生成值、第三方 kext 或修改配置可能导致 iCloud/iMessage 异常、系统不稳定或数据丢失；风险自负。
- 本项目与小米、Apple 无关联。
