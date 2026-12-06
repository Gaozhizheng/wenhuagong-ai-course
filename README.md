<div align="center">

# 文化宫 AI 课程 · 配套技能库

**把课堂里打磨好的 AI 工作流，直接装进你的桌面端 AI 客户端**

![skills](https://img.shields.io/badge/skills-1-185FA5) ![version](https://img.shields.io/badge/jimeng--image--workshop-v5.0-534AB7) ![model](https://img.shields.io/badge/适配-即梦%20Seedream%205.5-0F6E56) ![format](https://img.shields.io/badge/标准-Agent%20Skills%20(SKILL.md)-4A5568)

</div>

> 徐州市文化宫线下课《从想法到作品：AI 创作实战课》官方配套仓库。  
> 这里放的不是静态讲义，而是**装进 AI 客户端后就能直接提升出图与创作水准**的可复用技能包。

---

## 收录技能

| 技能 | 定位 | 最新版本 | 目录 |
|---|---|---|---|
| **即梦图像工坊**<br>`jimeng-image-workshop` | 适配 **即梦 5.5（Seedream 5.5）** 的中文生图提示词助手：把一句话或参考图变成可直接复制出图的结构化提示词，只给提示词与简短操作指引，**不直接生图、不调 API、不需要密钥** | **v5.0** | [skills/jimeng-image-workshop](skills/jimeng-image-workshop) |

---

## `jimeng-image-workshop v5.0` 核心升级（四锚结构）

v5.0 是一次**写词结构重排**：把过去靠经验堆出来的散句，换成可复用的四锚框架，并给每一锚配硬预算。目标是**一次出词就到 90 分**，而不是靠反复抽卡往上蹭。

| 锚 / 机制 | 具体做法 |
|---|---|
| **主体锚** | 谁 / 什么 ＋ 占画面多少 ＋ 姿态；动物必写眼睛开合、尾巴位置、爪子着地方式 |
| **光锚** | 光源数量 ＋ 方向 ＋ 落点 ＋ 强度；默认单光源，浅色、白毛、玻璃禁用强逆光轮廓光 |
| **色锚** | 主调色名 ＋ 配比 ＋ 落点；禁止「整体冷调，只有主体暖」这类区域化分配 |
| **质锚** | 介质 ＋ 物理痕迹（卧痕、水渍、绒毛结块、纸板软塌），痕迹才产生真实感 |
| **硬预算** | 主体 1 ＋ 道具 ≤1 ＋ 光源 1；单张 100–140 字，超 180 删元素；镜头词 ≤2 |
| **一致性检查** | 慢门雨丝 / 凝固水珠、强逆光 / 保细节、动感模糊 / 主体清晰等互斥组合，冲突即改 |
| **自检双轨** | 结构轨查参数，感知轨查「第一眼看哪儿、光是否自洽、像不像真人真景」 |
| **失败清单** | 新增 `references/failure-log.md`，12 条实测难兑现项，按「触发—表现—替代」记录 |

一句话差异：**v4.x 解决「写全」，v5.0 解决「写对」**——先想清楚这张图要让人记住什么，再决定留几个元素。

v4.2 的规则治理（决策优先级表、强断言降级、否定三分法）与 v4.1 的能力底座全部保留，明细见下方更新日志。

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
- **文章/观点做隐喻封面**：贴一段文章或观点说「帮我做一张公众号头图封面」，自动构思视觉隐喻并预留 `2.35:1` 居中防裁切安全区
- **跨媒介双画风创意图**：「画一只掌心大小的蜡笔涂鸦小黑猫，在真实电影感雨夜街道躲雨，两种画风不融糊、光影倒影真实」
- **宽泛写真时空选片**：上传自拍或合照说「帮我拍套好看的写真」，直接给出 **2 个现实地标 + 1 个穿越时空** 的 A/B/C 三套大片方向供挑
- **照片转画风去滤镜**：上传生活照说「帮我重绘成松弛水彩手绘插画，不要滤镜感」，只取五官轮廓从零重绘
- **视觉标注精准 P 图**：上传带红圈或框选的原图，说「把红圈里的路人 P 掉，其他保持不变」
- **传图没想好怎么改**：直接上传图片说「你看看能怎么改」，它会给出**保守 / 中等 / 大改**三档方案供挑选
- **连续多轮微调 & 诊断旧词**：出图后回一句「太亮了」「把右上角的字改成 XX」单点精修；贴旧提示词说「帮我优化一下」自动去外来语法并具象化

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
- **v5.0（2026-12-07）**：写词结构重排为四锚（主体 / 光 / 色 / 质），配套三条硬预算（1 主体 ＋ 道具 ≤1 ＋ 光源 1、单张 100–140 字、镜头词 ≤2）；光独立成章并加冲突表，浅色与白毛主体禁用强逆光轮廓光；色彩禁区域化分配；情绪一律转身体语言并加对照表；动物必写眼、尾、爪；新增一致性检查与自检双轨；参考图编辑改逐项保留清单；新增 `references/failure-log.md` 记录 12 条实测难兑现项；词库降为附录。同步更新展开目录、离线 ZIP 与仓库说明。
- **v4.2（2026-12-07）**：规则治理版。新增决策优先级表（锚点不清必须问 / 方向不清给方案 / 其余自己定），解决零问与必给方案互斥；透明底触发词与像素级保持由「必须」降为「优先 + 兜底」；规则分「模型通用层 / 版本特性层」；否定表达改三分法，解禁中文自然语言否定；四张词库统一标注「示例非穷举」；新增 `3:1` / `4:1` 超宽横幅与同图多比例重排；说明断行不改语义，示例真实日期地点改占位符；同步更新展开目录、离线 ZIP 与仓库说明。
- **v4.1（2026-12-02）**：新增照片转画风去滤镜重绘与多图借画风内容强隔离双硬句；内置 20 组中文经典主题配色 + 15 个标准化情绪词及反套路动态搭配原则；升级多张系列配图「全局视觉统一锚点」锁死规则；新增「文章/观点 → 视觉隐喻封面（含公众号 2.35:1 安全区）」「跨媒介双画风共存」「宽泛人像写真 2 现实 + 1 穿越 A/B/C 时空三方案破冰」三大爆款玩法，并扩充至 14 大场景配方、3 条针对性翻车速修与 5 组标杆示范；同步更新展开目录、离线 ZIP 与仓库说明。
- **v4.0（2026-11-30）**：全面适配即梦 Seedream 5.5；写词底座切换为官方四大能力句式与九条《Prompt 指导》；新增原生 RGBA 透明素材触发规则；全面放开信息图、单页 PPT、个人简历、电商拼接长图一图直出；场景扩展至 13 大类并收录官方 22 风格词 + 18 组美学组合词；同步更新展开目录与离线 ZIP。
- **v2.1（2026-11-18）**：初版公开，覆盖比例双轨、老照片两档修复、基础融图与离线分发包。

---

<div align="center">
徐州市文化宫《从想法到作品：AI 创作实战课》 · 公开仓库，欢迎 Star、Clone 与分享给更多学员
</div>
