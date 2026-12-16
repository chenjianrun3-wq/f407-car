---
name: car4-f407-tuning
description: CAR4（STM32F407VET6 四轮循迹 + 扑克牌识别小车）工程改码与调车手册。用户说调车、改某档 target/gain/PID/kp/ki、改循迹/灰度阈值、改按键或卡牌计时、看 Keil Watch、编译烧录排错，或要复盘这个项目走过的弯路与经验时使用。
---

# CAR4 F407 调车 · 改码 Skill

## 每次开工先做 3 件事

1. **认准工程副本。** 先用用户给的路径确认工程根（作者 2026-11-29 的基线是本机 Cubemx storage 下的 `CAR4 (10)\CAR4 (7)\CAR4`，即含 `Core\Src\app_car.c` 的那层）。历史上有 `CAR4`、`CAR4 (7)\CAR4` 等多份副本，用户说"以这份为准"就换基准；改错副本等于白改。改前先读该路径下 `Core\Src\app_car.c`、`Core\Inc\app_config.h`、`Core\Src\app_card.c` 的**当前值**，不要凭记忆或旧总结。
2. **只动点名的东西。** 用户常说"只改第五档的 Kp""其他地方不需要改"。不要顺手改相邻参数、不要主动重构优化（用户对优化建议回过"不需要"）。改完给"旧值 → 新值"表 + 构建结果即可。
3. **分清"写回默认值"与"在线值"。** 用户常在 Keil Watch 里现场调好（截图给你 `g_tune[档]` 的 target/gain/kp/ki/kd 或 `g_ch_gain`），你的活是把截图数值写回源码 `k_*` 表 / 全局默认值并重建，让上电即生效。`g_tune[]` 是唯一生效源：上电 `AppCar_LoadTune()` 从 `k_*` 表拷入，改它下一控制拍（5ms）生效。

## 硬约束（都用真金白银踩过）

- **永不关闭/重启用户的 Keil uVision；不要用脚本改 `MDK-ARM\CAR4.uvprojx`。** uVision 退出/构建时会用内存中的工程树覆盖写回，曾 3 次把脚本加的 `<File>` 抹掉，报 `Could not load file 'CAR4\CAR4.axf'` / `Undefined symbol`。源文件清单只在 `build_keil_cli.ps1` 的 `$sources` 与 `CMakeLists.txt` 同步。
- **不手改 CubeMX 生成的外设初始化**（`tim.c`、`gpio.c`、`adc.c`、`usart.c`、`i2c.c`、`main.c` 里的 MX_*_Init）。外设参数改 `.ioc` 并让用户重新生成；**重生成会冲掉**时钟（HSE 25↔8MHz）、USART 引脚、PWM PSC/ARR、新加的中断等，每次都要复核。
- **优化等级别凭记忆**：2026-12-16 实读 `MDK-ARM\CAR4.uvprojx` 主目标 CAR4 为 `<Optim>2</Optim>`（其余分组为 0）；`build_keil_cli.ps1` 里 `$cflags` 写死 `-O3`。MDK-Lite 有 32KB 代码上限，-O0 实测超限（试过删 OLED 才塞得下，用户否决）；不要为了 -O0 删功能。
- 改源码用精确字符串替换，**保持 UTF-8 BOM 与 CRLF**；脚本尽量纯 ASCII/Python，别整文件重写。PowerShell 5.1 编码坑多，写脚本实测优先。
- 改完跑两套构建再回报（见下）。

## 构建与验证

```powershell
# 1) armcc 命令行（工程根）
powershell -NoProfile -ExecutionPolicy Bypass -File .\build_keil_cli.ps1
# 期望: COMPILE OK: 47 objects / Program Size: Code=... RO-data=... RW-data=... ZI-data=... / LINK OK

# 2) Keil 批处理（不碰用户的 GUI 会话）
Start-Process '<Keil安装目录>\UV4\UV4.exe' -ArgumentList '-b "<工程根>\MDK-ARM\CAR4.uvprojx" -j0 -o "<日志>"' -Wait
# 读日志尾部期望 0 Error(s), 0 Warning(s)
```

- GCC/CMake（`cmake --build --preset Release`）在本机 LTO 插件经常失败，armcc 是主验证链。
- Watch 变量（都是全局，Watch 窗口直接加）：
  - `g_tune[0..5]`：`target`（rad/s）/ `gain` / `kp` / `ki` / `kd`
  - `g_ch_gain[8]`：8 路逐路增益（当前默认 `{1.0, 0.9, 0.9, 1.0, 1.0, 1.3, 1.4, 1.5}`）
  - `g_dbg[0..3]`：四轮 PID 调试；`g_gear_dbg`：当前档位；`g_card_num/suit/label/count`：牌表
  - 源码里的注释经常滞后于数值（例如注释写旧增益），**以实际宏/数组为准**。
- Watch 显示 `<cannot evaluate>`：多半调试器里还是旧 .axf（改完没 rebuild/重新下载），或变量被优化；先重新编译下载、重启调试会话再试。

## 调参模型（记住这一条链）

- 速度单位 rad/s。轮半径 0.024 m（24mm 小轮）：`v(m/s) = ω × 0.024`；42 rad/s ≈ 1.0 m/s。
- 档位表默认（以文件为准）：0 停 / 1 废弃 / 2=19 / 3=28 / 4=34 / 5=42 rad/s；按键循环 0→2→3→4→5→0。
- 循迹：模拟重心偏移 `off`（8 路半整数权重 3.5…−3.5，量程 ±0.35；二值路径 `k_line_analog==0` 用整数权重 ±3…±1、量程 ±0.3）→ `corr = off × g_tune[档].gain (+ k_line_kd × 偏移变化率)` → 限幅 `±lim` → 左轮 `−corr`、右轮 `+corr × APP_LINE_RIGHT_GAIN(1.25)`。
  - 限幅：2 档 `target×1.0`（=19），3 档 `APP_LINE_LIM_G3=16`，4 档 `APP_LINE_LIM_G4=16`，5 档 `APP_LINE_LIM_G5=20`。
  - **先算饱和**：`|off × gain|` 是否已经超 `lim`。饱和后继续加 gain 毫无变化——要更强就抬 `lim`（内侧轮更慢/可反转）或降 `target`。"入弯冲出去/加增益没用"很多次都源于此。
- 区分两种旋钮：`gain` 是"打得多不多"（转角幅度），`kp/ki` 是速度环（跟目标多快）。改 kp 想保持积分时间 Ti=kp/ki 不变就同比例改 ki；kd 极小（1e-4 或 0），大了会抖。
- 灰度阈值（当前）：`raw ≤ 1400` 判黑，`raw > 1700` 判白，中间保持上一拍（迟滞）；8 路原始值可用 `APP_GRAY_RAW_LOG` 串口打印核对。
- 调参节奏：一次只动一个量并实测；"太抖/冲出/摆头"先退最近动的那个参数，再考虑其他。用户用 Watch 调完后截图给你 → 照截图写回源码并重建。
- 实车安全：先架空轮子确认方向（正转/反转是否对、编码器符号），再落地跑。

## 绕过的弯路（别再走一遍）

| 坑 | 现象 / 根因 | 正解 |
|---|---|---|
| uVision 覆盖 uvprojx | 脚本加的源文件登记被抹，3 次 `Could not load axf` | 不脚本改 uvprojx；用 `build_keil_cli.ps1` + UV4 批处理 |
| Flash algorithm 缺失 | `Flash Download failed - "Cortex-M4"`、`No Algorithm found for 08000000H` | 装匹配的 DFP（3.1.1 与老 MDK 不兼容，用 2.13.0），在 Options→Debug→Settings→Flash Download 加 `STM32F4xx 512kB Flash`（0x08000000 / 0x00080000） |
| 时钟错 | CubeMX HSE 25MHz 但实物 8MHz → 主频/波特率差 3.125 倍 | `.ioc` 按 8MHz（PLLM=8）重配；CubeMX 重生成后必查时钟 |
| 编码器混叠 | ARR=8399 时高速计数折叠，反馈反向 | 运行期 ARR 设 0xFFFF；CPR=265.2×4=1060.8 |
| 负输出被压零 | `if (out_f<0) out_f=0` 使反转永远无效 | 删掉钳位；`out_min<0` 机制保留 |
| 制动方向覆盖 | `BSP_Motor_SetDuty` 强制 FORWARD，反转制动没力 | 制动必须走显式 REVERSE 的 Brake 分支 |
| 反转保护误判 | 命令负、轮被地面拖着仍正转 → 每 100ms 清零 → 抖/甩 | 保护逻辑慎加，别把正常制动当极性反 |
| 自动阈值/归一化 | 白峰跟踪、二次归一化出 4668 等爆表值 | 已回退；用固定 1400/1700 + 逐路 `g_ch_gain` |
| 前馈/限幅/斜坡大包 | 一次加太多，用户要求整段回退 | 小步、只改点名的；要回退就整段回退别留半截 |
| 卡牌规则反复 | 第一圈 C/S 停→纯记录→top3→漏牌补偿→取消→Key3 恢复；还出现过"第一张不刹车"门槛 | 每次改卡牌前重读 `app_card.c` 确认最新逻辑；"第一圈的 C/S 存在啊"→ 第一张是 C/S 也要停 |
| 副本混乱 | CAR4 / CAR4 (7) / CAR4 (10)\CAR4 (7)\CAR4 并存；65mm 轮实验后来整体换回 24mm 小轮 | 开工先确认基准路径；硬件/工程换版本就重新熟悉，不沿用旧基线 |
| 术语误解 | "停车时刻改成 13.2" 其实用户说的是**降档时刻**（Key1 定时降档） | 拿不准先问清再改 |
| -O0 看 Watch | 代码超 32KB 编译不过，还试过删 OLED | 避免 -O0（cli 脚本 -O3）；Watch 看不到就加全局变量暴露（如 `g_tune`） |

## 详细资料

- `references/retrospective.md`：整个对话的时间线、每次大回退的来龙去脉、经验总结。
- `references/tuning-playbook.md`：调参数学、灰度阈值、卡牌/按键/停车规则速查。
- `references/project-map.md`：模块/函数/宏/全局变量地图，构建脚本说明。
