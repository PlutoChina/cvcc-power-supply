# 数控 CV/CC 线性电源（12 V → 2.25–9 V）

基于 **STM32F103VET6 + LM324 + LM317** 的可调直流电源。恒压（CV）/ 恒流（CC）双环自动切换，继电器做预稳压切换，I²C 接口留给上位控制与显示。已完成原理图、PCB、打样与焊接，正在补齐实测数据。

> 设计源文件（立创EDA 专业版 4.1.78）在 `hardware/source/`，本文档为作品集说明。

## 关键指标

| 项目 | 值 | 状态 |
|---|---|---|
| 输入 | 12 V（变压器次级，板载桥式整流） | 已实现 |
| 输出 | 2.25 – 9.0 V 连续可调 | 已实现 |
| 最大输出电流 | 待实测 | — |
| 恒压 / 恒流 | 双环自动切换 | 已实现 |
| 输出纹波 | 待实测 | — |
| 负载调整率 | 待实测 | — |
| 线性调整率 | 待实测 | — |
| 控制接口 | I²C（SCL/SDA） | 已实现 |
| PCB | 74 × 42 mm，双层 | 已打样 |

## 系统框图

```mermaid
flowchart LR
    AC[12 V AC<br/>变压器次级] --> BR[桥式整流<br/>1N4007 ×4]
    BR --> VBUS[VBUS ~16 V<br/>2200 µF]
    VBUS --> PRE[预稳压 / 继电器切换<br/>SRD-12VDC ×2]
    PRE --> PASS[线性功率级<br/>LM317 + 调整管]
    PASS --> OUT[VOUT 2.25–9 V]

    OUT --> DIV[分压 24 k / 10 k]
    DIV --> CV[CV 误差放大器<br/>LM324-A]
    VSET[VSET<br/>设定电压] --> CV

    VBUS --> SENSE[电流采样]
    SENSE --> CC[CC 误差放大器<br/>LM324-B]
    IREF[IREF<br/>设定电流] --> CC

    CV --> COMP[竞争取小<br/>驱动 ADJ]
    CC --> COMP
    COMP --> PASS

    MCU[STM32F103VET6] -->|PWM/滤波| VSET
    MCU -->|PWM/滤波| IREF
    MCU <-->|I²C| UI[显示与按键]
```

## 原理图截图

**CV / CC 双环与 DAC 设定**

![CV/CC 环](assets/easyeda-sheet2-dac-cv-cc.png)

**继电器切换**

![继电器](assets/easyeda-relay.png)

**LM324 接线**

![LM324](assets/easyeda-lm324.png)

> 以上为立创EDA 工程截图；`assets/schematic-cv-cc-redraw.png` 是按原理重绘的示意图，非官方图纸，以 `hardware/source/` 工程为准。

## 设计要点

**1. 输入与整流**
12 V 交流经 1N4007 桥式整流、2200 µF 电解滤波得到约 16 V 的 VBUS；端子选用 WJ500V-5.08-2P，保险丝（F101）做过流保护。

**2. 线性功率级**
LM317 作为调整元件，ADJ 脚由双环输出共同驱动，实现输出电压连续可调；输出下限 2.25 V 高于 LM317 的 1.25 V 基准，留有裕量。

**3. 恒压环（CV）**
VOUT 经 24 k / 10 k 分压得 CVFB，与 VSET 比较：

```
VOUT = VSET × (24k + 10k) / 10k = 3.4 × VSET
```

即 VSET 0.66–2.65 V 对应输出 2.25–9 V。

**4. 恒流环（CC）**
采样电阻上的压降经放大后与 IREF 比较，环路把输出电流拉回设定值：

```
I_OUT = IREF / (R_sense × G)
```

**5. 双环竞争**
CV 与 CC 两路运放输出经二极管"取小"后送 COMP 节点驱动 ADJ，实现"谁先到限值谁说了算"的自动切换。

**6. 控制与接口**
STM32F103VET6 负责设定值生成（PWM + RC 滤波）、I²C 外设通信与状态采集；VDDA/V3V3 单独由 LM317 供电，避免功率级噪声串入。

**7. 保护**
整流侧保险丝、1N4007 反接保护、BZX55C10 稳压管钳位、MOS 软启动。

> 详细计算与选型理由见 [`docs/design.md`](docs/design.md)。

## 实测数据

> 以下待补，测量方法见 [`docs/test-plan.md`](docs/test-plan.md)。

| 条件 | 输出设定 | 实测输出 | 纹波 (mVpp) | 备注 |
|---|---|---|---|---|
| 空载 | 5.0 V | 待测 | 待测 | |
| 半载 | 5.0 V | 待测 | 待测 | |
| 满载 | 5.0 V | 待测 | 待测 | |
| 线性调整率 | 5.0 V | 待测 | — | 输入 ±10 % |
| 负载调整率 | 5.0 V | 待测 | — | 10 %→100 % |
| CC 模式 | 限流 1 A | 待测 | — | 短路/低阻负载 |
| 温升 | 满载 10 min | — | — | LM317 壳温 |

## 踩坑记录

1. **（待补）** 第一次上电现象、定位过程、改动
2. **（待补）**

## 复盘

- 若重做：优先把电流采样与环路地分开走，减小大电流回路对采样的干扰
- （待补）

## 目录结构

```
cvcc-power-supply/
├── README.md              # 本文件
├── docs/
│   ├── design.md          # 设计说明与计算
│   ├── bom.md             # 主要器件清单
│   ├── test-plan.md       # 测试方法
│   └── interview-qa.md    # 面试问答准备
├── assets/                # 原理图截图、PCB 预览
└── hardware/source/       # 立创EDA 工程源文件
```

## 复现

1. 用立创EDA 专业版 4.1.78 打开 `hardware/source/*.epru`
2. 按 `docs/bom.md` 备料（完整 BOM 从工程内导出）
3. 焊接后按 `docs/test-plan.md` 逐项测试
4. 记录数据回填到上表

## 许可

个人作品，未授权商用。引用请注明出处。
