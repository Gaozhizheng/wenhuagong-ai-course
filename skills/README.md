# 课堂 Skills

本目录存放展开形态的 skill，每个文件夹内含 `SKILL.md`，可直接放进客户端技能目录安装。安装步骤见仓库根 README。

| Skill | 中文名 | 版本 | 文件 | 说明 |
|---|---|---|---|---|
| `jimeng-image-workshop` | 即梦图像工坊 | v4.0 | 4 个 `.md` | 适配即梦（Seedream 5.5）生图提示词助手：先骨架后细节、多轮精准编辑与视觉标注、原生 RGBA 透明素材、复杂长图/信息图/单页 PPT 一图直出、13 大场景配方与官方词库。只产出提示词与简短操作指引 |

离线 ZIP 在 `dist/`。

## 维护约定

- skill 实体升级后，同轮更新三处：本目录的展开文件夹、`dist/` 里的 ZIP、仓库根 README 的收录表版本号与徽章
- 目录名与 `SKILL.md` frontmatter 的 `name` 一致
- 分享包格式：`<skill-name>.zip`，包内根目录即 skill 文件夹名
