
> **重要修订（同日，两次）**：初版 2.5.1 及第一次修复均在 `nvsmc_ioreg_value()` 里搞错了
> IOKit 引用计数——`getResourceService()` 与 `getProperty()` 都返回 borrowed 引用，释放它们会
> 破坏内核 registry 并触发 "releasing a(n) OSSymbol has corrupted the registry" panic。
> 已改为 `copyProperty()` + `release()` 的正确配对（与原版定制 kext 一致）。当前附件为
> **最终修复版**（sha256 `afeb7738…`，UUID `759DAF08`）。


> 返回的单例（IOKit 明确禁止），导致启动卡死。已修复为仅释放 `getProperty()` 的返回值，
> 与原版定制 kext 语义一致。当前 Release 附件为**修复后**的构建（sha256 `e33d9464…`）。

## SMCNvidiaGPU 2.5.1 — RTX 3060 Laptop 定制版

面向 NullMoth NVRM 3.2（620.70.06）+ RTX 3060 Laptop（GA106）的机器专用构建，基于上游 v2.5。

### 修复的问题

原 EFI 里的 kext 是 2026-11-27 的旧构建（只有 13 张旧绑定表、无读盘自动解析），`Info.plist` 却虚标为 2.5。
`kern.nvgpustate` 报 `matches none of the 13 known builds`，导致所有传感器归零、菜单栏 app 读不到数据；
换成官方 v2.5 后，又因为丢失原版的 iStat 桥接，iStat Menus 读不到 CPU/GPU 风扇转速与温度功耗。

### 本版改动

- **NVRM 3.2 专用绑定表**：8 个入口函数、7 个 OBJGPU 偏移，逐字节机器码签名校验，与驱动二进制绑定。
- **恢复 iStat Menus 主机传感器桥接**：`IntelPowerSensors` 的 `tctl`/`pkg_mw`、`AsusWmiSensors` 的
  `cpu_fan_rpm`/`gpu_fan_rpm` 镜像为 SMC 键 `TC0P`/`CUS1`、`PCPR`/`PCPT`/`PSTR`/`PGTR`、`F0Ac`/`F1Ac`，
  并写入 `PerformanceStatistics`。GPU 使用率沿用上游内置读数。
- kext 与 app 的 `CFBundleVersion` / `CFBundleShortVersionString` 均从 2.5 递增到 **2.5.1**。

### 安装

把 kext 放进 `EFI/OC/Kexts/`，确认 `config.plist` 条目已启用，重启。菜单栏 app 可选替换。验证：

```bash
sysctl kern.nvgpustate kern.nvgpulayoutsrc kern.nvgputemp kern.nvgpupower
```

### 注意

绑定表与 NVRM 3.2 二进制逐字节绑定，**升级驱动需重新编译**：
`NVRM=/Library/Extensions/NVRM.kext/Contents/MacOS/NVRM ./kext/build.sh`

详细机型信息、SMC 键映射表和编译说明见仓库内 `CUSTOM-2.5.1.md`。
