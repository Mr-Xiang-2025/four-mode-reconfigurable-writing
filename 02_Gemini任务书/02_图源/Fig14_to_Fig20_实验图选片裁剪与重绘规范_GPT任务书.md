# 第六章实验图（Fig. 14 ~ Fig. 20）选片、纯网格裁剪与 Visio/Python 绘图规范（GPT 执行任务书）

> **适用范围**：指导 GPT（或 Python + Visio 组合流程）完成论文第六章（`Section VI. Experimental Verification`）全部插图 **`Fig. 14` ~ `Fig. 20`** 及 **`Table II`** 的标准化制图与 Word 排版。
> **核心交付物已就绪**：
> 1. 第六章正文定稿：[`01_论文\第六章_实验验证定稿_1215.md`](file:///C:/Users/12404/Documents/LLC-DAB/deliverables/LLC-DAB_%E4%BA%A4%E6%8E%A5_1213/01_%E8%AE%BA%E6%96%87/%E7%AC%AC%E5%85%AD%E7%AB%A0_%E5%AE%9E%E9%AA%8C%E9%AA%8C%E8%AF%81%E5%AE%9A%E7%A8%BF_1215.md)
> 2. **21 张已完成纯网格裁剪 + Tektronix Ink-Saver 四通道色彩统一的即用型波形底图**（可直接拖入 Visio，无需重复裁剪）：
>    `C:\Users\12404\Documents\LLC-DAB\deliverables\LLC-DAB_交接_1213\02_图源\Fig15_to_Fig19_Unified_InkSaver_1215\`
>    *（如需未做黄色通道转深蓝的原始裁剪网格图，位于同级目录 `Fig15_to_Fig19_Cropped_Graticules_1215\`）*
> 3. **Fig. 20 实测效率与五分类物理损耗分解 CSV 数据源**：
>    - [`03_理论计算\chapter6_experiment_loss_1215\Fig20a_measured_efficiency_7pts.csv`](file:///C:/Users/12404/Documents/LLC-DAB/deliverables/LLC-DAB_%E4%BA%A4%E6%8E%A5_1213/03_%E7%90%86%E8%AE%BA%E8%AE%A1%E7%AE%97/chapter6_experiment_loss_1215/Fig20a_measured_efficiency_7pts.csv)
>    - [`03_理论计算\chapter6_experiment_loss_1215\Fig20b_loss_breakdown_7pts.csv`](file:///C:/Users/12404/Documents/LLC-DAB/deliverables/LLC-DAB_%E4%BA%A4%E6%8E%A5_1213/03_%E7%90%86%E8%AE%BA%E8%AE%A1%E7%AE%97/chapter6_experiment_loss_1215/Fig20b_loss_breakdown_7pts.csv)

---

## 一、全局版式与 IEEE TPEL / TTE 视觉硬性铁律（与 Fig. 1 ~ Fig. 13 完全统一）

1. **画布与 1:1 物理尺寸**：
   - Visio 画布统一设为 **A4 纵向（`210 mm × 297 mm`）**，所有子图按 **1:1 真实印刷尺寸** 排版，导入 Word 后**严禁二次缩放**。
   - **单个子图网格宽度固定为 `42.0 mm`（`4.2 cm`）**，对应网格高度按 `10×8` 示波器比例锁定为 **`27.0 mm`**（外加 `0.75 pt` 纯黑实线外框 `#000000`）。
   - 双列并排时，左右子图间距 `4.0 mm`，双列组合总宽 `42.0 + 4.0 + 42.0 = 88.0 mm`（`8.8 cm` = IEEE 双栏期刊标准单栏宽度 `3.46 in`）。
2. **字体与符号红线**：
   - 图中**严禁出现任何中文字样**（原图中的 `Tek 预览/停止`、`5.00G次/秒`、`20M点`、`12月` 以及 Windows 顶部 `File Edit...` 菜单栏已在预裁剪底图中 100% 剔除）。
   - 图中全部英文、数字、量程、角标统一使用 **`8 pt Times New Roman`**（物理变量斜体，下标说明词与单位正体，如 $V_{\text{in}}$, $V_{\text{o}}$, $i_{L1}$, $i_{\text{p1}}$, $v_{\text{GS,Q1}}$, $v_{\text{DS,Q1}}$；数值与单位间留半角空格，如 `150 V/div`, `5 A/div`, `2 μs/div`）。
   - 全文移相比统一为大写斜体 **`$D$`**（严禁出现 `D2` 或 `D1`），模式名统一为 `Mode 1`、`Mode 3`、`Mode 4`。
   - 子图下方仅居中放置 `(a)`、`(b)` 等子图编号（或极简工况标签如 `(a) 300 W`），**严禁在图内底部堆砌长句注释**。
3. **四通道波形颜色标准（Tektronix Ink-Saver 白底印刷配色）**：
   - **CH1（深海蓝 `#00009C`）**
   - **CH2（青蓝 `#00A8B2`）**
   - **CH3（品红 `#A5009B`）**
   - **CH4（深绿 `#008C00`）**
   *(注：12月2日截取的 `Mode 4` 与 `Mode 3-500W` 原图 CH1 为刺眼浅黄，在白底纸张上对比度极低且与 `Mode 3-300W`、`Mode 1` 的深蓝 CH1 冲突；`Fig15_to_Fig19_Unified_InkSaver_1215\` 已将其无损映射为上述标准四色，波形几何像素零改动。)*

---

## 二、硬件丝印与论文器件符号防错铁律 + 禁用图片黑名单

> **【最高优先级防错警告】**
> 实物样机共有两块相同 PCB 的高压全桥板（板内局部丝印均标为 `S1~S4`）。
> - 在 **`mode3\`** 与 **`mode4\`** 原始文件名中，所有带 **`S1, S2, S3, S4`** 的图片，在物理电路上测量的是**高压板 A，即论文中的输入桥开关管 `Q1, Q2, Q3, Q4`**（此时论文共享桥 `S1~S4` 处于完全关断状态）！**标注时必须写 `$v_{\text{GS,Q1}}, v_{\text{DS,Q1}}, v_{\text{GS,Q2}}, v_{\text{DS,Q2}}$`，绝对禁止写成 `S1, S2`！**
> - 在 **`mode1\300V-500W\mode1-300V-500W-S1S2-G.png`** 中，原文件名已区分 `Q1~Q4` 与 `S1~S4`，该张 `S1S2-G.png` 确实对应**论文共享桥 `S1, S2`**（其 $v_{\text{DS}}$ 幅值被钳位在中间母线 $V_{\text{M}} \approx 280\text{ V}$）。
> - 全部模式中的 **`S5, S6, S7, S8`** 均对应**论文副边低压 GaN 整流桥 `S5~S8`**（驱动电压 `+5 V`，量程 `4 V/div`）。

**绝对禁用图片黑名单（GPT 严禁读取或选用）**：
1. 任何路径中包含 `\bad\` 的全部废片；
2. `mode4\mode4-300W-三波形*.png` 与 `mode4\mode4-500W-三波形*.png`（11月29日早期测试时单路电流探头夹反，导致同相电流误呈反相，已由 12月2日 `108-S.png` 替代）；
3. 根目录下的 `tek00026.png` 与 `tek00027.png`（重复备份文件）。

---

## 三、Fig. 14 ~ Fig. 19 逐图选片映射、量程参数与 Visio 标注清单

### 1. Fig. 14：实验样机实物照片（预留展位）
- **版式**：单栏居中，外框尺寸 **`86.0 mm × 56.0 mm`**（`0.75 pt` 黑框，暂置浅灰底 `#F7F9FC` 占位框，待作者补拍实物图后置入）。
- **预设英文引线标签（`8 pt Times New Roman`，白底黑边圆角标签 + `0.75 pt` 指示线）**：
  - `DSP Controller (TMS320F280039C)`
  - `Input Full Bridge Q1–Q4 (SiC)`
  - `Shared Full Bridge S1–S4 (SiC)`
  - `Secondary Full Bridge S5–S8 (GaN)`
  - `Inductors L1, L2`
  - `Negatively Coupled Inductor L3, L4`
  - `HF Transformers T1, T2`
  - `Resonant Capacitors C1, C2` & `Intermediate Bus Capacitor CM`

---

### 2. Fig. 15：Mode 4 稳态主波形与软开关波形（$V_{\text{in}} = 240\text{ V}, V_{\text{o}} = 48\text{ V}, f_{\text{s}} = 108\text{ kHz}$）
- **排版结构**：`2×2` 四子图矩阵（单栏总宽 `88.0 mm`，每个子图宽 **`42.0 mm` × 高 `27.0 mm`**）。
- **逐子图文件与精确量程对照表**：

| 子图 | 预裁剪即用底图（`Fig15_to_Fig19_Unified_InkSaver_1215\`） | 原始桌面路径（`四模式重构\`） | 四通道变量与垂直量程 | 时基 | 图内关键标注要求 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **(a)** | `Fig15a_Mode4_240V_300W_Main.png` | `mode4\mode4-300W-108-S.png` | CH1: $V_{\text{in}}$ (`70 V/div`)<br>CH2: $V_{\text{o}}$ (`40 V/div`)<br>CH3: $i_{\text{p1}}$ (`4 A/div`)<br>CH4: $i_{\text{p2}}$ (`4 A/div`) | `2 μs/div` | 右上角或通道左端紧凑标注变量与量程；体现 $i_{\text{p1}}, i_{\text{p2}}$ 同相正弦 |
| **(b)** | `Fig15b_Mode4_240V_500W_Main.png` | `mode4\mode4-500W-108-S.png` | CH1: $V_{\text{in}}$ (`70 V/div`)<br>CH2: $V_{\text{o}}$ (`40 V/div`)<br>CH3: $i_{\text{p1}}$ (`4 A/div`)<br>CH4: $i_{\text{p2}}$ (`4 A/div`) | `2 μs/div` | 同 (a)，满载正弦峰值约 `3.7 A` |
| **(c)** | `Fig15c_Mode4_240V_300W_Q1_ZVS.png` | `mode4\mode4-300W-S1-L-108000.png` | CH1: $v_{\text{GS,Q1}}$ (`10 V/div`)<br>CH2: $v_{\text{DS,Q1}}$ (`100 V/div`)<br>CH3: $i_{\text{p1}}$ (`3 A/div`)<br>CH4: $i_{\text{p2}}$ (`3 A/div`) | `5 μs/div` | **注意标为 $\text{Q}_1$（严禁标 $\text{S}_1$）**！用细虚线圆圈标一处开通边沿指向 `ZVS`，电流过零处标 `Quasi-ZCS` |
| **(d)** | `Fig15d_Mode4_240V_500W_Q1_ZVS.png` | `mode4\mode4-500W-S1-L-108000.png` | CH1: $v_{\text{GS,Q1}}$ (`10 V/div`)<br>CH2: $v_{\text{DS,Q1}}$ (`100 V/div`)<br>CH3: $i_{\text{p1}}$ (`3 A/div`)<br>CH4: $i_{\text{p2}}$ (`3 A/div`) | `5 μs/div` | **标为 $\text{Q}_1$**；同样用细虚线圆圈标示 `ZVS` 与 `Quasi-ZCS` |

---

### 3. Fig. 16：Mode 3 稳态主波形与原副边 ZVS 波形（$V_{\text{in}} = 300\text{ V}, V_{\text{o}} = 48\text{ V}, f_{\text{s}} = 100\text{ kHz}$）
- **排版结构**：`3×2` 六子图矩阵（左列 `300 W`，右列 `500 W`；单栏总宽 `88.0 mm`，每子图宽 **`42.0 mm` × 高 `27.0 mm`**）。
- **逐子图文件与精确量程对照表**：

| 子图 | 预裁剪即用底图（`Fig15_to_Fig19_Unified_InkSaver_1215\`） | 原始桌面路径（`四模式重构\`） | 四通道变量与垂直量程 | 时基 | 图内关键标注要求 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **(a)** | `Fig16a_Mode3_300V_300W_Main.png` | `mode3\mode3q\mode3-300-S.png` | CH1: $V_{\text{in}}$ (`100 V/div`)<br>CH2: $V_{\text{o}}$ (`40 V/div`)<br>CH3: $i_{\text{p1}}$ (`3 A/div`)<br>CH4: $i_{\text{p2}}$ (`3 A/div`) | `2 μs/div` | 注意 CH3/CH4 量程为 **`3 A/div`**；体现 $i_{\text{p1}}, i_{\text{p2}}$ 严格 $180^\circ$ 反相梯形波 |
| **(b)** | `Fig16b_Mode3_300V_500W_Main.png` | `mode3\mode3-500W-0-38-S.png` | CH1: $V_{\text{in}}$ (`100 V/div`)<br>CH2: $V_{\text{o}}$ (`40 V/div`)<br>CH3: $i_{\text{p1}}$ (`4 A/div`)<br>CH4: $i_{\text{p2}}$ (`4 A/div`) | `2 μs/div` | 注意 CH3/CH4 量程为 **`4 A/div`** |
| **(c)** | `Fig16c_Mode3_300V_300W_Q1Q2_ZVS.png` | `mode3\mode3q\mode3-300-S1S2-S-G.png` | CH1: $v_{\text{GS,Q1}}$ (`10 V/div`)<br>CH2: $v_{\text{DS,Q1}}$ (`150 V/div`)<br>CH3: $v_{\text{GS,Q2}}$ (`10 V/div`)<br>CH4: $v_{\text{DS,Q2}}$ (`150 V/div`) | `1 μs/div` | **注意标为 $\text{Q}_1, \text{Q}_2$（严禁标 $\text{S}_1, \text{S}_2$）**！虚线椭圆圈出 $v_{\text{DS}}$ 先降为 `0 V` 再升 $v_{\text{GS}}$ 处，标 `ZVS` |
| **(d)** | `Fig16d_Mode3_300V_500W_Q1Q2_ZVS.png` | `mode3\mode3-500W-S1S2-S-G.png` | CH1: $v_{\text{GS,Q1}}$ (`10 V/div`)<br>CH2: $v_{\text{DS,Q1}}$ (`150 V/div`)<br>CH3: $v_{\text{GS,Q2}}$ (`10 V/div`)<br>CH4: $v_{\text{DS,Q2}}$ (`150 V/div`) | `1 μs/div` | **标为 $\text{Q}_1, \text{Q}_2$**；标出上下管 `ZVS` |
| **(e)** | `Fig16e_Mode3_300V_300W_S5S6_ZVS.png` | `mode3\mode3q\mode3-300-S5S6-S-G.png` | CH1: $v_{\text{GS,S5}}$ (`4 V/div`)<br>CH2: $v_{\text{DS,S5}}$ (`25 V/div`)<br>CH3: $v_{\text{GS,S6}}$ (`4 V/div`)<br>CH4: $v_{\text{DS,S6}}$ (`25 V/div`) | `1 μs/div` | 副边低压 GaN 桥标为 $\text{S}_5, \text{S}_6$（量程 `4 V/div`, `25 V/div`）；圈出 `ZVS` |
| **(f)** | `Fig16f_Mode3_300V_500W_S5S6_ZVS.png` | `mode3\mode3-500W-S5S6-S-G.png` | CH1: $v_{\text{GS,S5}}$ (`4 V/div`)<br>CH2: $v_{\text{DS,S5}}$ (`25 V/div`)<br>CH3: $v_{\text{GS,S6}}$ (`4 V/div`)<br>CH4: $v_{\text{DS,S6}}$ (`25 V/div`) | `1 μs/div` | 标为 $\text{S}_5, \text{S}_6$；圈出 `ZVS` |

---

### 4. Fig. 17：Mode 1 稳态主波形（$V_{\text{o}} = 48\text{ V}, P = 500\text{ W}, f_{\text{s}} = 100\text{ kHz}$）
- **排版结构**：每个子图宽度仍严格锁定 **`42.0 mm` × 高 `27.0 mm`**；单栏排版采用“上二下一居中”（第一行 `(a)`、`(b)` 间距 `4.0 mm`，第二行 `(c)` 水平居中，总宽 `88.0 mm`），若排跨栏则 `1×3` 横排（间距 `4.0 mm`，总宽 `134.0 mm`）。推荐单栏“上二下一居中”，省版面且字号 100% 统一。
- **逐子图文件与精确量程对照表**：

| 子图 | 预裁剪即用底图（`Fig15_to_Fig19_Unified_InkSaver_1215\`） | 原始桌面路径（`四模式重构\`） | 四通道变量与垂直量程 | 时基 | 图内关键标注要求 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **(a)** | `Fig17a_Mode1_300V_500W_Main.png` | `mode1\300V-500W\mode1-300V-500W.png` | CH1: $V_{\text{in}}$ (**`100 V/div`**)<br>CH2: $V_{\text{o}}$ (`30 V/div`)<br>CH3: $i_{L1}$ (`5 A/div`)<br>CH4: $i_{\text{p1}}$ (`5 A/div`) | `4 μs/div` | 注意 (a) 中 CH1 量程为 **`100 V/div`**！在 $i_{L1}$ 水平段轻标 `Zero-voltage plateau` |
| **(b)** | `Fig17b_Mode1_400V_500W_Main.png` | `mode1\400V-500W\mode1-400V-500W.png` | CH1: $V_{\text{in}}$ (**`150 V/div`**)<br>CH2: $V_{\text{o}}$ (`30 V/div`)<br>CH3: $i_{L1}$ (`5 A/div`)<br>CH4: $i_{\text{p1}}$ (`5 A/div`) | `4 μs/div` | 注意 (b)(c) 中 CH1 量程为 **`150 V/div`** |
| **(c)** | `Fig17c_Mode1_420V_500W_Main.png` | `mode1\420V-500W\mode1-420V-500W.png` | CH1: $V_{\text{in}}$ (**`150 V/div`**)<br>CH2: $V_{\text{o}}$ (`30 V/div`)<br>CH3: $i_{L1}$ (`5 A/div`)<br>CH4: $i_{\text{p1}}$ (`5 A/div`) | `4 μs/div` | 同 (b) |

---

### 5. Fig. 18：Mode 1 三组有源桥（输入桥、共享桥、副边桥）软开关波形（$P = 500\text{ W}, f_{\text{s}} = 100\text{ kHz}$）
- **排版结构**：`3×2` 六子图矩阵（第一行 `300 V`，第二行 `400 V`，第三行 `420 V`；单栏总宽 `88.0 mm`，每子图宽 **`42.0 mm` × 高 `27.0 mm`**）。
- **逐子图文件与精确量程对照表**：

| 子图 | 预裁剪即用底图（`Fig15_to_Fig19_Unified_InkSaver_1215\`） | 原始桌面路径（`四模式重构\`） | 四通道变量与垂直量程 | 时基 | 图内关键标注要求 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **(a)** | `Fig18a_Mode1_300V_500W_Q1_L.png` | `mode1\300V-500W\mode1-300V-500W-Q1-L.png` | CH1: $v_{\text{GS,Q1}}$ (`10 V/div`)<br>CH2: $v_{\text{DS,Q1}}$ (`150 V/div`)<br>CH3: $i_{L1}$ (`5 A/div`)<br>CH4: $i_{\text{p1}}$ (`5 A/div`) | `4 μs/div` | 圈出 $\text{Q}_1$ 开通瞬间对应 $i_{L1}(t_0)<0$ 谷值与 `ZVS` |
| **(b)** | `Fig18b_Mode1_300V_500W_S1S2_ZVS.png` | `mode1\300V-500W\mode1-300V-500W-S1S2-G.png` | CH1: $v_{\text{GS,S1}}$ (`10 V/div`)<br>CH2: $v_{\text{DS,S1}}$ (**`100 V/div`**)<br>CH3: $v_{\text{GS,S2}}$ (`10 V/div`)<br>CH4: $v_{\text{DS,S2}}$ (**`100 V/div`**) | `4 μs/div` | **此图为真共享桥 $\text{S}_1, \text{S}_2$**！标出阻断电压被钳位于 $V_{\text{M}}$ 及 `ZVS` |
| **(c)** | `Fig18c_Mode1_400V_500W_Q1Q2_ZVS.png` | `mode1\400V-500W\mode1-400V-500W-Q1Q2-S-G.png` | CH1: $v_{\text{GS,Q1}}$ (`10 V/div`)<br>CH2: $v_{\text{DS,Q1}}$ (`150 V/div`)<br>CH3: $v_{\text{GS,Q2}}$ (`10 V/div`)<br>CH4: $v_{\text{DS,Q2}}$ (`150 V/div`) | `1 μs/div` | 圈出输入桥 $\text{Q}_1, \text{Q}_2$ 干净 `ZVS` |
| **(d)** | `Fig18d_Mode1_400V_500W_S5S6_ZVS.png` | `mode1\400V-500W\mode1-400V-500W-S5S6-S-G.png` | CH1: $v_{\text{GS,S5}}$ (`4 V/div`)<br>CH2: $v_{\text{DS,S5}}$ (`25 V/div`)<br>CH3: $v_{\text{GS,S6}}$ (`4 V/div`)<br>CH4: $v_{\text{DS,S6}}$ (`25 V/div`) | `1 μs/div` | 圈出副边桥 $\text{S}_5, \text{S}_6$ 干净 `ZVS` |
| **(e)** | `Fig18e_Mode1_420V_500W_Q1Q2_ZVS.png` | `mode1\420V-500W\mode1-420V-500W-Q1Q2-S-G.png` | CH1: $v_{\text{GS,Q1}}$ (`10 V/div`)<br>CH2: $v_{\text{DS,Q1}}$ (`150 V/div`)<br>CH3: $v_{\text{GS,Q2}}$ (`10 V/div`)<br>CH4: $v_{\text{DS,Q2}}$ (`150 V/div`) | `1 μs/div` | 圈出 `420 V` 最高压下 $\text{Q}_1, \text{Q}_2$ `ZVS` |
| **(f)** | `Fig18f_Mode1_420V_500W_S5S6_ZVS.png` | `mode1\420V-500W\mode1-420V-500W-S5S6-S-G.png` | CH1: $v_{\text{GS,S5}}$ (`4 V/div`)<br>CH2: $v_{\text{DS,S5}}$ (`25 V/div`)<br>CH3: $v_{\text{GS,S6}}$ (`4 V/div`)<br>CH4: $v_{\text{DS,S6}}$ (`25 V/div`) | `1 μs/div` | 圈出 `420 V` 最高压下 $\text{S}_5, \text{S}_6$ `ZVS` |

---

### 6. Fig. 19：Mode 1 闭环动态响应长时基包络波形（$V_{\text{o}} = 48\text{ V}$）
- **排版结构**：`1×2` 左右并排双子图（每子图宽 **`42.0 mm` × 高 `27.0 mm`**，间距 `4.0 mm`，单栏总宽 `88.0 mm`）。
- **逐子图文件与精确量程对照表**：

| 子图 | 预裁剪即用底图（`Fig15_to_Fig19_Unified_InkSaver_1215\`） | 原始桌面路径（`四模式重构\`） | 四通道变量与垂直量程 | 时基 | 图内关键标注要求 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **(a)** | `Fig19a_Mode1_ClosedLoop_VinStep.png` | `mode1闭环\420V到400V到350V.png` | CH1: $V_{\text{in}}$ (`200 V/div`)<br>CH2: $V_{\text{o}}$ (`50 V/div`)<br>CH3: $i_{L1}$ (`10 A/div`)<br>CH4: $i_{\text{p1}}$ (`5 A/div`) | `2 s/div` | 在 CH1 三段台阶上方分别标 `420 V`、`400 V`、`350 V`（加垂直细虚线分隔阶跃时刻），CH2 旁标 `Vo = 48 V` |
| **(b)** | `Fig19b_Mode1_ClosedLoop_LoadStep.png` | `mode1闭环\500W到300W到500W.png` | CH1: $V_{\text{in}}$ (`200 V/div`)<br>CH2: $V_{\text{o}}$ (`50 V/div`)<br>CH3: $i_{L1}$ (`10 A/div`)<br>CH4: $i_{\text{p1}}$ (`5 A/div`) | `2 s/div` | 在三段稳态区间上方标 `500 W`、`300 W`、`500 W`（加垂直细虚线标示切载时刻），CH1 标 `Vin = 400 V`，CH2 标 `Vo = 48 V` |

---

## 四、Fig. 20：实测效率对比与五分类理论损耗分解双柱状图（Python / MATLAB 一键生成代码）

### 1. 版式与配色要求（严禁使用默认刺眼高饱和配色！）
- **物理尺寸**：总宽 **`88.0 mm`**（左右两张子图 `(a)` 与 `(b)` 绘图框或含轴区各占 **`42.0 mm`**，高 **`48.0 mm`**），`8 pt Times New Roman` 全英文。
- **7 个横轴工况分组简称（紧凑双行排布防拥挤）**：
  1. `M4\n240V\n300W`
  2. `M4\n240V\n500W`
  3. `M3\n300V\n300W`
  4. `M3\n300V\n500W`
  5. `M1\n300V\n500W`
  6. `M1\n400V\n500W`
  7. `M1\n420V\n500W`
- **IEEE TPEL 学术级低饱和高辨识度配色**：
  - **Fig. 20(a) 按模式区分柱色**：
    - `Mode 4`：`#1F4E79`（深钢蓝）
    - `Mode 3`：`#2E8B88`（学术青绿）
    - `Mode 1`：`#D97724`（暖琥珀橙）
    - 纵轴范围固定为 **`90% ~ 98%`**（切勿从 `0%` 起画导致 `92.7%~96.1%` 差异被压扁！），每根柱顶用 `7 pt Times New Roman` 标出精确数值（`95.9`, `96.1`, `95.6`, `94.5`, `92.7`, `95.0`, `94.0`）。
  - **Fig. 20(b) 五分类堆叠损耗柱 + 实测总损耗散点**：
    1. `Conduction`（导通损耗）：`#264653`（深石板蓝）
    2. `Sw. & DT`（开关、死区与驱动损耗）：`#E76F51`（赤陶珊瑚红）
    3. `Copper`（高频绕组与回路铜损）：`#2A9D8F`（青松绿）
    4. `Core`（磁芯铁损）：`#E9C46A`（柔金黄，配 `#555555` `0.4 pt` 细边）
    5. `Cap. & Aux.`（电容 ESR 与辅助驱动功耗）：`#8D99AE`（冷灰蓝）
    - **叠画实测总损耗校验点**：在每根堆叠柱对应的横坐标处叠画 **黑色空心/实心菱形散点 `◆ Measured`**（读取 CSV 中 `Total_Meas_Loss_W` 列：`12.83, 20.29, 13.81, 29.10, 39.37, 26.32, 31.91 W`），纵轴范围 `0 ~ 46 W`。

### 2. GPT 可直接运行的 Python 矢量出图脚本（读取已生成的 CSV，输出 PDF / SVG / 600 DPI PNG）

```python
import csv
from pathlib import Path
import matplotlib.pyplot as plt
import numpy as np

# 1. 全局 IEEE 字体与线宽规范
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman"],
    "mathtext.fontset": "stix",
    "font.size": 8,
    "axes.labelsize": 8,
    "xtick.labelsize": 6.5,
    "ytick.labelsize": 7.5,
    "legend.fontsize": 6.5,
    "axes.linewidth": 0.6,
    "xtick.major.width": 0.6,
    "ytick.major.width": 0.6,
})

csv_dir = Path(r"C:\Users\12404\Documents\LLC-DAB\deliverables\LLC-DAB_交接_1213\03_理论计算\chapter6_experiment_loss_1215")
out_dir = Path(r"C:\Users\12404\Documents\LLC-DAB\deliverables\LLC-DAB_交接_1213\02_图源")

with open(csv_dir / "Fig20b_loss_breakdown_7pts.csv", "r", encoding="utf-8-sig") as f:
    rows_b = list(csv.DictReader(f))
with open(csv_dir / "Fig20a_measured_efficiency_7pts.csv", "r", encoding="utf-8-sig") as f:
    rows_a = list(csv.DictReader(f))

xlabels = [
    "M4\n240V\n300W", "M4\n240V\n500W",
    "M3\n300V\n300W", "M3\n300V\n500W",
    "M1\n300V\n500W", "M1\n400V\n500W", "M1\n420V\n500W"
]
x = np.arange(len(xlabels))

# 88.0 mm x 54.0 mm (单栏并排双子图，每子图占约 42 mm 宽)
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(88.0 / 25.4, 54.0 / 25.4), dpi=600)
fig.subplots_adjust(left=0.085, right=0.99, bottom=0.25, top=0.86, wspace=0.28)

# --- (a) Measured Efficiency ---
eta_meas = [float(r["Eta_Meas_pct"]) for r in rows_a]
bar_colors_a = ["#1F4E79", "#1F4E79", "#2E8B88", "#2E8B88", "#D97724", "#D97724", "#D97724"]
bars = ax1.bar(x, eta_meas, width=0.58, color=bar_colors_a, edgecolor="#222222", linewidth=0.5, zorder=3)
ax1.set_ylim(90.0, 98.0)
ax1.set_yticks([90, 92, 94, 96, 98])
ax1.set_ylabel("Efficiency (%)")
ax1.set_xticks(x)
ax1.set_xticklabels(xlabels, linespacing=0.95)
ax1.grid(axis="y", linestyle="--", linewidth=0.4, color="#CCCCCC", zorder=0)

for b, val in zip(bars, eta_meas):
    ax1.text(b.get_x() + b.get_width() / 2.0, val + 0.18, f"{val:.1f}",
             ha="center", va="bottom", fontsize=6.3)

# Legend for Modes in (a)
from matplotlib.patches import Patch
legend_a = [
    Patch(facecolor="#1F4E79", edgecolor="#222222", linewidth=0.5, label="Mode 4"),
    Patch(facecolor="#2E8B88", edgecolor="#222222", linewidth=0.5, label="Mode 3"),
    Patch(facecolor="#D97724", edgecolor="#222222", linewidth=0.5, label="Mode 1"),
]
ax1.legend(handles=legend_a, loc="upper center", bbox_to_anchor=(0.5, 1.18),
           ncol=3, frameon=False, handlelength=1.0, handletextpad=0.3, columnspacing=0.7)
ax1.text(0.5, -0.36, "(a)", transform=ax1.transAxes, ha="center", va="top", fontsize=8)

# --- (b) 5-Category Loss Breakdown + Measured Total Loss ---
cats = [
    ("Cond_Loss_W",      "Cond.",       "#264653"),
    ("Sw_DT_Loss_W",     "Sw. & DT",    "#E76F51"),
    ("Copper_Loss_W",    "Copper",      "#2A9D8F"),
    ("Core_Loss_W",      "Core",        "#E9C46A"),
    ("Cap_Aux_Loss_W",   "Cap. & Aux.", "#8D99AE"),
]
bottom = np.zeros(len(x))
for col, label, color in cats:
    vals = np.array([float(r[col]) for r in rows_b])
    ax2.bar(x, vals, width=0.58, bottom=bottom, label=label,
            color=color, edgecolor="#222222", linewidth=0.4, zorder=3)
    bottom += vals

meas_loss = [float(r["Total_Meas_Loss_W"]) for r in rows_b]
ax2.plot(x, meas_loss, linestyle="None", marker="D", markersize=3.4,
         markerfacecolor="#FFFFFF", markeredgecolor="#000000", markeredgewidth=0.9,
         label="Meas.", zorder=5)

ax2.set_ylim(0, 46)
ax2.set_yticks([0, 10, 20, 30, 40])
ax2.set_ylabel("Power Loss (W)")
ax2.set_xticks(x)
ax2.set_xticklabels(xlabels, linespacing=0.95)
ax2.grid(axis="y", linestyle="--", linewidth=0.4, color="#CCCCCC", zorder=0)
ax2.legend(loc="upper center", bbox_to_anchor=(0.48, 1.22),
           ncol=3, frameon=False, handlelength=0.9, handletextpad=0.3, columnspacing=0.6)
ax2.text(0.5, -0.36, "(b)", transform=ax2.transAxes, ha="center", va="top", fontsize=8)

fig.savefig(out_dir / "Fig20_Efficiency_and_Loss_Breakdown.pdf")
fig.savefig(out_dir / "Fig20_Efficiency_and_Loss_Breakdown.svg")
fig.savefig(out_dir / "Fig20_Efficiency_and_Loss_Breakdown.png", dpi=600)
print("Saved Fig. 20 successfully.")
```

---

## 五、给 GPT 的最终自检清单（交付前逐条打钩）

- [ ] `Fig. 15` 与 `Fig. 16` 中原边输入桥开关是否**全部标为 `Q1, Q2`**（无任何误标为 `S1, S2` 的低级错误）？
- [ ] `Fig. 18(b)` 中共享桥是否准确标为 **`S1, S2`**（其 $v_{\text{DS}}$ 幅值约 `280 V`，量程 `100 V/div`）？
- [ ] 21 张示波器子图是否全部无任何中文（`Tek 预览/停止`、`次/秒`、`12月`）与无 Windows 顶部菜单栏，且每个子图物理宽度严格为 **`42.0 mm`（`4.2 cm`）**？
- [ ] 全部图内文字是否均为 **`8 pt Times New Roman`**，无 `D2`/`D1` 旧符号，无底部冗余解释注释？
- [ ] Word 正文中的 `Table II` 与 `Fig. 14` ~ `Fig. 20` 交叉引用是否与 [`第六章_实验验证定稿_1215.md`](file:///C:/Users/12404/Documents/LLC-DAB/deliverables/LLC-DAB_%E4%BA%A4%E6%8E%A5_1213/01_%E8%AE%BA%E6%96%87/%E7%AC%AC%E5%85%AD%E7%AB%A0_%E5%AE%9E%E9%AA%8C%E9%AA%8C%E8%AF%81%E5%AE%9A%E7%A8%BF_1215.md) 完全一致？
