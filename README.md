<div align="center">

# 文化宫 AI 课程 · 配套技能库

**把课堂里打磨好的 AI 工作流，直接装进你的桌面端 AI 客户端**

![skills](https://img.shields.io/badge/skills-1-185FA5) ![version](https://img.shields.io/badge/jimeng--image--workshop-v4.0-534AB7) ![model](https://img.shields.io/badge/适配-即梦%20Seedream%205.5-0F6E56) ![format](https://img.shields.io/badge/标准-Agent%20Skills%20(SKILL.md)-4A5568)

</div>

> 徐州市文化宫线下课《从想法到作品：AI 创作实战课》官方配套仓库。  
> 这里放的不是静态讲义，而是**装进 AI 客户端后就能直接提升出图与创作水准**的可复用技能包。

---

## 收录技能

| 技能 | 定位 | 最新版本 | 目录 |
|---|---|---|---|
| **即梦图像工坊**<br>`jimeng-image-workshop` | 适配 **即梦 5.5（Seedream 5.5）** 的中文生图提示词助手：把一句话或参考图变成可直接复制出图的结构化提示词，只给提示词与简短操作指引，**不直接生图、不调 API、不需要密钥** | **v4.0** | [skills/jimeng-image-workshop](skills/jimeng-image-workshop) |

---

## `jimeng-image-workshop v4.0` 核心亮点（全面适配即梦 5.5）

本次 v4.0 完整吸收《即梦 Seedream 5.5 官方用户手册》的写词工艺与新能力，在保持**零基础极简交互（信息够直接出词，缺项最多问一轮）**的基础上实现四大跃升：

| 能力维度 | v4.0 带来的实际提升 |
|---|---|
| **先定骨架，出图更稳** | 全面切换为即梦 5.5 官方四大能力句式与九条《Prompt 指导》——先定图种、比例与版面分区，再填具象光影与材质，告别抽象词堆砌与外来参数 |
| **原生 RGBA 透明素材** | 自动注入官方四类触发词（`透明背景` / `PNG 透明底` / `无背景` / `alpha 通道`），支持直接生成全透贴纸与玻璃/水珠/烟雾等**半透明免抠素材** |
| **复杂图文一图直出** | 放开旧字数与长图限制，默认支持 **信息图 Infographic、单页 PPT 视觉页、个人简历、电商拼接详情页长图、小红书复刻排版** 一图直出，逐字双引号分层级 |
| **多轮精准编辑与 13 大场景** | 支持 **红圈/框选/数字标注改图、动作草图与色卡配色迁移、连续多轮自包含微调**；覆盖美颜换妆、试穿试戴、OOTD 贴纸、品牌 VI、包装多视图、UI 图标、影视游戏概念等 13 大高频场景，内置官方 **22 个风格词 + 18 组美学组合词** |

---

## 快速安装

### 方式一：发一段话给你的 AI 自动装（推荐）

复制下面整段发给你的桌面端 AI 客户端（WorkBuddy / CodeBuddy / Claude Code / Cursor / Codex / Antigravity 等），它会自动完成下载与放置：

```text
请帮我安装一个技能。
仓库：https://github.com/Gaozhizheng/wenhuagong-ai-course
步骤：
1. 把仓库下载到本地（clone 或下载 ZIP 均可）
2. 找到 skills/jimeng-image-workshop/ 这个文件夹，里面直接包含 SKILL.md
3. 把整个文件夹复制到你的用户级 skills 目录（如 WorkBuddy/CodeBuddy 用 ~/.workbuddy/skills/，Claude Code 用 ~/.claude/skills/，其他客户端按自身技能目录放置）
4. 不要多套一层目录，装完列出技能名并告诉我要不要重启
```

### 方式二：客户端自带入口或命令行

| 客户端 | 安装方式 |
|---|---|
| **WorkBuddy / CodeBuddy** | 技能面板 →「导入 / 上传技能」选 ZIP，或「从 URL 安装」粘贴本仓库链接 |
| **Claude 桌面版** | 设置 → Customize → Skills → 上传 [dist/jimeng-image-workshop.zip](dist/jimeng-image-workshop.zip) |
| **Claude Code** | 运行 `npx skills add Gaozhizheng/wenhuagong-ai-course --skill jimeng-image-workshop` |
| **Antigravity / Cursor / Codex** | 直接使用「方式一」，或手动放入对应 `.agents/skills/` 目录 |

<details>
<summary>展开查看：手动命令行安装 & 离线 ZIP 下载</summary>

**Windows（命令提示符）**
```bat
git clone https://github.com/Gaozhizheng/wenhuagong-ai-course.git
xcopy /E /I "wenhuagong-ai-course\skills\jimeng-image-workshop" "%USERPROFILE%\.workbuddy\skills\jimeng-image-workshop"
```

**macOS / Linux**
```bash
git clone https://github.com/Gaozhizheng/wenhuagong-ai-course.git
cp -r wenhuagong-ai-course/skills/jimeng-image-workshop ~/.workbuddy/skills/
```
> 若安装到 Claude Code，把目标目录换成 `~/.claude/skills/` 即可。

**离线 ZIP 包**  
直接下载 [dist/jimeng-image-workshop.zip](dist/jimeng-image-workshop.zip)，解压得到 `jimeng-image-workshop/` 文件夹后放进技能目录。

</details>

> **重要提示**：装完或更新后请**新建会话或重启客户端**，技能列表只在启动时重新扫描。

---

## 装好之后怎么用

装好后直接用大白话提需求就会自动触发，以下是 6 种高频玩法示例：

- **生成透明免抠素材**：「帮我做一个能直接贴在海报上的冰块橘子汽水玻璃杯素材，要透明底的」
- **复杂长图 / 办公图文**：「帮我做一张 9:16 竖版科普信息图 / 16:9 单页 PPT 视觉页 / 电商拼接详情页长图」
- **视觉标注精准 P 图**：上传带红圈或框选的原图，说「把红圈里的路人 P 掉，其他保持不变」
- **传图没想好怎么改**：直接上传图片说「你看看能怎么改」，它会给出**保守 / 中等 / 大改**三档方案供挑选
- **连续多轮微调**：出图后直接回一句「太亮了」「把右上角的字改成 XX」，它只改那一处并保持其余不变
- **诊断优化旧词**：贴一段自己写好的提示词说「帮我优化一下」，自动清理外来语法并替换为具象光影与美学词

也可以随时问它一句「怎么用」，获取极简三步说明。

---

## 客户端兼容性与常见问题

| 客户端类型 | 是否支持 | 说明 |
|---|---|---|
| WorkBuddy / CodeBuddy / Claude Code / Claude 桌面版 | ✅ 支持 | 原生支持 `SKILL.md` 文件夹或 ZIP 导入 |
| Antigravity / Cursor / Codex 等 Agent Skills 客户端 | ✅ 支持 | 支持方式一自动安装或手动放入技能目录 |
| 豆包、Coze 等纯网页版对话助手 | ❌ 暂不支持 | 无本地技能目录机制，ZIP 仅可作参考资料上传 |

- **装完没生效？** 重启客户端或新建会话；检查 `SKILL.md` 是否直接位于 `jimeng-image-workshop/` 第一层，不要多套一层目录。
- **会不会自动调 API 或扣费？** 不会。技能只输出可直接复制的中文提示词和即梦 5.5 操作指引，不生图、不调 API、不需要密钥。
- **安全吗？** 全部技能均为纯 Markdown 指令文件，无脚本、无联网请求、不读取本地凭据。

---

## 目录结构与更新日志

```text
wenhuagong-ai-course/
├── skills/
│   ├── README.md                      技能清单与同步规范
│   └── jimeng-image-workshop/         展开形态技能目录（推荐安装）
├── dist/
│   └── jimeng-image-workshop.zip      离线分发 ZIP（与展开目录同步）
└── README.md                          本仓库首页说明
```

### 更新日志
- **v4.0（2026-11-30）**：全面适配即梦 Seedream 5.5；写词底座切换为官方四大能力句式与九条《Prompt 指导》；新增原生 RGBA 透明素材触发规则；全面放开信息图、单页 PPT、个人简历、电商拼接长图一图直出；场景扩展至 13 大类并收录官方 22 风格词 + 18 组美学组合词；同步更新展开目录与离线 ZIP。
- **v2.1（2026-11-18）**：初版公开，覆盖比例双轨、老照片两档修复、基础融图与离线分发包。

---

<div align="center">
徐州市文化宫《从想法到作品：AI 创作实战课》 · 公开仓库，欢迎 Star、Clone 与分享给更多学员
</div>
