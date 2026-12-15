# Skill 清单

整理日期：2026-12-15。体积为本仓库精简版收录量（文本文件，排除 .git / node_modules / 二进制 / 测试 / 单文件 >200KB）。

## 一、已安装（在 Muse 工作区 custom-skills 里）

| 目录 | 来源 | 收录 | 备注 |
|---|---|---|---|
| Awesome-muse-video-prompts-and-skills | https://github.com/imagineVid/Awesome-muse-video-prompts-and-skills | 59 文件 · 906 KB | 提示词库，非 skill |
| Muse-animated-short-film | https://github.com/sonlovinbot-team/Muse-animated-short-film | 18 文件 · 82 KB | 动画短片流水线 |
| agents-video-editing-skills | https://github.com/iamaanahmad/agents-video-editing-skills | 32 文件 · 120 KB | 2026-12-14 六个剪辑 skill 之一 |
| anatomy-reveal-skill | https://github.com/annnguyentt/anatomy-reveal-skill | 11 文件 · 45 KB | 产品拆解 |
| clause_kinetic_typography | 自制 | 2 文件 · 6 KB | 分句动态排版（Vibe 视频） |
| codex-tiktok-video-factory | https://github.com/yongyingZou/codex-tiktok-video-factory | 35 文件 · 178 KB | 2026-12-14 六个剪辑 skill 之一 |
| feed-ad-talking-head | 自制 | 1 文件 · 7 KB | 信息流口播混剪（四件套→分镜确认→渲染） |
| ffmpeg-skill | https://github.com/kajisho5/ffmpeg-skill | 492 文件 · 6.6 MB | 2026-12-14 六个剪辑 skill 之一，probe 已验证 |
| ghost-editor | https://github.com/kurbaitaev/ghost-editor | 292 文件 · 3.1 MB | 2026-12-14 六个剪辑 skill 之一 |
| hairline | https://github.com/lucasmarkes/hairline | 127 文件 · 1.2 MB | 内含 hairline-create / hairline-adopt |
| kaipai-skills | https://github.com/meitu/kaipai-skills | 31 文件 · 281 KB | 2026-12-14 六个剪辑 skill 之一；smart-montage 需美图服务端 CLI 并上传素材，使用前先确认 |
| media_delivery_check | 自制 | 2 文件 · 6 KB | 生成媒体交付前检查（参考角色标注、抽帧核对） |
| motion-design-skill | https://github.com/LottieFiles/motion-design-skill | 19 文件 · 65 KB | 内含 skills/motion-design |
| moviestar | https://github.com/jdilla1277/moviestar | 202 文件 · 2.5 MB | 2026-12-14 六个剪辑 skill 之一；仅 skill 文档，CLI 未装 |
| muse-active-learning | https://github.com/shuo4476-ship-it/muse-active-learning | 4 文件 · 6 KB | 助手工作流：卡住时查记忆→搜索→确认→记录 |
| muse-video-prompt-skill | https://github.com/masonmosen/muse-video-prompt-skill | 12 文件 · 30 KB | Muse 内置视频生成实战工作流 |
| muse-video-prompt-skill-masonmosen | https://github.com/masonmosen/muse-video-prompt-skill | 12 文件 · 30 KB | 与上一条同源，另存一份 |
| muse-video-prompts | https://github.com/apimodels/muse-video-prompts | 208 文件 · 935 KB | 提示词库，无 SKILL.md；data/prompts.json 超 200KB 未收录 |
| muse-video-skill | https://github.com/LuoJiangYong/muse-video-skill | 126 文件 · 2.7 MB | AI 视频前期策划（分镜/提示词），不负责渲染 |
| muse-video-skill-luojiangyong | https://github.com/LuoJiangYong/muse-video-skill | 126 文件 · 2.7 MB | 与上一条同源，另存一份 |
| remotion-skills | https://github.com/remotion-dev/skills | 227 文件 · 804 KB | 14 个子 skill：best-practices / captions / create / docs / elements / interactivity / license / maps / markup / multimedia / render / saas / studio / upgrade |

说明：以上 skill 均未在 Muse 中正式启用（部分未通过执行风险检查）；使用方式为对话中点名，助手读取其 SKILL.md 执行，项目规则优先于 skill 默认值。2026-12-14 的六个剪辑 skill 为用户知悉风险后明确要求启用的。

## 二、查找过但未安装

当时只有截断的链接、没有完整直达链接或 SKILL.md 文件，未能安装：

- stickman-video-director
- jasonbitsmith/muse-skills
- muse-skills-collection
- awesome-muse-skills

另有一条 X 帖子（x.com/zaihexx/status/2127258822955970774）曾用于传递链接，因 x.com 拒绝访问未能提取，未从中安装任何内容。

## 三、查找过的代码库（非 skill）

这些是代码库而非 Muse skill，不按 skill 方式调用：描述想要的效果后，在项目里用 npm 安装并写代码。

- Motion（motiondivision/motion）、GSAP、three.js、Blender、wheresryan22/anatomy、react-three-rapier、react-postprocessing、three.quarks、tweakpane

## 四、精简版未收录的大文件（单文件 >200KB）

- ffmpeg-skill/references/scripts.md（225 KB）
- ffmpeg-skill/scripts/_contract.py（281 KB）
- ffmpeg-skill/scripts/_common/runner.py（233 KB）
- ghost-editor/templates/vendor/hf-paper.js（275 KB）
- moviestar/app/src/moviestar/cli.py（1091 KB）
- moviestar/app/src/moviestar/ffmpeg.py（200 KB）
- muse-video-prompts/data/prompts.json（767 KB）
- muse-video-skill 与 muse-video-skill-luojiangyong 的 docs/preview 导出 HTML（各 269 KB）

需要这些文件时去对应原仓库获取。
