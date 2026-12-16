# CAR4 工程地图（作者 2026-11-29 基线：本机 Cubemx storage 下的 `CAR4 (10)\CAR4 (7)\CAR4`，即工程根）

## 目录结构

- `Core/Src/main.c`：CubeMX 骨架。`HAL_Init/SystemClock_Config/MX_*_Init` → `AppCar_Init()` → `while(1) AppCar_Loop()`；`SysTick_Handler` 里 `HAL_IncTick()`。改 USER CODE 段外的内容会被 CubeMX 覆盖。
- `Core/Src/app_config.h`（在 `Core/Inc/app_config.h`）：所有可调宏：控制周期、档位斜坡、循迹阈值/限幅/增益、灰度原始值打印、卡牌停车时间、按键定时、OLED 开关等，是大杂烩头文件，约 32KB。
- `Core/Src/app_car.c`（约 1188 行，46KB）：
  - 档位默认表 `k_gear_target / k_line_gain / k_pid_kp / k_pid_ki / k_pid_kd / k_line_alpha / k_line_kd / k_line_analog`
  - `GearTune_t g_tune[APP_GEAR_NUM]`（**唯一生效源**）与 `AppCar_LoadTune()`、`AppCar_ApplyPid()`
  - `AppCar_AnalogOffset()`：模拟重心偏移；`AppCar_IsCrossLine()`/`AppCar_LineInView()`
  - `AppCar_StopNow()`、`AppCar_ResetToPowerOn()`、`AppCar_CardStop()`、`AppCar_StartSingleLap()`、`AppCar_NextGear()`
  - `AppCar_Init()`、`AppCar_TimerTick1ms()`（TIM7 1ms 中断里分频：5ms 控制拍 + 5ms 循迹拍）、`AppCar_Loop()`（主循环：OLED、视觉包、按键、循迹采样、打印）
  - 全局 Watch 变量：`g_tune[]`、`g_ch_gain[8]`、`g_gear_dbg`、`g_stop_latch`、`g_laps_left`、`g_lap_armed`、`g_card_*`（见 app_card.c）、`g_dbg[4]`（app_chassis.c）
- `Core/Src/app_chassis.c`：四轮底盘。`AppChassis_SetTarget(l,r)`、`SetLineDelta(l,r)`、`SetInnerRev`、`GetTarget/GetLineDelta`、`Update()`（5ms PID 计算）、`Stop()`、`SetGain(wheel,kp,ki,kd)`、`ResetIntegral`、`BrakeStart(duty)/Stop()`（制动时 5ms 中断跳过 PID、四轮 REVERSE + duty）、`WheelTest`。
- `Core/Src/pid.c`：`PID_Update(pid,param,target,actual,dt)`、`PID_Reset`；`PID_Param_t` 含 kp/ki/kd/out_min/out_max/anti_windup/ff。
- `Core/Src/app_line.c`：8 路灰度二值判定 + 权重均值偏移（`AppLine_Update(raw)` 返回 offset×10 整数）；逐路 `k_line_weight`、`k_line_pct`、`k_line_th_black/white`（固定阈值覆盖，0=用宏/自动）。
- `Core/Src/app_card.c`：卡牌状态机（详见 playbook）。
- `Core/Src/bsp_uart.c`：USART3（PC 调试 0/1 出口：`BSP_UART_Printf`、`BSP_UART_Write`）。
- `Core/Src/bsp_encoder.c`：四路定时器编码器；ARR 运行期 0xFFFF；`BSP_ENCODER_RAD_PER_CNT ≈ 0.005923`。
- `Core/Src/bsp_motor.c`：`BSP_Motor_SetDuty`（只设正向 duty，方向由别处控制）、`BSP_Motor_SetDirection` 等；`SetReverseDuty` 历史版本。
- `Core/Src/bsp_gate.c`：PD1 闸门/高电平（卡牌停车时拉高 1.9s）。`bsp_key.c`：按键消抖。
- `Core/Src/bsp_adc.c` / `bsp_gray.c`：8 路灰度（PC5 模拟、PC2/3/4 选通）。`bsp_gray.c` 保留自动阈值/白峰跟踪代码，但 `APP_LINE_AUTO_TH=0` 时不用。
- `Core/Src/bsp_vision.c`：USART2 视觉包，`BSP_Vision_Init/TakePacket/PopRaw`、`g_vision_flag`、`g_vision_packet_count`、`g_vision_rx_count`。
- `Core/Src/bsp_oled.c` + `ssd1306.c` + `ssd1306_fonts.c`：OLED（SSD1306 128x64 I2C2 PB10/PB11）；`BSP_OLED_Init/Service` 按页刷新；`AppCard_Show()` 画 7 行（LAP + 6 张牌）。
- `Core/Src/bsp_clock.c`：时钟兜底。`app_telemetry.c` 在后期基本停用/删除（历史名）。
- `Core/Src/{tim,gpio,adc,usart,i2c}.c` 与 `Core/Inc/*.h`：CubeMX 生成，不手改；`main.h` 里有 Key1=PE4、Key2=PE2、Key3=PE0 等引脚宏。
- 构建：`CMakeLists.txt`、`CMakePresets.json`、`build_keil_cli.ps1`（调用 `<Keil安装目录>\ARM\ARMCC\Bin` 里的 armcc 按 uvprojx 参数编译，输出到 `build_cli\`，不动 uVision 产物；`-LinkOnly` 可只链接）；`tools\after_cubemx.ps1`（CubeMX 重生成后自检：18 源文件是否在清单、htim1/9/12 分频、47 文件、main.c hooks 等）。
- 文档：`Keil移植说明.md`（根部，章节 14.x 记录每次改动，4300+ 行）；`*.bak-refactor` 备份；`CAR4.ioc`（CubeMX 工程）。

## 关键宏（app_config.h 速查）

| 宏 | 当前值 | 说明 |
|---|---|---|
| `APP_CTRL_PERIOD_MS` | 5 | 速度环周期 5ms |
| `APP_LINE_PERIOD_MS` | 5 | 循迹/横线检测周期 5ms |
| `APP_GEAR_SLEW_RADPS2` | 120 | 换档目标斜坡 rad/s² |
| `APP_GEAR_NUM` | 6 | 0..5（1 废弃） |
| `APP_LINE_BLACK_LEVEL` | 1400 | 判黑 `≤` |
| `APP_LINE_WHITE_LEVEL` | 1700 | 判白 `>`；中间迟滞 |
| `APP_LINE_AUTO_TH` | 0 | 自动阈值关 |
| `APP_LINE_NORMALIZE` | 0 | 归一化关 |
| `APP_LINE_OFFSET_SCALE` | 0.1f | 偏移缩放 |
| `APP_LINE_RIGHT_GAIN` | 1.25f | 右轮差速放大 |
| `APP_LINE_CORR_MAX_RATIO` | 1.0f | 2/3 档 lim=target×ratio |
| `APP_LINE_LIM_G3` | 16.0f | 3 档绝对限幅 |
| `APP_LINE_LIM_G4` | 16.0f | 4 档绝对限幅 |
| `APP_LINE_LIM_G5` | 20.0f | 5 档绝对限幅 |
| `APP_LINE_GAIN_G2/G3/G4/G5` | 70/120/90/148 | 各档缺省循迹增益（`k_line_gain` 引用） |
| `APP_LINE_SMOOTH_ALPHA` | 1.0f | 修正量一阶低通，1=不平滑 |
| `APP_LINE_KD_G4` | 0.04f | 4/5 档偏移微分预判 |
| `APP_LINE_CENTER_GAIN/OUTER_GAIN` | 1.0 / 1.0 | 中心/外侧通道黑度整形 |
| `APP_LINE_LOST_MS` | 150u | 丢线停车（`APP_LINE_LOST_STOP_ENABLE=1`） |
| `APP_LINE_STOP_COUNT` | 4u | 计圈横线至少 4 路黑 |
| `APP_LAPS_DEFAULT` | 1u | 上电默认圈数（卡片/串口/按键可覆盖） |
| `APP_CARD_PICK_NUM` | 6u | 收牌上限（`app_card.h`） |
| `APP_CARD_TOP_NUM` | 3u | 最大三张（`app_card.h`） |
| `APP_CARD_STOP_BRAKE_MS` | 80u | 卡牌停车反向制动 0.08s |
| `APP_CARD_STOP_HOLD_MS` | 1900u | PD1 高保持 1.9s |
| `APP_BRAKE_DUTY` | 0.5f | 反向制动占空比 |
| `APP_STOP_BRAKE_MS` | 100u | 圈数归零反向制动 0.10s（2026-11-28 由 50ms 改） |
| `APP_STOP_BRAKE_MS_G4` | 100u | 4 档归零制动窗口 |
| `APP_KEY1_SLOW_MS` | 13200u | Key1 起步后 13.2s 降档 |
| `APP_KEY2_SLOW_MS_L1/L2/L3` | 5800/11800/17800u | Key2 按圈数定时降档 |
| `APP_KEY3_SLOW_MS` | 21500u | Key3 起步后 21.5s 降档 |
| `APP_KEY2_SLOW_GEAR` | 2u | 降档目标档位 |
| `APP_KEY2_RAMP_RADPS2` | 20.0f | 降档斜坡 |
| `APP_KEY2_SLOW_ENABLE` | 1（若存在） | 实际同时管 Key1/2/3 降档 |
| `APP_GRAY_RAW_LOG` | 0u | 8 路原始值串口打印开关（调阈值临时置 1） |
| `APP_GRAY_RAW_PERIOD_MS` | 50u | 原始值打印周期 |
| `APP_OLED_ENABLE` | 1 | OLED 总开关 |
| `APP_VISION_BRIDGE` | 0 | 视觉原始字节转 USART3 |
| `APP_UART_LOG` | 0 | `BSP_UART_Printf` 总开关 |
| `APP_CARD_DEBUG` | 1 | 卡牌调试打印 |
| `APP_WHEEL_RADIUS_M` | 0.024f | 轮半径 24mm |

## 关键全局（Watch）

- `g_tune[APP_GEAR_NUM]`：`{float target, gain, kp, ki, kd}`（结构体定义在 `app_car.h`：`GearTune_t`）。
- `g_dbg[4]`：`ChassisDebug_t`（四轮 target/gain/fdb/out 等），定义在 `app_chassis.h`。
- `g_ch_gain[8]`：逐路灰度增益（`app_car.c`）。
- `g_line`：`AppLineState_t { raw[8], mask, count, offset }`（`app_line.c`）。
- `g_card_num[12]`, `g_card_suit[12]`, `g_card_label[12][4]`, `g_card_count`, `g_card_lap`, `g_card_top_num[3]`, `g_card_top_label[3][4]`, `g_card_top_count`（`app_card.c`）。
- `g_laps_left`, `g_lap_armed`, `g_stop_latch`, `g_gear_dbg`, `g_pe2_dbg`, `g_pe0_dbg`（`app_car.c`）。

## 故障速查

| 现象 | 原因/处理 |
|---|---|
| `Could not load file 'CAR4\CAR4.axf'` / Undefined symbol | uvprojx 里的源文件条目被 uVision 覆盖丢；用 `build_keil_cli.ps1` 编；恢复工程文件需在 GUI 里重新加或手工比对备份，别脚本写 uvprojx |
| `Flash Download failed - "Cortex-M4"` / `No Algorithm found for: 08000000H` | 缺 flash 算法：Options→Debug→Settings→Flash Download 加 STM32F4xx 512kB Flash；DFP 用 2.13.0（3.1.1 需更新 MDK） |
| 串口收不到 / 数值全错 | 检查 HSE 8MHz 配置（HSE 25MHz 标错时主频/波特率差 3.125 倍）；检查 USART3 是否被 CubeMX 挪到 PD8/PD9；USART2 视觉 PA2/PA3 |
| Watch `<cannot evaluate>` | 调试器里还是旧 .axf（改完没 rebuild/重新下载），或变量被优化；重新编译下载、重启调试，必要时加全局变量 |
| 代码编译通过但烧录报 L6050U / too large | MDK-Lite 32KB 限制；避免 -O0（cli 脚本 -O3）；不要 -O0 |
| `i2c1.h` not found | CubeMX 命名是 `i2c.h`，脚本改 include 时写成 i2c1.h；应改回 `i2c.h` |
| GCC CMake 链接失败 | 本机 LTO 插件 liblto_plugin 加载失败；主验证用 armcc |
| 卡牌不停车 | 检查 `g_card_off`（Key2 会关掉）、`g_card_lap1_suit_stop`（Key3 第一圈为 0）、`s_stopped[]`、`s_stop_cnt`、top3 计算时机（收满 6 张 `AppCard_ComputeTop`）、`Card_Lap2Compensate` 是否已把牌插入 |
| 反转没力/无反转 | 查 `out_min` 是否 <0、`app_chassis.c` PID 后是否还有 `if (out<0) out=0` 的钳位、`BSP_Motor_SetDuty` 是否把方向强制 FORWARD、Brake 分支是否绕过 PID |
| 弯道冲出去 | 先算 `off×gain` 是否超 lim（饱和）；改 LIM 或 target；不要盲加 gain |
| OLED 花屏/慢 | I2C 100kHz 整屏约 98ms，按页刷（每页 12ms）；SSD1306/SH1106 列偏移 |
