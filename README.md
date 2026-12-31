# SkillPack · 身份包入口

**别再一个个找 skill 了。说你干哪行，我给你一包真跑过的。**
**Stop hunting skills one by one. Tell me your trade, get a pack that's actually been tested.**

换智能体、换电脑、新装 Muse / WorkBuddy 时，最痛的不是没有 skill，是不知道装哪个、装了搁置、用时提不起来。SkillPack 不是目录站：不拼收录数量，每条带实测结论、许可证、大小、机器条件和踩过的坑；没实测的明确标「未实测」，不冒充。

Switching agents or machines hurts not for lack of skills, but not knowing which to install — then they sit unused and can't be found when needed. SkillPack is not a directory: no quantity race. Every entry carries a hands-on test verdict, license, size, machine requirements, and real pitfalls. Untested items are labeled untested, never faked.

## 现在有什么 / What's inside (v0.3.18 · 17 行业 · 158 条 · 已实测 158/158（100%）)

| 行业 Industry | 条数 | 已实测 Tested | 包 Pack |
|---|---|---|---|
| 通用必装 General | 12 | 12 | [packs/通用必装.md](packs/通用必装.md) |
| 视频制作 Video | 21 | 21 | [packs/短视频创作者.md](packs/短视频创作者.md) |
| 传媒运营 Media Ops | 9 | 9 | [packs/传媒运营.md](packs/传媒运营.md) |
| 课程讲解 Teaching | 9 | 9 | [packs/课程讲解.md](packs/课程讲解.md) |
| 写作出版 Writing | 7 | 7 | [packs/写作出版.md](packs/写作出版.md) |
| 商家电商 E-commerce | 5 | 5 | [packs/商家电商.md](packs/商家电商.md) |
| 商业管理 Business | 9 | 9 | [packs/商业管理.md](packs/商业管理.md) |
| 法律合规 Legal | 7 | 7 | [packs/法律合规.md](packs/法律合规.md) |
| 地产家居 Real Estate & Home | 8 | 8 | [packs/地产家居.md](packs/地产家居.md) |
| 金融财务 Finance | 10 | 10 | [packs/金融财务.md](packs/金融财务.md) |
| 办公效率 Office | 7 | 7 | [packs/办公效率.md](packs/办公效率.md) |
| 设计创意 Design | 10 | 10 | [packs/设计创意.md](packs/设计创意.md) |
| 3D与游戏 3D & Games | 10 | 10 | [packs/3D与游戏.md](packs/3D与游戏.md) |
| 编程开发 Coding | 7 | 7 | [packs/编程开发.md](packs/编程开发.md) |
| 数据研究 Data & Research | 8 | 8 | [packs/数据研究.md](packs/数据研究.md) |
| 生活服务 Life | 7 | 7 | [packs/生活服务.md](packs/生活服务.md) |
| 远程兼职赚钱 Remote & Freelance | 12 | 12 | [packs/远程兼职赚钱.md](packs/远程兼职赚钱.md) |

**选装页 / Picker**：[docs/index.html](docs/index.html)（筛选/勾选/一键复制安装指令；GitHub Pages 开启后为 https://jasonwood20261224-cloud.github.io/skill-pack/ ）

v0.3.18 每日巡检（地产/金融/办公/设计）新增 5 条已实测 pass：金融 研报审计（72，中文研报复算真跑 19/19）、接单算税（71，大陆一人经营者税后利润复算 24/24）；设计 编辑图解（87，54 种图解）、文章成图（84，中文文章转长图/卡片/海报真渲染）、设计审稿（81 弱 pass，检测器未真跑，与 unslop/design-taste 三选一）；无替换。累计 158 条、已实测 158/158（100%）。
v0.3.18 daily patrol (Real Estate/Finance/Office/Design) adds 5 tested passes: research-report auditor (72), China solo-operator tax calculator (71), editorial diagram design (87), article-to-long-image/poster (84), design critique/audit (81, weak pass). No replacements. 158/158 (100%) tested.

**评分口径 / Scoring**：实测 30 > 星级 20（对数折算）> 许可证 15 > 易用 15 > 中文 10 > 维护 10。不唯星级：低星新锐照样推，靠实测翻身（本仓库刚起步时也只有 1 星）；没测的标预评分、封顶 69、默认不勾。全部条目的分项与总分公开在 [docs/评分表.md](docs/评分表.md)，实测淘汰的从包里删掉、只在淘汰区留理由。
Hands-on testing (30) outweighs GitHub stars (20, log-scaled). Low-star newcomers still get recommended and earn their place by testing — this repo itself started with 1 star. Untested = provisional score, capped at 69, unchecked by default.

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

17 行业候选已全覆盖、151 条全部实测（v0.3.16）。下一步：**推广后按评论区反馈排更新顺序**——你在评论区报身份（「我是做电商的」「我是老师」），并说哪条装不上/不好用；每日巡检查上游更新、许可证变化与新候选，条件实测条目在账号/GPU/本体等条件具备时复测升级。

All 17 industries covered, all 151 entries tested (v0.3.16). Next: **comment your trade and what did not work for you** — daily checks track upstream updates and license changes, and conditional entries get retested when their missing condition is met.

## 许可证 / License

本仓库原创内容（清单、实测结论、流程）MIT。所列第三方 skill 各归其原作者，许可证见各条目与原仓库。
Original content here (lists, test verdicts, workflow) is MIT. Third-party skills belong to their authors; see each entry and its original repo for licenses.
