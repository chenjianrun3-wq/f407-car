# car4-f407-tuning

把一次真实的长对话蒸馏成的 **Agent Skill**：STM32F407VET6 四轮循迹 + 扑克牌识别小车（CAR4）的工程改码、调参与排错经验。

覆盖内容：

- 工程结构与模块地图（`app_car` / `app_chassis` / `app_line` / `app_card` / PID / 各路 BSP）
- 逐档调参逻辑：target、循迹 gain、限幅 lim、速度环 kp/ki/kd、Watch 里 `g_tune[]` 的写回
- 灰度阈值（1400/1700 迟滞）、模拟量重心偏移、逐路 `g_ch_gain`
- 卡牌与按键：Key1 单圈、Key2 五档 + 定时降档、Key3 两圈记录/补偿，制动与 PD1 闸门
- 走过的弯路与回退复盘：Keil 工程覆盖、Flash 算法、HSE 时钟、编码器 ARR、PWM、反转制动、-O0 32KB 限制等

## 目录结构

```
car4-f407-tuning/
├── SKILL.md                      # 入口：每次开工必读的约束、构建、调参模型
├── README.md
└── references/
    ├── retrospective.md          # 对话复盘：弯路、回退的来龙去脉、经验条目
    ├── tuning-playbook.md        # 调参数学、按键/卡牌规则、阈值、停车速查
    └── project-map.md            # 模块/宏/全局变量/故障速查
```

## 安装

把整个文件夹放到你的 Agent 的 skills 目录：

- **DeepSeek Harness (DSH)**：`~/.dsh/skills/car4-f407-tuning/` 或项目内 `.dsh/skills/car4-f407-tuning/`
- **Claude Code**：`~/.claude/skills/car4-f407-tuning/` 或项目内 `.claude/skills/car4-f407-tuning/`
- 其他支持 Agent Skills 的工具：放进对应 skills 目录；或直接把 `SKILL.md` 及其 `references/` 交给 agent 阅读

解压 `car4-f407-tuning-v1.0.0.zip` 后应得到同名文件夹，里面是 `SKILL.md` 与 `references/`。

## 用法

在加载了 skill 的会话里直接说：

> 用 car4-f407-tuning 调车：只把第 5 档 Kp 改成 0.067

skill 会要求先确认工程根、读源码当前值；只改点名的参数；改完用 armcc + Keil 批处理两套构建验证。

## 注意

- 数值（`target/gain/kp/ki`、阈值、按键定时等）基于作者 2026-11-29 的工程基线；**换版本或重烧之前请以源码当前值为准**，文中注释可能滞后。
- 文中 `<Keil安装目录>` 与作者本机的工程基线路径是占位/示例，请按你的环境替换。
- 本仓库只包含经验文档，不包含 CAR4 的工程源码、固件或二进制。

## License

未指定许可证。若希望别人自由复用，可在 GitHub 仓库中添加 MIT / Apache-2.0 等 `LICENSE` 文件。
