# 调车 Playbook · 数值模型与规则速查

> 数值是 2026-11-29 的定稿快照；每次动手前用 `Select-String` 读实际文件，别照抄本表。

## 1. 控制链（一切都从这里推）

```
v_target (rad/s) = g_tune[档].target
  → AppChassis_SetTarget(s_l_target, s_r_target)
  → AppChassis_SetLineDelta(-corr, +corr × APP_LINE_RIGHT_GAIN)
  → 每 5ms: 目标斜坡(换档用) + PID(速度环) + 方向/占空比 → 四个电机
```

- 控制周期 `APP_CTRL_PERIOD_MS = 5ms`（200Hz）；`APP_LINE_PERIOD_MS = 5ms`。
- 档位切换目标斜坡：`APP_GEAR_SLEW_RADPS2 = 120 rad/s²`（5ms 步长约 0.6 rad/s）。
- 轮半径 `APP_WHEEL_RADIUS_M = 0.024 m`；`v = ω × 0.024`（42 rad/s ≈ 1.0 m/s，19 rad/s ≈ 0.46 m/s）。

### 档位表（`Core/Src/app_car.c` 顶部 `k_*`，上电拷进 `g_tune[]`）

| 档 | target rad/s | gain | kp | ki | kd | 限幅 lim |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | — | — | — | — |
| 1 | 0（废弃占位） | 0 | 0 | 0 | 0 | — |
| 2 | 19.0 | 70.0 | 0.0250 | 0.0748 | 0 | 19（target×1.0） |
| 3 | 28.0 | 120.0 | 0.2000 | 0.2500 | 1e-4 | 16.0 |
| 4 | 34.0 | 90.0 | 0.0720 | 0.2300 | 1e-4 | 16.0 |
| 5 | 42.0 | 148.0 | 0.0670 | 0.2200 | 1e-4 | 20.0 |

- 按键（行进中）循环：0 → 2 → 3 → 4 → 5 → 0（`AppCar_NextGear`）。
- `g_tune[档]` 是**唯一生效来源**；Watch 改任意字段下一拍生效，复位回默认。
- 注释可能滞后（例如 `APP_LINE_GAIN_G4` 的宏注释写 95，实际 `90.0f`），**以宏实际值/数组为准**。

## 2. 循迹偏移与增益

### 两条偏移路径

- `k_line_analog[gear] == 1`（现 1~5 档都是 1）：`AppCar_AnalogOffset()`：
  - 半整数权重 `{+3.5, +2.5, +1.5, +0.5, −0.5, −1.5, −2.5, −3.5}`（CH1 最左，CH8 最右）。
  - 每路黑度：`raw ≤ 1400 → 1`；`raw ≥ 1700 → 0`；中间线性插值 `(1700−raw)/(1700−1400)`。
  - 黑度 × `g_ch_gain[i]` ×（中心 CH4/CH5 乘 `APP_LINE_CENTER_GAIN`，外侧 CH1/2/7/8 乘 `APP_LINE_OUTER_GAIN`，现都 1.0）。
  - `off = Σ(w·k_w)/Σw × APP_LINE_OFFSET_SCALE(0.1)` → 满量程约 ±0.35；`Σw < 0.20` 视为丢线返回 0。
- 二值路径（`k_line_analog==0` 时才用）：`AppLine_Update` 用整数权重 `{+3,+2,+1,0,0,−1,−2,−3}`，加权均值 × 0.1，量程 ±0.3。
- **量纲**：模拟路径量程 ±0.35、随压线位置连续；二值路径量程 ±0.3、只有几个离散值。同一 gain 数值在两条路径上意义不同，换算法就要重调 gain。

### 修正量与限幅（`AppCar_TimerTick1ms` 末尾）

```c
off   = k_line_analog[gear] ? AppCar_AnalogOffset() : s_line_offset * 0.1f;
corr  = off * g_tune[gear].gain + k_line_kd[gear] * s_doff_flt;   // 停止锁存/0 档时 0
lim   = s_l_target * APP_LINE_CORR_MAX_RATIO;   // 1.0
if (gear == 3) lim = APP_LINE_LIM_G3;   // 16
if (gear == 4) lim = APP_LINE_LIM_G4;   // 16
if (gear == 5) lim = APP_LINE_LIM_G5;   // 20
corr  = clamp(corr, -lim, +lim);
corr  = s_corr_flt + (corr - s_corr_flt) * k_line_alpha[gear];
```

- **先算饱和**：CH1 满偏 off≈0.35 → `off×gain`：
  - 2 档 0.35×70=24.5 → 撞 lim 19；
  - 3 档 0.35×120=42 → 撞 16；
  - 4 档 0.35×90=31.5 → 撞 16；
  - 5 档 0.35×148=51.8 → 撞 20。
  - 所以这些档的偏中心几路早已饱和；要"更猛"应抬 LIM 或降 target，而不是继续加 gain。
- 右轮外侧加 `APP_LINE_RIGHT_GAIN = 1.25`（右轮多给 25%）。
- 方向：`corr>0`（线偏左/CH1 侧）→ 左轮 `−corr`（减速）、右轮 `+corr` → 车向右转。
- 平滑：`k_line_alpha = {1,1,1,1, APP_LINE_SMOOTH_ALPHA, 1}`，`APP_LINE_SMOOTH_ALPHA=1.0`（无平滑）。曾用 alpha 0.5~0.7，最后被反馈抖动/迟钝后取消。
- 微分预判：`k_line_kd = {0,0,0,0,0.04,0.04}`（4/5 档），`s_doff_flt` 是 0.5 低通的 `d(off)/dt`；太大抖就先归 0。

### 灰度阈值与逐路增益

- 判黑 `raw ≤ APP_LINE_BLACK_LEVEL (1400)`；判白 `raw > APP_LINE_WHITE_LEVEL (1700)`；中间保持上一拍（三态迟滞）。
- `APP_LINE_AUTO_TH = 0`，`APP_LINE_NORMALIZE = 0`（不再用自动阈值/归一化；试过两次爆表已回退）。
- `g_ch_gain[8]` 默认 `{1.0, 0.9, 0.9, 1.0, 1.0, 1.3, 1.4, 1.5}`，Watch 可改，下一拍生效。
- `APP_GRAY_RAW_LOG=1` 时 USART3 按 50ms 打 8 路原始值 + 阈值（`R 1:xxxx ... 8:xxxx B1400 W1700`）；调阈值时用它核对；`APP_UART_LOG` 是另一路 MCU 文本，`APP_VISION_BRIDGE` 是视觉原字节转发——三者共用 USART3 115200，别同时开太多。
- 丢线判定 `AppCar_LineInView()`：判黑路数 >0 或任意一路 `raw < 白阈值`（中线两路都发灰时 count 可能是 0 但线还在）。连续 `APP_LINE_LOST_MS=150ms` 看不到线 → 停车并回上电状态（`APP_LINE_LOST_STOP_ENABLE=1`）。

## 3. 速度环 PID（四轮）

- `g_tune[gear].kp/ki/kd` 经 `AppCar_ApplyPid()` → `AppChassis_SetGain()` 下发到四轮。
- 结构：`PID_Update(pid,param,target,actual,dt)`：`i += err*dt`（抗积分饱和 / 条件积分）；`out = kp*err + ki*i + kd*d(err)/dt`；输出 per-unit duty ∈ [0,1]（反转 `out_min<0` 允许负）。
- 反馈量化：5ms 下 1 count ≈ 1.18 rad/s；kd 太大会"哆嗦"，默认 1e-4 或 0。
- Ti = kp/ki：2 档 0.33s，3 档 0.80s，4 档 0.31s，5 档 0.305s。改 kp 若不想改响应形状，按同比例改 ki。
- 历史 IMC 起点 kp≈0.0213 / ki≈0.0748（λ≈0.15，K≈84.9 rad/s per p.u.，τ≈0.29s）；后来各档按实车改开。
- 轮子测试：`APP_WHEEL_TEST=1` 时上电逐轮给 `APP_WHEEL_TEST_DUTY` 转 1.5s（1=L_B 2=L_F 3=R_B 4=R_F）；调完记得设回 0。

## 4. 按键语义（`app_car.c`，`main.h` 引脚）

| 键 | 引脚 | 作用 |
|---|---|---|
| Key1 | PE4 | 停着（s_l_gear==0）按 → `AppCar_StartSingleLap()`：清牌表、圈数 1、卡牌开、第一圈 C/S 停车、**4 档起步**、定时 13.2s 降档到 2 档；行进中按 → `AppCar_NextGear()` 换档 0→2→3→4→5→0 |
| Key2 | PE2 | 纯循迹：`AppCard_SetDisabled(1)` 关掉卡牌、**5 档起步**、按当前圈数定时降档（1/2/3 圈 = 5.8/11.8/17.8s）到 2 档；4 档以上回 0 档？看代码（实际见下） |
| Key3 | PE0 | 一键开赛：卡牌开、2 圈、4 档起步、第一圈纯记录不停车、第二圈补偿漏牌 + top3 停三次、21.5s 后降档到 2 档 |

- Key2/Key3 用"按住 4 拍（20ms）"的电平锁存判定（`pe2_low/pe0_low`），松开重新武装；Key1 走 `BSP_Key_Poll` 消抖。
- 定时降档：`APP_KEY2_RAMP_RADPS2 = 20 rad/s²` 斜坡，目标档 `APP_KEY2_SLOW_GEAR = 2`。`APP_KEY2_SLOW_MS_L1/L2/L3` 5800/11800/17800；`APP_KEY1_SLOW_MS` 13200；`APP_KEY3_SLOW_MS` 21500。开关 `APP_KEY2_SLOW_ENABLE` 实际同时管 Key1/2/3 的定时（命名误导，用户否了改名）。
- PE2 在旧版本曾是"上电设 4 档"的调试键；现在按 Key2 语义。
- 默认 `APP_LAPS_DEFAULT = 1`；"按键之前视觉送来的牌"当作圈数牌（`g_card_lap_phase=1` → `AppCard_GetRxData` 返回 2 → 主循环 `g_laps_left = lap_card`，可覆盖），之后按过的牌进牌表。

## 5. 卡牌规则（`app_card.c`）

- 牌面：`7H`、`10C` 等（点数 2~13，花色 C/D/H/S）；表最多 `APP_CARD_MAX 12`，实际只收 `APP_CARD_PICK_NUM 6` 张（`g_card_count` 到 6）。
- 逐包流程 `AppCard_GetRxData(label)` → 关/圈数牌判断 → 第二圈补偿 `Card_Lap2Compensate` → 第一圈 `Card_Lap1SuitStop` 或第二圈 `Card_TryStop` → 全表按"点数+花色"去重（重复包在第二圈也调用 `Card_TryStop` 但不再入表）→ 入表。
- 第一圈（Key1 单圈模式，`g_card_lap1_suit_stop=1`）：遇到 **C(梅花)/S(黑桃)** 停车（同一张只停一次，最多 6 次）；Key3 双圈模式第一圈 `g_card_lap1_suit_stop=0` 纯记录不停。
- 第二圈：top3 = 点数最大的三张（`AppCard_ComputeTop`；同点数多张按点数比对，`AppCard_IsTopNum`）；`Card_TryStop` 条件 = 点数是 top3 + 这个表位没停过 + `s_stop_cnt < 3`，所以 `13/13/13` 各停一次、`13/12/10/10/10` 停 13、12、第一张 10 后封顶。停车后 `s_stopped[idx]=1`。
- 漏牌补偿 `Card_Lap2Compensate`：第一圈快照 `s_lap1_num/suit` 是真实牌序的子序列；第二圈每包在快照里从 `s_merge_ptr` 往后找同点数+同花色：找到就 `s_merge_ptr=q+1`（中间没见到的算第二圈自己漏的，不补）；找不到 = 第一圈漏的牌，按 `ins_at=s_merge_ptr+s_ins_count` 插入，后移表项，`g_card_count++`，重算 top3。插进来的牌若属于 top3，后面的 `Card_TryStop` 照样会停（"补偿这个动作本身不停车" ≠ "补录的牌不停")。
- 第一张牌门槛的历史 bug：曾加 `if (g_card_count>0)` 才判停，导致按键后第一张 C/S 不刹车；用户指"第一圈的 C/S 存在啊" → 去掉门槛。
- 停车动作 `AppCar_CardStop()`：`AppChassis_SetTarget(0,0)` → Stop → `BrakeStart(APP_BRAKE_DUTY=0.5)` → `HAL_Delay(APP_CARD_STOP_BRAKE_MS=80ms)` → BrakeStop → `BSP_Gate_Set(1)` PD1 高 → `HAL_Delay(APP_CARD_STOP_HOLD_MS=1900ms)` → PD1 低 → 目标写回本档继续。**阻塞约 2s**，期间主循环不走（审计提过可能丢视觉包，用户选择不动）。
- 圈数归零（`g_laps_left` 减到 0）：立刻停 + 反向制动 `APP_STOP_BRAKE_MS`（0.10s，`APP_STOP_BRAKE_MS_G4` 同为 100ms），不用滑行；后由 `ResetToPowerOn` 恢复默认圈数（`APP_LAPS_DEFAULT=1`）、清牌、回到设圈数模式。
- 横线计圈：至少 `APP_LINE_STOP_COUNT 4` 路判黑且离线上次横线足够久才计一根（`APP_LAP_CLEAR_MS`）；之前是 3，用户最后改为 4。
- `g_card_off=1`（Key2 纯循迹）时 `AppCard_GetRxData` 直接返回 0：不记录、不停车、不抬 PD1。

## 6. OLED / 其他

- `APP_OLED_ENABLE=1`；`BSP_OLED_Service()` 每次最多刷一个脏页（100kHz 约 12ms/页）。
- 8 路灰度原始值：`APP_GRAY_RAW_LOG` 0/1（当前 0），50ms 打印一次。
- 视觉：USART2 115200 收 `$10C\r\n` 类包，`BSP_Vision_TakePacket` 给 `AppCard_OnPacket`；`APP_VISION_BRIDGE=1` 时原样转发到 USART3 给电脑。
- 文档：项目根 `Keil移植说明.md` 记录了每一版改动的细节（超过 4000 行）；要追溯某次改动先搜它。
