# FunnyPet（暂定名）— Windows 本地轻量生活提示桌宠 MVP 设计文档

> 版本：v0.1 (MVP 设计定稿)  
> 目标平台：Windows 10 / Windows 11  
> 数据策略：Local-First（纯本地存储，无云端上传与社交内容审核风险）

---

## 1. 项目概述与设计理念

### 1.1 项目定位
**FunnyPet** 是一款常驻于 Windows 10/11 桌面的轻量级、纯本地化（Local-First）可爱小桌宠。  
与传统以“喝水提醒、久坐番茄钟、待办清单”为主的工具型桌面插件不同，FunnyPet 聚焦于**日常微小观察与轻量情绪陪伴**：它平时安静地待在屏幕角落发呆、做些小动作，偶尔冒出一个带着生活气息的小提示气泡（例如“拍下你身边的绿色”“描述一下今天的午饭”）；用户点击气泡即可弹出迷你卡片随手写两句话或拖入一张图片，桌宠会立刻用可爱的动作和短句给予回应，并将这条片段折成一颗“记忆玻璃珠”存进本地的**记忆罐子**里——在未来的某一天，它还会随机把旧纸条叼出来陪你重温。

### 1.2 核心设计原则
1. **纯本地、零隐私与合规负担**
   - 无账号体系、无服务端、无公开广场或云端内容分享，彻底规避用户上传敏感/不当言论带来的审核与合规压力。
   - 所有文字、图片附件与状态数据默认保存在用户本地磁盘，构建高安全感的私人桌面“小树洞”。
2. **零压力、反打卡焦虑**
   - 不设连续签到天数（Streak）、不设饥饿/生病/死亡惩罚、不强制要求每日完成指标。
   - 错过气泡或直接点“先收起”完全无负面反馈，桌宠依旧乖巧陪伴。
3. **轻陪伴、克制防打扰**
   - 气泡定时自动温和收回，不抢焦点、不弹模态强弹窗。
   - 自动识别全屏游戏/视频/演示模式并进入静默，支持自定义免打扰时段，常驻资源占用极低。
4. **可爱优先于“聪明”**
   - 回应不需要长篇大论或说教式“心理咨询”。一句有性格、带表情和动作的短句（15~35 字），比列 1/2/3 建议清单更有温度、更像真实小生物。

---

## 2. 核心闭环与桌宠状态机

### 2.1 MVP 核心体验闭环

```mermaid
flowchart LR
    A["日常待机 / 小动作"] --> B["偶尔冒出生活 tips 气泡"]
    B --> C["点击弹出迷你输入卡片（文字或拖图）"]
    C --> D["本地存储（SQLite + 压缩图片）"]
    D --> E["桌宠做动作并回一句可爱的话"]
    E --> F["收入记忆罐子（化作彩色玻璃珠）"]
    F --> G["未来某天随机叼出旧纸条重温"]
    G --> A
```

### 2.2 桌宠核心状态机

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> PlayfulAction : "随机计时触发小动作"
    PlayfulAction --> Idle : "动作播完（3-5秒）"

    Idle --> Sleep : "进入免打扰时段或全屏静默"
    Sleep --> Idle : "离开免打扰时段或用户双击唤醒"

    Idle --> Dragging : "鼠标左键按住拖拽"
    Dragging --> Idle : "松开鼠标并吸附/校验屏幕边界"

    Idle --> TipBubble : "调度器触发或用户主动戳桌宠"
    Idle --> RecallBubble : "满足回忆条件且命中随机抽卡"

    TipBubble --> Idle : "展示20-30秒无交互自动淡出 / 点击收起"
    RecallBubble --> Idle : "展示20-30秒无交互自动淡出 / 点击收起"

    TipBubble --> ComposerOpen : "点击气泡或开始记录"
    RecallBubble --> ComposerOpen : "点击追加当下感想"
    Idle --> ComposerOpen : "右键菜单/快捷键直接自由记一句"

    ComposerOpen --> Idle : "按Esc取消或关闭"
    ComposerOpen --> Reacting : "提交保存成功"

    Reacting --> Idle : "开心动作+回应气泡展示6-8秒结束"
```

### 2.3 状态流转与超时规则说明
| 状态 | 进入条件 | 核心表现 | 退出 / 超时回退 |
| :--- | :--- | :--- | :--- |
| `Idle` | 启动默认状态或其余状态结束 | 呼吸、眨眼等循环微动效 | 触发其他状态 |
| `PlayfulAction` | 每 45~120 秒随机触发 | 打哈欠、伸懒腰、晃耳朵、左右张望 | 动画结束（3~5 秒）自动回 `Idle` |
| `Sleep` | 到达免打扰时段 / 检测到全屏应用 / 手动开启专注勿扰 | 闭眼打盹、冒出 `Zzz` 符号 | 条件解除或用户双击唤醒回 `Idle` |
| `Dragging` | 鼠标左键长按桌宠拖动 | 切换为“被拎起/晃脚”动画 | 松手后保存新坐标并回 `Idle` |
| `TipBubble` | 调度器命中 / 双击或右键戳桌宠 | 切换“冒气泡期待”姿势，展示小 tip | **25 秒**无鼠标悬停或点击自动淡出回 `Idle`；悬停时暂停倒计时 |
| `RecallBubble` | 满足回忆门槛并命中随机抽卡（约 20%~30% 概率） | 切换“叼出旧纸条”姿势，展示历史片段 | **25 秒**无交互自动淡出回 `Idle`；点击可打开详情或追加感想 |
| `ComposerOpen` | 点击气泡、或从托盘/快捷键直接打开 | 桌宠旁弹出迷你输入卡片，保持关注姿态 | 提交进入 `Reacting`；`Esc` 或关闭按钮回 `Idle` |
| `Reacting` | 卡片提交并成功写入本地数据库 | 播放对应反馈动画（开心蹦跶/流口水/贴贴）并展示 1 句回复气泡 | 展示 **6~8 秒**后自动收起回到 `Idle` |

---

## 3. MVP 核心功能模块详细设计

### 3.1 桌宠形象与动作系统
- **美术技术选型建议**：MVP 阶段优先采用 **轻量 PNG 序列帧（Sprite Sheet，建议 2x 清晰度如 `256x256` 逻辑渲染尺寸）** 或 **SVG / Lottie 矢量动画**，避免引入重型 3D/Spine 运行时，保证低内存与资源制作可控。
- **MVP 必需的 8 组基础状态动画**：
  1. **待机呼吸 / 眨眼（`idle`）**：柔和起伏 + 周期性眨眼（2~4 秒/周期）。
  2. **随机小动作（`playful`）**：打哈欠、晃尾巴/耳朵、左顾右盼（至少准备 2~3 个随机片段轮播）。
  3. **打盹睡觉（`sleep`）**：趴下闭眼 + 缓缓浮现 `Zzz`。
  4. **冒气泡期待（`bubble_ask`）**：竖起耳朵/举起小纸条，眼睛亮晶晶等待点击。
  5. **被拖动 / 拎起（`dragging`）**：双脚悬空轻晃或小爪抱紧，松手有轻微弹性落地。
  6. **收到记录开心回应（`react_happy`）**：蹦跳、冒爱心/小星星、转圈。
  7. **吃货 / 好奇特定反应（`react_yummy` / `react_curious`）**：收到美食类记录时流口水或舔嘴巴；收到观察类记录时歪头看放大镜。
  8. **叼出旧纸条回忆（`recall`）**：嘴里叼着泛黄小纸条或从口袋里扒拉出玻璃珠。

### 3.2 生活小 Tips 引擎
- **6 大内置主题分类与示例文案（首版内置 60~100 条）**：

| 分类 Key | 中文分类 | 示例 Tips 文案 |
| :--- | :--- | :--- |
| `color_hunt` | 色彩观察 | “拍下你身边的一抹绿色吧，叶子、杯子还是便利贴都可以 🌱” / “找找看，现在视线里最明亮的颜色是什么？” |
| `meal_log` | 餐食美食 | “描述一下你今天的午饭！好吃吗，还是勉强凑合的一顿？🍱” / “现在手边有喝水或喝饮料吗？什么味道的？” |
| `sky_weather` | 窗外天气 | “抬头看一眼窗外，今天的天空和光线是什么脾气？☁️” / “猜猜外面的风吹在脸上会是什么温度？” |
| `micro_mood` | 微情绪 / 当下 | “如果给此刻的心情起一个天气预报，会是什么？🌦️” / “此时此刻脑海里闪过的第一个无厘头念头是什么？” |
| `desk_item` | 桌面小物 | “拍一张离你左手最近的小物件，今天它陪你营业了多久？🖱️” / “书桌或包里有没有什么买来很久但一直喜欢的小东西？” |
| `mini_break` | 短暂放松 | “伸个懒腰，把肩膀放下来！顺便说说今晚想怎么奖励自己～” / “闭眼听 10 秒钟周围的声音，最清晰的是哪一个？” |

- **时段感知调度策略**：
  - **上午（08:30–11:30）**：提高 `sky_weather`、`color_hunt`、`mini_break` 权重。
  - **午间（11:30–14:00）**：显著提高 `meal_log` 权重，触发“午饭吃什么”类提示。
  - **下午（14:00–18:30）**：均衡推送 `color_hunt`、`desk_item`、`mini_break`（防下午茶犯困）。
  - **晚间（18:30–23:00）**：提高 `micro_mood`、`meal_log` 权重，语气更柔和舒缓。
  - **免打扰时段（默认 23:00–08:30）**：不主动弹气泡，进入 `Sleep` 状态（仅用户手动双击可唤醒）。
- **防重复与气泡轻交互**：
  - 优先抽取最近 14 天内未展示过的 tip；支持记录用户“跳过”偏好。
  - 气泡右上角/底部提供轻量小按钮：`换一条`（立即切下一条同/跨类 tip）与 `先收起`（直接回 `Idle`，绝不记为失败）。
  - 用户随时可通过**双击桌宠**或**右键菜单 -> “给点小灵感”**主动要一条 tip。

### 3.3 迷你输入卡片（Quick Composer）
- **定位与尺寸**：宽度约 `300~340px`，高度自适应（约 `220~360px`），紧贴桌宠上方或侧边弹出（自动避开屏幕边缘），呈现为圆润的“小便利贴”浮层。
- **卡片结构**：
  1. **顶部 Tip 引用区**：展示本次触发的小提示内容与主题小图标；若是自由记录，则显示“随时记一句此刻的想法 ✨”（支持点击切换为随机 tip）。
  2. **中部文本输入区**：自动聚焦的多行文本框，placeholder 温和提示（如“写一两句话就够了…”），不设最小字数限制，**允许纯发图不写字**。
  3. **底部工具与插图区**：支持最多附带 **1~3 张**图片，提供 3 种极简插图方式：
     - **拖拽图片**：直接将桌面/文件夹的 JPG/PNG/WebP 图片拖入卡片。
     - **剪贴板粘贴**：使用截图工具（如 `Win+Shift+S`）后直接在输入框按 `Ctrl+V` 贴图。
     - **文件选择器**：点击图片小图标打开本地文件选择框。
  4. **操作与快捷键**：
     - `Ctrl + Enter`：提交并投进记忆罐子。
     - `Esc`：关闭收起（若输入框有未保存内容，做轻量二次确认或自动保留草稿至下次打开）。

### 3.4 小 Bot 回应系统（双层架构，MVP 离线优先）
为了实现“无需联网、零成本、零维护即可有温度地接话”，同时保留未来扩展能力，采用**抽象接口 + 双层引擎**设计：

#### MVP 默认层：100% 离线本地回应引擎
1. **输入特征提取**：结合 `tip 所属分类` + `本地轻量关键词/情绪词典` + `当前时段` + `是否附带图片`。
2. **规则匹配优先级**：
   - 第一优先：**具体关键词命中**（如出现“火锅/奶茶/烤肉/面/米饭”→ 触发吃货开心回复；出现“累/困/加班/烦/难受”→ 触发温柔抱抱/递热茶回复；出现“猫/狗/花/绿/太阳/雨”→ 触发好奇/赞叹回复）。
   - 第二优先：**附带图片命中**（用户发了照片但文字很少时，夸赞视角或表达“收下这张小照片啦”）。
   - 第三优先：**Tip 分类 + 时段兜底模板库**（每个分类准备 15~25 条口语化短句，轮换抽取避免近期重复）。
3. **输出结构**：返回 `{ replyText: string, reactionAnim: AnimationKey }`，同时驱动气泡文字与桌宠动作。
4. **人设与文案红线**：
   - 回复长度严格控制在 **15~35 个汉字**（最多 1~2 句话 + 1 个轻量 emoji）。
   - **禁止**说教、大道理、心理咨询式剖析（如“我理解你的焦虑，建议你尝试以下三点…”）。
   - 保持“桌面小生物”视角：会馋、会犯困、会好奇、会替你把小纸条收好。

#### 可选扩展层（v1.1 预留 `Responder` 接口）
- 定义统一前端/Rust 接口 `generateReply(context: MemoryContext): Promise<BotReply>`。
- 未来允许用户在设置中自愿填写本地 Ollama 地址（如 `http://localhost:11434`）或自带 API Key（BYOK），System Prompt 严格约束字数（≤ 40 字）与人设，**超时（> 4 秒）或断网时自动无缝降级回离线引擎**。

### 3.5 记忆罐子（Memory Jar）与“随机叼出重温”
- **记忆罐子主界面**：
  - **视觉化呈现**：顶部或左侧为一个可爱的透明玻璃罐，每保存一条记录，就生成一颗带有主题颜色与微弱光泽的小玻璃珠（或折纸星星）落入罐中；同时提供清爽的时间轴/卡片流列表视图方便浏览。
  - **核心交互**：
    - **摇一摇抽一颗**：点击“摇摇罐子”按钮，玻璃珠晃动并随机弹出一张历史记忆卡片。
    - **筛选与检索**：按主题分类标签、月份、关键词、“仅看带图”筛选。
    - **详情与编辑**：点击查看完整文字、高清本地大图、当时触发的 tip 以及桌宠当时的那句回应；支持补写“后来的感想”、编辑或软删除（放回回收站/彻底删除）。
    - **本地导出备份**：一键导出选定范围或全部记忆为 `.md`（Markdown 文件夹 + 图片附件，方便导入 Obsidian 等笔记工具）或 `.json` 归档包。
- **主动重温机制（Recall）**：
  - **触发门槛**：本地有效记录数 `>= 5` 条，且存在至少 1 条距今 `>= 7` 天的记录。
  - **抽取策略**：每次调度器准备冒气泡时，有 **20%~30%** 的概率从 `TipBubble` 切换为 `RecallBubble`（优先抽取 7 天前、30 天前、去年同月或近期最少被重温的记录）。
  - **防打扰去重**：通过记录 `recalled_count` 与 `last_recalled_at`，同一条记录至少间隔 14 天才会再次被叼出。
  - **桌宠展示文案示例**：*“翻罐子时摸到一张 12 天前的纸条：‘拍到了楼下发芽的小树’——现在它又长高了吗？”*

### 3.6 Windows 系统托盘与防打扰设计
- **系统托盘菜单（Tray Icon）**：
  - 召唤 / 隐藏桌宠
  - 立刻要一条小提示（Tip）
  - 自由记一句（直接打开输入卡片）
  - 打开记忆罐子
  - 专注勿扰开关（勾选态：暂停气泡与动作并进入睡眠）
  - 设置 / 打开本地数据目录
  - 退出程序
- **防打扰机制**：
  1. **全屏自动静默**：轮询或检测 Windows 处于全屏游戏、全屏视频播放、PPT 演示模式时，自动挂起气泡推送并切换桌宠静默状态（可选自动隐藏）。
  2. **自定义免打扰时段**：默认 `23:00 - 08:30`，支持用户自由修改起止时间。
  3. **推送频率档位**：
     - **极简安静**：每 4~5 小时 1 次（或每天最多 2 次）
     - **默认日常**：每 2~3 小时 1 次（每天上限可配，如 4 次）
     - **高频陪伴**：每 45~90 分钟 1 次
     - **仅手动触发**：永不主动冒气泡，完全由用户双击/托盘召唤

---

## 4. 本地数据存储与数据库设计

### 4.1 本地目录结构规范
默认存储路径为 `%APPDATA%\FunnyPet\`（预留启动参数或同级 `portable.flag` 切换为软件同目录便携模式）：

```text
%APPDATA%\FunnyPet\
├── memory.db                 # SQLite 主数据库（WAL 模式）
├── attachments\              # 本地图片附件目录（按年月分片）
│   └── 2026\
│       └── 12\
│           └── 8f3c...a1.webp
├── backups\                  # 用户手动导出或定期自动备份的 JSON/SQLite 快照
└── logs\                     # 轻量本地运行日志（仅错误与异常排查，不记录用户输入内容）
```

> **图片存储优化**：用户拖入或粘贴的图片在落盘前统一在本地转码压缩为 **WebP**（或保留动态图 GIF），长边限制在 `1600px` 以内、质量约 `82%`，既保证罐子大图清晰度，又避免高像素手机原图迅速撑爆磁盘。

### 4.2 SQLite 数据库表结构（DDL）

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

-- 1. 生活小 Tips 题库表（内置 + 用户自定义）
CREATE TABLE IF NOT EXISTS tips (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    code            TEXT UNIQUE,                      -- 内置唯一标识，如 'color_green_01'；自定义可为空
    category        TEXT NOT NULL,                    -- color_hunt | meal_log | sky_weather | micro_mood | desk_item | mini_break | custom
    content         TEXT NOT NULL,                    -- 提示文案
    time_slot       TEXT NOT NULL DEFAULT 'any',      -- any | morning | noon | afternoon | evening
    is_builtin      INTEGER NOT NULL DEFAULT 1,       -- 1=内置, 0=用户自建
    is_enabled      INTEGER NOT NULL DEFAULT 1,       -- 1=启用, 0=停用
    shown_count     INTEGER NOT NULL DEFAULT 0,
    last_shown_at   TEXT,                             -- ISO-8601 UTC/本地时间戳
    created_at      TEXT NOT NULL DEFAULT (datetime('now', 'localtime'))
);

-- 2. 用户记忆记录表（核心表）
CREATE TABLE IF NOT EXISTS memories (
    id              TEXT PRIMARY KEY,                 -- UUID v4
    tip_id          INTEGER,                          -- 关联 tips.id，自由记录则为 NULL
    tip_snapshot    TEXT,                             -- 当时展示的 tip 文案快照（防题库改动导致历史丢失上下文）
    category        TEXT NOT NULL DEFAULT 'free',     -- 继承 tip 分类或 'free'
    content         TEXT NOT NULL DEFAULT '',         -- 用户写下的想法（可为空，仅发图时允许）
    image_paths     TEXT NOT NULL DEFAULT '[]',       -- JSON 数组，存相对路径如 ["attachments/2026/12/xxx.webp"]
    bot_reply       TEXT NOT NULL DEFAULT '',         -- 桌宠当时给出的一句回应
    bot_reaction    TEXT NOT NULL DEFAULT 'react_happy', -- 当时触发的动作 key
    jar_color       TEXT NOT NULL DEFAULT '#A8E6CF',  -- 记忆罐子中对应的玻璃珠颜色
    follow_up_note  TEXT NOT NULL DEFAULT '',         -- 重温或后续编辑时追加的一句感想
    recalled_count  INTEGER NOT NULL DEFAULT 0,       -- 被桌宠叼出重温的次数
    last_recalled_at TEXT,                            -- 上次被叼出重温时间
    is_deleted      INTEGER NOT NULL DEFAULT 0,       -- 软删除标记：0=正常, 1=已删
    created_at      TEXT NOT NULL DEFAULT (datetime('now', 'localtime')),
    updated_at      TEXT NOT NULL DEFAULT (datetime('now', 'localtime')),
    FOREIGN KEY (tip_id) REFERENCES tips(id) ON DELETE SET NULL
);

CREATE INDEX IF NOT EXISTS idx_memories_active_created
    ON memories(is_deleted, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_memories_recall
    ON memories(is_deleted, recalled_count, last_recalled_at);

-- 3. 桌宠状态与成长/收藏元数据表（单行记录 id=1）
CREATE TABLE IF NOT EXISTS pet_state (
    id              INTEGER PRIMARY KEY CHECK (id = 1),
    nickname        TEXT NOT NULL DEFAULT '团子',
    skin_id         TEXT NOT NULL DEFAULT 'default',
    pos_x           REAL NOT NULL DEFAULT -1,         -- -1 表示首次启动使用主屏右下角安全默认位
    pos_y           REAL NOT NULL DEFAULT -1,
    scale           REAL NOT NULL DEFAULT 1.0,        -- 桌宠显示缩放（如 0.8 / 1.0 / 1.25）
    total_memories  INTEGER NOT NULL DEFAULT 0,
    unlocked_items  TEXT NOT NULL DEFAULT '[]',       -- JSON 数组，预留解锁小屋装饰/徽章
    updated_at      TEXT NOT NULL DEFAULT (datetime('now', 'localtime'))
);

-- 4. 用户偏好设置表（KV 配置）
CREATE TABLE IF NOT EXISTS settings (
    key             TEXT PRIMARY KEY,
    value           TEXT NOT NULL,                    -- JSON 字符串或标量文本
    updated_at      TEXT NOT NULL DEFAULT (datetime('now', 'localtime'))
);
```

---

## 5. Windows 平台技术栈选型与系统架构

### 5.1 技术选型对比与决策

| 评估维度 | **Tauri 2 (Rust + React/TS)** ✅推荐 | Electron (Node + React) | Python (PySide6 / Qt) | C# (WPF / .NET 8) |
| :--- | :--- | :--- | :--- | :--- |
| **安装包体积** | **极小（约 5~12 MB）**，复用 Win10/11 自带 WebView2 | 较大（约 90~140 MB，需打包 Chromium） | 中大（约 40~80 MB） | 较小~中等（框架依赖约 10MB，独立部署约 60MB） |
| **常驻内存占用** | **低（桌宠窗口约 40~80 MB）** | 较高（单窗口常驻约 150~250 MB） | 低（约 30~60 MB） | 极低（约 25~50 MB） |
| **透明窗与可爱动效** | **极佳**（CSS 动画、Canvas/Lottie、罐子物理摇晃用前端库极易出效果） | 极佳 | 一般（QML/QPainter 做复杂手帐罐子动效开发成本高） | 良好（XAML 动效可以做，但审美微调效率不如 Web 前端） |
| **Windows 系统集成** | **强**（Rust 直接调 Win32 API 处理全屏检测、鼠标穿透、托盘、文件压缩） | 中（底层 API 常需 C++ N-API 或外部依赖） | 中（需 `pywin32` / `ctypes`） | **最强**（原生 Win32/P/Invoke 生态成熟） |
| **开发效率与生态** | **高**（前端生态丰富 + Rust 保证稳定性与低功耗） | 高 | 中 | 中（适合重度原生桌面软件） |

**最终推荐方案**：**Tauri 2 + React + TypeScript + SQLite（Rust `rusqlite` 或 `tauri-plugin-sql` + `image` crate）**。  
理由：桌宠常驻桌面最忌讳“吃内存、安装包臃肿”，而记忆罐子与迷你便利贴又非常依赖精致的 UI 微交互与动效。Tauri 2 利用 Windows 10/11 原生自带的 Edge WebView2，同时兼顾了**前端极致的视觉表现力**与**Rust 原生级低内存和 Win32 系统控制能力**。

### 5.2 系统整体架构图

```mermaid
flowchart TD
    subgraph UI["前端视图层（WebView2 多窗口）"]
        W1["pet-window（透明置顶桌宠与气泡）"]
        W2["composer-window（迷你输入卡片浮层）"]
        W3["jar-window（记忆罐子与设置界面）"]
    end

    subgraph IPC["Tauri 2 通信桥（Commands & Events）"]
        CMD["Invoke Commands（写记录 / 抽提示 / 导出）"]
        EVT["Global Events（状态同步 / 定时气泡触发）"]
    end

    subgraph Core["Rust 后端核心层"]
        S1["Scheduler 服务（定时 + 时段感知 + Recall 抽卡）"]
        S2["Responder 引擎（本地关键词/情绪匹配 + 模板库）"]
        S3["Storage 服务（SQLite 读写 + WebP 图片压缩落盘）"]
        S4["Win32 平台适配层（全屏检测 / 鼠标穿透 / 屏幕边界 / 托盘）"]
    end

    subgraph OS["Windows 10/11 本地环境"]
        DB["memory.db & attachments"]
        WIN["Win32 API & System Tray & Autostart"]
    end

    W1 <--> CMD
    W2 <--> CMD
    W3 <--> CMD
    EVT --> W1
    EVT --> W2

    CMD --> S1
    CMD --> S2
    CMD --> S3
    CMD --> S4

    S1 --> S2
    S1 --> S4
    S3 --> DB
    S4 --> WIN
```

### 5.3 多窗口职责划分
将常驻窗口与重型浏览窗口拆开，确保平时待机内存最低：
1. **`pet-window`（常驻轻量窗）**
   - 属性：`transparent: true`、`decorations: false`、`alwaysOnTop: true`、`skipTaskbar: true`、尺寸约 `320x320`（足够同时容纳桌宠本体与上方/侧边弹出的小气泡）。
   - 职责：只渲染桌宠序列帧/矢量动画与轻量提示/回应气泡。
2. **`composer-window`（按需浮层窗）**
   - 属性：无边框、置顶、带柔和阴影与圆角背景、`skipTaskbar: true`；平时隐藏（或按需创建），打开时根据 `pet-window` 坐标与当前屏幕安全边界智能定位在桌宠上方或左/右侧。
   - 职责：承载输入文本、图片拖拽/粘贴预览、提交快捷键响应。
3. **`jar-window`（按需主窗）**
   - 属性：常规带圆角自定义标题栏窗口，在任务栏显示；**用户关闭时直接销毁 WebView 实例**，彻底释放罐子渲染（如 Canvas/物理摇晃）所占用的内存。
   - 职责：记忆罐子可视化、摇一摇抽卡、历史记录检索编辑、本地导入/导出、设置项配置。

### 5.4 Windows 关键技术实现细节与坑点
1. **透明窗口鼠标穿透（Click-through）**
   - **痛点**：`pet-window` 为了给气泡留空间，透明画布会比桌宠本体大一圈，若不处理透明区域穿透，会挡住用户点击桌宠背后的桌面图标或浏览器按钮。
   - **解决方案**：Rust 侧通过 Tauri 的 `window.set_ignore_cursor_events(true)` 默认开启穿透；同时开启轻量高频（如 `30~50ms`）光标位置检测（`GetCursorPos`），当鼠标坐标落入“桌宠本体包围盒”或“当前可见气泡包围盒”内时动态关闭穿透（`false`），离开后立即恢复穿透（`true`）。注意保留拖拽期间强制不穿透锁。
2. **Windows 全屏应用自动勿扰检测**
   - **实现方式**：Rust 调用 Win32 Shell API `SHQueryUserNotificationState`（`windows` crate）。当返回值为 `QUNS_BUSY`、`QUNS_RUNNING_D3D_FULL_SCREEN`（全屏游戏）或 `QUNS_PRESENTATION_MODE`（演示模式）时，调度器自动跳过本次冒泡并让桌宠进入 `Sleep` 状态，同时可配置“全屏时暂时隐藏桌宠”。
3. **多显示器与 DPI 缩放（100% / 125% / 150% / 200%）**
   - **痛点**：双屏拔掉副屏或切换缩放比例后，上次保存的 `(pos_x, pos_y)` 可能导致桌宠飘到屏幕外不可见。
   - **解决方案**：统一使用**逻辑像素/物理像素边界校验**；每次启动或显示器变更事件触发时，读取当前所有显示器可用工作区（Work Area，排除任务栏），若保存坐标不在任何显示器可视范围内，自动复位到主显示器右下角安全区（如距右边 40px、距任务栏上方 20px）。
4. **剪贴板图片与拖拽安全处理**
   - 处理 `Ctrl+V` 时兼容文件列表（`CF_HDROP`）与截图位图流（`CF_DIB` / PNG 流），统一经 Rust `image` crate 解码并重编码为 WebP 存入 `attachments/YYYY/MM/`，**禁止直接引用用户原路径**（防止用户清理桌面原图后回忆卡片裂图）。
5. **开机自启与系统托盘**
   - 使用 Tauri 官方插件 `tauri-plugin-autostart`（写入 Windows 注册表当前用户启动项 `HKCU\...\Run`）与原生托盘菜单，支持用户一键开关开机自启。

---

## 6. MVP 非目标（明确边界，防止范围蔓延）

为了保证第一版能够快速落地、稳定可用，以下功能**明确不纳入 MVP 范围**：
- ❌ **账号登录、云同步与在线社区**：不做任何服务端、公开动态广场、好友系统或内容审核后台。
- ❌ **重度数值养成系统**：不做饥饿值、口渴值、生病掉血、金币商城或断签惩罚机制。
- ❌ **全屏物理爬墙/跨窗口寻路**：不做桌宠满屏幕乱跑、爬任务栏/浏览器边框等高复杂度碰撞检测（保留在原地及附近拖拽定位即可）。
- ❌ **跨平台同步发布**：首版专注打磨 Windows 10/11 的透明穿透、托盘与全屏检测体验，macOS / Linux 留待架构稳定后扩展。
- ❌ **内置官方付费 AI 对话**：MVP 不接付费云端大模型、不搞 Token 计费与长对话聊天窗口。

---

## 7. 分阶段开发里程碑（Roadmap）

### M1：桌宠桌面外壳跑通（可站住、可拖动、不挡鼠标）
- 初始化 Tauri 2 + React + TypeScript 项目骨架。
- 实现 `pet-window` 透明无边框置顶窗口 + Rust 鼠标穿透动态命中切换。
- 实现左键拖拽、双屏/DPI 边界防丢失复位、系统托盘基础菜单。
- 接入 8 组基础状态占位/正式动画与状态机切换逻辑。

### M2：核心“冒泡 → 记录 → 回应”闭环
- 完成 SQLite 初始化与 4 张核心表迁移脚本。
- 整理录入 60~100 条高质感中文生活 Tips 题库，并实现时段权重调度器。
- 完成 `composer-window` 迷你输入卡片：文本输入、拖拽/粘贴/选图、WebP 本地压缩存储、`Ctrl+Enter` / `Esc` 快捷键。
- 完成 100% 离线本地小 Bot 回应引擎（关键词+分类+时段匹配）及 `Reacting` 反馈闭环。

### M3：记忆罐子、重温机制与 Windows 打磨
- 完成 `jar-window` 记忆罐子界面：玻璃珠落罐动效、摇一摇随机抽卡、筛选/详情/编辑删除、Markdown/JSON 本地导出。
- 上线旧纸条随机叼出重温（`RecallBubble`）与去重冷却机制。
- 接入 Windows 全屏应用检测自动勿扰、免打扰时段、开机自启与 `.msi` / NSIS `.exe` 安装包构建。

### M4（v1.1 延伸方向）
- **主题小彩蛋装饰**：累计记录特定主题解锁桌宠小摆件（例如记够 5 次“拍绿色”，窝边长出一盆小绿植 🌱）。
- **本地回忆小票/手帐图生成**：纯前端 Canvas 一键导出今日/本月记忆长图，供用户自行保存或发朋友圈。
- **可选 AI 扩展层**：允许高级用户在设置里自填本地 Ollama 或自带 API Key，赋予桌宠个性化记忆回应。
- **自定义 Tips 题库导入**：支持用户导入自己喜欢的每日小问题清单。

---

## 8. 待拍板的开放问题

在正式初始化工程代码前，建议先确认以下 3 个小问题：

1. **桌宠形象与美术风格偏好**
   - 首版更倾向哪种画风？（例如：**A. 软萌手绘团子/小动物**、**B. 复古像素风（Pixel Art）**、**C. 极简几何/表情符号生物**），以及暂时想叫它什么名字？
2. **技术栈确认**
   - 是否确认采用 **Tauri 2 + React/TypeScript + SQLite**（兼顾小体积与动效）？如果开发者本人更熟悉 Python（PySide6）或 C#（WPF），也可以在开工前调整底座。
3. **小 Bot 性格基调**
   - 希望这只桌宠平时说话偏向哪种可爱人设？（例如：**贪吃懒洋洋型**、**元气好奇宝宝型**、还是**温柔安静树洞型**）——这会直接决定内置 60~100 条 Tips 与回应词库的语感。
