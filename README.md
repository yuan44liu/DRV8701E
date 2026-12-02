# DRV8701E 双路有刷直流电机驱动板（嘉立创 EDA 专业版离线工程）

本项目为基于 **TI DRV8701E** + **AOS AOD4184A** 设计的 **12V–24V 双路独立 H 桥有刷直流电机驱动板**（单路斩波限流约 **5.88A**），采用嘉立创 EDA 官方开源工具 [easyeda-eprj3-skill](https://github.com/easyeda/easyeda-eprj3-skill) 生成标准 `.eprj3` 离线工程，可直接由 **嘉立创 EDA 专业版（V3/V4 桌面端）** 离线打开。

---

## 快速上手：最简 3 步打开工程

1. **下载 ZIP**：点击本仓库右上角绿色 **`Code`** 按钮 → 选择 **`Download ZIP`**。
2. **解压到本地目录**：将压缩包解压至任意不含特殊字符的本地文件夹（例如 `D:\Projects\DRV8701E\`）。
3. **打开工程文件**：启动 **嘉立创 EDA 专业版（V3/V4 桌面端）** → 点击顶部菜单 **文件 → 打开 → 工程** → 选择根目录下的 **`DRV8701E.eprj3`** 即可完整查看 3 页原理图与 PCB 完整布局。

---

## 工程目录结构

```text
DRV8701E/
├── DRV8701E.eprj3                  # 嘉立创 EDA 专业版工程入口文件
├── sch/
│   └── Schematic1/
│       ├── Schematic1.ecfg         # 原理图工程配置
│       ├── Schematic1.evar         # 原理图变量配置
│       ├── Power_Control.esch2     # 第 1 页：电源入口保护 + 双路控制排针
│       ├── Motor_A_Driver.esch2    # 第 2 页：Motor A 驱动芯片 U1 + H 桥功率级
│       └── Motor_B_Driver.esch2    # 第 3 页：Motor B 驱动芯片 U2 + H 桥功率级
├── pcb/
│   └── PCB1.epcb2                  # 双层板 96.52×81.28 mm (3800×3200 mil) placed-only 完整布局
├── design.json                     # 完整可复现设计源文件（可用于重新运行全部官方脚本校验）
├── DRV8701E_BOM.csv                # 物料清单（UTF-8 with BOM，Windows Excel 直接打开不乱码）
└── README.md                       # 本说明文档
```

---

## 核心电路规格与数据手册要点

严格依据 **TI DRV8701 数据手册（SLVSCX5B）** 与 **AOS AOD4184A 数据手册** 设计：

| 项目 | 规格说明 |
| :--- | :--- |
| **供电电压 (`VM`)** | 12V–24V DC（TVS `SMBJ26A` 浪涌保护，推荐母线电压 ≤ 24V） |
| **驱动架构** | 双路完全独立 H 桥：2× TI `DRV8701ERGER`（PH/EN 控制模式）+ 8× `AOD4184A`（40V/50A N-MOSFET，每路 4 颗） |
| **封装规范** | 自定义 `VQFN-24-EP`（TI `RGE0024B`，4.0×4.0mm，0.50mm 间距，**25 引脚含底部 2.45×2.45mm 散热焊盘 Pin 25 = GND**） |
| **斩波限流 (`I_CHOP`)** | 每路 `AVDD` (4.8V) 经 10kΩ + 10kΩ 分压得 `VREF = 2.40V`，配合 20mΩ/1W 采样电阻：`I_CHOP = (2.40 - 0.05) / (20 × 0.02) = 5.875A ≈ 5.88A` |
| **栅极驱动 (`IDRIVE`)** | 每路 `IDRIVE` 接 33kΩ 到 GND（12.5mA 拉电流 / 25mA 灌电流，开启上管过流保护 HS OCP） |
| **休眠控制 (`nSLEEP`)** | 芯片内部含 ~115kΩ 下拉电阻，休眠时 `AVDD`/`DVDD` 均会关闭；**严禁仅上拉至 DVDD/AVDD**，本设计直接引出至 `J4`/`J5` 由外部 MCU GPIO 控制（高电平唤醒） |
| **电荷泵与 LDO** | `VCP` 与 **`VM`** 之间接 1µF 电容（非接 GND）；`CPH`–`CPL` 接 100nF/50V 飞电容；`AVDD`/`DVDD` 各接 1µF 电容至 GND |
| **电源储能滤波** | 共用电源入口配 TVS `SMBJ26A` + 100nF 退耦 + 绿色上电指示灯；A/B 两路 H 桥各配独立 470µF/50V 电解电容 + 10µF/50V + 100nF/50V 陶瓷退耦 |
| **故障与状态反馈** | 每路开漏 `nFAULT` 与 `SNSOUT` 经 10kΩ 上拉至本路 `DVDD`（3.3V，兼容 3.3V MCU）；每路 `nFAULT` 另配 1kΩ + 红色故障 LED；`SO` 电流检测模拟输出直连排针（未挂大电容，满足手册 ≤1nF 要求） |
| **PCB 尺寸与布局** | 3800 × 3200 mil（96.52 × 81.28 mm），2 层板，左进右出功率流，下边双排针控制接口，53 个器件全部无重叠/无越界完整布局（`placed-only`） |

> **高压再生制动提示**：`AOD4184A` 耐压为 40V，`SMBJ26A` 反向截止电压为 26V（击穿 28.9V–31.9V）。在 24V 供电下驱动大惯量/大电感电机急停或反转时，请确保电源端具备能量吸收能力，必要时可将 MOSFET 升级为 60V 耐压型号。

---

## 接口与引脚定义

### 1. 主电源入口 `J1`（5.08mm 2P 螺钉端子）

| 引脚 | 网络名 | 说明 |
| :---: | :--- | :--- |
| 1 | `VM` | 电机主电源正极输入（12V–24V DC） |
| 2 | `GND` | 系统功率与参考地 |

### 2. 电机输出端子 `J2`（Motor A） / `J3`（Motor B）（5.08mm 2P 螺钉端子）

| 端子 | 引脚 1 | 引脚 2 | 说明 |
| :---: | :---: | :---: | :--- |
| `J2` | `OUTA1` | `OUTA2` | Motor A 有刷直流电机两端 |
| `J3` | `OUTB1` | `OUTB2` | Motor B 有刷直流电机两端 |

### 3. MCU 控制排针 `J4`（Motor A） / `J5`（Motor B）（2.54mm 1×8P 直插排针）

| 引脚 | `J4` (Motor A) | `J5` (Motor B) | 方向 | 电气说明 |
| :---: | :--- | :--- | :---: | :--- |
| 1 | `PH_A` | `PH_B` | MCU → 驱动板 | 方向控制（Phase），高/低电平切换转向 |
| 2 | `EN_A` | `EN_B` | MCU → 驱动板 | PWM 调速/使能（Enable） |
| 3 | `nSLEEP_A` | `nSLEEP_B` | MCU → 驱动板 | 休眠控制（低电平休眠，高电平使能；内部 115kΩ 下拉，必须由 MCU 主动拉高） |
| 4 | `nFAULT_A` | `nFAULT_B` | 驱动板 → MCU | 故障指示（开漏低有效，板载 10kΩ 上拉至 3.3V `DVDD` 并带红色 LED） |
| 5 | `SO_A` | `SO_B` | 驱动板 → MCU | 模拟电流检测输出：`V_SO ≈ 20 × I_MOTOR × 0.02Ω + 0.05V`（接 MCU ADC） |
| 6 | `SNSOUT_A` | `SNSOUT_B` | 驱动板 → MCU | 斩波限流触发指示（开漏低有效，板载 10kΩ 上拉至 3.3V `DVDD`） |
| 7 | `DVDD_A` | `DVDD_B` | 驱动板输出 | 芯片内部 3.3V 逻辑 LDO 参考输出（仅作电平参考/微弱负载，休眠时关闭） |
| 8 | `GND` | `GND` | 共地 | 与 MCU 共地连接 |

---

## BOM 与立创商城（LCSC）编号核验说明

完整 53 颗物料清单见 [DRV8701E_BOM.csv](./DRV8701E_BOM.csv)（已采用 **UTF-8 with BOM** 编码，Windows Excel 可直接双击打开无中文乱码）。

在逐一核查立创商城（LCSC）实物型号时，发现原始参考列表存在以下 **3 处编号错位/不匹配**，已在 `DRV8701E_BOM.csv` 中全部更正为真实对应编号，采购贴片时请以 `DRV8701E_BOM.csv` 为准：

1. **TVS / 470µF 电解电容 / 20mΩ 采样电阻三者编号循环错位**：
   - `SMBJ26A`（RUILON SMB TVS）正确立创编号为 **`C2979158`**
   - `470µF / 50V` 贴片电解电容（ROQANG `RVT1H471M1213`，50V 优于 35V 要求）正确立创编号为 **`C90272`**
   - `20mΩ ±1% 1W 2512` 采样电阻（RALEC `LR2512-21R020F4`）正确立创编号为 **`C304383`**
2. **33kΩ 电阻编号不匹配**：
   - 原列 `C25811` 在立创商城实为 **200kΩ**（`0603WAF2003T5E`）；已更正为真实 33kΩ ±1% 0603 编号 **`C4216`**（UNI-ROYAL `0603WAF3302T5E`）。
3. **红/绿 LED 编号互换**：
   - 红色 0603 LED（`KT-0603R`，用于 `D3`/`D4` 故障指示）正确编号为 **`C2286`**
   - 黄绿色 0603 LED（`KT-0603YG`，用于 `D2` 电源指示）正确编号为 **`C2289`**

其余器件编号（`C90964`、`C99124`、`C89632`、`C14663`、`C15849`、`C25804`、`C21190`、`C8465`、`C42431840`）均已核实与立创商城实物型号完全一致。

---

## 6 项官方工具校验结果

全部校验均使用官方仓库 `easyeda/easyeda-eprj3-skill` 命令行工具在严格模式（`--strict`）下实测通过：

| 序号 | 校验项 | 执行命令 | 实测结果 |
| :---: | :--- | :--- | :--- |
| 1 | 工程结构校验 (`validate`) | `validate.js --dir .` | **PASS** — `0 errors, 0 warnings` |
| 2 | 电气规则校验 (`erc`) | `erc.js --dir . --design design.json --strict` | **PASS** — `0 errors, 0 warnings`（53 器件 / 45 网络 / 172 引脚） |
| 3 | 原理图版面评分 (`lint-layout`) | `lint-layout.js --dir . --strict --min-score 100` | **PASS** — **100/100**（3 页均 100 分，`0 errors, 0 warnings`） |
| 4 | PCB 规则校验 (`drc`) | `drc.js --dir . --design design.json --placed-only --strict --min-score 100` | **PASS** — **100/100**（`placed-only` 模式，`0 errors, 0 warnings`） |
| 5 | 原理图 ↔ PCB 网表一致 (`netcheck`) | `netcheck.js --dir . --design design.json` | **PASS** — `172 pins ↔ 172 pads` 完全一致 |
| 6 | 设计意图校验 (`intent`) | `intent.js --design design.json --strict` | **PASS** — `0 errors, 0 warnings`（14 条规则全部通过） |
| 附 | 独立网表机械审计 (`netlist --audit`) | `netlist.js --dir . --design design.json --audit` | **PASS** — `mechanical.ok = true`，规格与生成网表零差异 |

---

## 客户端打开后的后续步骤与工具边界说明

本工程由 `easyeda-eprj3-skill` 在无图形客户端的离线环境下生成，遵循以下已知边界，**投板/SMT 前请在嘉立创 EDA 专业版桌面端完成以下操作**：

1. **PCB 布线与铺铜**：当前 `pcb/PCB1.epcb2` 为 **`placed-only`** 完整无重叠布局（0 条导线、0 个过孔、0 块铺铜），本地 `drc.js` 已跳过 `D004`（未布通）和 `D006`（缺地铺铜）。请在桌面端完成：
   - 大电流路径（`VM`、`GND`、`OUTA1/2`、`OUTB1/2`、`SP_A/B`）使用 **≥ 60 mil 粗走线或铜皮区域（建议 2oz 铜厚）**；
   - `U1`/`U2` 底部散热焊盘（Pin 25 `EP_GND`）及 8 颗 `AOD4184A` 漏极焊盘下方添加 **散热过孔阵列** 连接至底层大面积铜皮；
   - `SP`/`SN` 电流采样走线从 `R8`/`R15` 两端采用 **开尔文（Kelvin）差分走线** 返回 `U1`/`U2`。
2. **器件官方库绑定（可选）**：`U1`/`U2`/`J4`/`J5` 及部分大功率封装使用严格按数据手册尺寸生成的本地自定义符号/封装，如需直接使用嘉立创 SMT 一键下单关联 3D 模型，可在桌面端通过 `DRV8701E_BOM.csv` 中的立创编号重新绑定立创商城系统器件并核对引脚映射。
3. **运行客户端真实 DRC**：布线与铺铜完成后，务必在嘉立创 EDA 专业版桌面端执行官方 **实时/完整 DRC** 与 **Gerber 预览检查**，确认无误后再下单制板。
