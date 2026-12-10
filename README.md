# ZhuoSkadi · GoodSmileRacing

> RoboMaster / ROBOCON 机器人研发 · 轮腿强化学习与板载部署 · 多传感器 SLAM 感知 · 赛事视觉自动化

---

## 近期更新（2026-11 ~ 2026-12）

- **2026-12-10 · [`MC02-Infantry`](https://github.com/34fdsf232sa/MC02-Infantry) & [`MC02-Infantry-RL`](https://github.com/34fdsf232sa/MC02-Infantry-RL) (`v4-6dof`)**
  - 推出 **20 颗被动滚动导轮（6 轴）+ `0 N` 无气弹簧** 整车物理模型与训练套件；L40 `#960` 冠军权重在全随机化（`DR = 1.0`）纯盲攀爬下取得平均回合回报 `525.64`、40 局综合通关率 `95.0%`（`flat / slopes / mixed` `100%`，`steps` `87.5%`）。
  - 车端 `STM32H723` 集成纯 C++20 **W8A16 行对称量化 + Cortex-M7 SIMD (`SXTB16 + SMLAD`)** 推理引擎，仅占 `277.18 KiB` Flash 与 `~4.6 KiB` 静态缓冲，无需 ST Edge AI 即可直跑 50 Hz 整车策略。
  - 完整训练大权重与评估遥测已发布至 Release [`v4-6dof-champ`](https://github.com/34fdsf232sa/MC02-Infantry-RL/releases/tag/v4-6dof-champ)。
- **2026-12-09 · [`MC02-DS5-Remote`](https://github.com/34fdsf232sa/MC02-DS5-Remote) (`v2.1.0`)**
  - 完成 **Pico 2 W 三模无线遥控与遥测桥**（DualSense Classic BT 100 Hz + Wi-Fi SoftAP UDP 14550 + BLE GATT NUS）。
  - 发布配套 Android 应用 **MC02 Balance Companion v2.1.0**：全新 `MATRIX // VOID` 工业仪表 UI（`VOID / PAPER` 双主题）、ISO-13850 急停 + `1.2s` 持压防误触、五步装车校准向导、3D 四元数姿态与八销轴闭链连杆实时同步、17 通道示波器及 CSV 导出，APK 见 [Releases](https://github.com/34fdsf232sa/MC02-DS5-Remote/releases/latest)。
- **2026-11-23 · [`ZhuoSKADI-RM-BK`](https://github.com/34fdsf232sa/ZhuoSKADI-RM-BK)**
  - 集成 **DJI Agras 版 MID-360 360° 全周解锁驱动**、FAST-LIO2 建图、LI-Init 外参/时偏标定与 Electron 点云上位机，并完善 Unitree L2 / Mid-70 PTP 时间同步及 Nav2 双模式无图导航文档。
- **2026-10-03 · [`robocon-motion-rmrc`](https://github.com/34fdsf232sa/robocon-motion-rmrc)**
  - 开源基于脚本驱动 **After Effects + Blender + Python** 的 RM/RC 赛事宣传开场动画自动化工具链与 Agent Skills。

---

## 轮腿平衡步兵三仓协同架构

```text
MC02-Infantry (主固件仓库 · STM32H723)
├─ 500 Hz 平衡内环 + 50 Hz W8A16 / X-CUBE-AI 策略推理
├─ rl/ ──────────────────────► MC02-Infantry-RL (URDF / MuJoCo 3.4 五地形训练 / ONNX & 检查点)
└─ third_party/ds5_remote/ ──► MC02-DS5-Remote  (Pico 2 W 三模无线桥 / 协议 / Android 调参台)
```

---

## 开源仓库总览

| 仓库 | 定位与核心技术栈 | 最新状态 |
| --- | --- | --- |
| [`MC02-Infantry`](https://github.com/34fdsf232sa/MC02-Infantry) | 轮腿平衡步兵双 DM-MC02 (`STM32H723`) 固件：LibXR、500 Hz 内环、W8A16 SIMD / X-CUBE-AI 板载推理 | 已集成 `v4-6dof` 0 N 车端策略 |
| [`MC02-Infantry-RL`](https://github.com/34fdsf232sa/MC02-Infantry-RL) | 全车/底盘 URDF、MuJoCo 3.4 五地形 20 导轮闭链仿真、PPO + 特权历史编码器训练套件 | Release [`v4-6dof-champ`](https://github.com/34fdsf232sa/MC02-Infantry-RL/releases/tag/v4-6dof-champ) |
| [`MC02-DS5-Remote`](https://github.com/34fdsf232sa/MC02-DS5-Remote) | Pico 2 W (Bluepad32 / Wi-Fi UDP / BLE GATT) 遥控遥测桥 & Jetpack Compose 调参应用 | Release [`v2.1.0`](https://github.com/34fdsf232sa/MC02-DS5-Remote/releases/tag/v2.1.0) |
| [`ZhuoSKADI-RM-BK`](https://github.com/34fdsf232sa/ZhuoSKADI-RM-BK) | ROS 2 Humble 多传感器感知与无图导航：Agras MID-360、FAST-LIO2、Unitree L2、T40 毫米波与 YOLOv12 | 已集成 Agras MID-360 套件 |
| [`robocon-motion-rmrc`](https://github.com/34fdsf232sa/robocon-motion-rmrc) | 代码驱动 After Effects + Blender + Python 赛事开场动画制作流与 Agent Skills | 含 `rm-cut` / `rc-cut` 完整工程 |

> 注：早期规划文档仓库 [`GoodSmileRacing-RL`](https://github.com/34fdsf232sa/GoodSmileRacing-RL) 已归档，相关设计均已落地并迁移至 `MC02-Infantry` 与 `MC02-Infantry-RL`。
