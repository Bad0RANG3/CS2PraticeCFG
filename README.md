# 🎮 CS2 跑图练习配置（CS2 Practice CFG）

[![CS2](https://img.shields.io/badge/CS2-Counter%20Strike%202-orange)](https://www.counter-strike.net/)
[![Version](https://img.shields.io/badge/version-2.0.3-blue)](CHANGELOG.md)
[![Author](https://img.shields.io/badge/author-Bad0RANG3-9cf)](https://space.bilibili.com/482966540)

一套开箱即用的 **CS2 离线跑图 / 道具练习配置**：一键初始化练习房参数、投掷物轨迹与落点预览、15 张地图出生点传送、20 种刀型循环切换，以及 7 张主流地图的内置道具指南（Annotations）。

📖 **English**: [README_EN.md](README_EN.md) ・ 📜 **更新日志**: [CHANGELOG.md](CHANGELOG.md)

---

## 📦 安装与快速开始

### 1. 安装文件

1. 在 Steam 库中右键 **Counter-Strike 2** → **管理** → **浏览本地文件**
2. 进入 `game\csgo\` 目录：
   - 将本仓库 `game\csgo\cfg\` 下的**全部内容**（包含 `spawn` 子目录）复制到 `game\csgo\cfg\`
   - （可选）将本仓库 `game\csgo\annotations\` 复制到 `game\csgo\`，获得内置的 7 张地图道具指南

### 2. 开始跑图

1. 启动 CS2，通过 **开始游戏 → 练习** 创建离线练习房（如需使用地图指南，请勾选左侧「**加载地图指南**」）
2. 打开控制台（`~`），输入：
   ```cfg
   exec PT
   ```
3. 按需输入功能命令启用对应快捷键，或随时输入 `showmenu` 查看菜单
4. 练习结束后输入 `default` 恢复竞技模式参数

> 💡 **小技巧**：可以把 `exec PT` 绑定到任意按键方便一键加载，例如 `bind F10 "exec PT"`。

---

## ✨ 功能一览

| 功能 | 说明 | 启用方式 |
| --- | --- | --- |
| 🔫 无限备弹 | 备弹无限（`sv_infinite_ammo 2`，需换弹；如需免换弹可改为 `1`） | 加载 `PT` 自动生效 |
| 🧨 无限道具与轨迹 | 投掷物携带上限 5 个、开启落点预览窗口与 8 秒轨迹 | 加载 `PT` 自动生效 |
| 🎯 子弹落点显示 | 显示服务器子弹命中判定箱（`sv_showimpacts 1`） | 加载 `PT` 自动生效 |
| ⏱ 无限回合与秒复活 | 回合 60 分钟、关闭胜利条件、阵亡 1 秒复活、自动回血 | 加载 `PT` 自动生效 |
| 🪢 重投 / 清空道具 | 一键重投上一次道具 / 一键清空场上所有烟火闪雷 | `AG` / `QC` |
| 🦅 飞天穿墙 | 开关 `noclip` 自由探图 | `CQ` |
| 👁 视野放大 | 动态切换 FOV，方便找细小瞄点 | `FOV` |
| 🔪 20 种刀型循环 | 一键循环生成 20 种刀型 | `HD` 或 `dao` |
| 🤖 BOT 控制 | 踢出 / 添加 / 准心放置 / 站蹲切换 / 动作模仿 | `BOT` |
| 🛡 一键补甲 | 补满全甲 | `BJ` |
| 🏁 出生点传送 | 支持 15 张地图的 CT / T 出生点传送 | `spawn` |
| 🗺 地图指南 | 内置 7 张竞技地图的烟点/道具标注 | 游戏内 UI「加载地图指南」 |
| 🔄 恢复竞技参数 | 一键还原官方竞技房间设置 | `default` |

---

## ⌨️ 按键绑定与控制台命令

> ⚠️ **按需绑键设计**：执行 `exec PT` 时**不会**直接改动你的键位，只有在控制台输入对应的启用命令后，才会绑定相应按键。

| 启用命令 | 绑定按键 | 功能说明 |
| --- | --- | --- |
| `BJ` | `F1` | 补满护甲 |
| `HD` | `F2` | 循环生成 20 种刀型（也可直接输入 `dao` 手动切换） |
| `BOT` | `F5` / `F6` / `F7` / `F8` / `F9` | 移除全部 / 添加随机 / 准心放置 / 切换站蹲 / 开关动作模仿 |
| `FOV` | `V` | 放大视野（再按恢复） |
| `CQ` | `C` | 穿墙模式（`noclip`） |
| `AG` | `,` | 重新投掷上一次道具 |
| `QC` | `.` | 清空场上所有投掷物及特效 |

**其他常用命令：**

| 命令 | 说明 |
| --- | --- |
| `spawn` | 启用出生点传送系统并打印地图对照表 |
| `showmenu` | 随时在控制台重新打印功能菜单 |
| `unbindbindings` | 一键清除本配置绑定的全部按键 |
| `default` | 恢复官方竞技模式参数并重启房间 |

---

## 🏁 出生点传送系统

控制台三步操作：

```text
spawn       # 1. 启用出生点系统
dust2       # 2. 加载目标地图的出生点
CT1 / T3    # 3. 传送到对应编号出生点（CT1~CT15 / T1~T15）
```

**已内置 15 张地图：**

| 命令 | 地图 | 命令 | 地图 | 命令 | 地图 |
| --- | --- | --- | --- | --- | --- |
| `dust2` | 炙热沙城 II | `anubis` | 阿努比斯 | `italy` | 意大利小镇 |
| `inferno` | 炼狱小镇 | `overpass` | 死亡游乐园 | `pool_day` | 泳池日 |
| `mirage` | 荒漠迷城 | `train` | 列车停放站 | `shoots` | 射击练习 |
| `ancient` | 远古遗迹 | `cache` | 死城之谜 | `baggage` | 行李仓库 |
| `nuke` | 核子危机 | `office` | 办公室 | `vertigo` | 殒命大厦 |

> 每张地图的实际出生点数量会在加载时提示；输入超出该图数量的编号只会给出提示，不会报错。

---

## 🗺️ 地图指南（Annotations）

内置 7 张主流地图的本地标注数据：**Dust II、Inferno、Mirage、Nuke、Ancient、Anubis、Overpass**，文件位于 `game/csgo/annotations/local/<地图名>/`（详见 [annotations/README.md](annotations/README.md)）。

- **使用方法**：通过 **开始游戏 → 练习** 建房并勾选左侧「**加载地图指南**」，进图后在游戏内菜单的「地图指南」中直接选择本地标注，或订阅创意工坊指南。
- **权限解锁**：`PT.cfg` 已内置 `sv_allow_annotations_access_level 2`、`sv_annotation_limits_max_rounds_per_half -1` 与 `annotation_auto_load 1`，在练习模式下可完整加载全部节点。
- **说明**：新版 CS2 的控制台 `annotation_load` 指令已无法直接加载本地文件，因此本配置自 v2.0.3 起移除了原有的 `guide` / `guides_menu.cfg`，统一使用游戏内 UI 加载。

---

## 🛠️ 自定义说明

- **修改按键**：直接编辑 `game/csgo/cfg/PT.cfg` 中对应别名的 `bind` 行（注意不要在 `alias "..." "..."` 内嵌套双引号，带空格的指令请沿用现有的 `_xxx` 辅助别名写法）。
- **自定义刀型**：编辑 `game/csgo/cfg/knife.cfg`，文件顶部附有全部 20 种刀型的 ID 对照表。
- **调整练习参数**：所有服务器参数集中在 `PT.cfg` 的「练习模式服务器参数」区块，均有中文注释。
- **新增地图出生点**：复制 `spawn/` 下任一地图文件，用 `getpos_exact` 获取坐标替换，并在 `spawn/spawn.cfg` 中添加一行别名即可。
- **新增地图指南**：将标注文件放入 `game/csgo/annotations/local/<地图名>/<地图名>.txt`，即可在游戏内 UI 菜单中选用。

---

## ❓ 常见问题

**Q：加载后部分指令不生效？**
确认当前处于离线练习房或本地服务器，穿墙、刷刀、传送等指令需要 `sv_cheats 1`（`PT.cfg` 会自动开启）。

**Q：按 `F1`~`F9`、`V`、`C`、`,`、`.` 没反应？**
本配置采用按需绑键，需要先在控制台输入对应的启用命令（如 `BOT`、`HD`、`CQ`、`QC`）才会绑定。

**Q：按键和个人习惯冲突了怎么办？**
在控制台输入 `unbindbindings` 一键解绑本配置的全部按键，再按需修改 `PT.cfg`。

**Q：地图指南只显示 30 个节点或看不到？**
竞技 / 回防模式对地图指南有 30 节点与前 5 回合的硬性限制；请使用 **开始游戏 → 练习** 建房，勾选左侧「加载地图指南」并在 UI 菜单中选择指南。

---

## 📁 目录结构

```text
CS2PraticeCFG/
├── README.md                     # 中文文档
├── README_EN.md                  # English documentation
├── CHANGELOG.md                  # 更新日志
├── annotations/README.md         # 地图指南说明与创意工坊链接
└── game/csgo/
    ├── cfg/                      # 复制到 game\csgo\cfg\
    │   ├── PT.cfg                # 主配置入口（功能别名 + 练习参数）
    │   ├── knife.cfg             # 刀型循环模块（PT 自动加载）
    │   ├── Default.cfg           # 恢复竞技模式参数（default 命令）
    │   ├── showmenu.cfg          # 功能菜单显示
    │   ├── QC.cfg                # 清空投掷物（绑定 [.]）
    │   └── spawn/                # 出生点传送系统
    │       ├── spawn.cfg         # 地图别名与对照表
    │       ├── init_spawns.cfg   # 占位初始化（自动加载）
    │       └── <地图>.cfg        # 15 张地图的出生点坐标
    └── annotations/              # 复制到 game\csgo\
        ├── rgb.txt               # 标注颜色定义
        └── local/<地图>/         # 7 张地图的本地标注文件（KV3）
```

---

## 🔗 相关链接

- 👤 [Bad0RANG3 的 B站主页](https://space.bilibili.com/482966540)
- 🐙 [GitHub 主页](https://github.com/Bad0RANG3)
- ⚙️ [更多游戏设置（Settings.gg）](https://settings.gg/Bad0RANG3)

觉得有帮助的话欢迎点个 ⭐！
