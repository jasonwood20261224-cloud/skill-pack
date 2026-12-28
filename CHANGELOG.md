# Changelog

## v0.2.1 · 2026-12-28
- 新增课程讲解包（`packs/课程讲解.md`）：8 条强候选·未实测（官方 pptx、notebooklm-py、academic-pptx、video-podcast-maker、universal-examprep、anything-to-course、university-teacher-skills，及 AGPL 条件区 dashi-ppt-skill），星数/许可证已核实（快照 2026-12-28），默认不勾、预评分封顶 69，实测后升级。

## v0.2.0 · 2026-12-28
- 选型口径升级：不再只参照维护者个人装机，按官方出品/高星高安装量（大家都需要的）扩充强候选池，实测决定默认勾选；强候选未实测默认不勾，勾选=审查后试装+验证。
- 通用包：新增 find-skills、skill-creator、Anthropic 文档四件套、planning-with-files、方法论三选一（superpowers/mattpocock/addyosmani）、frontend-design、agent-browser、mcp-builder/webapp-testing、claude-mem 等强候选（星数快照 2026-12-28）。
- 创作者包：新增 Remotion/GSAP 官方、Cinetic、HyperFrames（冷档翻案重评）、video-use、WhisperX、auto-editor、edge-tts（商用风险标注）、MoneyPrinterTurbo、yt-dlp、instagram-agent-skill、封面组合、CosyVoice 共 13 个强候选。
- 测试队列扩充作家/商家/3D/游戏/办公各身份头部候选，标注许可证红线（非商用/AGPL/不明）与 P0/P1 顺序。
- registry.json 新增 `strong_candidates_untested` 与 `candidate` 状态定义。


## v0.1.1 · 2026-12-28
- 勾选目录机制：新增 `CATALOG.md` 编号勾选总表（推荐默认勾/可选默认不勾/已装自动跳过/不装记本地名单不再推，进阶与冷档不可勾选）；`registry.json` 每条加 `recommendation`/`default_checked`/`installability`；新增本地状态模板 `my-selection.example.json`（真实状态文件不提交仓库）；入口 SKILL.md 交互流程升级为编号勾选。

## v0.1.0 · 2026-12-28
- 首发：通用必装包（5 能力位）+ 短视频创作者包（12 个实测热档、6 个进阶待部署、8 个冷档理由）。
- 入口 SKILL.md：问身份→给包→确认→逐个审查安装→登记→7 天验证/30 天淘汰。
- 日常跟踪与测试机制、行业包测试队列建立。
