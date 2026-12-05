# SMCNvidiaGPU 2.5.1 — RTX 3060 Laptop 定制版

基于上游 [zzzyy678/SMCNvidiaGPU](https://github.com/zzzyy678/SMCNvidiaGPU) v2.5 的机器专用构建。
面向 **NullMoth NVRM 3.2** 驱动 + **RTX 3060 Laptop (GA106)**，并恢复了原定制版给 iStat Menus
供数的主机传感器桥接。

## 这台机器的实测环境

| 项目 | 值 |
|---|---|
| 机型 | 黑苹果，macOS 26.7.3 (25G342) |
| 显卡 | NVIDIA GeForce RTX 3060 Laptop GPU（GA106，device `0x2520`） |
| 驱动 | NullMoth NVRM **3.2**（620.70.06，GA10x 固件） |
| VirtualSMC / Lilu | 1.3.9 / 1.7.3 |
| EFI | disk1s1，OpenCore 注入 `EFI/OC/Kexts/SMCNvidiaGPU.kext` |

## 为什么需要定制

上游 v2.5 的绑定表只到 NVRM 3.1；本机装的 3.2 不在表内。原 EFI 里那个 kext 更糟：二进制
实际是 2026-11-27 的旧构建（只有 13 张旧表、没有 v2.4/v2.5 的读盘自动解析），`Info.plist`
却被写成 2.5。`sysctl kern.nvgpustate` 显示 `NVRM ... matches none of the 13 known builds`，
于是所有传感器归零，菜单栏 app 读不到任何数据。

另外，原 EFI 里的 kext 是一份**给 iStat Menus 供数的定制版**：它额外桥接了主机传感器。直接换成
官方 v2.5 会让 iStat 丢失 CPU/GPU 风扇转速与温度、功耗读数。

本构建同时解决这两点：

1. **重新生成绑定表**——用上游 `tools/test/run.sh` 对本机 NVRM 3.2 现场解析，8 个入口函数、
   7 个 OBJGPU 字段偏移、16 字节机器码签名全部通过，再编译进 kext。绑定表与驱动二进制逐字节
   绑定（本机驱动 sha256 `e2792ad6…`）。
2. **恢复 iStat Menus 桥接**——从原定制版（保留符号表）反汇编还原出 `nvsmc_refresh_host_sensors`、
   `nvsmc_ioreg_value`、`HostFanValue` / `GPUFanSpeedValue` 等逻辑并移植进 v2.5 源码。

## 桥接的具体内容

kext 从 IOResources 上读取其它 kext 发布的字符串属性，再镜像成 iStat Menus 认识的 SMC 键：

| 源属性 | 字段 | 发布为 SMC 键 |
|---|---|---|
| `IntelPowerSensors` | `tctl=`（CPU DTS 温度） | `TC0P` `TC0p` `TC0c` `TC0C` `TC1c` `TC2c` `TC3c` `CUS1`（sp78） |
| `IntelPowerSensors` | `pkg_mw=`（CPU 封装功耗） | `PCPR` `PCPT`（sp96） |
| `IntelPowerSensors` + GPU 功耗 | 合计 | `PSTR`（系统功耗，sp96） |
| GPU 功耗（RUSD） | — | `PGTR`（sp96） |
| `AsusWmiSensors` | `cpu_fan_rpm=` | `F0Ac`（fpe2，标签 `CPU Fan`） |
| `AsusWmiSensors` | `gpu_fan_rpm=` | `F1Ac`（fpe2，标签 `GPU Fan`） |

同时在 `PerformanceStatistics` 里写入 `CPU Temperature(C)`、`CPU Package Power(W)`、
`System Power(W)`、`CPU Fan Speed(RPM)`、`GPU Fan Speed(RPM)` 属性，供按 IORegistry 取数的监控项使用。

注意：数值都经过范围校验（温度 1–125000 m°C、功耗 0–500000 mW、风扇 1–20000 RPM），
读不到时对应键返回 `SmcNotReadable`，不会给出假数据。GPU 使用率（`Device Utilization %`、
`GPU Activity(%)` 等）是上游 v2.5 内置、写在 `PerformanceStatistics` 里的，本构建保持原样。

## 安装

1. 把 `SMCNvidiaGPU-NVRM3.2-iStat-2.5.1-kext.zip` 里的 `SMCNvidiaGPU.kext` 解压到
   `EFI/OC/Kexts/`，确认 `config.plist` 的 `Kernel → Add` 里该条目为 Enabled。
2. 重启。
3. 验证：

```bash
sysctl kern.nvgpustate kern.nvgpulayoutsrc kern.nvgpupower
sysctl kern.nvgputemp kern.nvgputhermcount kern.nvgpuprocutil
```

正常的 `nvgpustate` 不再出现 `matches none`，`nvgpulayoutsrc` 以 `table:` 或 `current:` 开头。
菜单栏 app（`SMCNvidiaGPUStatus.app`）只读 sysctl，是通用构建；本机 `/Applications` 里若已是
官方 v2.5，无需替换，不过随包也附了 2.5.1 的全新编译版。

## 重要：驱动升级需重新编译

这份 kext 的绑定表与 **NVRM 3.2 的二进制逐字节绑定**。升级 NullMoth 驱动后必须重新生成：

```bash
# 在本机驱动更新后
NVRM=/Library/Extensions/NVRM.kext/Contents/MacOS/NVRM ./kext/build.sh
```

上游默认开启的「读盘自动解析」（`nvsmcauto`）通常能应付新版本；只有内置表和读盘都解析不出时
才需要重新编译——本机这次就属于这种情况（旧 kext 连自动解析都没有）。

## 来源与许可

- 上游项目：https://github.com/zzzyy678/SMCNvidiaGPU （v2.5，GPL）
- 依赖：VirtualSMC 1.3.9 SDK、Lilu 1.7.3 SDK
- 本定制版仅针对上述硬件/驱动组合验证，其它机器请勿直接使用
