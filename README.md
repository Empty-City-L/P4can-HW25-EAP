# P4can-HW25-EAP

> 让 **HW2.5 车机（pre-refresh Model 3 / Model Y，DAS_status 走 0x39B）** 上的
> 「TLSSC 恢复 / TLSSC 免重启」和 AP 相关判定真正生效。

这是 [P4can-No-Reboot](https://github.com/baicyber/P4can-No-Reboot) 的**分支工程**，
不是上游 [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock) 的直接替身。

适用于 **Waveshare ESP32-P4 WiFi6 3×TWAI（32 MB flash，app5M_fat24M_32MB）**。

> [!WARNING]
> **只适用于 32 MB Flash 的板子**（微雪 ESP32-P4-WIFI6 / rev3.2）。
> 16 MB 版本刷这个包会直接变砖 —— 分区表 `app5M_fat24M_32MB` 与 16 MB flash 不匹配，
> 烧进去连 bootloader 都起不来，只能用 USB 重新救回来。

---

## 它修的是什么

上游 v3.29.3（含 P4can-No-Reboot 的 TLSSC 免重启）整套 DAS / Advanced EAP 实现
是照 **Model Y L（HW4）+ refreshed 3/Y（HW3）** 的帧集写的。这套帧集里：

| 帧 | 上游假设 | 实际归属（据 Tesla CAN 信号库） |
|---|---|---|
| `0x399 DAS_status` | Chassis CAN B | Model3 实录 **CH 定义、VEH 上不存在**；VEH 上只有 `0x39B` |
| `0x24A DAS_visualDebug` | Chassis CAN B，DLC 8 | Model3 实录 VEH 上 `0x24A` **DLC=1**（1 字节心跳，装不下 bit56..57） |
| `0x331 DAS_autopilotConfig` | Chassis CAN B | Model3 628 条网关路由里 **VEH/CH 都没有 0x331**，只有 PARTY 有 |

于是落到 HW2.5 上，出现「开关打开、功能没动作」：

1. **DAS 状态门永远不成立** —— `0x39B` 只喂了 `nagProcessTsl9NativeA()` 做手扶转向改写，
   **从来没喂 `handle921()`**，所以 `dasAutopilotStateValid` 恒 `false`，
   `advEap` / ALC / 所有 AP 相关判定全部锁死。
2. **TLSSC 恢复与免重启一次都不触发** —— `case 0x331` 外面套着 `if (activeCanBIsChassis())`，
   0x331 若在 Body 或 Party 上就永远收不到，`stockRx` 恒 0、`cacheValid` 恒 false。
3. **免重启存在让位死锁** —— 旧逻辑「2 秒内见过车端 0x331 就沉默让位」。
   多数车 `0x331` 是周期常发、发的正是**被封**载荷，于是补发一帧都发不出去，
   车机每轮上电照旧锁存封禁。
4. **补发窗口从本机开机起算**（60 s）—— P4 常电、车机可能几十秒到几分钟后才启动，
   窗口早就走完。

---

## 本工程做了什么

| # | 改动 | 文件 |
|---|---|---|
| ① | `0x39B`（网关翻译的 DAS_status）接进 `handle921()`，一次性喂满 AP state / hands-on / ALC state 三道门 | `can_runtime.h` |
| ② | 新增 `doInjectTlsscRestoreBodyA()`：0x331 在 Body 上时也做读-改-重发，语义同 Chassis（byte0 高 2 位保留、低 6 位强制 `0x1B SELF_DRIVING`） | `vehicle_logic.h` |
| ③ | 让位条件改为**语义化**：只有车端帧本身已是 `SELF_DRIVING` 才让位 | `feifan_eap_norestart.h` |
| ④ | 补发窗口改为从「车唤醒」起算（目的总线 RX 边沿判活，30 s 无流量算车睡），窗口 60 s → **180 s**，帧上限 600 → **1800** | `feifan_eap_norestart.h` |
| ⑤ | 缓存帧记住来源总线，**原路补发**（Body 走 `canTxNativeASend`，Chassis 走 `canTxTwaiTransmit`），就绪判断分开（`nativeAReady` / `twaiReady`） | `feifan_eap_norestart.h` |
| ⑥ | 0x24A 观察也挂到 Body 分支（DLC>=8 时才当作 `DAS_visualDebug`） | `can_runtime.h` |
| ⑦ | 状态页新增 `cacheBus` / `stockSelfDriving`；原来「车在发 → 显示工作中」那支只在车端确实 `SELF_DRIVING` 时才亮，不再用假状态盖住真问题 | `feifan_eap_norestart.h`、`dashboard_source.html` |

所有发送仍过与其它注入相同的闸门：TX 屏障锁、管理员挂起、USB 被动、epoch 检查、`twaiNonSummonAdmissionOpen()`。

---

## 成品

| 文件 | 大小 | 用途 |
|---|---|---|
| `P4can-unlock-more-v3.29.3-hw25-ota.bin` | 1,487,328 B (1.42 MB) | **平时升级用**，只写 app 分区，失败可回滚 |
| `P4can-unlock-more-v3.29.3-hw25-full.bin` | 33,554,432 B (32 MB) | **首次烧录 / 救砖用**，整片镜像 |
| `manifest.json` | 1.3 KB | 两个包的 sha256、大小、分区余量、构建参数 |

校验值（来自 `manifest.json`，已核对）：

| 文件 | sha256 |
|---|---|
| OTA | `4c63538f307fc4137fe1b7310e9775ef81fb246a9c365a03f7e1768c45bcbe0f` |
| full | `b3f455436e8b8f4222124e22034748d4c6810a30073d17e9bf854b35ee5fdd0b` |

```bash
sha256sum P4can-unlock-more-v3.29.3-hw25-ota.bin
# 应输出 4c63538f...bcbe0f
```

---

## 刷机

### 升级包 `*-ota.bin`

1. 手机/电脑连上 P4 的热点
2. 打开 `http://192.168.4.1` → **设置 → 固件更新**
3. 选 `P4can-unlock-more-v3.29.3-hw25-ota.bin`
4. 点一下，再点一下确认，等进度条走完自动重启

刷完页面顶部版本号应为 **`v3.29.3-hw25`**。

### 完整包 `*-full.bin`

```bash
esptool.py --chip esp32p4 -p <PORT> -b 460800 write_flash 0x0 P4can-unlock-more-v3.29.3-hw25-full.bin
```

ESP32-P4 整片布局（`0x0` 是空白 `0xFF`）：`0x2000` bootloader、`0x8000` 分区表、`0x10000` 应用。

---

## 刷之前：车型档必须选对

**选 `Model 3 Legacy` 或 `Model Y Legacy` + `BODY + CHASSIS + PARTY`。**

选成 `Model Y L` 时，`vehicleProfileTlsscRestoreSupported()` 返回 `false`，
`vehicle_logic.h` 每次加载都会把 `bannedCar` / `tlsscRestoreEnabled` **强制写回 false** ——
页面上点了看着是开，重启就没了，`prereq` 永远 false。

---

## 刷完怎么判读

```powershell
$b='http://192.168.4.1'
$s=(irm "$b/api/feifan/status").eapNr
$s | select enabled,prereq,cacheValid,cacheBus,stockRx,stockSelfDriving,replayOk,replayFail,replayBusy,burst,cacheHex
irm "$b/api/blinkA/stats" | select dasState,dasStateValid,alcState,alcValid,visualDebugRx,behaviorType,seen249,cksumSelfTest
```

| 读数 | 含义 |
|---|---|
| `dasStateValid=true` | ① 生效，0x39B 喂进 `handle921` 了 —— 本次改动最硬的验证点 |
| `cacheBus="BODY-A(0x331)"` | ② 生效，0x331 在 Body 上被抓到 |
| `stockRx` 开始涨 | 车端 0x331 确实在这条线上 |
| `stockRx` 恒 0 不涨 | 0x331 在**第三路 PARTY** 上，需要再补一条路由（见「已知限制」） |
| `replayOk` 涨、`burst` 递增 | ③④⑤ 生效，真的在补发 |
| `stockSelfDriving=false` 但 `replayOk` 在涨 | 正是修复前那个死锁场景，现在绕过了 |
| `replayOk` 涨但车机仍被封 | 车机侧已封（见下） |

---

## 已知限制

- **0x331 若在第三路 PARTY**：本工程只接了 Chassis 与 Body 两条路由。信号库显示 Model3 的
  `0x331` 定义挂在 PARTY 的 `EPAS3P_info` 上，若实车确实只在 PARTY 出现，需要把
  `p4CanDrainExtra()` 也接上 0x331 —— 但那条帧同时是 EPAS3P 的转向机信息帧，
  **必须先用 `cacheHex` 钉死真实身份再动**，不能盲改。
- **0x24A 的 `behaviorType` 触发源**：HW2.5 的 DAS 构建是否产出 `DAS_behaviorType`（2=左 / 3=右）
  没有实证。若 `visualDebugRx` 恒 0，Advanced EAP 的自动转向灯没有触发源——这是 DAS 侧能力问题，
  固件补不回来。**打灯变道（0x293 `UI_autoLaneChangeEnable`）不依赖 0x24A**，那条只要
  `dasStateValid` 成立就能用。
- **订阅/授权**：`0x293` 在车侧没有 EAP/FSD 授权时会被 DAS 直接忽略；本工程不做 entitlement 破解。
- **0x249 校验**：`cksumSelfTest=false` 时不要强发 0x249，SCCM 会把乱拨杆判成持续拨杆。
- **未在实车上逐项验证**：本次改动基于静态代码分析 + Tesla CAN 信号库（talas9 仓库）对照，
  没有实车抓包对照。
- 分区表、bootloader、flash 参数只能线刷，OTA 无法更改。

---

## 源码

- 固件 sketch：`source/firmware/P4can-unlock-more/P4can-unlock-more.ino`
- 前端页面：`source/firmware/P4can-unlock-more/dashboard_source.html`
- 0x39B 路由：`source/firmware/P4can-unlock-more/can_runtime.h`（CAN A / Body 分支）
- TLSSC Body 路由：`source/firmware/P4can-unlock-more/vehicle_logic.h`（`doInjectTlsscRestoreBodyA`）
- TLSSC 免重启：`source/firmware/P4can-unlock-more/feifan_eap_norestart.h`
- 打包/构建：`source/tools/more/pack_ota.py`

构建（需 Arduino-ESP32 core 3.3.12）：

```powershell
cd source
python tools\more\pack_ota.py --tag hw25
```

FQBN：`esp32:esp32:esp32p4:ChipVariant=postv3,FlashSize=32M,PartitionScheme=app5M_fat24M_32MB,PSRAM=enabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio`

---

## 硬件与接线

板子：Waveshare ESP32-P4-WIFI6，rev3.2，32 MB flash，`app5M_fat24M_32MB` 分区。
`ota_0` / `ota_1` 各 `0x480000`（4.5 MB），单包上限 4,718,592 B。

| 总线 | TWAI | TX | RX |
|---|---|---|---|
| CAN 1 BODY | 0 | GPIO20 | GPIO21 |
| CAN 2 CHASSIS | 1 | GPIO22 | GPIO23 |
| CAN 3 PARTY | 2 | GPIO26 | GPIO27 |

---

## 归属

基于 [P4can-No-Reboot](https://github.com/baicyber/P4can-No-Reboot)
（其本身基于 [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock) `v3.29.3`）。
上游基线的版权与条款见 [NOTICE](NOTICE)，本项目新增部分的授权见 [LICENSE](LICENSE)。
灯光算法、Advanced EAP 等模块的原始归属在源码注释与 NOTICE 中逐项标注。

与特斯拉公司无任何关联。Tesla、Model 3/Y 等商标归其所有者。

---

## 安全与合规

这是给**封闭场地调试**用的工具。改动车身行为（灯光爆闪、免打扰抑制、
驾驶员监控抑制等）在公共道路上可能违法，也可能让车辆进入不符合型式认证的状态。

- 一切后果自负，作者不承担任何责任
- 不要在公共道路使用影响灯光、喇叭、限速识别的功能
- 刷机前确认你有办法救砖（完整包 + USB 线）
