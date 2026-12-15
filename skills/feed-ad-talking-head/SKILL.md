---
name: feed-ad-talking-head
description: 信息流口播混剪：用户给口播MP3+实拍MP4+对标视频+简版脚本，按口播时长匹配素材、按脚本和对标分析产出迭代成片。用户说“口播混剪/对标/按脚本配素材/信息流迭代”时用。
---

# 信息流口播混剪（用户 2026-12-12 确认的需求形态）

输入四件套：口播 MP3、实拍 MP4（可多条）、对标视频、简版脚本。
目标：画面严格贴口播时长，脚本逐句配实拍画面，借对标的结构/节奏/字幕样式产出新内容（学结构不抄画面和文案）。

引擎：`~/workspace/feed-ad-autoedit/vo_montage.py`
- `analyze --voice 口播.mp3 --script 脚本.txt --benchmark 对标.mp4 --footage 素材... --out-dir 目录`
  产出 package.json、storyboard.md 分镜匹配表、对标和每条素材的接触表图。
- `render --edl edl.json --voice 口播.mp3 [--bgm 音乐] --out 成片.mp4`
  按 EDL 渲染 1080×1920，字幕按句烧录，BGM 侧链压低，响度 -14 LUFS。

## 流程
1. analyze：脚本按口播停顿逐句对齐时间轴（句数与说话段一致时精确对齐，否则按字数比例估算并标注需核对）；对标拆镜头数/平均镜头/前3秒镜头数；素材盘时长与场景，算覆盖率。
2. 助手看接触表做语义匹配，填 EDL：每句配哪条素材哪几秒。原则：钩子句配最抓眼画面，卖点句配产品/效果特写，行动号召句配人物或产品全景；素材不重复用同一区间；单段变速控制在 0.65–1.5 倍内，超了换素材或拆两段。
3. 先发分镜匹配表 + 对标分析结论给用户确认（学对标哪几点、改哪几点），确认后渲染。用户已确认过模板时可直接出片。
4. 迭代版：在同一 EDL 基础上换钩子画面顺序、换字幕样式、换 BGM、调整镜头节奏（对标快切则一句拆 2–3 个短镜头），每版单独命名 v1/v2/钩子A/钩子B。
5. 交付前校验：成片时长与口播差 <0.1s、抽帧看字幕遮挡、ffprobe 核画幅。

## 注意
- 场景检测会漏检色调相近的切点，对标镜头数以接触表目视为准，机器数只作参考。
- 口播句界估算不准时，先让用户确认脚本断句或装本地转写，不要闷头渲染。
- 素材覆盖率 <1.2 倍时提醒用户补素材，否则只能重复或大幅慢放。

## 已验证
2026-12-12 合成四件套测试：口播 12.6s/脚本 4 句逐段对齐，对标拆解、素材盘点、接触表、EDL 渲染全通，成片视频轨 12.63s 与口播差 0.03s，字幕抽帧正常。
另有 talking_head_edit.py 处理“真人口播原素材去停顿”形态。

## 剪映时间线交付（2026-12-12 新增）
用户要最后微调时，除成片外再给剪映草稿包：`~/workspace/feed-ad-autoedit/.venv-jy/bin/python export_jianying.py --edl edl.json --voice 口播.mp3 --name 项目名 --out-dir 目录 [--bgm 音乐]`（依赖 pyJianYingDraft，已装在 .venv-jy）。产出 zip：草稿文件夹（draft_content.json + draft_info.json 副本 + draft_meta_info.json + materials/ 素材 + Mac/Windows 路径修复脚本）+ 使用说明。时间线分轨：实拍画面（原声静音）/字幕/口播/背景音乐（0.25 音量循环铺满）。合成测试已验证结构（4画面段/4字幕/1口播，时长与口播一致），但尚未在用户真实剪映里验证打开；首次交付需问清 Windows/Mac 与剪映版本，并请用户反馈能否打开、素材是否离线。

## 脚本标准格式（2026-12-12 与用户确认）
一行一句、与口播断句一致、文案与口播一字不差。推荐格式：
`01【钩子】口播原文 | 画面: 建议画面 | 强调: 放大词`
角色（钩子/痛点/卖点/信任/行动号召）、画面、强调均可选；# 开头为项目信息行（产品/平台/目标时长/卖点/禁用词/对标学与不学）。vo_montage.parse_script_entries 已支持此格式并把 role/visual/emphasis 带入分镜表；纯文本一行一句也兼容。模板在 ~/workspace/your_files/feed-ad-test/脚本模板.txt。工作台已支持完整标准格式直接粘贴/导入，序号/角色/画面/强调标记自动拆分到分镜对应位置、不进字幕，脚本区有一键填入标准模板与解析预览（2026-12-12 实测示例 4 句通过）；纯文案一行一句也继续兼容。

## PawSwing 模板（2026-12-14 用户确认 1A 2A 3A 4A 5A）
PawSwing 同产品迭代：四件套输入、每版先确认分镜再渲染、完全复刻其朴素带货风、TikTok 英文 17–29 秒。
骨架：后悔/惊叹/提问钩子（0–3s，猫已在产品里动）→痛点放大→证据镜头前置（扯毛团，尽量 5s 内）→一句机制话术→附加卖点→限时 CTA（不报价格，结尾衔接开头循环）。
参数：每 2–4s 一切、6–10 镜头、中近景+特写、硬切、字幕下三分之一白粗黑描边整句切换无关键词变色、AI 女声 170–190 词/分钟、BGM 压低、-14 LUFS、同一素材区间不重复。
完整模板：~/workspace/goals/goal/files/pawswing-editing-template.md。学结构不抄对标画面与文案；不照抄其横屏置顶、AI 封面、钩子脱节、只换音乐的同质化。

## GitHub 学习落地（2026-12-14）
学 codex-tiktok-video-factory 的流程门禁/镜头库/排重/先校准再批量，ffmpeg-skill 的 probe→dry-run→check→look，moviestar 的非破坏性 edit-plan 与切点不切词中间，kaipai smart-montage 的 analyze→确认→generate 两段式。只学方法不装外部代码。
引擎新增 `vo_montage.py qa --edl edl.json [--voice 口播.mp3] [--out-video 成片.mp4]`：查未配素材、素材区间重复、证据晚于5s、镜头过长/过短、变速超0.65-1.5、分镜不连续、成片时长差与画幅；渲染前后各跑一次，errors 不过不交付。已用合成 EDL 验证能拦重复区间与过长镜头。

## 镜头库打标签与自动匹配（2026-12-14 落地）
- `vo_montage.py shots --footage 素材... --out-dir 目录`：实拍按场景切点拆镜头，长场景均衡拆成 ≤4s 子镜头（无切点的长素材按 3s 均分），每镜头出缩略图 thumbs/S001.jpg，产出 shot_library.json/md（id/来源/入出点/时长/画幅/竖屏与否/role/tags/note/used_count）。
- 语义标签由助手看缩略图填写 role（hook/pain/evidence/mechanism/selling/trust/cta，中英文均可）与 tags；引擎不假装自动识别画面语义。
- `vo_montage.py match --package package.json --library shot_library.json --out-dir 目录`：脚本句按角色（脚本标了用标注，没标按关键词/位置推断）自动配同角色镜头，排重（区间不重叠）、优先用得少且时长接近的、变速守 0.65–1.5、长句拆 3s 子段且字幕撑满整句、同角色不够时相近角色兜底并标注、缺素材明确报出不硬凑。产出 edl.json + storyboard_matched.md，先发用户确认再 render；used_count 回写镜头库，迭代版自动轮换。
- 已验证：合成四件套 analyze→shots（6 镜头）→打标签→match→qa 通过→render 1080×1920 12.60s 与口播差 0.00s→qa 成片通过。真实素材的标签质量待首套四件套验证。
