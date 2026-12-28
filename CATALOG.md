# 勾选目录 Catalog（通用包 + 短视频创作者包）

> 用法：智能体先扫本机已装 skill，把已装的标 `[✓已装]` 自动跳过；其余按下面默认勾选呈现，你回编号增减即可（如「装 1 3 5」「去掉 7」「全选推荐」「可选也全装」）。确认后才逐个审查安装。
> 状态说明：**推荐**=默认勾选 `[x]`；**可选**=默认不勾 `[ ]`；**已装**=锁定跳过；**不装**=你跳过的记入本地 `my-selection.json`，下次不再推；**强候选·未实测**=官方/高星大家都需要的，默认不勾，勾选=审查后试装+验证，测过才升级推荐；**进阶/不进包**=不可勾选，只看理由。

## 通用必装（所有身份）

| 勾选 | # | 能力位/skill | 级别 | 干什么 | 备注 |
|---|---|---|---|---|---|
| [x] | G1 | last30days 全网调研 | 推荐 | 近30天讨论/趋势调研 | MIT·20M·数据源偶失效 |
| [x] | G2 | design-taste-frontend 去AI味 | 推荐 | 界面/文案设计判断 | MIT·12K |
| [ ] | G3 | 文档处理（Word/Excel/PPT/PDF） | 可选 | 读写改文档表格演示 | 能力位·未单独实测，智能体多为内置，有内置就不装 |
| [ ] | G4 | 浏览器/网页读取 | 可选 | 查资料读原文 | 能力位·未单独实测，有内置就不装 |
| [x] | G5 | 安全审查（入口内置流程） | 推荐 | 装前读 SKILL.md/LICENSE/scripts | 不是独立 skill，默认开启不可取消 |

## 短视频创作者包

| 勾选 | # | skill | 级别 | 干什么 | 许可证/大小 | 坑 |
|---|---|---|---|---|---|---|
| [x] | 1 | last30days | 推荐 | 选题调研 | MIT·20M | 同 G1，已装自动跳过 |
| [x] | 2 | social-media-research-skills | 推荐 | 找爆款/拆同行/评论挖掘 | MIT·260K | 数据层付费 API，可只用方法论 |
| [ ] | 3 | family-drama-writing | 推荐·自制未公开 | 家庭亲子编剧方法论 | 自制·16K | 勾选=登记需求，暂不可直接安装 |
| [ ] | 4 | siko-family-writer | 可选·自制未公开 | 家庭题材专属编剧 | 自制·16K | 强绑定具体项目 |
| [ ] | 5 | family_either_or_propositions | 可选·自制未公开 | 二选一命题+金句 | 自制·8K | 去AI味≠口语化 |
| [x] | 6 | muse-video-prompt-skill | 推荐 | 六段式分镜提示词 | MIT·1.6M | 参考图必须真传 |
| [ ] | 7 | studio-motion-editing | 推荐·自制未公开 | 横屏讲解剪辑红线 | 自制·16K | 勾选=登记需求 |
| [x] | 8 | explainer-video | 推荐 | 代码动画模板本地渲染 | MIT·62M | 重3D需云端 GPU；避频道标识 |
| [ ] | 9 | huashu-motion | 可选 | 代码动效/发布片 | MIT·420K | 与 explainer 部分重叠，二选一可 |
| [x] | 10 | design-taste-frontend | 推荐 | 去AI味设计判断 | MIT·12K | 同 G2，已装自动跳过 |
| [ ] | 11 | visual_style_selection | 可选·自制未公开 | 样图对照选画风 | 自制·8K | 选项必须带图 |
| [ ] | 12 | nuwa-skill（女娲） | 可选 | 思维/写作逻辑蒸馏成 skill | MIT·604K | 蒸馏靠原料质量 |

## 进阶区（不可勾选，本体待部署/待验证）
blender-mcp / comfyui-video / concat-video / openscreen-demo / threejs-video / super-muse-skill —— 可登记意向，条件具备（GPU/桌面本体/验证通过）后再开放勾选。

## 不进包（不可勾选，装过又弃）
lemo-opuscar、hallmark、anything2explainer（非商用）、grok_x_search、motion-muse-editing、after-effects-motion、muse-video-prompts —— 理由见创作者包冷档说明。

## 回复示例
- 「全选推荐」→ 只装所有 `[x]` 且未装的
- 「装 2 6 8，不要 9」→ 按编号增减
- 「可选也全装」→ 推荐+可选全装（自制未公开的只登记需求）
- 「9 不装，以后别推」→ 记入本地不装名单

## 强候选·未实测（v0.2 新增，默认不勾）
通用：G6 find-skills / G7 skill-creator / G3' Anthropic文档四件套 / G8 planning-with-files / G9 方法论三选一（superpowers·mattpocock·addyosmani）/ G10 frontend-design（与G2二选一）/ G4' agent-browser / G11 mcp-builder·webapp-testing（进阶）/ G12 claude-mem（可选）。详情见 `packs/通用必装.md`。
创作者：13 Remotion官方 / 14 GSAP官方 / 15 Cinetic / 16 HyperFrames（冷档翻案）/ 17 video-use / 18 WhisperX / 19 auto-editor / 20 edge-tts（商用风险）/ 21 MoneyPrinterTurbo / 22 yt-dlp / 23 instagram-agent-skill / 24 canvas-design+rembg / 25 CosyVoice（进阶）。详情见 `packs/短视频创作者.md`。
回复「试装 G7 15 19」即按强候选流程逐个审查试装并给验证任务；不回复则只进测试队列排期实测。

课程讲解：K1 官方pptx / K2 notebooklm-py / K3 academic-pptx / K4 video-podcast-maker / K5 universal-examprep / K6 anything-to-course / K7 university-teacher-skills（均为强候选·未实测默认不勾）；K8 dashi-ppt-skill 为 AGPL 条件区不可勾。详情见 `packs/课程讲解.md`。
