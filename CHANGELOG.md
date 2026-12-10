# Changelog

本工程基于 [P4can-No-Reboot](https://github.com/baicyber/P4can-No-Reboot) `v3.29.3-tlssc1`，
后者基于 [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock) `v3.29.3`。
版本号格式 `v3.29.3-<tag>`，`tag` 写进 `FW_VERSION` 并显示在页面顶部。

## v3.29.3-hw25 — 首个版本

### 问题

HW2.5 / pre-refresh Model 3 / Model Y 上，「TLSSC 恢复 + TLSSC 免重启」开关打开后
**完全不动作**；AP 相关判定（Advanced EAP / ALC）也全部锁死在 BLOCKED。

### 根因（对照 Tesla CAN 信号库 talas9 逐条核实）

| 帧 | 上游假设 | 实际 |
|---|---|---|
| `0x399 DAS_status` | Chassis CAN B | Model3 实录中 `0x399` 不在 VEH；VEH 上只有 `0x39B`（DLC 8，585 帧） |
| `0x24A DAS_visualDebug` | Chassis CAN B、DLC 8 | Model3 实录 VEH 上 `0x24A` **DLC=1**，装不下 bit56..57 |
| `0x331 DAS_autopilotConfig` | Chassis CAN B | Model3 628 条网关路由里 VEH/CH 均无 0x331，仅 PARTY |

1. **AP 状态门永不成立**：`0x39B` 只喂给 `nagProcessTsl9NativeA()`（手扶转向改写），
   从未喂给 `handle921()` → `dasAutopilotStateValid` 恒 `false`。
2. **TLSSC 路由缺失**：`can_runtime.h` 的 `case 0x331` 外层是 `if (activeCanBIsChassis())`，
   0x331 在 Body / Party 上就收不到 → `stockRx` 恒 0、`cacheValid` 恒 `false`。
3. **免重启让位死锁**：`feifanEapNrTick()` 旧逻辑「2 s 内见过车端 0x331 就 return」。
   多数车 0x331 是周期常发且发的正是被封载荷 → 补发 0 帧，车机照旧锁存封禁。
4. **补发窗口锚点错误**：从本机首个 tick 起算 60 s。P4 常电、车机可能晚几十秒到几分钟启动，
   窗口早已走完。

### 改动

| # | 内容 | 文件 |
|---|---|---|
| ① | `0x39B` 接进 `handle921()`（Body 分支），一次性喂满 AP / hands-on / ALC 三道门 | `can_runtime.h` |
| ② | 新增 `doInjectTlsscRestoreBodyA()`，0x331 在 Body 上时同样读-改-重发（byte0 高 2 位保留、低 6 位强制 `0x1B`） | `vehicle_logic.h` |
| ③ | 让位改为语义化：仅当车端帧本身 = `SELF_DRIVING` 才让位 | `feifan_eap_norestart.h` |
| ④ | 窗口改为从「车唤醒」起算（目的总线 RX 边沿，30 s 静默算车睡），60 s → **180 s**，600 → **1800** 帧 | `feifan_eap_norestart.h` |
| ⑤ | 缓存帧记住来源总线并**原路补发**；就绪判断按路由分开（`nativeAReady` / `twaiReady`） | `feifan_eap_norestart.h` |
| ⑥ | `0x24A` 观察挂到 Body 分支（仅 DLC>=8 当作 `DAS_visualDebug`） | `can_runtime.h` |
| ⑦ | 新增状态字段 `cacheBus`、`stockSelfDriving`；修正页面「车在发 → 工作中」的误报分支 | `feifan_eap_norestart.h`、`dashboard_source.html` |

### 构建

- Arduino-ESP32 core 3.3.12，FQBN
  `esp32:esp32:esp32p4:ChipVariant=postv3,FlashSize=32M,PartitionScheme=app5M_fat24M_32MB,PSRAM=enabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio`
- app 镜像 1,487,328 B / 4,718,592 B（32%）
- 页面内嵌校验通过（gzip 解压后与 `dashboard_source.html` 逐字节一致，533,572 B）

### 未验证 / 限制

- 无实车抓包对照；结论来自静态代码分析 + talas9 信号库。
- `0x24A` 的 `DAS_behaviorType` 在 HW2.5 的 DAS 构建上是否存在未验证。
- `0x331` 若实际只在第三路 PARTY（信号库把它标为 `EPAS3P_info`），需要额外接
  `p4CanDrainExtra()`，且必须先确认该帧真实身份，不能盲改。
- 未做 entitlement / 订阅破解。
