# SkillPack · 身份包入口

**别再一个个找 skill 了。说你干哪行，我给你一包真跑过的。**
**Stop hunting skills one by one. Tell me your trade, get a pack that's actually been tested.**

换智能体、换电脑、新装 Muse / WorkBuddy 时，最痛的不是没有 skill，是不知道装哪个、装了搁置、用时提不起来。SkillPack 不是目录站：不拼收录数量，每条带实测结论、许可证、大小、机器条件和踩过的坑；没实测的明确标「未实测」，不冒充。

Switching agents or machines hurts not for lack of skills, but not knowing which to install — then they sit unused and can't be found when needed. SkillPack is not a directory: no quantity race. Every entry carries a hands-on test verdict, license, size, machine requirements, and real pitfalls. Untested items are labeled untested, never faked.

## 现在有什么 / What's inside (v0.2.0)

- **通用必装包 General Essentials**：实测三件默认勾选 + 强候选未实测（find-skills / skill-creator / Anthropic 文档四件套 / planning-with-files / 方法论三选一 / frontend-design / agent-browser 等，官方/高星大家都需要的，默认不勾、测过才升级）。Tested essentials pre-checked, plus strong untested candidates (official/high-star, unchecked until tested).
- **短视频创作者包 Short-Video Creator Pack**（旗舰 / flagship）：12 个实测热档真跑过 + 13 个强候选未实测（Remotion/GSAP 官方、Cinetic、HyperFrames、video-use、WhisperX、auto-editor、edge-tts、MoneyPrinterTurbo、yt-dlp 等）；进阶区本体待部署不冒充，冷档装过又弃理由写明。12 tested in daily use + 13 strong untested candidates; advanced/cold honestly labeled.

## 怎么用 / How to use

1. 把本仓库的 `SKILL.md` 装进你的智能体（Muse 放 custom-skills 目录，WorkBuddy 用文件导入）。
   Install this repo's `SKILL.md` into your agent (Muse: custom-skills folder; WorkBuddy: file import).
2. 对它说：「我是做短视频的，装什么 skill？」
   Say: "I make short videos — which skills should I install?"
3. 它先给编号勾选目录（见 `CATALOG.md`：推荐默认勾选、可选默认不勾、已装自动跳过、不装的记本地名单不再推），你回编号增减（如「装 2 6 8」），确认后逐个审查安装、登记、给 10 分钟验证任务。
   It shows a numbered checklist first (see `CATALOG.md`: recommended pre-checked, optional unchecked, already-installed auto-skipped, declined items remembered locally and not re-pitched); reply with numbers to adjust (e.g. "install 2 6 8"), then it reviews and installs each one, registers it, and assigns a 10-minute verification task.
4. 7 天未验证降冷档，30 天未用报批淘汰。装完不管等于没装。
   Unverified after 7 days → cold tier; unused after 30 days → flagged for removal. Installed and forgotten equals never installed.

## 原则 / Principles

- 同功能只留一个，去重优先于堆量。One skill per job; dedupe beats volume.
- 非商用许可证当面标注，商用场景默认不进包。Non-commercial licenses flagged upfront; excluded from commercial packs by default.
- 本体待部署的封装只进进阶区，写明缺什么机器。Wrappers awaiting their runtime stay in the advanced section, with missing hardware stated.
- 选型不只参照维护者个人装机：官方出品/高星高安装量决定强候选池（大家都需要的），实测决定默认勾选。星数/安装量只作参考，把关依据是实测。Selection is not just the maintainer's setup: official/high-star picks form the candidate pool; hands-on testing decides defaults.
- 本仓库只收录清单与实测结论，不再分发上游代码；每个 skill 从其原仓库安装，许可证以原仓库为准。
  This repo lists verdicts only and redistributes no upstream code; install each skill from its original repo, under its original license.

## 路线 / Roadmap

通用包 + 创作者包先行，后续按行业逐个加包（作家/商家/3D/游戏/办公……），每个新包先下载实测、给出意见，再更新进包。日常跟踪机制见 `docs/跟踪与测试机制.md`，候选队列见 `docs/测试队列.md`。

General + Creator packs first; industry packs follow one by one (writers / merchants / 3D / games / office…), each downloaded, tested, and judged before entering the pack. See `docs/跟踪与测试机制.md` for the tracking mechanism and `docs/测试队列.md` for the test queue.

## 许可证 / License

本仓库原创内容（清单、实测结论、流程）MIT。所列第三方 skill 各归其原作者，许可证见各条目与原仓库。
Original content here (lists, test verdicts, workflow) is MIT. Third-party skills belong to their authors; see each entry and its original repo for licenses.
