# WhateverXe same-context detail-4 CSB fix

2026-12-28. 验证环境：Xiaomi Book Pro 16 2022 OLED（TM2121 / i5-1240P / Iris Xe
`8086:46A6`）/ macOS 26.7.5（25G450）/ WhateverXe 0.9.0。

## 根因

19:47 的 panic 是 video/CCS engine 上的 same-context CSB 事件：

```text
CSB12-intake e=1 error=4
raw = 0x034c0004034c002c
away id = 0x698, to id = 0x698
detail = 4, semaphoreWaitMode = 1, newQueue = 0
```

默认 `classify()` 将该事件判为 `Invalid`；旧的 `-wex-s0-csb-resync` 路径
(`classifyS0()`) 只处理 same-context detail 0。`handlerFor(Invalid)` 返回
`Invalid`，r113 guard 因此主动 panic。相关上游讨论：WhateverXe #171、#262、#213，
以及 ADL-P 46A6 S0ix/Display13 路径 #117、#252、#299。

## 修复

- 新增 `Kind::ElementSameContextWait`。
- `classifyS0()` 接受 same-context、`detail == 4`、`semaphoreWaitMode == 1`、
  `newQueue == 0` 的等待事件。
- `legacyEntryS0()` 将该事件规范为 native element-wait 标志（`0x884`），使
  native 等待队列保留未完成工作。
- `nativeSemaphoreWait()` 包含新类型；`handlerFor()` 将其路由到现有的
  `SameContextElementSwitch` 校验路径。该路径仍要求 live ELSP 两个槽位都证明
  是同一个 context，然后才使用 native ElementSwitch。
- 默认 `classify()` 不变，仍拒绝该 raw；必须保留 `-wex-s0-csb-resync`。
- 测试：更新 `tests/tgl_csb.cpp`，覆盖该 raw、非 semaphore-wait 的 detail-4
  拒绝，以及 same-context detail-0 的既有行为。

**补丁基线**：`detail4-csb.patch` 针对本地 `wex-hdr` 工作树（含已有的 S0/HDR
改动）；它不是 upstream main 上的 patch，因为 upstream main 没有
`classifyS0()` / `ElementSameContext` 这套 S0 代码。请在同一分支上应用：

```sh
git apply detail4-csb.patch
python3 tools/build.py --release
python3 tools/test.py --only tgl_csb
```

## 目录内容

- `detail4-csb.patch` — 本次源码修复和测试改动。
- `WhateverXe.kext` — 含本次修复的可选构建（version 0.9.0，binary SHA-256
  `9cae0366a64c83470e3d62c13bf440d5784329d8b4ea27093b6b4eeb55245e4c`，loaded
  UUID `D5CDAAE1-B3FA-3D10-A486-14752B706F43`）。
- `SHA256SUMS.txt` — 主 EFI 旧构建和本可选构建的校验值。

## 与主 EFI 的关系（重要）

**主 EFI 的 `EFI/OC/Kexts/WhateverXe.kext` 暂时保留旧构建 `6d4e31d5`，没有在本
次提交中替换。** 原因：旧构建带有 GPU 利用率上报（`TGLUtilizationStatsReady` /
`Device Utilization %` 等符号），而当前源码和这次的 `9cae0366` 新构建**不含**这个
私有补丁。本仓库的已知问题也记录过“重编后可能丢失”。

因此：

- 要保留 GPU 利用率上报：继续使用主 EFI 里的 `6d4e31d5`。
- 要使用 detail-4 CSB 修复：把 `patches/WhateverXe-detail4/WhateverXe.kext` 复制到
  `EFI/OC/Kexts/WhateverXe.kext`（先备份旧 kext）。`config.plist` 已经带有
  `-wex-s0-csb-resync`，无需改 boot-args。
- 如果以后找回 `6d4e31d5` 的利用率私有补丁源码，把它合入当前源码后重新构建，
  就可以同时保留两项功能。

本机当前已实际运行 `9cae0366`（active EFI 和 Desktop EFI 副本均已更新），但仓库
的主 EFI 为避免静默丢失利用率上报，仍保持 `6d4e31d5`。

## 测试与验证

- `python3 tools/test.py --only tgl_csb`：通过。
- 全量 CPU 套件：221 通过，8 个与本 CSB 改动无关的本地源码/旧测试漂移失败，其余
  因缺少本地 donor/accelerator 输入而跳过。
- 20:21:57 重启后，`kextstat` 显示新构建的 UUID `D5CDAAE1...`。
- 20:27–20:42 做了多轮息屏/唤醒；最长一次息屏 5 分 35 秒，没有新的 panic 或
  GPU Reset，显示器均正常唤醒。此前 19:44 息屏约 3 分 34 秒后发生过 panic，该窗口
  本次未复现。
- **这条 detail-4 事件本次没有真正出现**：内核日志没有
  `same-context` IOLog 行，因此当前只能确认“未复现”，不能声称该分支已被实际
  触发验证。仍需在正常使用/后台 media analysis 中继续观察。
- 本修复只针对 same-context detail-4 CSB panic。Display13/S0ix 的 GPU Reset/
  显示唤醒是另一条路径；如果再次黑屏且没有 CSB panic，需要继续处理 #117/#252/#299。

## 说明

- 新 kext 从本地 `wex-hdr` 工作树构建，包含该工作树已有的 S0/HDR 代码，但
  boot-args 没有启用 HDR，内置 OLED 的 HDR 保持关闭。
- 主 EFI 的版本、boot-args、`AppleIntelTGLCompat` 和其余 kext 均未改动。
- 本仓库根目录许可为 Apache-2.0；WhateverXe 上游及第三方组件的许可归各自作者。
