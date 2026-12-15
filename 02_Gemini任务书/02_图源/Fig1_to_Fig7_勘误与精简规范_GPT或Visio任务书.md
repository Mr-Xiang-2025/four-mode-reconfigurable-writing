# Figs. 1–7 全图符号统一、勘误与精简规范（Visio / GPT 修订任务书）

> **用途**：本文件针对论文第二至四章原理类矢量图 `Fig. 1`～`Fig. 7` 进行**全局符号强制统一、图文硬伤勘误、半周期模态图精简及全英文化（8 pt Times New Roman）**。可直接作为 Visio 手工修订清单或交给 GPT 通过 Python/Visio 脚本批量核改 `.vsdx` 源文件。

---

## 1. 全文唯一标准符号字典（严禁在任何图中出现右侧禁用旧符号！）

| 物理对象 | **唯一合法图面符号**（斜体变量+正体下标；正体器件） | 必须彻底清除的旧符号 / 混用符号 |
| :--- | :--- | :--- |
| 输入、输出、中间母线电压 | $V_{\text{in}}$、$V_{\text{o}}$、$V_{\text{M}}$ | ~~`V1`、`V2`、`Vout`、`Vm`~~ |
| 负载电阻 | $R_{\text{o}}$ | ~~`RL`、`R`~~ |
| 输入、母线、输出分裂电容 | $C_{\text{in}}$、$C_{\text{M}}$、$C_{\text{o1}}$、$C_{\text{o2}}$ | ~~`Cout1`、`Cout2`、`Cm`~~ |
| 谐振分裂电容与等效电容 | $C_1$、$C_2$；等效网络标 $C_{\text{r},2}$ 或 $C_{\text{r},4}$（或 $C_1 \parallel C_2$） | ~~`Cre`、`Cr1`、`Cr2`~~ |
| 输入半桥 $\text{HB}_1, \text{HB}_2$（最左侧两桥臂） | $\text{Q}_1, \text{Q}_2$（$\text{HB}_1$ 上/下管）、$\text{Q}_3, \text{Q}_4$（$\text{HB}_2$ 上/下管） | ~~原 `Fig. 1` 误标为 `S1–S4`~~ |
| 共享半桥 $\text{HB}_3, \text{HB}_4$（中间两桥臂） | $\text{S}_1, \text{S}_2$（$\text{HB}_3$ 上/下管）、$\text{S}_3, \text{S}_4$（$\text{HB}_4$ 上/下管） | ~~原 `Fig. 1` 误标为 `S5–S8`~~ |
| 副边有源桥（右侧输出桥臂） | $\text{S}_5, \text{S}_6, \text{S}_7, \text{S}_8$ | ~~原 `Fig. 1` 误标为 `Q1–Q4` 或 `Q5–Q8`~~ |
| 电感与变压器 | $L_1, L_2$；负耦合 $L_3, L_4$；变压器 $\text{T}_1, \text{T}_2$ | — |
| DAB 主传输等效电感 | $L_{\text{DAB},1}$、$L_{\text{DAB},3}$ | ~~`LΣ,1`、`LΣ,3`~~ |
| 前级占空比与隔离级移相比 | 小写 $d$、大写 **$D$**（移相时间 $\Delta t = D T_{\text{s}}/2$） | ~~`D1`、`Δt1`、`D2`、`Δt2`~~ |
| 参考电流标注 | $i_{L1}, i_{L2}, i_{\text{p1}}, i_{\text{p2}}, i_{\text{m1}}, i_{\text{m2}}$ | — |

**字体与画布统一规范**：所有图件置于 **A4 Visio 画布（`210 mm × 297 mm`）**，图内全部文字统一为 **全英文 `8 pt` `Times New Roman`**（1:1 原尺寸粘入双栏论文，严禁画大图后缩放！单栏图总宽 **`88.0 mm`**，跨双栏通栏大图总宽 **`180.0 mm`**）。

---

## 2. 逐图勘误与精简操作明细

### 2.1 `Fig. 1`：主电路拓扑图（单栏满宽 `88.0 mm`）
* **源文件路径**：[图1.vsdx](file:///C:/Users/12404/Documents/LLC-DAB/deliverables/LLC-DAB_交接_1213/02_图源/作者Visio/图1.vsdx)（亦可参考 [4mode波形.vsdx](file:///C:/Users/12404/Documents/LLC-DAB/deliverables/LLC-DAB_交接_1213/02_图源/作者Visio/4mode波形.vsdx) 第 2 页已部分修正的拓扑图）。
* **必改 6 项硬伤**：
  1. **纠正全部开关管编号**：左侧输入桥 $\text{HB}_1, \text{HB}_2$ 改为 `Q1–Q4`；中间共享桥 $\text{HB}_3, \text{HB}_4$ 改为 `S1–S4`；右侧副边桥改为 `S5–S8`。
  2. **补画中间母线电容 $C_{\text{M}}$**：跨接于共享桥正、负母线之间，标 `$C_{\text{M}}$`。
  3. **统一端口与输出元件符号**：左端口 `V1` $\to$ `$V_{\text{in}}$`；右端口 `V2` $\to$ `$V_{\text{o}}$`；负载 `RL` $\to$ `$R_{\text{o}}$`；输出分裂电容 `Cout1, Cout2` $\to$ `$C_{\text{o1}}, C_{\text{o2}}$`。
  4. **补齐负耦合电感 $L_3, L_4$ 的异名端圆点（`•`，关键物理依据！）**：
     * 因 $i_{\text{p1}}$（上支路 $L_3$）与 $i_{\text{p2}}$（下支路 $L_4$）参考正方向均**从左向右**（由共享桥中点流向变压器原边），为严格满足负耦合方程 $v_{L3} = L(\mathrm{d}i_{\text{p1}}/\mathrm{d}t) - M(\mathrm{d}i_{\text{p2}}/\mathrm{d}t)$（反相得 $L+M$、同相得 $L-M$），**$L_3$ 的同名端黑圆点 `•` 必须标在左端，而 $L_4$ 的同名端黑圆点 `•` 必须标在右端**（严禁同标在左端，否则变成正耦合！），并用双向耦合弧线或虚线框标示耦合关系 $M$。
  5. **补齐变压器 $\text{T}_1, \text{T}_2$ 同名端圆点 `•` 与匝比标注 `$n:1$`**。
  6. **补齐参考电流方向小箭头**：在 $L_1, L_2$ 支路向右标 `$i_{L1}$`、`$i_{L2}$`；在 $L_3, L_4$ 支路向右标 `$i_{\text{p1}}$`、`$i_{\text{p2}}$`。

---

### 2.2 `Fig. 2`：四种工作模式关键工作波形（跨双栏通栏宽 `180.0 mm`，1行 × 4列 `(a)–(d)`）
* **源文件路径**：[4mode波形.vsdx](file:///C:/Users/12404/Documents/LLC-DAB/deliverables/LLC-DAB_交接_1213/02_图源/作者Visio/4mode波形.vsdx) / `02_图源/从双栏稿提取/Fig02_Mode1..4.vsdx`。
* **必改核对项**：
  1. **`(a) Mode 1`**：在时间横轴最右端周期结束处**补齐漏标的 `$t_6$`**（完整显示 `$t_0, t_1, t_2, t_3, t_4, t_5, t_6$`）；可在驱动波形上清晰标出占空比宽度 `$dT_{\text{s}}$` 与原副边移相延迟 `$DT_{\text{s}}/2$`（注意用大写 `$D$`，绝不标 `D2` 或 `D1`）。
  2. **`(b) Mode 2`**：核对横轴时刻 `$t_0, t_1, t_2, t_3$`，确认 $[t_0, t_1]$ 导通框为 `Q1&Q3`（对应 $i_{L1}, i_{L2}$ 线性上升）、$[t_1, t_3]$ 为 `Q2&Q4`（其中 $[t_1, t_2]$ 线性下降至负值，$[t_2, t_3]$ 维持负向水平续流平台）。
  3. **`(c) Mode 3`**：核对时刻 `$t_0, t_1, t_2, t_3, t_4$`，移相宽度标 `$DT_{\text{s}}/2$`。
  4. **`(d) Mode 4`**：核对时刻 `$t_0, t_1, t_2$`，波形标注 `$i_{\text{p1}}, i_{\text{p2}}, i_{\text{m1}}, i_{\text{m2}}$` 字号统一 `8 pt Times New Roman`。

---

### 2.3 `Figs. 3–6`：模态导通等效电路图（由 15 幅精简为 10 幅，全部单行排布！）
* **源文件路径**：`02_图源/从双栏稿提取/Fig03_Mode1_Stage1..6.vsdx` 等。
* **半周期对称精简方案**：
  * **`Fig. 3`（Mode 1 正半周期）**：**只保留 3 幅**——`(a) Stage I [t0, t1]`、`(b) Stage II [t1, t2]`、`(c) Stage III [t2, t3]`，1 行 × 3 列通栏排布（总宽 `180.0 mm`，单幅宽约 `58.0 mm`），**删去原 `(d)(e)(f)` 负半周 3 幅图**。
  * **`Fig. 4`（Mode 2 全周期）**：**保留全部 3 幅**——`(a) Stage I [t0, t1]`、`(b) Stage II [t1, t2]`、`(c) Stage III [t2, t3]`，1 行 × 3 列通栏排布（总宽 `180.0 mm`）。
  * **`Fig. 5`（Mode 3 正半周期）**：**只保留 2 幅**——`(a) Stage I [t0, t1]`、`(b) Stage II [t1, t2]`，1 行 × 2 列排布（单栏 `88.0 mm` 或通栏紧凑居中），**删去原 `(c)(d)` 负半周 2 幅图**。
  * **`Fig. 6`（Mode 4 全周期）**：**保留全部 2 幅**——`(a) Stage I [t0, t1]`、`(b) Stage II [t1, t2]`，1 行 × 2 列排布（与 `Fig. 5` 尺寸严格一致，对称美观）。
* **10 幅子图统一勘误项**：
  1. 右侧输出端口全部将 **`RL` $\to$ `$R_{\text{o}}$`**、**`V2` $\to$ `$V_{\text{o}}$`**、**`Cout1/Cout2` $\to$ `$C_{\text{o1}}/C_{\text{o2}}$`**（左侧已是 `$V_{\text{in}}$`，开关管编号已是正确的 `Q1–Q4 / S1–S4 / S5–S8`）。
  2. 同步补上与 `Fig. 1` 一致的 $L_3$（左端 `•`）、$L_4$（右端 `•`）负耦合同名端黑圆点。
  3. 核对各模态起始电流箭头方向与第三章定稿文字严格一致（特别是 `Mode 1 Stage I` 起始 $i_{L1}<0, i_{\text{p1}}<0$；`Mode 2/4 Stage I` 起始 $i_{\text{p1}}=i_{\text{p2}}<0$；`Mode 3 Stage I` 起始 $i_{\text{p1}}<0$）。
  4. 子图题统一为简洁英文 `8 pt Times New Roman`：`(a) Stage I [t0, t1]` 等（罗马数字或阿拉伯数字均可，但 `Figs. 3–6` 必须全篇统一用 `Stage I, Stage II, Stage III` 以对齐英文图题）。

---

### 2.4 `Fig. 7`：四模式交流等效传能网络（全英文化 + 符号纠偏，2行 × 2列，单栏宽 `88.0 mm` 或通栏 `180.0 mm`）
* **源文件路径**：[四模式等效电路.vsdx](file:///C:/Users/12404/Documents/LLC-DAB/deliverables/LLC-DAB_交接_1213/02_图源/作者Visio/四模式等效电路.vsdx) / `Fig07_AC.vsdx`。
* **必改 4 项硬伤（彻底消灭残余中文与异名符号！）**：
  1. **全部中文替换为精炼英文（`8 pt Times New Roman`）且删去底部啰嗦图注**：
     * 子图标题改为底部居中简洁英文：`(a) Mode 1`、`(b) Mode 2`、`(c) Mode 3`、`(d) Mode 4`（删去顶部的 `(a) 模式1：BB-DAB` 及底部的中文长句 `前级调压；隔离级移相传能`、`L1、L2复用为传输电感`、`DAB忽略励磁...` 等一切多余注释！）。
  2. **电感与电容符号强制对齐正文**：
     * `(a)` 中 `LΣ,1` 全部改为 **`$L_{\text{DAB},1}$`**（公式注记如保留则写 `$L_{\text{DAB},1}=2(L+M)+L_{\ell 1}+L_{\ell 2}$`，建议直接删去图内公式注记，只标元件符号 `$L_{\text{DAB},1}$`，图面瞬间清爽一倍！）。
     * `(c)` 中 `LΣ,1` / `LΣ,3` 统一标为串联的 `$L_1$`、`$L_{\text{DAB},1}$`、`$L_2$`（或总电感 `$L_{\text{DAB},3}$`）。
     * `(b)` 与 `(d)` 中底部等效电容 `Cre` 分别改为 **`$C_{\text{r},2}$`** 与 **`$C_{\text{r},4}$`**。
  3. **移相符号更新与删去 `D1=0`**：
     * `(a)` 中删去 **`D1=0`**，将 `Δt2 = D2Ts/2` 改为 **`$\Delta t = DT_{\text{s}}/2$`**（或直接省去图内多余文字）。
     * `(c)` 中将 `Δt2 = D2Ts/2` 改为 **`$\Delta t = DT_{\text{s}}/2$`**。

---

## 3. 配套英文图题（Figure Captions，供直接粘入论文）

* **Fig. 1.** Circuit topology of the proposed four-mode reconfigurable DC–DC converter.
* **Fig. 2.** Key operating waveforms of the four operating modes. (a) Mode 1. (b) Mode 2. (c) Mode 3. (d) Mode 4.
* **Fig. 3.** Positive-half-cycle equivalent circuits of Mode 1. (a) Stage I $[t_0, t_1]$. (b) Stage II $[t_1, t_2]$. (c) Stage III $[t_2, t_3]$.
* **Fig. 4.** Equivalent circuits of Mode 2. (a) Stage I $[t_0, t_1]$. (b) Stage II $[t_1, t_2]$. (c) Stage III $[t_2, t_3]$.
* **Fig. 5.** Positive-half-cycle equivalent circuits of Mode 3. (a) Stage I $[t_0, t_1]$. (b) Stage II $[t_1, t_2]$.
* **Fig. 6.** Equivalent circuits of Mode 4. (a) Stage I $[t_0, t_1]$. (b) Stage II $[t_1, t_2]$.
* **Fig. 7.** AC equivalent power-transfer networks of the four operating modes. (a) Mode 1. (b) Mode 2. (c) Mode 3. (d) Mode 4.
