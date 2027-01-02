# Changelog

## v0.3.21 · 2027-01-02
- 生活服务新增 1 条已实测 pass（维护者指定收录）：紫微排盘（Renhuai123/ziwei-doushu，22,041★、4,300 fork，代码 MIT/数据集 CC BY 4.0，85 分为生活包新头部）。本机真跑：克隆 133MB、npm ci 126 包成功，generateChart 传公历年月日+时辰支+性别 90ms 出完整十二宫盘（主星/辅星/煞星/亮度/大限/命主身主齐），自带 31 个回归测试文件全过（20 张标准盘逐宫逐星、3975 张逐年校验、闰月/真太阳时/港澳台夏令时边界）。基于倪海厦《天纪》、底层 iztro 加自有修正，带格局知识库与古籍原文素材。坑：只是排盘引擎、解读文案需自接；133MB 偏重需 Node；命理仅供娱乐与传统文化参考，不作人生决策依据。无替换、无 fail 删除。
- 累计 165 条、已实测 165/165（100%），生活服务 8/8。CATALOG/README/registry/公开评分表/选装页同步。

## v0.3.20 · 2027-01-02
- 每日巡检（轮换：通用必装/视频制作/传媒运营/课程讲解）：新增 3 条已实测 pass，无替换、无 fail 删除。通用 省话模式（JuliusBrussee/caveman，129,904★、Apache-2.0 实读，核心 skill 仅 89 行纯提示词，走查压缩运维说明否定/数字/命令逐字保留、安全警告改回完整句，82 分高于通用包原中位 80.5；坑：只装单个 skill，整仓 CLI 默认使用统计遥测+hooks 须另行审查并可关）。视频 短剧全流程（zenstory-ai/drama-skills，6,564★、MIT 实读，12 个中文 skill 点子→剧本→分镜→提示词→成片，连戏锁防跨镜穿帮，review 走查逐项命中 3 个预埋问题，77 分高于视频包原中位 71；坑：按阶段挑装、README 付费 API 广告为可选且有确认门禁、脚本未真跑）。课程 官方K12备课（anthropics/k12-teacher-skills，728★、Apache-2.0 实读，Anthropic 官方教案/分层教学/形成性检查，形成性检查走查通过，69 分高于课程包原中位 65；坑：英文+美国 CCSS 课标需适配、plugin 含 11 个第三方 MCP 默认不开）。
- 传媒本轮无合格补充（宁缺毋滥）：最高 dososo/blcaptain-book-pages conditional 66 差中位 1 分（真渲染一页后复评）；PestoPost/claude-marketing-skills pass 62 未达中位观察。候选队列：kajisho5/ffmpeg-skill（conditional 74，优先补测真跑）、addsumtech/slides_maker（conditional 71，优先补测，真跑 pass 后可议替换 AGPL 的 dashi-ppt-skill）、Vincentwei1021/video-shotcraft（72）、tt-a1i/archify（77，转设计与 diagram-design 二选一）。
- 不合格示例：vercel-labs/agent-skills 官方出品但仓库无 LICENSE 文件（README 仅写 MIT），按规则 fail 不进库。
- 复查本组 42 个上游仓库：无归档。停更标记待替换：greensock/GSAP-skills（最后提交 2026-04-21，停更>8 个月，视频包头部 85 分暂无同功能合格新品，先标记不降位）、blacktwist/social-media-skills（默认分支 HEAD 停在 2026-05-01 但 pushed_at 2026-12-24 口径冲突，下轮核分支）；anything-to-course（2026-07-07）与 academic-pptx-skill（2026-07-14）临界观察。许可证记录更新：edge-tts 已澄清 LGPL-3.0（srt.py 例外，微软声音/服务商用仍未授权，分数 60→63）、remotion-dev/skills 已补 LICENSE.md（两档许可证）。
- 累计 164 条、已实测 164/164（100%），通用必装 13/13、视频制作 22/22、课程讲解 10/10。CATALOG/README/registry/公开评分表/选装页同步。

## v0.3.19 · 2027-01-01
- 每日巡检（轮换：3D与游戏/编程开发/数据研究/生活服务，远程兼职赚钱同组留意）：新增 3 条已实测 pass，无替换、无 fail 删除。3D 游戏打磨诊断（ndragun92/gamedev-craft，478★、MIT 实读，20 个纯 Markdown skill 源于作者两款已上架游戏，audit 走查虚构 demo 逐项命中 3 个预埋问题，67 分恰达 3D 包原中位 67；坑：英文、2026-12-17 新仓观察、全装占上下文建议只装 audit、install.py 未运行装前需审）。数据 实证三件套（frankchu91/elemental-agent-skills，297★、MIT 实读，原则/目标/最便宜证伪检查闭环，validate.py+unittest 全过含中文用例，70 分高于数据包原中位 66；坑：三件套整装才成环、英文正文）；亚马逊选品（KrisWuli006/amazon-product-research-skill，106★、MIT 实读，中文离线选品/竞品分析，unittest 20 项全 OK、无需 API Key，72 分；坑：数据自备不抓亚马逊、样本虚构已标注、销量宣称未核实、只装 skill 子集）。
- 编程/生活/远程本轮无合格补充（宁缺毋滥）：编程中位 78，最高 alibaba/open-code-review（62,444★ 阿里官方 Apache-2.0，代码审查空白位）conditional 74 未真跑，下轮优先补测 delegate 模式；garrytan/gstack conditional 70 侵入性大且与现有重叠。生活最高 career-ops-hq/career-ops（92,029★ MIT，中文 README）conditional 77 未真跑（克隆超时），深测后再议；对 ResumeSkills 80 未高 8 分不构成替换。远程无明显好货。
- 不合格示例：luisMDev/game-mechanics-skill 无 LICENSE 且为他人帖子逐字转录，版权风险 fail；op7418/guizang-game-skill AGPL+付费素材依赖 conditional 54；kevin-2023-code/job-agent curl|sh 免确认安装+可自动投递 conditional 60。
- 复查本组 32 个上游仓库：无归档、无许可证变化；停更超 6 个月标记待替换 3 处——Aider-AI/aider（最后提交 2026-05-22，编程）、Paramchoudhary/ResumeSkills（2026-06-19，生活头部 80 分）、liyupi/yupi-skill（2026-04-09，生活）；均暂无同功能合格新品，先标记观察不降位。
- 累计 161 条、已实测 161/161（100%），3D与游戏 11/11、数据研究 10/10。CATALOG/README/registry/公开评分表/选装页同步。

## v0.3.18 · 2026-12-31
- 每日巡检（轮换：地产家居/金融财务/办公效率/设计创意）：新增 5 条已实测 pass，无替换、无 fail 删除。金融 研报审计（sleeeeeepy-adam/financial-report-auditor，0★ 新仓、MIT 实读，纯标准库无联网/凭证，unittest 19/19 真跑，72 分高于金融包原中位 67；坑：新仓观察、限单币种正 EPS 模型、不构成投资建议）；接单算税（zxfpro/TaxPilot-CN，0★ 新仓、Apache-2.0 实读，附政策原文，npm test 24/24 且 CLI 复算与文档逐字一致，71 分；坑：政策核对日 2026-12-29 不自动同步、未算增值税/分红）。设计 编辑图解（cathrynlavery/diagram-design，84,893★、MIT，54 种图解填补空白位，校验脚本真跑全 OK，87 分；坑：英文、样例引 Google Fonts、只装 skill 子集）；文章成图（threerocks/article2media，761★、MIT，中文文章转长图/卡片/海报，单元测试 64 项全过且真渲染海报 0 错误，84 分；坑：需 Node 22+/Chrome、抓取注意平台条款版权）；设计审稿（pbakaus/impeccable，134,079★、Apache-2.0，24 命令+63 条检测规则方法论走查，检测器二进制未真跑故弱 pass、实测分封顶，81 分；坑：英文、live 改源码权限面大、与 unslop/design-taste 三选一勿叠装）。
- 未替换 design-taste-frontend：impeccable 81 对其库内 69 高 12 分，但 69 含星数快照缺失（星级分 0），上游实为 135k★ 且 2026-12-25 仍活跃，非落后条目，故作补充并注明三选一，不降旧条目。
- 地产/办公本轮无合格补充（宁缺毋滥）：地产最高 rodiqb/house-planner 与 andrewgcross/interior-lighting-skill 同为 60 < 中位 65；办公最高 aijacob/spillcheck pass 72 < 中位 75（候选队列优先）。无许可证一票否决：nekt0/wall-street-skills、chenjian200501-pixel/home-3d-studio、twhsi/skills 均无 LICENSE 不入。
- 复查本组 30 个上游仓库：无归档、无已确认许可证变化（guizang-ppt-skill 仍 AGPL-3.0、openai/plugins 仍无根 LICENSE）；停更超 6 个月标记待替换 2 处——zarazhangrui/frontend-slides（最后提交 2026-06-23，办公头部 87 分，暂无同功能合格新品）、alonw0/web-asset-generator（2026-01-28，约 11 个月）；jiemianduan/poster-style-transfer（2026-08-07）临界观察；gadicc/yahoo-finance2 根目录未读到 LICENSE 文件（表内记 MIT）待下轮人工核实。
- 累计 158 条、已实测 158/158（100%），金融财务 10/10、设计创意 10/10。CATALOG/README/registry/公开评分表/选装页同步。

## v0.3.17 · 2026-12-30
- 每日巡检（轮换：写作出版/商家电商/商业管理/法律合规）：新增 2 条已实测 pass，无替换、无 fail 删除。写作 改稿守门（xgmt1234/novel-revision-checker，0★ 2026-12-29 新仓、MIT 实读；单文件纯标准库零依赖，审查无联网/凭证/删文件；隔离真跑 unittest 21/21、假改稿判 near-copy 51.1%+3 硬阻断退出码 1、好改稿 2.1% 退出码 0；72 分高于写作包原中位 71.5；坑：新仓维护史极短标注观察、只做验收裁判与创作类搭配）。商业 名著框架（wondelai/skills，4,657★、MIT 实读；67 个畅销书框架+引导旅程、本体纯 Markdown 无凭证/付费；方法论走查蓝海战略虚构奶茶店案例 9 步完整，67 个未逐个验质量实测分封顶；73 分高于商业包原中位 63；坑：英文、只装商业子集勿 --all、框架为方法论转述非原著）。
- 商家/法律本轮无合格补充（宁缺毋滥）：商家最高 KrisWuli006/ecommerce-product-image-skill conditional 73 < 中位 74；法律最高 blueclause/skills conditional 62（无非法律意见免责+无中国适配）不给 pass。farrashaykar/not-just-x（661★ MIT，80 分）与 Humanizer-zh 同功能、未达替换线 96，不入。phuryn/product-engineering（65 弱 pass，与 pm-skills 同作者重叠）留候选队列。
- 复查本组 25 个上游仓库：无归档、许可证无变化（Shopify 仍无许可证、refine-legal-chinese/Product-Manager-Skills/academic-research-skills 非商用不变）；Shopify/agent-skills（2026-04-01）、zh-xx/legal-assistant-skills（2026-04-18）、sboghossian/master-claude-for-legal（2026-05-18）最后提交超 6 个月，标记待替换观察，本轮无同功能合格新品故不替换；evolsb/claude-legal-skill 最后提交 2026-07-23 临界观察。
- 累计 153 条、已实测 153/153（100%），写作出版 7/7、商业管理 9/9。CATALOG/README/registry/公开评分表/选装页同步。

## v0.3.16 · 2026-12-29
- 修复选装页一键复制/下载在文件预览与微信等受限环境不好用：复制三级兜底（Clipboard API→execCommand→弹窗手动复制），下载被拦时弹窗给出内容手动保存。
- 新增第 17 类目「远程兼职赚钱」12 条（Jason 指定兼职/远程/赚钱单独成包）：n8n自动化（n8n-io/n8n，68 conditional）由商业管理迁入主归属，商业管理 9→8 条；新增 11 条审查实测（星数 2026-12-29 快照）。
- pass 默认勾 2 条：落地页模板库（PaulleDemon/awesome-landing-pages，1,081★ MIT，72 分，20 模板预览全通、作品集样例改版成功，交付前须替换作者表单/预约/社交链接）；独立黑客导航（johackim/awesome-indiehackers，680★ GPL-3.0，61 分，维护活跃，但 GPL 进条件区不可默认勾）。
- conditional 9 条写清缺什么：AI搞钱手册（74，Apache-2.0，含发卡站/代写/搬运等高风险条目须剔除、收入宣称未核实）、远程工作指南（74，CC0 仅 README 声明无独立 LICENSE、老文多）、闲鱼监控（71，MIT，未真抓平台、登录态/代理/付费 API/弱口令风险）、远程接单导航（66，Unlicense，排名数据陈旧含联盟链接）、招聘平台导航（66，CC0，不覆盖大陆资格/收款/税务）、一人企业法（63，CC BY-NC-SA 非商用）、精益副业（54，无许可证、2024 后停更）、独立开发导航（48，CC-BY-NC-SA、2020 停更链接多失效）、发票生成器（42，MIT 与 README 表述冲突、未真跑、非国内数电票合规）。
- fail 淘汰 1 条：自由职业指南（coding-daily/awesome-freelancer，无许可证、停更逾 5 年、空壳外链），只在包淘汰区留理由。
- 每条编中文名便于即时调用，选装页中文名主标题。累计 151 条、已实测 151/151（100%），17 行业。收入类宣称一律未核实，不承诺赚钱。CATALOG/README/registry/公开评分表/选装页同步。

## v0.3.15 · 2026-12-29
- 新增 1 条 conditional（Jason 指定抖音文章第 6 个）：商业管理 n8n自动化（n8n-io/n8n，215,930★ GitHub API 仓库级快照 2026-12-29，68 分：实测 18/星级 19/许可证 6/易用 9/中文 6/维护 10）。许可证实读 Sustainable Use License 1.0（Fair-code，非 OSI 开源，GitHub 识别 NOASSERTION，.ee. 企业代码另需 Enterprise License）：自用内部业务行；收费为客户搭建/配置/维护工作流属咨询服务可做，最稳妥装客户自己实例，自己实例多客户只收结果不进界面官方 FAQ 称允许但社区解读有分歧、规模化前邮件 license@n8n.io 确认；托管收费让客户进界面建流、白标、嵌入转售均不行，需 Enterprise/Embed 商业协议。能卖「用 n8n 做的服务」，不能卖「n8n 本身」。
- 实测：仓库约 1.08GB、npm 包解包 36.7MB 不含依赖、Node>=24，官方推荐 Docker 自托管、生产 2GB+ 内存，本机可用内存约 334MB 未硬跑实例，明示不冒充；自写漏接电话自动回短信工作流 JSON（Webhook→IF→HTTP 占位短信→响应 4 节点）结构校验 7/7，可导入界面接真实服务商；实例启动/真实执行/国内短信电话节点未验证，补测需 2GB+ 隔离环境 Docker 起实例导入触发。库内无同类工作流平台不重复。进商业管理条件区、默认不勾：适合有服务器愿运维、只卖搭建服务不卖托管的用户。
- 累计 140 条、已实测 140/140（100%），商业管理 9/9。CATALOG/README/registry/公开评分表/选装页同步。

## v0.3.14 · 2026-12-29
- 每日巡检（轮换：通用必装/视频制作/传媒运营/课程讲解）：新增 2 条已实测 pass，无替换、无 fail 删除。课程讲解 boraiks/illustrate（231★，2026-12-23 新仓，MIT 实读；scripts 审查：build 本地组装、quotes.py 仅抓用户给的来源页核引文、look.py 调本机 Chrome 截图，无凭证/付费调用；隔离实测 start.py 路由正确、build.py 构建电水壶示例 9.5s 出 1.69MB 离线交互剖面页、7 标签全放置；70 分，高于课程包原中位 64；坑：只画实体物不画抽象概念，中文页靠智能体写 JSON）。传媒运营 oil-oil/xhs-check（201★，MIT 实读；纯标准库快检+ffmpeg 动态度，内置 OCR 仅 macOS、其他系统导入外部 OCR，无联网外发/凭证；隔离实测合成风险字幕 BLOCK exit20、干净字幕 PASS exit0、限流诊断对 40/基线1000 正确提示且明示不能证明限流；70 分，高于传媒包原中位 66.5；坑：规则为作者经验、校准前置信度封顶，非平台明文）。
- 同轮复查本组 39 个上游仓库：无归档、无停更超 6 个月（anything-to-course 最后推送 2026-07-07 约 5.7 个月临界观察）、许可证无变化，故无替换。候选未入：lishanglong90/koubou-video-edit 中文口播剪辑（243★ MIT）首装下载约 630MB 模型、封面抠图权重商用不明，估分低于视频包中位 71，不进库。
- 累计 139 条、已实测 139/139（100%），传媒运营 9/9、课程讲解 9/9。CATALOG/README/registry/公开评分表/选装页同步。

## v0.3.13 · 2026-12-28
- 收官实测：最后 5 条全部 conditional、无 fail 删除，137 条至此全部实测。商业：Product-Manager-Skills（8,486★，LICENSE 实读 CC BY-NC-SA 4.0 全文，LICENSING.md 明示营利公司内部日常使用可以、产出归使用者，但卖 skill/包装成付费产品课程培训须书面许可、改编分享须署名同协议；97 个 SKILL.md 纯 Markdown 为主，虚构 PRD 按 prd-development 核查 6/6，构建脚本与可选 app 未真跑，conditional 进条件区只作方法论参考）。办公：guizang-ppt-skill（31,823★，AGPL-3.0 实读全文，商用分发需合规确认不进默认包；636 行 SKILL.md+双模板，scripts 仅配色纯函数与只读校验器、未见删文件/凭证/付费 API，模板引 Google Fonts/jsDelivr/unpkg CDN，虚构 10 页分享叙事弧核查 6/6，真实 HTML 生成与演讲者模式未真跑已明示，conditional 进条件区）。通用：claude-mem（124,388★，Apache-2.0 实读+NOTICE，open-core：核心引擎/CLI/MCP/存储开源，Magic Recall 托管云/团队同步/SSO 为商业保留区，Cloud Sync 默认关、试用 30 天后续费 $12/月；重型实锤——浅克隆 161MB、需 Node+Bun+SQLite、hooks 把每次工具调用喂给本地 worker 与观察者第二模型持续耗额度，遥测与自动更新默认开、截图默认保留须逐项收紧，虚构跨会话场景配置核查 7/7，未真安装未启 worker 已明示，conditional 默认不勾、先轻后重）。3D与游戏进阶：unity-mcp（17,104★/MIT 实读，有简体中文 README，前置 Unity 2021.3 LTS→6.x+Python 3.10+，HTTP 本地默认仅绑 loopback、远程强制 https+API key fail-closed，代码执行面即产品本体、权限等于 Editor 进程，虚构建方块场景工具映射核查 7/7，本机无 Unity 未真跑）；mcp-for-blender（42,044★，GPL-3.0 实读全文、2.4.0 起由 MIT 转 GPL-3.0-or-later 商用分发注意传染性，MCP 非 skill，前置 Blender 3.0+，execute_blender_code 直接 exec 进 Blender 进程默认无校验、SAFE_MODE 只是护栏非沙箱，生成类功能走 Premium 或自备付费 key，虚构房间场景工具映射核查 5/5，本机无 Blender 未真跑）。两者 conditional 进阶默认不勾。
- 累计 137 条、已实测 137/137（100%），16 行业全部全测（通用 12/12、商业 8/8、办公 7/7、3D与游戏 10/10 本轮补齐）。pass 才默认勾，conditional 写清缺什么默认不勾，无未测条目。CATALOG/README/registry/公开评分表/选装页同步。后续转每日巡检：上游更新/许可证变化/新候选审查，条件实测在条件具备时复测。

## v0.3.12 · 2026-12-28
- P1/条件实测推进：新测 6 条，pass 1、conditional 5、无 fail 删除。生活：skywain/trip-planner-skill（58★/MIT 实读，中文原生，硬规则永不代订/付款/填个人数据、价格与开放时间必须工具核实带来源否则写待查不许猜，虚构一日行程排程核查 7/7，默认勾；低星单作者、仅 Claude Code 实测、自列 36 条已知问题、克隆 99MB、国内网络机票源须走 Trip.com，上游脚本未真跑已明示）。地产：MeltFlexDevs/skills（27★/MIT，4 个 skill 审查干净、联网仅自家 API，虚构 virtual_staging 请求体核查 6/6，但核心生成必须付费订阅+API key 按 credits 计费、无免费档，付费生成未真调用，conditional）。金融：agentii-ai/agentii-investment-intelligence（219★/Apache-2.0，免责到位且真跑 check_disclaimer.py exit 0、虚构公司 DCF/比率核查 5/5，但 AGENTII_API_KEY 必填（7 天试用后 $19.90–39.90/月）、仅 1146+ 美股 SEC 覆盖 A股不适用、安装脚本有 rm -rf prune，真实检索未真跑，conditional，不构成投资建议）。商家：Shopify/agent-skills（118★，逐目录核实许可证不明实锤——根+15 个 skill 目录均无 LICENSE、无任何许可证声明，确认前不进默认包不可再分发；search/validate 默认回传遥测到 shopify.dev 可关、整仓 612MB 纯开发者面，conditional 进条件区）。办公：openai/plugins（13,391★，仓库无统一许可证，65 插件许可证分布 MIT 37/未声明 13/Proprietary 8/Apache-2.0 3/GPL 1 等、仅 9 个带 LICENSE 文件，多数需第三方账号授权；纯文档插件 build-web-apps 合成审查规则可用，整仓不可默认勾只点名单个 MIT/Apache 插件，conditional 进条件区）。课程：dashi-ppt-skill（12,121★，AGPL-3.0 实读全文含第 13 条网络服务开源义务，商用分发需合规确认不进默认包；1020 版式/12 主题结构核查属实、中文原生，但生成需联网装依赖+下载 Chromium，HTML/PDF/PPTX 未真跑已明示，conditional 进条件区）。
- 累计 137 条、已实测 132/137（96%）；地产家居 8/8、金融财务 8/8、生活服务 7/7、商家电商 5/5、课程讲解 8/8 全测，办公效率 6/7。16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表/选装页同步。未测剩 5 条。

## v0.3.11 · 2026-12-28
- P1/条件实测推进：新测 6 条，pass 2、conditional 4、无 fail 删除。数据：xingtaxueshu/literature-review-skills（140★/MIT 实读，中文五阶段综述+source-integrity 反编造，虚构无文献样例提纲核查 4/4，默认勾；深学科 profile 仅新闻传播+情报学、v0.3 未系统评测）、caylent/tufte-data-viz（255★/MIT，只读工具声明、22 规则+11 库别含 ECharts，虚构销量图改版核查 7/7，默认勾；英文为主、serif 米白审美可能与国内大屏冲突）、tronghieu/agent-skills（146★/MIT，实为 19 skill 整包，只宜单装 data-scientist 子目录，整包脚本面过大含 subprocess/rmtree/socket，conditional）。三条上游脚本均因执行风险仅静态审查+合成样例，未冒充真跑。法律：Legal-Agent-Skills（8★/MIT，虚构 SaaS 条款双轴风险卡走通、免责硬底线，但 legal-research 需自备法律库 MCP Token 可能涉付费、Word 红线脚本未真跑，conditional）、refine-legal-chinese（31★，LICENSE 实读 CC BY-NC 4.0 非商用，纯 Markdown 零风险、改写语义保真，进条件区不可默认勾，商用须作者书面授权）。地产：charlesdove977/re-walkthrough-pro（199★/MIT，8 镜头分镜结构验证完整，但真跑强依赖 Apify token+Higgsfield 付费 credits 未真跑、仅支持美国 Zillow、抓取与房源照片再利用有条款/版权风险，国内默认不勾）。
- 累计 137 条、已实测 126/137（92%）；数据研究 8/8、法律合规 7/7 全测，地产家居 7/8。16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表/选装页同步。未测剩 11 条。

## v0.3.10 · 2026-12-28
- P1/条件实测推进：新测 6 条均 conditional（默认不勾、缺什么写清），无 pass、无 fail 删除。写作：academic-research-skills（62,019★，LICENSE 实读 CC BY-NC 4.0 非商用，10 阶段学术流水线方法论样例机器核查 8/8 过，进条件区；537 脚本仅静态审查未实跑）、webnovel-writer（8,299★，GPL-3.0 强 copyleft 分发须开源，中文网文 init→plan→write 样例核查 9/9 过，进条件区；226 脚本未实跑）。商业：hr-skills（约104★/MIT，JD 样例要点达标，但英文+美/越合规框架无中国劳动法社保、整包 bun monorepo 体量大，须抽子 skill 本地化）、closer-skill（199★/MIT，虚构线索缺口评分与逐封批准规则核查通过，但强绑 Gmail/Calendar/Meet、冷邮件 CAN-SPAM 框架需按国内个保法/广告法本地化，脚本未真跑）。生活：home-box-ops（26★/MIT，运维护栏成体系只读审查核实，但需自有家庭服务器硬件+root、SSH 模板关 host key 校验、含代理/影视等合规敏感模块，标可选/进阶）、claude-skill-garden（11★/MIT，虚构霜冻日种植日期核算通过，但欧美温带定位、无霜地区不适用、需本地化）。
- 累计 137 条、已实测 120/137（88%）；写作出版 6/6、商业管理 7/8、生活服务 6/7 全测或近全测。16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表/选装页同步。未测剩 17 条。

## v0.3.9 · 2026-12-28
- P1 实测推进：新测 6 条，pass 2（deslop：30★/MIT 实读，纯 Markdown 单文件零脚本，虚构租赁条款 65 词→41 词、shall/and-or/provided that 机器核查全消除且 indemnify/gross negligence 术语保留，英文法律写作默认勾，中文不适用、改写须律师确认语义；gadicc/yahoo-finance2：826★/MIT，非官方 Yahoo 接口免凭证无付费 API，沙盒 npm 装 v4.1.0 真跑 quote('AAPL') 返回 345.67 USD/NasdaqGS/CLOSED，默认勾，坑为非官方限流/改版/新鲜度不保证、不构成投资建议、需 Node≥22 服务端）、conditional 4（master-claude-for-legal：85★/MIT 纯 Markdown 零脚本，虚构 NDA 分诊 RED/ESCALATE 完整，但强绑 Claude Cowork+Anthropic legal plugin+商业版、默认 playbook 占位须定制；luyou666/china-housing-forecast-lite-skill：25★/MIT 纯 Markdown 含免责，虚构数据框架完整（Data Gap/自住投资分离/Bear Case/低置信度），但维护薄、预测误用与虚假精确风险；miron-tech/realtor-claude-skills：21★/MIT 12 个海外经纪技能，手动输入可产英文营销/跟进骨架，完整体验需付费 Claude+Perplexity/Firecrawl key 且美国 MLS 语境国内难用；Geeksfino/finskills：295★/Apache-2.0，30 个金融 skill，真跑 macro_data.py --rates 返回 FRED 联邦基金利率 latest 3.88，但 yfinance/akshare 重依赖未装、选股/组合结论未逐个验证须专业复核、CN 安装路径与实际不符）。
- 累计 137 条、已实测 114/137（83%）；法律合规 5/7、地产家居 6/8、金融财务 7/8。16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表/选装页同步。无 fail 删除。

## v0.3.8 · 2026-12-28
- P1 实测推进：新测 6 条，pass 1（claude-skill-management-consultant-B1：Apache-2.0 实读、NOTICE 要求再分发保留署名链回原仓，142 references+16 案例、仅 1 个纯标准库自检脚本，无联网/凭证/付费，中文面包店毛利样例按 Solve 流程结论先行、MECE 拆解算账完整，默认勾；坑：全英文、印度案例偏多需适配）、conditional 5（dzhng/deep-research：20015★/MIT 实读，无 SKILL.md 本质 Node 应用，须 Firecrawl+OpenAI/Fireworks 付费 key 未真跑，与 gpt-researcher 二选一；JLSteenwyk/iris：294★/MIT，17 个科学可视化 skill 审查干净、独立样例导出 SVG/PDF 成功，但未跑上游脚本、依赖重偏科研，只取 iris+colorblind-friendly 子集；awesome-claude-corporate-skills：166 个岗位 skill 顶层 MIT，但子集许可证混杂——docx/pdf/pptx/xlsx 明标 Proprietary、twitter-algorithm-optimizer 为 AGPL-3.0、多件无 license 字段，整包不可默认勾只挑 Custom 纯提示词子集；liyupi/yupi-skill：470★/MIT 纯提示词，作者本人蒸馏但要求第一人称冒充且内置自有产品引流，粉丝/求职者可选、使用须标注 AI 模拟；mediwise-health-suite：44★/MIT，默认本地 SQLite、免责声明强不诊断不用药，但可选云视觉/后端会外发完整病历乃至全部健康记录，健康类从严默认关云端、备份加密）。新增选装页 docs/index.html（筛选/勾选/复制安装指令/下载安装包与安装脚本），GitHub Pages 开启后即公开选装页。
- 累计 137 条、已实测 108/137（79%）；商业管理 5/8、数据研究 5/8、生活服务 4/7。16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表/选装页同步。无 fail 删除。

## v0.3.7 · 2026-12-28
- P1 实测推进：新测 6 条，pass 1（meeting-minutes（github/awesome-copilot）：MIT 核实、社区贡献非官方出品，只取单个 SKILL.md 无脚本/联网/凭证，中文合成周会素材按 12 节 schema 产纪要且行动项含 Owner+Due+验收，默认勾；坑：不做转写、小会偏重宜 concise、英文/UTC 需本地化）、conditional 5（awesome-social-media-skills：CC0 仅覆盖目录本身，444 条中 124 条无许可证，选型目录可选默认不勾、收录≠免审查，维护脚本读 gh token 勿跑；university-teacher-skills：根 MIT 仅覆盖原创，ibook-skills 7 目录无许可证未授权收录、thinking-toolkit CC BY-NC-SA 禁商用，整包不可商用分发、只装课件子集，脚本未真跑；imagegen-skills：MIT 纯 Markdown 零风险，但强依赖生图模型、无模型零产出，中文文字渲染不保证，未冒充出图；Aider-AI/aider：Apache-2.0 独立工具非 skill，须自备模型 API、重依赖、遥测未核实，进阶可选；gotalab/cc-sdd：MIT 规格驱动包，流程偏重小项目不划算，未真跑 dry-run）。
- 累计 137 条、已实测 102/137（74%）；传媒运营 8/8、设计创意 7/7、编程开发 7/7 全测。16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表同步。无 fail 删除。

## v0.3.6 · 2026-12-28
- P1 实测推进：新测 6 条，均 conditional（MoneyPrinterTurbo：MIT 核实，整套应用非轻量 skill，默认 Pexels+Moonshot 但 101 个 key 字段全空、开箱无法成片，须自配 LLM+素材 key，config 默认监听 0.0.0.0 且 api_key 为空、自带背景音乐未见单独授权说明，进阶可选不勾；instagram-agent-skill：MIT，13 个提示词 skill+5 个纯本地工具审查无联网/凭证，英文 hook 样例自检通过，但全英文 IG 语境、hook 评分挑赢家 AUC 仅 0.56，做海外 IG 才可选；universal-examprep-skill：MIT 中文临考教练，只装 skills/universal-exam-cram-coach 子文件夹，无-Python 回退流程真讲一题自检全对，coach.py 本体未运行待补测；anything-to-course：MIT 纯 Markdown 零风险，真转中文微课程自检全对，低星英文、状态维护靠 agent 自觉，可选手动启用；larksuite/cli（飞书官方）：官方 MIT，25 个 skills 抽查质量高、二进制 SHA256 校验、凭证存密钥链，缺飞书账号未真跑读写，默认随 API 发送 OS+硬件型号风控信号可关；googleworkspace/cli (gws)：Apache-2.0 社区项目非 Google 官方，官方 gwscli 已发布须先对比，未到 1.0、需自建 GCP+OAuth 且未验证应用 scope 上限约 25 而 recommended 85+ 必失败，国内无镜像回退）。
- 累计 137 条、已实测 96/137（70%）；视频制作 21/21 全测。16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表同步。无 fail 删除。

## v0.3.5 · 2026-12-28
- P1 实测推进：新测 6 条，pass 2（webapp-testing 静态+动态两条路真跑通、默认勾；addyosmani/agent-skills 方法论样本真跑通、精选子集可选不全勾）、conditional 4（mcp-builder：Python 指南未跟上 mcp SDK v2，照抄 FastMCP 导入必报错，须钉 mcp<2，evaluation 需付费 key 未验；agent-browser：postinstall 下载二进制/Chrome，未硬装真跑；yt-dlp：源码 Unlicense 但二进制含 GPLv3+，合规红线只下自有/授权内容，未真跑下载；canvas-design+rembg：封面样例真产出，rembg 默认模型 bria-rmbg 商用需付费协议、须显式指定 u2net/birefnet，抠图未真跑）。
- 累计 137 条、已实测 90/137（65%）；16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表同步。无 fail 删除。

## v0.3.4 · 2026-12-28
- P0 清零：新实测最后 7 条 P0，均为 conditional（默认不勾、缺什么写清）：Anthropic 文档四件套（四文件夹 LICENSE 逐个核实 Apache-2.0，自写样例四格式造+回读跑通，上游 validate/recalc 脚本未实跑、依赖需自装）、Remotion 官方 skills（仓库仍无 LICENSE、本体自有许可证，团队商用需付费 Company License）、Claude-Code-Game-Studios（MIT，hooks 面大、强绑定 Claude Code）、blender-skills×2（均 MIT，本机无 Blender 未建模渲染；arjun988 版 meshy-3d 子项需付费 key）、opengame（Apache-2.0，大型 monorepo 需 LFS+Studio+MCP）、scenario-labs/skills（MIT 但核心依赖 Scenario 账号与 Creative Units 计费）。
- 累计 137 条、已实测 84/137（61%）；16 行业各 ≥5 条、每行业已实测 ≥2。CATALOG/README/registry/公开评分表同步。无 fail 删除。

## v0.3.3 · 2026-12-28
- 新实测 4 条 P0，均为 conditional（默认不勾、缺什么写清）：superpowers（非代码小任务过度流程化）、mattpocock/skills（较轻，非代码只挑子集）、HyperFrames（审查通过未实跑渲染，待获准环境补 HTML→MP4）、video-use（核心转写硬依赖 ElevenLabs 付费 key 且音频上云，本地调色部分实测通过）。
- 办公效率补齐 4→7 条：新增 larksuite/cli（飞书官方，MIT）、googleworkspace/cli (gws)（Apache-2.0）、meeting-minutes（MIT）三条强候选·未实测，预评分封顶 69、默认不勾；16 行业现全部 ≥5 条。
- 累计 137 条、已实测 77/137（56%）；CATALOG/README/registry/公开评分表同步。无 fail 删除。

## v0.3.2 · 2026-12-28
- 六线并行实测 61 个新条目（pass 31 / conditional 30 / fail 0），累计已实测 73/134（54%），16 行业每行都有实测。pass 升级默认勾，conditional 标条件实测并写清缺什么、默认不勾，未测继续预评分封顶 69；淘汰区机制保留，本轮无 fail 删除。
- 关键坑：edge-tts 代码许可不授予微软声音/服务权利，商用变现无授权，应改 Azure AI Speech 或取得书面授权；eCommerce-Skills 深度薄且引流自家工具，明确降级只作清单参考、不作主力；notebooklm-py 需 Google 凭证走非官方 API；WhisperX/CosyVoice/auto-editor/Cinetic 审查通过但依赖/GPU 未实跑，标条件实测不冒充跑通。
- 16 个 packs 与 CATALOG/README/registry 同步实测状态、评分与各行业已实测数；公开评分表 docs/评分表.md 同步 73/134。

## v0.3.1 · 2026-12-28
- 公开评分表 docs/评分表.md：134条全部分项与总分公开，权重实测30/星级20/许可证15/易用15/中文10/维护10，不只看星级；实测淘汰直接删、淘汰区留理由。
- 种子条目来源链接逐条核实补齐。

## v0.3.0 · 2026-12-28（可推广版）
- 16 行业全覆盖：新增传媒运营/写作出版/商家电商/商业管理/法律合规/地产家居/金融财务/办公效率/设计创意/3D与游戏/编程开发/数据研究/生活服务 13 个身份包（加上已有通用必装/短视频创作者/课程讲解），共 134 条、已实测 12 条。办公效率仅 4 条如实标注不凑数。
- 每条带星数快照（2026-12-28，仓库级）、许可证、评分与坑；已实测才默认勾，未实测强候选默认不勾，非商用/许可证不明/AGPL·GPL 进条件区不可勾；法律/金融/地产包带免责。
- 评分口径公开：实测 30 > 星级 20（对数折算，不唯星级，低星新锐靠实测翻身）> 许可证 15 > 易用 15 > 中文 10 > 维护 10；未实测预评分封顶 69。
- CATALOG 改为 16 行业总览表；README 首屏更新 v0.3.0 行业表与评分口径（中英对照）。
- 路线图：推广后按评论区身份票数排实测顺序，票高行业先测先升级。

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
