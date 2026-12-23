# π0.5 Real-World Burger Assembly Demo

基于 **π0.5（OpenPI / JAX）** 的 **UR5** 机械臂多阶段汉堡自主组装真机部署演示（含双视角遥操作数采、单卡 LoRA 微调、RTC 异步推理与 HG-DAgger 人工纠偏管线）。

Real-world deployment demo of **π0.5** for autonomous multi-stage burger assembly on a **UR5** robotic arm.

---

## Demo Video / 演示视频

- **在线查看（GitHub 页面）**：[burger_demo.mp4](https://github.com/zrw20260106/pi05-burger-assembly-demo/blob/main/burger_demo.mp4)
- **直接下载 / 播放直链**：[Download burger_demo.mp4](https://raw.githubusercontent.com/zrw20260106/pi05-burger-assembly-demo/main/burger_demo.mp4) (~8.0 MB)

> **Task Description**：UR5 真机自主完成包含 **3 次连续抓放** 的多阶段汉堡组装任务。

---

## System Architecture / 系统架构

```mermaid
flowchart LR
    A["GELLO Teleop + Dual Views<br/>(Global RealSense + Wrist ZED)"] --> B["15 Hz Sync & LeRobot Dataset<br/>(24 demos / 9,911 steps)"]
    B --> C["OpenPI / JAX Fine-tuning<br/>π0.5 LoRA on RTX 3090"]
    C --> D["WebSocket Inference Server<br/>(~341 ms inference latency)"]
    D <--> E["RTC Async Scheduler<br/>(Chunk = 10 steps)"]
    E <--> F["RTDE Servo Control<br/>(UR5 Real-World Execution)"]
    F --> G["HG-DAgger Pipeline<br/>(Human Takeover & Data Reflow)"]
    G -.-> B
```

---

## Hardware & Data Collection / 硬件与数据采集

| Item | Configuration |
| --- | --- |
| **Robot Arm** | UR5（底层通过 RTDE 通信与伺服控制） |
| **Teleoperation** | GELLO 主从遥操作 |
| **Vision (Dual-View)** | 全局视角：RealSense；腕部视角：ZED |
| **Sampling Rate** | **15 Hz** 时间同步采集 |
| **Dataset Format** | LeRobot |
| **Dataset Size** | **24 条**有效示教，共 **9,911 个控制步** |
| **Train / Val Split** | 轨迹级划分：**21 条训练 / 3 条验证**（避免时序数据泄漏） |

---

## Model & Fine-Tuning / 模型与微调配置

| Item | Configuration |
| --- | --- |
| **Base Model & Framework** | π0.5（OpenPI / JAX） |
| **Input Observation** | 双视角 RGB 视觉 + 7 维本体状态 |
| **Action Space** | 混合动作空间（关节相对增量 + 夹爪绝对开合） |
| **Hardware** | 单张 **RTX 3090（24 GB）** |
| **Training Steps** | **20,000 steps** |
| **LoRA Config** | PaliGemma 主干 `r=16`；Action Expert `r=32` |

---

## Offline Evaluation / 离线评估指标

基于留出验证轨迹（3 条未见轨迹）开展多步动作预测评估：

| Metric | Before → After / Improvement |
| --- | --- |
| **10-step Joint MAE** | `3.97° → 1.02°`（**↓ 74.2%**） |
| **Gripper MAE** | **↓ 82.9%** |
| **1st-step Joint MAE** | **↓ 84.8%** |

---

## Async Inference & Real-World Deployment / 异步推理与真机部署

- **分布式架构**：基于 **WebSocket** 与 **RTDE** 解耦模型推理服务与底层伺服控制。
- **RTC 实时分块异步衔接**：引入 Real-Time Chunking（RTC）实现动作块异步生成与连续衔接，缓解约 **341 ms** 推理延迟带来的执行停顿：
  - 控制步长：15 Hz 对应 `T_step = 1 / 15 ≈ 66.7 ms`；
  - 延迟折合步数：`d ≈ 341 / 66.7 ≈ 5.1` 步；
  - 10 步动作块覆盖约 `667 ms`，单次推理耗时占动作块时长约 **51%**，因此采用异步生成与队列调度是保障动作连续性的关键。
- **部署问题排查与优化**：
  - 联合策略执行日志与 RTDE 运动日志，定位**动作块边界速度跳变**与**动作缓冲耗尽**问题；
  - 针对性优化动作接续调度逻辑，提升真机执行平滑度。
- **HG-DAgger 人工纠偏管线**：
  - 集成人工接管与纠偏数据采集管线，支持策略失误后的人工干预与数据回流。

---

## Planned Evaluations / 后续待补充实验

- [ ] 标准初始状态 20 次重复测试（完整三阶段组装成功率、平均耗时、缓冲耗尽次数）
- [ ] 随机初始位置偏移 20 次测试（空间泛化能力）
- [ ] 不同背景 / 光照 10 次测试（视觉泛化能力）
- [ ] RTC 开 / 关对照各 10 次（动作连续性与成功率对比）

---

## Repository Files

| File | Description | Size |
| --- | --- | --- |
| `burger_demo.mp4` | π0.5 real-world UR5 autonomous burger assembly demo | ~8.0 MB |
| `README.md` | Project architecture, training config, evaluation & deployment notes | — |

## Contact

- GitHub: [@zrw20260106](https://github.com/zrw20260106)
- Email: `zrw123636960@163.com`
