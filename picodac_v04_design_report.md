# picoDAC v0.4 回路設計・SPICEシミュレーション検証・JLCPCB BOM 設計レポート

> [!NOTE]
> 本設計レポートは **回路設計・SPICEシミュレーション検証（`spice` MCP / LTspice 26.0.2）・JLCPCB PCBA向け部品選定（BOM作成）** に限定しており、ファームウェア実装およびPCBレイアウト作業は含みません。  
> また、本セッションでは **JLCPCB MCP サーバーが未接続** であるため、BOM表の型番・C番号・参考単価・在庫状況は Web検索に基づく参考値であり、発注前に JLCPCB/LCSC 上での最新確認が必要です。

---

## 1. 構成案の比較と推奨案の選定理由

### 1.1 セル数・動作周波数・電源/ゲート電圧の比較

| 比較項目 | 案1（4セル/ch・384kHz） | **案2：推奨（8セル/ch・384kHz・5.5V）** | 案3（8セル/ch・768kHz・5.5V） | 案4（8セル/ch・384kHz・5.0V） |
|---|---:|---:|---:|---:|
| 片chセル構成 | 2セル(+)＋2セル(−) | **4セル(+)＋4セル(−)** | 4セル(+)＋4セル(−) | 4セル(+)＋4セル(−) |
| ステレオ総GPIO数（電力段） | 8本 | **16本**（RP2350A 30本中） | 16本 | 16本 |
| セル単体 $f_{\text{sw}}$ / 実効 $f_{\text{eff}}$ | 384 kHz / 768 kHz | **384 kHz / 1.536 MHz** | 768 kHz / 3.072 MHz | 384 kHz / 1.536 MHz |
| レール電圧 $V_{\text{PVDD}} = V_{\text{gate}}$ | 5.5 V | **5.5 V** | 5.5 V | 5.0 V |
| BTL無音時消費電力（LTspice実測） | 31.82 mW/ch | **52.22 mW/ch** | 72.14 mW/ch（+38%） | — |
| SE無音時消費電力（L−停止） | — | **26.50 mW/ch**（−49.3%） | — | — |
| 3.5mm SE 最大出力 @ 32Ω | — | **81.58 mW**（$m=0.85$） | — | **75.47 mW**（$m=0.90$, **未達**） |
| 4.4mm BTL 出力 @ 32Ω | — | **155.90 mW** ($m=0.60$) / **313.03 mW** ($m=0.85$) | — | — |
| LPF減衰量 @ $f_{\text{eff}}$ | ~31 dB（要高 $f_{\text{sw}}$ 化） | **55.0 dB（BTL） / 53.5 dB（SE）** | ~76 dB | 55.0 dB / 53.5 dB |
| 総合評価 | 帯域外ノイズ除去・量子化分解能で不利 | **音質・省電力・コスト・面積の最適解** | 無音時損失+38%・デッドタイム歪増加 | SE 80mW仕様を満たせず不可 |

#### 推奨案の選定理由
1. **セル数：片ch 8セル（L+/L−/R+/R− 各4セル、ステレオ計16セル）**
   - 4相インターリーブ（0°/90°/180°/270°）により実効スイッチング周波数が **4倍（1.536 MHz）** となり、各セルは 384 kHz で低速スイッチングしつつ 1.536 MHz の搬送波除去比（53.5〜55.0 dB）を得られます。
   - 16セル/ch構成は RP2350B（QFN-80）とドライバ倍増を要し、無音時電力・基板面積・コストが増大するため採用しませんでした。
2. **動作周波数：$f_{\text{sw,cell}} = 384\,\text{kHz}$（$f_{\text{eff}} = 1.536\,\text{MHz}$）**
   - 96 kHz PCM 入力の整数倍（4×オーバーサンプリング）かつ RP2350 のオーディオ同期クロック（147.456 MHz = $384\,\text{kHz} \times 384$）からジッタゼロで生成可能。
   - 768 kHz 案と比べ BTL 無音時電力を **72.14 mW/ch → 52.22 mW/ch（27.6%削減）** でき、パルス幅が2倍広いためデッドタイム歪み（THD）も低減します。
3. **電力段レール電圧 & ゲート駆動電圧：$V_{\text{PVDD}} = V_{\text{gate}} = 5.5\,\text{V}$**
   - 3.5mm SE で 80 mW @ 32Ω を得るには $2.263\,\text{V}_{\text{pk}}$（単電源中心 2.75V から $\pm 2.263\,\text{V}$）が必要です。5.0V レールでは $m=0.90$ でも `75.47 mW` に留まり仕様未達ですが、**5.5V レール** なら $m=0.85$ で **`81.58 mW`**（THD `0.0562%`）を余裕を持って達成し、駆動 IC `SN74LVC8T245PWR` の推奨最大定格（5.5V）にも合致します。
   - ゲート電圧と電力段電源を共通の 5.5V にすることで専用ゲート電源DCDCを不要化し、かつ超低 $Q_g$ 相補FET（`CJ3134K` / `CJ3139K`）と 384 kHz 駆動の組み合わせでゲート駆動損失を片レグ `17.8 mW` に抑えています。

---

### 1.2 LPF トポロジーの比較と選定

4.4mm BTL（32Ω差動＝**片レグ 16Ω負荷**）と 3.5mm SE（32Ω対GND＝**片レグ 32Ω負荷**＋DCカットコンデンサ $C_{\text{DC}}$）では、単一パッシブLPFから見た負荷インピーダンスが **2倍（16Ω vs 32Ω）** 異なります。

| LPF 方式 | 定数（1レグあたり） | 20Hz–45kHz 偏差（BTL 16Ω / SE 32Ω） | 1.536MHz 減衰量 | 1kHz 抵抗損失 @1Vrms |
|---|---|---|---:|---:|
| LPF-A：2次 LC + Zobel | $L_1=8.25\mu\text{H}, C_1=53.8\text{nF}, R_z=22\Omega, C_z=4.7\text{nF}$ | `+0.224 dB` / `+0.301 dB` | 32.3 dB | 0.000 mW |
| **LPF-B（推奨）：4次 LC-LC + 高域Zobel** | **$L_{\text{cell}}=33\mu\text{H}\times 4\ (8.25\mu\text{H}), C_1=47\text{nF}, L_2=15\mu\text{H}, C_2=6.8\text{nF}, R_z=22\Omega, C_z=4.7\text{nF}$** | **`[-0.238, +0.000] dB` / `[-0.065, +0.264] dB`** | **55.0 dB / 53.5 dB** | **0.0000 mW**（45kHzでも 0.034 mW） |
| LPF-C：2次 LC + 32Ωシャントダンピング | $L_1=8.25\mu\text{H}, C_1=53.8\text{nF}, R_{\text{damp}}=32\Omega$ | `+0.086 dB` / `+0.199 dB` | 31.8 dB | **28.46 mW**（負荷電力 56.93 mW に対し **50%損失**） |

- **DCカットコンデンサ $C_{\text{DC}}$（3.5mm SE用）**：20Hz での低域ロールオフを `-0.065 dB`（-20%公差時でも `-0.11 dB`）に抑えるため、低ESR導電性高分子コンデンサ `1000µF / 6.3V`（`C19270699`）を **2本並列（計 2000µF）** としています。
- **無負荷時損失ゼロ化**：無負荷時はジャック検出により電力段そのものを停止（スタンバイ）するため、LPFダンピング抵抗損失・アイドリング損失ともに完全にゼロ化されます。

---

## 2. `spice` MCP によるシミュレーション検証結果

すべての回路ネットリストは `d:\projects\ltspicemcp\picodac_sim\` に保存し、`verify_circuit(checks=["syntax"])` で構文検証後、LTspice 26.0.2（`spice` MCP）にて実行・解析しました。

### 2.1 AC周波数特性 & コーナー・負荷変動検証（[sim1_lpf_opt.cir](file:///d:/projects/ltspicemcp/picodac_sim/sim1_lpf_opt.cir)）

- **32Ω 標準条件（公称定数）**：
  - **4.4mm BTL（片レグ16Ω）**：20 Hz = `+0.000 dB`、20 kHz = `-0.049 dB`、45 kHz = `-0.238 dB` → **偏差 `[-0.238, +0.000] dB`**、1.536 MHz 減衰 **`55.0 dB`**（3.072 MHz = `76.8 dB`）。
  - **3.5mm SE（片レグ32Ω + 2000µF）**：20 Hz = `-0.065 dB`、20 kHz = `+0.052 dB`、45 kHz = `+0.264 dB` → **偏差 `[-0.065, +0.264] dB`**、1.536 MHz 減衰 **`53.5 dB`**（3.072 MHz = `76.1 dB`）。
- **部品ばらつきコーナー検証（$L \pm 10\%$、$C_{\text{0G}} \pm 5\%$、$C_{\text{DC}} -20\%$ 全組合せ）**：
  - **4.4mm BTL 最悪値**：**`≤ ±0.347 dB`**（±0.4 dB 仕様内）
  - **3.5mm SE 最悪値**：**`≤ ±0.293 dB`**（±0.4 dB 仕様内）
  - 1.536 MHz 最小減衰量：**`≥ 50.9 dB`**
- **Bode線図プロット**：[sim1_lpf_bode.html](file:///d:/projects/ltspicemcp/picodac_sim/exp_sim1-lpf-opt_1796230469_fb13ca48_case_1_ac_run1_plot0_20261203T015442_634782.html) / [PNG](file:///d:/projects/ltspicemcp/picodac_sim/exp_sim1-lpf-opt_1796230469_fb13ca48_case_1_ac_run1_plot0_20261203T015442_634782.png)

### 2.2 多セルスイッチング電力段の過渡解析・損失内訳（[sim2_power_stage_tran.cir](file:///d:/projects/ltspicemcp/picodac_sim/sim2_power_stage_tran.cir)）

デッドタイム抵抗最適化の結果、PMOS (`CJ3139K`: $C_{\text{iss}} \approx 170\,\text{pF}$) と NMOS (`CJ3134K`: $C_{\text{iss}} \approx 80\,\text{pF}$) の入力容量差（約2:1）を補償するため **$R_{g,\text{P}} = 220\,\Omega$、$R_{g,\text{N}} = 680\,\Omega$**（ターンオフ用 `BAT54DW` ショットキー並列）を選定し、貫通電流を完全抑制しました（セルピーク電流 `300 mA` のみ、シュートスルー `0 mA`）。

| 動作モード（1chあたり @ 32Ω, 5.5V, 384kHz） | 出力電力 $P_{\text{out}}$ | 総入力電力 $P_{\text{in,tot}}$ | 電力段 $P_{\text{PVDD+}}$ / $P_{\text{PVDD-}}$ | ゲート駆動 $P_{\text{drv+}}$ / $P_{\text{drv-}}$ | 損失内訳（FET+L1 / L2 / Zobel / Mute+Rs） | THD (4kHz) | 残留リップル (>100kHz) |
|---|---:|---:|---:|---:|---|---:|---:|
| **3.5mm SE 無音（L−停止）** | 0.00 mW | **26.50 mW** | 8.67 / **0.00 mW** | 17.83 / **0.00 mW** | 8.67 / 0.00 / 0.00 / 0.00 mW | — | 0.015 mVrms |
| **3.5mm SE 80mW出力 ($m=0.85$)** | **81.58 mW** | **108.49 mW** | 90.67 / **0.00 mW** | 17.82 / **0.00 mW** | 7.86 / 0.25 / 0.00 / 0.97 mW | **0.0562%** | 0.987 mVrms |
| **4.4mm BTL 無音** | 0.00 mW | **52.22 mW** | 8.28 / 8.28 mW | 17.83 / 17.83 mW | 16.56 / 0.00 / 0.00 / 0.00 mW | — | 0.000 mVrms |
| **4.4mm BTL 150mW出力 ($m=0.60$)** | **155.90 mW** | **212.87 mW** | 88.60 / 88.60 mW | 17.83 / 17.83 mW | 16.62 / 0.97 / 0.00 / 3.70 mW | **0.0635%** | 1.261 mVrms |
| **4.4mm BTL 最大出力 ($m=0.85$)** | **313.03 mW** | **376.16 mW** | 170.26 / 170.26 mW | 17.82 / 17.82 mW | 18.10 / 1.96 / 0.00 / 7.43 mW | **0.0440%** | 1.627 mVrms |

- **波形プロット**：
  - SE 80mW 動作：[SE 80mW HTML](file:///d:/projects/ltspicemcp/picodac_sim/exp_sim2-power-stage-tran_1796230907_4f6e329d_case_1_transient_run1_plot0_20261203T020347_154569.html) / [PNG](file:///d:/projects/ltspicemcp/picodac_sim/exp_sim2-power-stage-tran_1796230907_4f6e329d_case_1_transient_run1_plot0_20261203T020347_154569.png)
  - BTL 150mW 動作：[BTL 150mW HTML](file:///d:/projects/ltspicemcp/picodac_sim/exp_sim2-power-stage-tran_1796230907_4f6e329d_case_3_transient_run3_plot0_20261203T020353_289137.html) / [PNG](file:///d:/projects/ltspicemcp/picodac_sim/exp_sim2-power-stage-tran_1796230907_4f6e329d_case_3_transient_run3_plot0_20261203T020353_289137.png)

### 2.3 安全・保護・ミュート回路の検証

1. **マイコン電源喪失時のハードウェア自動遮断（[sim3a_powerloss.cir](file:///d:/projects/ltspicemcp/picodac_sim/sim3a_powerloss.cir)）**：
   - `3.3V_USB` が 3.3V → 0V へ 100 µs で喪失した際、`SN74LVC1G08` ハードウェアANDゲート＋100kΩプルダウンで `TPS61022` を即遮断、`SN74LVC8T245` の $I_{\text{off}}$ 機能により全32出力が Hi-Z 化（10kΩプルアップ/ダウンで全FET安全OFF）、チャージポンプ停止で直列ミュートSWが開放。
   - 電源喪失後の最大FET電流：`I_p_peak = 0.123 A`、`I_n_peak = 1.87 mA`（貫通電流ゼロ）、最終負荷電圧 `6.25 µV`、ミュートゲート電圧 `0.111 V`（完全遮断）。
   - プロット：[Powerloss HTML](file:///d:/projects/ltspicemcp/picodac_sim/exp_powerloss_1796231176_e154fdc7_case_0_transient_run0_plot0_20261203T021033_265824.html) / [PNG](file:///d:/projects/ltspicemcp/picodac_sim/exp_powerloss_1796231176_e154fdc7_case_0_transient_run0_plot0_20261203T021033_265824.png)
2. **ポップノイズ防止ミュート＆プリチャージ（[sim3b_mute_pop.cir](file:///d:/projects/ltspicemcp/picodac_sim/sim3b_mute_pop.cir)）**：
   - SPICE検証により、**直列ミュートSW（`AO3400A` 逆直列）は $C_{\text{DC}}$ のアンプ側（常に 0〜5.5V で負電圧にならない位置）に配置**し、シャントSWは **負電圧チャージポンプ（`-3.5V`）駆動の逆直列 `AO3400A`**、プリチャージSWも **逆直列 `2N7002` + `22Ω`** とすることで、電源OFF時の負電圧導通・ボディダイオード整流による大ポップを完全に根絶しました。
   - 検証結果：プリチャージ完了時電圧 `2.745 V`（目標 2.750 V）、**起動/アンミュート時最大ポップ `5.05 mV_pk`**、**ミュート/電源OFF時最大ポップ `0.054 mV_pk`（54 µV）**。
   - プロット：[Mutepop HTML](file:///d:/projects/ltspicemcp/picodac_sim/exp_mutepop_1796231429_1471a234_case_0_transient_run0_plot0_20261203T021056_809811.html) / [PNG](file:///d:/projects/ltspicemcp/picodac_sim/exp_mutepop_1796231429_1471a234_case_0_transient_run0_plot0_20261203T021056_809811.png)
3. **3.5mm/4.4mm 出力短絡保護 OCP（[sim3c_short_ocp.cir](file:///d:/projects/ltspicemcp/picodac_sim/sim3c_short_ocp.cir)）**：
   - 出力に `0.1 Ω` デッドショート発生時、`0.33 Ω` センス抵抗＋高速コンパレータ（`TLV3201` 40ns）＋ラッチが **`6.4 µs` で遮断**、前段 `TPS2553`（`450 mA` 電流制限）およびセルインダクタ `33 µH` による `dI/dt` 抑制と相まって、**1セルあたりのピーク電流は `0.221 A`**（`CJ3139K` 連続定格 `0.66 A` の 1/3 以下）、定常短絡電流は **`-12.9 nA`（完全ラッチ遮断）**。
   - プロット：[ShortOCP HTML](file:///d:/projects/ltspicemcp/picodac_sim/exp_powerloss_1796231176_e154fdc7_case_2_transient_run2_plot0_20261203T021035_948399.html) / [PNG](file:///d:/projects/ltspicemcp/picodac_sim/exp_powerloss_1796231176_e154fdc7_case_2_transient_run2_plot0_20261203T021035_948399.png)

---

## 3. 全体回路ブロック図・詳細設計・消費電力見積もり

### 3.1 全体回路ブロック図

```mermaid
flowchart LR
    USBC["USB Type-C<br/>(TYPE-C-31-M-12)"] --> ESD["ESD保護<br/>USBLC6-2SC6"]
    USBC --> VBUS["VBUS 5V"]
    ESD --> RP["RP2350A + 16Mbit Flash<br/>(3.3V_USB給電)"]
    VBUS --> LDO["3.3V LDO<br/>ME6211C33M5G"] --> RP
    VBUS --> CHG["充電+PowerPath IC<br/>BQ24075RGTR (DPPM)"]
    BAT["1セル Li-ion 3.7V"] <--> PROT["保護IC<br/>DW01A + FS8205A"] <--> CHG
    CHG -->|"SYS (3.0-4.4V)"| BOOST["昇圧DCDC (Forced PWM)<br/>TPS61022RWUR -> 5.5V"]
    RP -->|"EN + 3.3V_USB"| ANDG["HW遮断AND<br/>SN74LVC1G08"] -->|"EN"| BOOST
    BOOST --> OCP1["1次電流制限<br/>TPS2553 (450mA)"] --> PVDD["V_PVDD = 5.5V"]
    RP -->|"16ch PWM + OE_N"| DRV["4x SN74LVC8T245PWR<br/>(3.3V->5.5V / Ioff Hi-Z)"]
    PVDD --> DRV
    DRV -->|"BAT54DW + 220/680R"| HB["16x 相補HBセル<br/>CJ3134K + CJ3139K"]
    PVDD --> HB
    HB --> LPF["4次 LC-LC + Zobel<br/>33uH x4 / 47nF / 15uH / 6.8nF"]
    LPF --> RSNS["0.33R センス + TLV3201<br/>高速OCPラッチ (<6.4us)"]
    RSNS -->|"L+, L-, R+, R-"| MUTE["直列ミュートSW<br/>逆直列 AO3400A"]
    RP -->|"MUTE_CLK"| CP["正(+9.5V)/負(-3.5V)<br/>BAT54S チャージポンプ"] --> MUTE
    MUTE -->|"4.4mm (L+,L-,R+,R-)"| J44["4.4mm 5極バランス<br/>(PJ-4502-01 + DET)"]
    MUTE -->|"L+, R+ のみ"| CDC["C_DC 2000uF<br/>(1000uF x2並列)"] --> J35["3.5mm 3極SE<br/>(PJ-320A + DET)"]
    CP -->|"シャント -3.5V/+5.5V"| J35
```

### 3.2 主要回路ブロック詳細設計
- **電源・充電・保護**：`BQ24075RGTR` によるリニア DPPM パワーパス充電（再生中のスイッチング雑音ゼロ、最大充電 500 mA、`SYSOFF` / `CE` 自動管理）。バッテリー保護は `DW01A` + `FS8205A`（過充電 4.28V / 過放電 2.4V / 過電流 3A）。電力段昇圧は `TPS61022RWUR`（`MODE=HIGH` 1MHz Forced PWM 固定で可聴帯PFM雑音回避、出力 5.5V、Pi型LCフィルタ後段配置）。
- **USB側・MCU**：`RP2350A` + `W25Q16JV` + `12MHz` 水晶をすべて `3.3V_USB` 系統で駆動（USB未接続時は電力段もHW遮断で完全スタンバイ）。
- **電力増幅段**：`L+`, `L−`, `R+`, `R−` 各レグに `SN74LVC8T245PWR` を1個ずつ割当（8ch中4chをP-gate用、4chをN-gate用、入力 `A_P`・`A_N` を共通接続）。3.5mm 挿入時（`DET_35MM`）は `L−`・`R−` の `OE_N` を HIGH 固定し負側電力を完全 0 mW 化。
- **基板仕様目安**：4層基板（L1: 信号/電力、L2: 全面GNDプレーン、L3: 電源分割 `3.3V_USB` / `V_PVDD 5.5V`、L4: 信号・アナログ出力）、サイズ目安 **95 mm × 62 mm（約 58.9 cm² ≤ 100 cm²）**。

### 3.3 消費電力見積もり（USB側／バッテリー側別）

前提：USB 5V→3.3V LDO (`ME6211`, 効率 66%)、RP2350A (`~30 mA` 稼働時 / `~0.5 mA` スリープ)、バッテリー `3.7V 1000 mAh (3.7 Wh)`、`TPS61022` 昇圧効率 `91%`（無音時）〜 `93%`（負荷時）、充電なし再生時。

| 動作状態 | USB側消費電力 (VBUS 5V) | バッテリー側電力 (3.7V端) | 1000mAh連続再生目安 | 備考 |
|---|---:|---:|---:|---|
| **1. スタンバイ**（USB未接続/無負荷/停止） | ~0–2.5 mW (USB接続停止時 ~0.5mA) | **< 0.05 mW** (< 15 µA) | > 20,000時間 | `TPS61022` True Load Disconnect + `DW01A` 待機電流のみ |
| **2. 無音・アイドリング（3.5mm SE）** | ~150 mW (30 mA) | **~58.2 mW** (15.7 mA) | **約 63時間** | SE両ch合計 53.0 mW ÷ 0.91（L−/R−停止） |
| **2b. 無音・アイドリング（4.4mm BTL）** | ~150 mW (30 mA) | **~114.8 mW** (31.0 mA) | **約 32時間** | BTL両ch合計 104.4 mW ÷ 0.91 |
| **3. 通常試聴（5 mW/ch @ 32Ω SE）** | ~150 mW (30 mA) | **~70.4 mW** (19.0 mA) | **約 52時間** | 出力10 mW + SE無音ベース ~53 mW + 導通/保護損 |
| **3b. 通常試聴（5 mW/ch @ 32Ω BTL）** | ~150 mW (30 mA) | **~127.0 mW** (34.3 mA) | **約 29時間** | 出力10 mW + BTL無音ベース ~104.4 mW + 導通/保護損 |
| **4. 最大出力（3.5mm SE 80 mW/ch）** | ~150 mW (30 mA) | **~233.3 mW** (63.1 mA) | **約 15.8時間** | LTspice実測 108.49 mW/ch × 2ch ÷ 0.93 |
| **4b. 最大仕様出力（4.4mm BTL 150 mW/ch）** | ~150 mW (30 mA) | **~457.8 mW** (123.7 mA) | **約 8.1時間** | LTspice実測 212.87 mW/ch × 2ch ÷ 0.93 |
| **4c. 限界出力（4.4mm BTL 313 mW/ch）** | ~150 mW (30 mA) | **~808.9 mW** (218.6 mA) | **約 4.6時間** | LTspice実測 376.16 mW/ch × 2ch ÷ 0.93 |

---

## 4. JLCPCB PCBA向け BOM表（主要部品・ステレオ2ch分）

> [!WARNING]
> **重要注記**：本セッションには JLCPCB MCP が接続されていないため、以下の LCSC/JLCPCB 部品番号（C番号）・単価・在庫状況は **Web検索時点の参考情報（キャッシュ/過去スナップショット相当）** です。PCBA発注前に必ず JLCPCB Parts Library 上で最新在庫・MOQ=1可否・Basic/Extended区分・単価を再確認してください。

| 回路ブロック | Ref | 部品名 / 定数 | パッケージ | 数量 | JLCPCB / LCSC番号 | 参考単価 (USD) | MOQ / 区分目安 |
|---|---|---|---:|---:|---|---:|---|
| USB-C コネクタ | J1 | TYPE-C-31-M-12 (16pin) | SMD | 1 | `C165948` | ~$0.10 | MOQ=1 / Extended (要最新確認) |
| USB ESD保護 | D1 | USBLC6-2SC6 | SOT-23-6 | 1 | `C7519` | ~$0.08 | MOQ=1 / Extended (要最新確認) |
| MCU | U1 | RP2350A (QFN-60) | QFN-60-EP | 1 | `C42411118` | ~$0.80–1.00 | MOQ=1 / Extended (要最新確認) |
| QSPI Flash | U2 | W25Q16JVSNIQ (16Mbit) | SOIC-8 | 1 | `C2456211` / `C179172` | ~$0.18 | MOQ=1 / Extended (要最新確認) |
| 水晶振動子 | Y1 | X322512MSB4SI (12MHz, 20pF) | 3225-4P | 1 | `C9002` | ~$0.09 | MOQ=1 / Basic (要最新確認) |
| USB 3.3V LDO | U3 | ME6211C33M5G | SOT-23-5 | 1 | `C82832` | ~$0.04 | MOQ=1 / Basic (要最新確認) |
| 充電+PowerPath | U4 | BQ24075RGTR (DPPM) | VQFN-16 | 1 | `C154642` | ~$1.20 | MOQ=1 / Extended (要最新確認) |
| 1セル保護IC | U5 | DW01A | SOT-23-6 | 1 | `C351410` | ~$0.02 | MOQ=1 / Basic (要最新確認) |
| 保護用Dual FET | Q_PROT | FS8205A | SOT-23-6 | 1 | `C2873403` | ~$0.05 | MOQ=1 / Basic (要最新確認) |
| 電力段昇圧DCDC | U6 | TPS61022RWUR (5.5V FPWM) | VQFN-7 | 1 | `C915088` | ~$0.85 | MOQ=1 / Extended (要最新確認) |
| 1次電流制限IC | U7 | TPS2553DBVR (450mA設定) | SOT-23-6 | 1 | `C55266` | ~$0.45 | MOQ=1 / Extended (要最新確認) |
| HW遮断ANDゲート | U8 | SN74LVC1G08DBVR | SOT-23-5 | 1 | `C13063` | ~$0.08 | MOQ=1 / Extended (要最新確認) |
| ゲートドライバ | U9–U12 | SN74LVC8T245PWR (1レグ1個) | TSSOP-24 | 4 | `C27643` | ~$0.34 | MOQ=5→1要確認 / Extended |
| 電力段 N-FET | Q_N1..16 | CJ3134K (or DMG1012T-7 `C20512`) | SOT-723 / 523 | 16 | `C20512` 等 | ~$0.03 | MOQ=1目安 (要最新確認) |
| 電力段 P-FET | Q_P1..16 | CJ3139K | SOT-723 | 16 | `C154868` | ~$0.03 | MOQ=1目安 (要最新確認) |
| デッドタイムSBD | D_DT1..16 | BAT54DW / BAT54C 等 | SOT-363/23 | 16 | BAT54C/DW各種 | ~$0.02 | MOQ=1 / Basic多数 (要最新確認) |
| LPF 1段インダクタ | L_cell1..16 | 33µH シールドSMD (SWPA3015/4018) | 3015/4018 | 16 | 例: SWPA3015S330MT | ~$0.06 | Extended (要C番号・最新在庫確認) |
| LPF 2段インダクタ | L2_1..4 | 15µH シールドSMD (SWPA4020) | 4020 | 4 | 例: SWPA4020S150MT | ~$0.08 | Extended (要C番号・最新在庫確認) |
| LPF C0Gコンデンサ | C1, C2, Cz | 47nF / 6.8nF / 4.7nF 50V C0G | 0805 | 各4 | Samsung CL21C系 | ~$0.03 | Extended/Basic (要C番号・最新確認) |
| SE DCカットCap | C_DC1..4 | 1000µF 6.3V 導電性高分子 | SMD | 4 | `C19270699` | ~$0.18 | Extended (要最新確認) |
| 高速OCP比較器/論理 | U13, U14 | TLV3201AIDCKR + SN74LVC1G02 | SC70-5 | 各2 | `C143125`, `C3166` | ~$1.23 / $0.04 | Extended (要最新確認) |
| ミュート用N-FET | Q_M1..12 | AO3400A (直列&シャント用) | SOT-23 | 12 | `C20917` | ~$0.02 | MOQ=1 / Basic (要最新確認) |
| プリチャージN-FET | Q_PRE1..4 | 2N7002 (逆直列用) | SOT-23 | 4 | `C8545` | ~$0.01 | MOQ=1 / Basic (要最新確認) |
| チャージポンプSBD | D_CP1..4 | BAT54S (正・負ポンプ用) | SOT-23 | 4 | `C50176387` 等 | ~$0.015 | Basic/Extended (要最新確認) |
| 3.5mm ジャック | J2 | PJ-320A (スイッチ付) | SMD/DIP | 1 | `C49284721` / `C22355837` | ~$0.15 | Extended (要最新確認) |
| 4.4mm ジャック | J3 | PJ-4502-01 (5極バランス) | SMD/THT | 1 | `C41347689` 等 | ~$0.60–1.20 | 在庫変動大・手半田実装代替も可 |

- **概算部品コスト（受動部品・抵抗コンデンサ含む）**：1台あたり約 **\$10〜\$14**（4層PCBA・Extended部品フィー除く）。
