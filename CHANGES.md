# 2.5.1 定制版改动详解

本仓库基于上游 `zzzyy678/SMCNvidiaGPU` v2.5。本分支相对 v2.5 的全部改动集中在
**一个源文件 + 两个 Info.plist + 两份文档**。本文逐项说明改了什么、为什么、怎么工作。
阅读时可用 `git diff v2.5..HEAD` 对照。

---

## 1. 背景：为什么要改

### 1.1 原 EFI 里的 kext 是"旧二进制 + 假版本"

诊断这台机器时发现 `EFI/OC/Kexts/SMCNvidiaGPU.kext` 的 `Info.plist` 写着 2.5，但二进制实际
编译于 2026-11-27，只有 13 张旧绑定表，且不包含 v2.4/v2.5 引入的读盘自动解析
（`strings` 里找不到 `nvrmpath` / `nvgpulayoutsrc` / `nvsmcauto` / `nvgpucmd`）。

直接证据：

```
$ sysctl kern.nvgpustate
NVRM at 0x... matches none of the 13 known builds
```

驱动是 **NullMoth NVRM 3.2（620.70.06，GA10x 固件）**，对应 RTX 3060 Laptop 的 GA106。旧 kext
认不出驱动 → 拒绝绑定 → 所有 `kern.nvgpu*` 归零 → 菜单栏 app 读不到任何数据。

上游 v2.5 自带读盘自动解析（`nvsmcauto`），但默认表也只到 3.1。因此本分支用上游的解析工具针对
本机 NVRM 3.2 **现场重新生成绑定表**并编译进去。

### 1.2 原 kext 还是给 iStat Menus 供数的定制版

换成官方 v2.5 后，显卡数据恢复了，但 iStat Menus 读不到 **CPU/GPU 风扇转速、CPU 温度、功耗**。
原因是原定制 kext 有一层"主机传感器桥接"，官方版没有。本分支从原版（保留符号表）反汇编还原了
这层逻辑并移植进 v2.5 源码，见第 3 节。

---

## 2. 改动文件一览

| 文件 | 改动 | 目的 |
|---|---|---|
| `kext/SMCNvidiaGPU.cpp` | +158 行（桥接逻辑），1 行版本号 | 恢复 iStat 桥接；版本递增 |
| `kext/Info.plist` | `CFBundleVersion` / `CFBundleShortVersionString` → `2.5.1` | 版本递增 |
| `app/Info.plist` | 同上 → `2.5.1` | 版本递增 |
| `kext/nvrm_bindings.h` | 由 `kext/build.sh` 自动生成，含 NVRM 3.2 绑定表 | 让 kext 认出本机驱动 |
| `CUSTOM-2.5.1.md` | 新增 | 机型范围、SMC 键映射、安装与重编说明 |
| `CHANGES.md` | 新增（本文） | 源码级改动详解 |

`app/` 下 Swift 源码**未改动**——菜单栏程序只是读 `kern.nvgpu*` sysctl，通用构建，无机器相关代码。

---

## 3. 源码改动详解（`kext/SMCNvidiaGPU.cpp`）

### 3.1 主机传感器全局缓存（约 948–953 行）

```cpp
static int gIstatCpuTempC;      // CPU 温度，摄氏度
static int gIstatCpuPowerMw;    // CPU 封装功耗，毫瓦
static int gIstatGpuPowerMw;    // GPU 功耗，毫瓦（来自 nvgpupower）
static int gIstatTotalPowerMw;  // 系统总功耗，毫瓦
static int gIstatCpuFanRpm;     // CPU 风扇转速
static int gIstatGpuFanRpm;     // GPU（/mini）风扇转速
```

这 6 个变量是桥接层的中枢：IOResources 上读到的原始值先写进来，再由各个 SMC value 类的
`readAccess()` 读取。命名与原定制版反汇编出的符号（`gIstat*`）保持一致。

### 3.2 `GPUFanSpeedValue::readAccess()` 增加回退（约 962–966 行）

```cpp
int rpm = (!gDriverFanKeys && fIndex < 8) ? nvgpufans[fIndex] : 0;
if (rpm <= 0 && fIndex == 0 && !gDriverFanKeys && gIstatGpuFanRpm > 0)
    rpm = gIstatGpuFanRpm;
```

这台笔记本的 GSP 固件不在 RUSD `fanCoolerStatus` 里报风扇槽位，所以 `nvgpufans[]` 是 0。
当 GPU 自带风扇键无效、且 EC 读到有效转速时，用 `gIstatGpuFanRpm` 兜底，让 iStat 的
`F1Ac` 有数据。台式卡（`gDriverFanKeys` 有效）永不走这条回退。

### 3.3 `nvsmc_ioreg_value()`（约 972–998 行）

新增函数：在 `IOService::getResourceService()`（IOResources）上取指定字符串属性，在字符串里
找 `field=`（如 `tctl=`），解析后面的十进制整数到 `*out`。找不到 / 解析失败返回 false。
这就是原定制版 `nvsmc_ioreg_value` 符号的移植，用来读其它 kext 发布的传感器字符串。

### 3.4 `nvsmc_refresh_host_sensors()`（约 1002–1016 行）

新增函数：周期性刷新上述 6 个全局变量——

| 源 | 字段 | 处理 → 目标变量 | 范围校验 |
|---|---|---|---|
| `IntelPowerSensors` | `tctl=` | m°C → 四舍五入成 °C → `gIstatCpuTempC` | 1–125000 |
| `IntelPowerSensors` | `pkg_mw=` | 原值 → `gIstatCpuPowerMw` | 0–500000 |
| `AsusWmiSensors` | `cpu_fan_rpm=` | 原值 → `gIstatCpuFanRpm` | 1–20000 |
| `AsusWmiSensors` | `gpu_fan_rpm=` | 原值 → `gIstatGpuFanRpm` | 1–20000 |
| `nvgpupower` | — | → `gIstatGpuPowerMw` | >0 |
| 计算 | GPU + CPU | → `gIstatTotalPowerMw` | >0 |

每个源都做了范围校验，读不到 / 非法值不会污染缓存（保留上次的有效值）。这个函数在时间回调
`onTimer`（约 2447 行）里调用，与 GPU 传感器同周期刷新。

### 3.5 三个 SMC value 类（约 1019–1054 行）

- `CpuTempValue`：`readAccess()` 返回 `gIstatCpuTempC`，用 `SmcKeyTypeSp78` 编码；≤0 返回 `SmcNotReadable`。
- `PowerValue`：构造时传 `const int *` 指向某个功耗全局变量，`readAccess()` 把毫瓦换算成瓦，用
  `SmcKeyTypeSp96` 编码，上限 500 W；≤0 返回 `SmcNotReadable`。四个功率键各传不同指针。
- `HostFanValue`：构造时传 `const int *` 指向风扇转速变量，`readAccess()` 用 `SmcKeyTypeFpe2`
  编码（Apple 风扇键的标准类型），上限 0x3FFF。

### 3.6 `publish()` 里注册 SMC 键（约 2534–2569 行）

```cpp
// 8 个 CPU 温度别名 → CpuTempValue
static const char kCpuTempKeys[][4] = {
    {'T','C','0','P'}, {'T','C','0','p'}, {'T','C','0','c'}, {'T','C','0','C'},
    {'T','C','1','c'}, {'T','C','2','c'}, {'T','C','3','c'}, {'C','U','S','1'}
};
// 4 个功率键 → PowerValue
static const char kPowerKeys[][4] = {
    {'P','C','P','R'}, {'P','C','P','T'}, {'P','S','T','R'}, {'P','G','T','R'}
};
const int *kPowerSources[4] = { &gIstatCpuPowerMw, &gIstatCpuPowerMw,
                                &gIstatTotalPowerMw, &gIstatGpuPowerMw };
// 2 个风扇键 + F<N>ID 标签 → HostFanValue / GPUStringValue
static const SystemFanKey kSystemFans[] = {
    {{'F','0','A','c'}, &gIstatCpuFanRpm, "CPU Fan"},
    {{'F','1','A','c'}, &gIstatGpuFanRpm, "GPU Fan"},
};
```

iStat Menus 探测多个 CPU 温度 / 功率别名，所以同一读数注册到它认识的所有键名下。`F0Ac`/`F1Ac`
用 Apple 风扇键的标准编码，并附带 `F0AID`/`F1AID` 的文本标签（`CPU Fan` / `GPU Fan`）。

### 3.7 `publish()` 里写 IORegistry 属性（约 2309–2318 行）

新增把桥接值写进 `PerformanceStatistics` 字典：`CPU Temperature(C)`、`CPU Package Power(W)`、
`System Power(W)`、`CPU Fan Speed(RPM)`、`GPU Fan Speed(RPM)`——供按 IORegistry 取数的监控项使用。
同时把风扇的瞬时 0 读数做短暂保持（约 2324 行），避免轮询间隙导致 iStat 里风扇键闪烁消失。

### 3.8 版本号（约 1086 行）

```cpp
"SMCNvidiaGPU", parseModuleVersion("2.5.1"), VirtualSMCAPI::Version,
```

VirtualSMC 插件注册的版本字符串，与 Info.plist 一致。

---

## 4. 绑定表（`kext/nvrm_bindings.h`，自动生成）

`kext/build.sh` 在编译时调用 `tools/test/run.sh` / 解析脚本，从
`/Library/Extensions/NVRM.kext/Contents/MacOS/NVRM` 现场提取：

- 8 个 RM 入口函数地址；
- 7 个 OBJGPU 字段偏移；
- 16 字节机器码签名（用于加载时校验地址没变）。

本机结果：驱动 sha256 `e2792ad6…`、UUID `1B87F16E…`，与已加载驱动一致，解析全部 PASS。
该文件是**机器相关的自动生成产物**，换机器或升级驱动后必须重新运行 `kext/build.sh`。

---

## 5. 没有改动的部分

- GPU 使用率（`Device Utilization %`、`GPU Activity(%)`、`GPU FB Utilization(%)` 等）是上游 v2.5
  内置、写在 `PerformanceStatistics` 的，本分支未改——实测读数正常（如 21–24%）。
- 菜单栏 app 的 Swift 代码、UI、本地化全部沿用上游 v2.5，只有版本号递增。
- `config.plist` 无需改动（SMCNvidiaGPU.kext 条目本来就是 Enabled）。

---

## 6. 编译与验证

```bash
# 依赖：本机 VirtualSMC / Lilu SDK
VSMCDIR=/path/to/VirtualSMC LILUDIR=/path/to/Lilu/Lilu MODE=release ./kext/build.sh
./app/build.sh

# 验证
sysctl kern.nvgpustate kern.nvgpulayoutsrc kern.nvgpupower
```

重编产物：kext 150816 B，UUID `0514DCBB-14C8-3CF0-863D-FFF6A83BFAEA`，
sha256 `fb9caa6a5a674c3105a3e80d…`。

---

## 7. 修订：修复启动卡死（refcount bug）

**症状**：2.5.1 初版装上后系统启动卡死，禁用该 kext 即可正常进入。

**根因**：`nvsmc_ioreg_value()` 移植时把引用计数搞反了。IOKit 头文件 `IOService.h` 对
`getResourceService()` 明确写着 *"It should not be released by the caller"*（返回系统持有的
borrowed 单例），而 `getProperty()` 返回的是 **retained** 对象，调用方必须 release。初版写成：

```cpp
IOService *root = IOService::getResourceService();
...
root->release();          // 错误：释放了不该释放的单例
// getProperty() 的返回值 s 没有 release —— 内存泄漏
```

该函数在 `tick()` 里每秒被调用多次（每次刷新读 4 个字段），反复多释放单例会破坏 IOResources
的引用计数，导致启动阶段卡死。

**修复**：去掉 `root->release()`，改为 release `getProperty()` 返回的对象：

```cpp
IOService *root = IOService::getResourceService();   // borrowed，不 release
OSObject *prop = root->getProperty(serviceProp);     // retained
...
if (prop) prop->release();
```

反汇编验证：修复后 `nvsmc_ioreg_value` 只在 `getProperty` 返回值非 null 时调用一次
`release`（vtable +0x28），与原版定制 kext 的语义完全一致。`getResourceService` 返回值
只用于那一次 `getProperty` 调用，不再被 release。

修复版 UUID `DDCE3613-29CC-3351-906D-42FB2DBF51E3`，sha256 `e33d9464…`，仍为 2.5.1。
