# 信息源清单

外部动态雷达所使用的信息源。选源原则是**质量大于数量**：优先一手、原创、有深度的来源。

> 状态：试用期，每周维护一次（新增、降级、移除都记在文末的“变更记录”里）。最近更新：2026-12-06。

## 怎么读这张清单

- **层级**：A = 周三、周六都扫；B = 只在周六扫；C = 每月第一个周六扫。
- **抓取**：RSS / API / 仅网页 / 被挡 / 不可用，均为实测，最近一次在 2026-12-06。被挡的源用搜索补位；“不可用”指源本身有用，但云环境暂时抓不到，每期重试。
- **付费**：💰 表示全部或部分内容需要付费订阅。雷达只读免费部分，付费内容只看标题和导语，是否订阅由 Yue 决定。
- **方向**：通用、AI 产品、金融、医疗。金融和医疗是重点追踪的行业，雷达里单独成节。

## 通用 AI

| 层级 | 信息源 | 类别 | 说明 | 质量评价 | 抓取 | 付费 |
| --- | --- | --- | --- | --- | --- | --- |
| A | [OpenAI News](https://openai.com/news/rss.xml) | 官方博客 | 模型、产品与合作发布；一周约 20 条，过半是客户案例，只留金融、医疗案例和产品发布；文章页此前拒绝抓取，11-21 起带浏览器标识能直接读 | 高 / 信噪比中 | RSS | |
| A | [Anthropic News](https://www.anthropic.com/news) + [Engineering](https://www.anthropic.com/engineering) + [Research](https://www.anthropic.com/research) | 官方博客 | Engineering 栏是 Harness 与 Agent 工程的一手经验；研究长文发在 Research 栏；News 列表页更新滞后，11-05 的个人理财公告到 11-08 仍没列出，配合 Research 栏和搜索补位；产品文章有时只发在 claude.com（如 11-10 的 Claude Data、11-23 的零数据留存安全检测，后者经 PYMNTS 才发现），每期加扫 claude.com/resources；三个列表页每期都要扫，11-18 一期只扫了 News，漏掉 Research 栏 11-16、11-17 两篇 | 高 / 信噪比高 | 仅网页 | |
| A | [Google DeepMind Blog](https://deepmind.google/blog/rss.xml) | 官方博客 | 科学与医疗方向的研究多 | 高 / 信噪比高 | RSS | |
| A | [HF Daily Papers](https://huggingface.co/api/daily_papers) | 论文 | 社区投票筛过的 arXiv，按票数取前 10；11-11 至 11-21 四期没有入选条目，多是视频生成和具身方向，11-22 降到 B 层；11-25、11-28 两期 3 条入选（RLVB、模型自管上下文、排行榜分辨率），11-29 升回 A 层；11-29 实测 API 最新一条停在 11-24，12-05 一度恢复到 12-02，12-06 又停在 12-02，网页已更新到 12-04，改读[网页](https://huggingface.co/papers)；12-05 一期 50 篇没有入选，高票多是视频和具身，再空一周就降级 | 高 / 信噪比中 | 仅网页 | |
| B | [arXiv cs.CL](https://rss.arxiv.org/rss/cs.CL) / cs.LG / [q-fin](https://rss.arxiv.org/rss/q-fin) | 论文 | 每天上百篇，只用金融、医疗关键词过滤；周六 RSS 为空；11-21 至 12-05 六期没有入选条目，好论文多经 HF Daily Papers 进来，12-06 降到 B 层；RSS 只给当天一批，周六扫描改用 arXiv API 按关键词查一周 | 高 / 信噪比低 | RSS | |
| A | [Hacker News](https://hn.algolia.com/api/v1/search_by_date?tags=front_page) | 社区讨论 | 只看上过首页的 AI 讨论；原先按 100 分过滤的查询自 10-13 起不再返回新条目，10-25 改为首页查询；查询里加 hitsPerPage 参数会返回 9 月的旧数据，只用默认参数；search_by_date 偶尔停在旧日期（11-04 停在 10-31），这时改用 search?tags=front_page；11-11、11-12 两天两种查询都只返回 5 条，是第三次缺数据，hnrss.org 只能给当前首页 30 条，补不了历史；11-14 至 11-16、11-18 午后至 11-19、11-21 至 11-22、11-25 至 11-28 又各缺一次，共七次；11-28 至 12-02 只返回 30 条、12-02 至 12-05 只返回 28 条，是第八、九次；带 numericFilters 时 hitsPerPage 正常 | 中 / 信噪比中 | API | |
| B | [Hugging Face Blog](https://huggingface.co/blog/feed.xml) | 开源生态 | 开源模型与训练实践；11-07 至 11-14 三期没有入选条目，11-15 降到 B 层 | 高 / 信噪比中 | RSS | |
| A | [Simon Willison](https://simonwillison.net/atom/everything/) | 个人博客 | 工具与 Agent 实操最快的一手记录；10-31 至 11-07 三期没有入选条目，11-08 降到 B 层；11-14 至 11-21 三期带出 4 条入选（GPT-6.2、外置沙箱、token 欺诈等），11-22 升回 A 层；12-02 一期 1 条入选，12-05 一期多是 Datasette 发布 | 高 / 信噪比中 | Atom | |
| C | [Import AI](https://importai.substack.com/feed)（Jack Clark） | 周刊 | 研究、政策与安全的解读，每周一更新；11-14、11-21 两个周六没有入选条目，多是基准论文的转述，11-22 降到 C 层 | 高 / 信噪比高 | RSS | |
| C | [Interconnects](https://www.interconnects.ai/feed)（Nathan Lambert） | 周刊 | 开源模型与后训练；最新一篇停在 11-14，11-21、11-28 两个周六没有新文章，11-29 降到 C 层；11-30、12-02 恢复更新（演讲合集、播客），没有入选，留在 C 层 | 高 / 信噪比高 | RSS | 💰 部分 |
| B | [Latent Space](https://www.latent.space/feed) | 周刊 + 播客 | AI 工程师视角，访谈质量高；网页拒绝抓取，RSS 带全文，直接读 RSS；12-05 一期后量子迁移的政府引文靠它补位（CISA 原页 403） | 高 / 信噪比高 | RSS | |
| C | [SemiAnalysis](https://newsletter.semianalysis.com/feed) | 深度分析 | 算力与产业链；离金融、医疗产品远，10-24 之后四期没有入选条目，11-08 降到 C 层；11-14 一期黄仁勋辞职的分析被引用，Latent Space、Interconnects 也有覆盖，维持 C 层 | 高 / 信噪比高 | RSS | 💰 部分 |
| C | [HF Trending](https://huggingface.co/api/trending) | 开源模型 | 社区正在追的模型、Space 和数据集；榜单变化慢，常挂着两周前的模型，10-24 至 10-31 三期没有入选条目，11-01 降到 B 层；之后五期仍没有入选条目，11-15 降到 C 层 | 中 / 信噪比中 | API | |
| C | [GitHub Trending](https://github.com/trending?since=daily)，经 [Trendshift](https://trendshift.io/) 读取 | 开源项目 | 全站榜大半与 AI 无关，只留 AI 相关仓库。GitHub 的 robots.txt 不许抓取工具读 /trending，工具只能返回多年前的旧缓存，所以改读 Trendshift 汇总的每日榜；Trendshift 也抓不到时在雷达附录 C 标“不可用”。Trendshift 页面不写日期，10-24 至 10-31 三期没有入选条目，11-01 降到 B 层；之后五期仍没有入选条目，11-15 降到 C 层。按 Yue 的意见保留这个源 | 中 / 信噪比低 | 仅网页 | |
| C | [量子位](https://www.qbitai.com/feed) | 中文媒体 | 补国内发布动态，标题偏夸张；RSS 只保留约两天，用[首页列表](https://www.qbitai.com/)补齐；10-31 至 11-14 五期没有入选条目，中文发布多是转载，11-15 降到 C 层 | 中 / 信噪比低 | RSS + 网页 | |
| C | [Lilian Weng](https://lilianweng.github.io/index.xml) | 个人博客 | 一年几篇长文，最新一篇讲 Harness Engineering | 极高 | RSS | |

## AI 产品

消费级与 SaaS 方向的 AI 产品方法，和金融、医疗并列的另一条线。

| 层级 | 信息源 | 类别 | 说明 | 质量评价 | 抓取 | 付费 |
| --- | --- | --- | --- | --- | --- | --- |
| C | [Lenny's Newsletter](https://www.lennysnewsletter.com/feed) | 周刊 + 播客 | 一线产品负责人讲具体做法；2026-10-13 至 10-21 的 7 篇里 5 篇讲 AI，如给 Agent 写 PRD、AI 时代的护城河；10-31 至 11-14 五期没有入选条目（多为个人经验和播客），11-15 降到 C 层；11-21 一期 token 欺诈一条进了必看（80 分），11-22 升回 B 层；11-28、12-05 两个周六没有入选，12-06 再降到 C 层 | 高 / 信噪比高 | RSS | 💰 **部分**：长文与社区精华多为付费，播客免费 |

## 金融 AI

| 层级 | 信息源 | 类别 | 说明 | 质量评价 | 抓取 | 付费 |
| --- | --- | --- | --- | --- | --- | --- |
| C | [Finextra · AI 频道](https://www.finextra.com/rss/channel.aspx?channel=ai) | 行业快讯 | 每天十几条，只看头部机构与产品发布；文章页一直拒绝抓取；RSS 11-15、11-18、11-21、11-22 四次实测都被 Cloudflare 挡住（403），三期雷达没有金融快讯，11-22 标失效、降到 C 层，每月重试，由 PYMNTS 接替；12-05 月度重试仍是 403 | 中 / 信噪比中 | 被挡 | |
| A | [PYMNTS · AI](https://www.pymnts.com/artificial-intelligence-2/feed/) | 行业快讯 | 11-22 加入，试用，接替 Finextra：每天约十条，金融机构用 AI、Agent 支付和监管动态；11-20 一天就有花旗提醒客户别用第三方 AI Agent、纽约州设 AI 执法部门等条目；新闻稿转述多，要找一手出处；11-25、11-28 两期 5 条入选（FCA、零数据留存检测、Google Wallet、BNY 国债谈判、本地小模型），11-29 结束试用 | 中 / 信噪比中 | RSS | |
| C | [Fintech Business Weekly](https://fintechbusinessweekly.substack.com/feed)（Jason Mikula） | 周刊 | 美国金融科技监管与合规事件；10-25、10-28 恢复更新；11-08 一期带出 OCC 的银行 AI 检查框架，进了 11-14 那期必看；11-21、11-28 两个周六没有 AI 相关文章，11-29 降到 C 层；12-05 两篇仍与 AI 无关 | 高 / 信噪比中 | RSS | 💰 部分 |
| C | [Net Interest](https://www.netinterest.co/feed)（Marc Rubinstein） | 周刊 | 银行、保险、资管的商业逻辑；10-23 之后三篇都与 AI 无关，11-08 降到 C 层；11-13 一篇讲 Anthropic 上市进了 12-05 雷达 | 高 / 信噪比高 | RSS | 💰 部分 |
| C | [FSB 金融稳定理事会](https://www.fsb.org/feed/) | 监管 | 只挑 AI 与金融科技条目；2026-10-15 定稿《负责任采用 AI 的良好实践》；10-24 之后没有 AI 条目，11-08 降到 C 层，每月看一次 | 极高 / 信噪比中 | RSS | |
| C | [FCA · 智能体 AI](https://www.fca.org.uk/firms/innovation/ai-approach/agentic-ai) | 监管 | 英国 FCA 对金融类 Agent 产品的监管预期，页面写明会定期更新；11-24 首发一期进了 11-25 雷达，经 PYMNTS 转述发现，11-29 收录一手出处 | 极高 / 信噪比高 | 仅网页 | |
| C | [Evident AI Index](https://evidentinsights.com) | 研究机构 | 银行与保险业 AI 成熟度排名 | 高 / 信噪比高 | 仅网页 | |
| C | BIS 国际清算银行 | 监管研究 | 央行视角的 AI 与金融稳定研究 | 极高 / 信噪比中 | 被挡 | |

## 医疗 AI

| 层级 | 信息源 | 类别 | 说明 | 质量评价 | 抓取 | 付费 |
| --- | --- | --- | --- | --- | --- | --- |
| A | [medRxiv · Health Informatics](https://connect.medrxiv.org/medrxiv_xml.php?subject=Health_Informatics) | 预印本 | 每天十几篇临床 AI 评估，未经评审 | 中 / 信噪比中 | RSS | |
| B | [STAT · AI 专题](https://www.statnews.com/topic/artificial-intelligence/feed/) | 医疗新闻 | 独立调查报道；大半是 STAT+，免费部分只有导语，10-28 至 11-07 四期没有入选条目，11-08 降到 B 层；11-21、11-28 两个周六没有入选，免费的 AI 文章每周只有一两篇 | 高 / 信噪比高 | RSS | 💰 部分（STAT+） |
| A | [npj Digital Medicine](https://www.nature.com/npjdigitalmed.rss) | 期刊 | 系统综述与临床评估；RSS 停在 08-31 后，11-15 实测已恢复，带日期；11-21 起文章页能读到摘要，11-21、11-28 两期各 2 篇入选，11-29 升到 A 层，和 medRxiv 一起覆盖周三的医疗条目；12-05 一期 8 篇都是观点和综述，没有入选 | 高 / 信噪比高 | RSS + 网页 | |
| C | [FDA AI 医疗器械清单](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-enabled-medical-devices) | 监管 | 每月对比新增获批产品；12-05 实测页面仍写“内容更新于 2026-09-04”，三个月没更新 | 极高 / 信噪比高 | CSV 下载 | |
| C | NEJM AI | 期刊 | 临床 AI 顶刊 | 极高 / 信噪比高 | 被挡 | 💰 部分 |
| C | [Stanford RAISE Health](https://med.stanford.edu/raisehealth/news/newsletter.html) | 月刊 | 负责任的医疗 AI | 高 / 信噪比高 | 仅网页 | |

## 扫描组合

| 扫描 | 时间窗口 | 范围 | 产出上限 |
| --- | --- | --- | --- |
| 周三 | 上周六 → 周三 | A 层 | 精选 10 条 |
| 周六 | 周三 → 周六 | A 层 + B 层 | 精选 15 条 |
| 每月第一个周六 | 上个月 | 另加 C 层 | 另加 5 条 |

arXiv 过滤关键词：

- 金融：financial, banking, credit, fraud, risk, trading, insurance, compliance
- 医疗：clinical, medical, EHR, radiology, diagnosis, patient, healthcare

## 未收录

| 信息源 | 原因 |
| --- | --- |
| TLDR AI、The Rundown、The Neuron、Ben's Bites | 二手摘要，太短、广告多，与一手源重复 |
| AINews（smol.ai） | feed 最新一条停在 2026-09-09，排序颠倒 |
| 机器之心 | 没有可用的 RSS，量子位已覆盖同类内容 |
| Healthcare IT News | AI 页最新内容停在 2026-06 |
| Ground Truths（Eric Topol） | 10-11 之后两个月没有医疗 AI 内容，11-01 降到 C 层，12-06 移出；医疗线由 medRxiv、npj、STAT 覆盖 |
| The Information、Stratechery | 💰 全付费，质量高，是否订阅由 Yue 决定 |
| 播客（Dwarkesh、No Priors 等） | 音频难摘要，干货会被周刊转述，按需收听 |

## 变更记录

| 日期 | 变更 |
| --- | --- |
| 2026-12-06 | 第八次维护：arXiv 从 A 层降到 B 层，连续六期没有入选，周六改用 API 按关键词查一周；Lenny's Newsletter 从 B 层降到 C 层，连续两个周六没有入选；Ground Truths 移出清单，两个月没有医疗 AI 内容；HF Daily Papers 的 API 又停更，改读网页；Hacker News 记第八、九次缺数据；Interconnects、Latent Space、Fintech Business Weekly、Net Interest、npj Digital Medicine、Finextra、FDA 清单补充说明 |
| 2026-11-29 | 第七次维护：HF Daily Papers 从 B 层升回 A 层，npj Digital Medicine 从 B 层升到 A 层，两周各有 2 到 3 条入选；Interconnects、Fintech Business Weekly 从 B 层降到 C 层，连续两个周六没有新文章或 AI 相关内容；新增 FCA · 智能体 AI 页面（C 层），是 PYMNTS 转述的一手出处；PYMNTS · AI 结束试用；Anthropic 加扫 claude.com/resources；Hacker News 记第六、七次缺数据；arXiv、STAT 补充说明 |
| 2026-11-22 | 第六次维护：Finextra 的 RSS 连续一周被挡，标失效，从 A 层降到 C 层，新增 PYMNTS · AI（A 层，试用）接替；HF Daily Papers 从 A 层降到 B 层，Import AI 从 B 层降到 C 层，都是连续两周没有入选条目；Simon Willison 从 B 层升回 A 层，Lenny's Newsletter 从 C 层升回 B 层，本周都有条目入选；OpenAI、Anthropic、Hacker News、npj Digital Medicine 补充说明 |
| 2026-11-15 | 第五次维护：Hugging Face Blog 从 A 层降到 B 层；GitHub Trending、HF Trending 从 B 层降到 C 层，量子位、Lenny's Newsletter 从 B 层降到 C 层，都是连续两周以上没有入选条目；npj Digital Medicine 的 RSS 恢复，改回 RSS 加网页；Finextra 的 RSS 11-15 起被 Cloudflare 挡住，标为关注；Hacker News、Anthropic、Latent Space、Fintech Business Weekly、SemiAnalysis、Ground Truths 补充说明 |
| 2026-11-08 | 第四次维护：Simon Willison 从 A 层降到 B 层，STAT 从 A 层降到 B 层；SemiAnalysis、Net Interest、FSB 从 B 层降到 C 层，都是连续两周以上没有入选条目；Anthropic 注明 News 列表页更新滞后；Hacker News 写明 search_by_date 停更时的备用查询 |
| 2026-11-01 | 第三次维护：GitHub Trending（经 Trendshift）和 HF Trending 从 A 层降到 B 层，10-24 至 10-31 三期雷达都没有入选条目；Ground Truths 降到 C 层，10-11 之后三周没有 AI 内容；Fintech Business Weekly 恢复更新，撤掉观察标记；Hacker News 写明只用默认参数 |
| 2026-10-28 | GitHub Trending 改经 Trendshift 读取，恢复可用：查明旧榜单来自抓取工具的缓存，GitHub 的 robots.txt 禁止抓取工具读 /trending |
| 2026-10-28 | 按 Yue 意见恢复 GitHub Trending：榜单本身有用，问题出在云环境的抓取（旧缓存、直连被挡），保留在 A 层，标“不可用”，每期重试；HF Trending 保留补位 |
| 2026-10-25 | 第二次维护：GitHub Trending 失效，移除，由 HF Trending 接替；Hacker News 改为首页查询；npj Digital Medicine 改抓文章列表页；量子位加抓首页列表；Fintech Business Weekly、Ground Truths 两周未更新，继续观察 |
| 2026-10-23 | 首次维护：Anthropic 增加 Research 栏目（形式化验证一文只发在这里）；OpenAI News 写明过滤规则 |
| 2026-10-23 | 首版：29 个源，A 层 12、B 层 11、C 层 6；新增 AI 产品方向，收录 Lenny's Newsletter |
