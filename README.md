# SkillPack · 身份包入口

**别再一个个找 skill 了。说你干哪行，我给你一包真跑过的。**
**Stop hunting skills one by one. Tell me your trade, get a pack that's actually been tested.**

换智能体、换电脑、新装 Muse / WorkBuddy 时，最痛的不是没有 skill，是不知道装哪个、装了搁置、用时提不起来。SkillPack 不是目录站：不拼收录数量，每条带实测结论、许可证、大小、机器条件和踩过的坑；没实测的明确标「未实测」，不冒充。

Switching agents or machines hurts not for lack of skills, but not knowing which to install — then they sit unused and can't be found when needed. SkillPack is not a directory: no quantity race. Every entry carries a hands-on test verdict, license, size, machine requirements, and real pitfalls. Untested items are labeled untested, never faked.

## 现在有什么 / What's inside (v0.3.12 · 16 行业 · 137 条 · 已实测 132/137（96%）)

| 行业 Industry | 条数 | 已实测 Tested | 包 Pack |
|---|---|---|---|
| 通用必装 General | 12 | 11 | [packs/通用必装.md](packs/通用必装.md) |
| 视频制作 Video | 21 | 21 | [packs/短视频创作者.md](packs/短视频创作者.md) |
| 传媒运营 Media Ops | 8 | 8 | [packs/传媒运营.md](packs/传媒运营.md) |
| 课程讲解 Teaching | 8 | 8 | [packs/课程讲解.md](packs/课程讲解.md) |
| 写作出版 Writing | 6 | 6 | [packs/写作出版.md](packs/写作出版.md) |
| 商家电商 E-commerce | 5 | 5 | [packs/商家电商.md](packs/商家电商.md) |
| 商业管理 Business | 8 | 7 | [packs/商业管理.md](packs/商业管理.md) |
| 法律合规 Legal | 7 | 7 | [packs/法律合规.md](packs/法律合规.md) |
| 地产家居 Real Estate & Home | 8 | 8 | [packs/地产家居.md](packs/地产家居.md) |
| 金融财务 Finance | 8 | 8 | [packs/金融财务.md](packs/金融财务.md) |
| 办公效率 Office | 7 | 6 | [packs/办公效率.md](packs/办公效率.md) |
| 设计创意 Design | 7 | 7 | [packs/设计创意.md](packs/设计创意.md) |
| 3D与游戏 3D & Games | 10 | 8 | [packs/3D与游戏.md](packs/3D与游戏.md) |
| 编程开发 Coding | 7 | 7 | [packs/编程开发.md](packs/编程开发.md) |
| 数据研究 Data & Research | 8 | 8 | [packs/数据研究.md](packs/数据研究.md) |
| 生活服务 Life | 7 | 7 | [packs/生活服务.md](packs/生活服务.md) |

**选装页 / Picker**：[docs/index.html](docs/index.html)（筛选/勾选/一键复制安装指令；GitHub Pages 开启后为 https://jasonwood20261224-cloud.github.io/skill-pack/ ）

v0.3.12 新实测 6 条，pass 1（skywain/trip-planner-skill 58★/MIT 中文原生旅行规划，永不代订付款、价格时间必须工具核实不许编造，虚构行程排程核查 7/7，默认勾；低星单作者、国内机票源须走 Trip.com）、conditional 5（MeltFlexDevs/skills 核心生成须付费订阅+key 按 credits 计费无免费档；agentii-ai/agentii-investment-intelligence 须自备 API key 订阅、仅美股 SEC 覆盖 A股不适用、不构成投资建议；Shopify/agent-skills 逐目录核实许可证不明实锤，确认前不进默认包且默认回传遥测；openai/plugins 65 插件许可证混杂（MIT 37/未声明 13/Proprietary 8 等）只能点名单个 MIT/Apache 插件；dashi-ppt-skill AGPL-3.0 商用分发需合规确认、生成链未真跑已明示）；累计 137 条、已实测 132/137（96%）：pass 才默认勾，conditional 默认不勾，未测标预评分。
v0.3.12 tested 6 more entries (1 pass pre-checked, 5 conditional with gaps stated). 132/137 (96%) tested overall. Only passes are pre-checked; untested stay provisional.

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

16 行业候选已全覆盖、P0 全部测完、实测 96%（v0.3.12）。下一步不按我们拍脑袋排：**推广后按评论区身份票数排实测顺序**——你在评论区报身份（「我是做电商的」「我是老师」），票高的行业先逐个下载实测、升级推荐，办公效率等薄弱包优先补齐。

All 16 industries covered, P0 queue cleared (v0.3.12). Next, testing order is set by you: **comment your trade, and the most-voted industries get tested and upgraded first.**

## 许可证 / License

本仓库原创内容（清单、实测结论、流程）MIT。所列第三方 skill 各归其原作者，许可证见各条目与原仓库。
Original content here (lists, test verdicts, workflow) is MIT. Third-party skills belong to their authors; see each entry and its original repo for licenses.
