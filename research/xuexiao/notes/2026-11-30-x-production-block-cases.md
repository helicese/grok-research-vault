---
topic: xuexiao
date: 2026-11-30
query: 雪鸮 4.0 对标：非研发人员能否用 AI 修改已有产品里的真实功能区块，复用业务数据和动作，并独立完成验收、发布、灰度、回退和按看到的版本复盘。
sources:
  - https://x.com/jladuval/status/2055097572101099781
  - https://rough.app/how-it-works
  - https://rough.app/docs/capabilities
  - https://rough.app/docs/getting-started/react/expose-data
  - https://rough.app/docs
  - https://rough.app/privacy
  - https://rough.app/blog/plugin-system-or-app-marketplace
  - https://rough.app/malleable-software/hris-malleability-report
  - https://help.shopify.com/en/manual/online-store/themes/customizing-themes/theme-editor/shopify-magic
  - https://help.shopify.com/en/manual/ai-powered-tools/sidekick/generate-apps
  - https://help.shopify.com/en/manual/shopify-admin/productivity-tools/sidekick
  - https://x.com/itsHujjat/status/1897804071240908945
  - https://x.com/ddsvibeacademy/status/2118087153574113301
  - https://www.coframe.com/post/1-5m-profit-for-l-nutra
  - https://www.coframe.com/answers/do-ai-ab-testing-tools-work
  - https://www.coframe.com/ai-conversion-optimization
  - https://x.com/joshpxyne/status/2120391343239565612
  - https://x.com/bradmenezes/status/1927414638632735069
  - https://www.superblocks.com/blog/announcing-clark-ai
  - https://docs.superblocks.com/development-lifecycle/deploy/version-control
  - https://www.builder.io/c/docs/abtesting
  - https://www.builder.io/c/docs/ab-data-models
  - https://docs.plasmic.app/learn/code-components
  - https://docs.plasmic.app/learn/nextjs-quickstart
  - https://x.com/plasmicapp/status/1920805439056359527
  - https://university.webflow.com/videos/introducing-webflow-optimize
  - https://x.com/ataiiam/status/2008923900751802805
  - https://x.com/Blum_OG/status/2062527973270458440
  - https://x.com/ConfigCat/status/2076685377956385009
  - https://x.com/fabrice_mayrand/status/2037516260565463288
summary: 公开材料里，Rough 最接近「宿主定契约、使用者在已有页面里发布功能」；Shopify Sidekick 是商家真的在改现有店铺；Coframe 有生成、批准、实验、再改的闭环，但收益是厂商自报且只覆盖胜出版。没有一份公开案例同时给出功能区块、业务写入、产运独立发版次数、曝光日志和带样本量的对照结果。
---

# 雪鸮 4.0：已有页面里的 AI 区块怎么上生产

检索日期是 2026-11-30（亚洲/上海）。X 全文检索用了任务里的英文关键词，以及 Rough、Shopify Sidekick、Coframe、Superblocks、Builder.io、Plasmic、Keak、CopilotKit。短语 `"embedded AI feature builder" "existing app"` 几乎没有对上产品帖。Rough 是用 `rough.app` 和创始人账号对上的，产品自己的页面才使用 surface、capability 这些词。

证据分成四档：官方文档、厂商工程博客或创始人帖、厂商客户故事、转述和口号。收益数字下面都写了是谁报的、覆盖哪些变体、有没有样本。

## 发现

### 最贴近的三个

#### 1. Rough：宿主定契约，使用的人在页面里发布功能

**谁在改什么。** 宿主研发把 Rough 嵌进自己的产品。Surface 是面板、侧栏或区块，capability 是这块地方允许调用的读、写和订阅。定价页把人分成两组：宿主团队在 Feature management dashboard 里照看功能；客户从应用里的按钮打开 Feature Builder。首页的推出顺序是两条轨道：功能从自然语言报表，到日常功能，再到带 AI 和网页搜索的完整能力；搭建者从一支内部团队，到全部内部团队，再到部分客户、全部客户。销售和客户成功可以在通话里替客户做，也可以把 Builder 交给客户。原来排进研发 backlog 的长尾需求，改由这个 Surface 上的人发布。

**怎么上线。** 官方流程是八步：定义带 schema 和 sample 的 capability；打开该 Surface 的 Builder；用户用对话描述；构建代理按 capability 编译静态文件；Rough 托管构建并供预览；用户用 sample 试，预览不保存；用户把这次构建发布成该功能的线上版本；宿主应用只渲染已发布版本。运行时功能在沙箱 iframe 里，读不到宿主页面、cookie 和存储。唯一出口是宿主提供的 capability。调用在宿主前端执行，由宿主代码去打宿主自己的 API；权限仍按当前登录用户在服务端检查。Query 读一次，Subscription 跟着变，Mutation 才是写。文档写明：Builder 预览用 `outputSample`，不用线上实现；sample 必须是编造数据。Rough 收到的是 schema 和 sample，收不到实现代码。输入输出在进出实现时都会按 schema 校验。

可见范围按用户和账号控制，可以内部先做好，再只对某一个客户打开。新版本发布后，iframe 里的功能自动换成新构建。一个功能坏了，其他功能还在各自的 iframe 里。文档没有写百分比灰度、指标变差时自动回退，也没有写「这个用户这次看见的构建」如何记进业务事件。

**证据到哪一步。** 创始人 Jacob Duval 于 2026-05-15 09:26（亚洲/上海）发帖，称 Rough Features 是迈向 malleable software 的第一步，用户能加自己的功能且不动宿主代码库。链接卡片写的是：工程师定义契约，用户在契约里搭建。这是产品发布帖，互动很低（约 442 次展示、6 次赞）。怎么做，以 2026-11-30 仍在线上的文档为准，属于厂商公开的产品机制，不是客户上线复盘。

同日能核对到的边界：

- 接入文档要求先做一个 Surface、几条只读 capability，并明确说不要在未经确认时加写能力。功能可以按账号共享，或只属于单个用户。
- 博客写明：需要跑在宿主服务器上的扩展，仍然适合插件或应用市场；Rough 与插件可以并存。
- 隐私政策写明：已发布功能的文件和源码包放在没有访问控制的公开 URL 上；提示词、sample 和生成代码里不能放秘密。删除功能或账号目前不能保证这些文件马上消失。服务日志最多留 30 天。
- 2026-10-07 修订的 HRIS 报告由 Jacob Duval 撰写，评估约 1,500 个产品：2.9% 被评为 malleable，56.6% extensible，35.5% configurable。修订时 338 个产品改了评级。报告还写：当时被标成 malleable 的平台里，只有 6.2% 用自然语言当搭建界面。这是 Rough 自己的行业计数，不是 Rough 客户的使用成绩。

**对雪鸮。** capability 已经在 Surface 上时，下一轮改版由搭建的人在 Builder 里发布，宿主不用为这一轮发版。要新的数据、新的写动作、改已有 capability，或把逻辑放到宿主服务器上，仍然要研发改契约。公开材料没有证明「看业务结果后再改一版」已经跑通，也没有把「谁看见了哪一版」记成可分析的曝光。

#### 2. Shopify Sidekick：商家在现有店铺里描述、预览、再发布

**谁在改什么。** 店铺商家或员工在 Shopify 后台使用 Sidekick，对象是自己已经在运营的店。主题编辑器里，Sidekick 可以改主题已有的设置，添加主题已经自带的 section 和 block，也可以按一段描述生成新的 theme block，并把结果直接写进主题。折扣、客户分群、metaobject、metafield、自定义报表和 Flow 工作流，是另一条路：在后台用描述创建或修改，生效前先给人看。自定义应用是第三条路，生成的是后台里的管理应用，不是顾客看到的店面区块。

**怎么上线。** 官方帮助中心写：Sidekick 使用店铺数据，并在应用更改前把变更交给人复核。多步任务会先计划，人可以离开对话，做完再回来审。主题路径是生成、在编辑器里改、保存，再由商家发布主题。帮助中心要求发布前检查生成的文字和代码。自定义应用的路径是描述、在 app editor 里改、在对话里点 Install，并可以像其他应用一样查看权限和卸载。已安装的应用只有当初生成它的那位员工能用 Edit with Sidekick 接着改，改完再 Install 最新一版。

自定义应用的数据边界是官方写死的：只能使用本店 Admin API 里的订单、商品、客户、折扣、内容（metaobject、文件、菜单、博客）和分析。应用只出现在后台，顾客看不见，也不能碰到主题、结账或顾客账户。所以它组合的是 Shopify 已经提供的管理接口，不是新的店面服务，也不是前后端一起发一版店面代码。

**证据到哪一步。**

- 官方帮助中心是机制证据，页面本身没有客户转化实验。
- 商家 Hujjat Nazari 于 2025-03-07 08:18（亚洲/上海）发帖：Sidekick 已经在主题自定义器里，商家可以用对话改 section。这是使用者目击，不是对照实验。
- DDS Vibe Academy 于 2026-11-05 05:05（亚洲/上海）发帖：一句笼统提示在主题编辑器里改了 14 项设置，其中 5 项被每个页面共用，一次链接修改指向了未发布的商品系列；他们说 14 项列出、14 项写进了主题文件。这是第三方拆解帖，不是 Shopify 官方，也没有公布对照转化。

**对雪鸮。** 商家可以在不找主题开发发版的情况下，自己生成区块并发布主题；下一轮还是商家发布，不是应用商店发版。发布单位是整个主题，不是带独立版本号、灰度和曝光日志的区块服务。一句笼统提示会改到全站共用设置，说明验收必须限定区块，并在发布前做 diff。自定义应用证明了「复用已有管理接口、人点安装才生效、可以卸载」，同时证明了它还没有进入顾客可见的功能区块。

#### 3. Coframe：生成多版、人工批准、用实验看结果、再改

**谁在改什么。** 营销和增长团队改的是现有网站上的文案、图片、布局和 UI 代码，例子包括价值主张、行动号召、商品页内容和页面结构。工程不负责每一版的制作。L-Nutra 这篇客户故事里，改的是 Prolon Life 的首页、商品详情、结账信任信息和移动端微文案，不是一个带业务写入的产品功能区块。

**怎么上线。** 产品页写：AI 和 CRO 人员一起研究、制作、实现和测试；团队决定什么可以上线，品牌、法务和合规可以参加复核。L-Nutra 故事把节奏写成四步：生成多个符合品牌的版本；负责品牌和增长的人在产品里批准；实验放在 Intelligems 里，优化的是每位访客利润，不只是转化率；每周发布。故事写「四个月内发出了几十个变体」。Coframe 自己的方法文还描述过用 Thompson sampling 换掉差的变体并生成新变体；L-Nutra 这篇具体写的执行工具是 Intelligems，两套说法要分开记。

CEO Josh Payne 于 2026-11-11 13:41（亚洲/上海）回复：除了实验级 holdout，他们一直还有一个全局 holdout。帖子没有附分桶规则、样本量和曝光日志格式。

**证据到哪一步。** L-Nutra 是厂商客户故事，不是独立复盘，也不是预注册实验报告。页面上的数字是：

- 胜出变体的转化提升 21%。页面没有写这是相对谁、是否包含全部变体、流量和转化样本。
- 由已上线的胜出项投影出每年增加 150 万美元以上利润，并写出超过 27 倍 ROI。利润是 projected，不是已入账现金。
- 时间范围是不到四个月。引言来自 L-Nutra 增长与消费者高级副总裁 Bryan Welker，说 Coframe 换掉了整个 CRO 职能。这是评价，不是指标。

Coframe 自己的文章《Do AI A/B testing tools actually work?》把判断标准写成五问：数字是全部测试还是只有胜出变体；是实测还是投影；时间范围；对照是什么；谁在报告。他们用这五问评价自己的 L.A.B. Golf 故事：四个月转化提升 30%，由 Coframe 报告，页面没有基线，也没有说明 30% 是全部变体还是胜出变体。同一篇文章写了失败形态：变体在桌面预览正常，在 Safari 或旧手机上失败；表单不再提交、分析事件不再发送、链接丢掉追踪参数，画面看起来仍正常；胜出结果可能不符合品牌。他们写最终上线批准留在客户。文章引用的 MIT NANDA 报告是关于企业生成式 AI 试点，作者自己说明它不是 A/B 工具研究。

2026 年 11 月融资转述里出现过 Dropbox 转化提升 158%、Replit 提升 410%。这些数字出现在投资和媒体转帖里。本次没有打开客户自己的复盘，也没有看到样本。不要把它们写成已核实成绩。X 上另有人把工具分成「写变体的」和「跑实验的」，把 Coframe 放在前者。L-Nutra 故事表明写和跑可以拆开：Coframe 制作，Intelligems 承担实验。

**对雪鸮。** 脚本或实验工具接上之后，下一轮文案和页面结构可以由增长团队批准再发，不必每轮等研发发版。这个案例没有覆盖业务数据写入、新的服务端逻辑、区块级回退，也没有公开「每个访客看见哪一版」的日志。汇报如果引用 21% 或 150 万美元，必须同时写上：厂商故事、只计胜出变体、利润为投影、实验工具是 Intelligems、没有样本量。

### 其余七个，各记一条判断

**4. Superblocks Clark。** CEO Brad Menezes 于 2025-05-28 01:20（亚洲/上海）发帖介绍 Clark，并写已融资 6,000 万美元。官方公告写：业务、数据和 IT 用自然语言生成内部应用；Clark 套用设计系统、集成权限、SSO、审计和安全扫描，并在需要时生成 React、Python、JS 或 SQL。官方文档写：每次提示完成保存一个 checkpoint；可预览且不改生产；Publish 时构建、做发布前检查并部署；回退是把更早的 checkpoint 再发布，用户刷新后看到旧版；可以 Undeploy。接了 Git 时，编辑在 `superblocks/live`，合并到默认分支后再从 Deploy 发布。定价页写 Clark 只能使用该搭建者已被授权的数据，例如 Postgres、Snowflake、Salesforce、Databricks。这是厂商机制说明加融资帖，博客里的「速度 10 倍」没有客户样本。判断：它是目前最清楚的「生成版本、预览、发布、再发布旧版」说明，但对象是一块新的内部应用，不是已有顾客页面里的一个区块。后端是在 Superblocks 里生成查询和 API，数据仍走已有集成；不是宿主生产服务的联合发布和联合回退。

**5. Builder.io。** 研发注册自己的组件。编辑在可视化编辑器里组合并发布，应用在请求时拉取内容 JSON，这一步不必为内容再发一次应用。官方 A/B 文档写：用滑杆分配流量；分配记在 cookie `builder.tests.{builderId}` 里，值是默认内容或变体键；`testRatio` 是每个变体的展示比例；关了追踪的用户不进组；默认变体是无 JavaScript 用户和搜索引擎看到的对照。已发布页面要做实验，文档要求先复制条目。数据模型文档给了用 CTA 文案做实验的结构。这是官方产品文档，本次没有客户对照成绩。Fusion 是另一条路：连到代码仓库，设计师改真实组件，开发者审 PR。内容发布可以不再发版；Fusion 这种改代码的下一轮仍然要合并。

**6. Plasmic。** 官方文档：把自己的 React 组件注册进 Studio，组件可以带动态数据和业务行为；应用里放一个 app host，Studio 跑在宿主应用里才看得见这些组件。Next.js loader 示例使用增量静态再生，`revalidate = 300`，内容发布后不必为了这次内容再做一次部署 webhook。代码组件本身的改动仍然要发宿主。官方账号于 2025-05-09 19:37（亚洲/上海）预告和设计师一起用 Plasmic 与 Cursor 现场搭，属于公开演示。判断：契约和「内容发布不必等应用发版」已经写成文档；下一轮如果要新的代码组件或新的数据动作，还是要研发发版。

**7. Webflow Optimize（原 Intellimize）。** Webflow University 说明：营销人员在现有站点上做 A/B/n 或按人群手工个性化，也可以把多个变体交给 AI Optimize，由它找受众并把流量分给更可能转化的组合。适用站点包括 Webflow 站和非 Webflow 站。本次读到的材料是产品说明和定性客户引言，没有带样本量的公开对照。判断：它证明营销人员可以在已有页面上持续加变体并让系统改流量；变体主要是页面体验，不是带宿主写入动作的功能区块。

**8. CopilotKit / AG-UI。** CopilotKit CEO Atai Barkai 于 2026-01-07 23:29（亚洲/上海）写 MCP Apps 让工具返回小型界面。另一篇 2026-06-04 21:32（亚洲/上海）的帖把 agent UI 分成预先做好的组件和更自由的生成，并写预先注册很多工具会增加 token、选错组件。官方博客的模式是：前端注册动作，危险动作用 human-in-the-loop 停下来等人批准，生成式 UI 在当次对话里画组件。判断：这是运行时生成，不是把一版区块发布给一批用户。雪鸮若要记录「用户实际看到的版本」，这条路要先给每次渲染一个可落日志的版本号；只靠对话当时的生成，事后无法复盘。

**9. ConfigCat。** 官方账号于 2026-07-13 23:09（亚洲/上海）发帖：把 AI 生成的功能放进 feature flag，先给 1% 用户，并保留 kill switch。链接的博客把 flag 写成 vibe coding 的安全网。帖中「2025 年一项研究称 AI 代码问题是人工的 1.7 倍」没有在本次打开原文核对。判断：这是研发侧的发布控制，不是产运改区块。1% 和 kill switch 可以套在雪鸮已发布的区块版本上，它本身不生成区块，也不复用业务动作。

**10. Keak。** 创始人 Fab 于 2026-03-27 21:05（亚洲/上海）发帖：Keak 扫描页面、发现机会、自行修改，并用内置 A/B 继续学；配文写网站转化可以提升 30% 以上。该帖约 25 万次展示。帖子没有客户名、时间范围、基线、样本和是否只统计胜出变体。判断：它是 X 上传播最广的「AI 改站并自动实验」说法，证据停在厂商口号。

### 放进汇报的一个新案例

用 **Coframe 的 L-Nutra 故事** 当新的一页，不要用 Rough 或 Sidekick 代替。Rough 是这次对标的架构基准，Sidekick 是「描述、预览、再改」的对照。L-Nutra 是公开材料里最完整的一条「生成多版、人工选、发布或实验、看利润、按周再改」。

这一页只放这些事实：不到四个月、几十个变体、品牌和增长负责人在产品里批准、实验在 Intelligems、指标是每位访客利润、胜出变体转化 21%、150 万美元是投影的年化利润。旁边写上 Coframe 自己的五问，以及他们承认 L.A.B. Golf 的 30% 没有基线。不要把 Dropbox 158% 或 Replit 410% 放进同一页。

如果听众问的是「下一版怎么控」，同一场汇报里配的机制是下面三条，而不是再找一个带百分比的客户。

### 最值得借鉴的三个机制

1. **契约一次，发布多次。** 采用 Rough 的 Surface、capability schema、`outputSample` 和沙箱。预览打 sample，发布后才打真实实现；写操作走 Mutation，权限留在宿主服务端。capability 不变时，下一轮不发宿主版本。改 schema 或删 capability 会弄坏已发布功能，所以契约变更仍走研发。sample 和提示词按 Rough 隐私政策处理：不要放真实客户数据和秘密；他们的已发布文件目前是公开 URL，雪鸮的版本包不能照这个做。

2. **每个生成结果都是可预览、可发布、可再发布的 checkpoint。** 采用 Superblocks 写明的顺序：提示完成就存 checkpoint，预览不碰生产，发布前跑检查，回退等于把旧 checkpoint 再发布，必要时整段下线。Rough 公开文档写到「发布成为线上版本」和按账号打开，没有写到这一步。Shopify 的自定义应用只有生成者能再改，再 Install 最新版或卸载，粒度更粗。

3. **先记下用户看见的版本，再谈优化。** Builder 把变体写进 `builder.tests.{builderId}`，并用 `testRatio` 分配；关追踪的人保持默认对照。Coframe 的 CEO 确认实验级 holdout 和全局 holdout 同时存在。雪鸮的曝光日志至少要有区块、版本、是否对照、用户或账号。没有这条记录，业务表现无法回到「这个人看见的那一版」。ConfigCat 帖里的 1% 和 kill switch 是这个机制的研发侧开关，不是替代品。

### 仍缺公开证据的问题

- 没有找到同时满足这些条件的公开案例：已有产品页面上的真实功能区块、复用宿主的查询和写入、产运在验收后独立发布、有百分比灰度、失败可回退、记下每个用户看见的版本，并给出带样本量和对照的业务变化。
- Rough 没有公开的命名客户、产运或客户的发布次数、业务指标和曝光日志。按账号打开不等于灰度百分比。
- Sidekick 没有公开的主题区块转化实验。自定义应用明确进不了顾客可见的主题、结账和顾客账户。第三方帖只说明笼统提示的爆炸半径，没有前后业务数字。
- Coframe 的客户数字是厂商故事。L-Nutra 的 21% 只写了胜出变体，150 万美元是投影。没有客户写的失败复盘；失败形态来自 Coframe 自己的方法文。
- 前后端联合交付没有公开跑通的例子。Rough 把必须跑在服务器上的扩展留在插件。Sidekick 应用只组合现有 Admin API。Superblocks 能在自己的平台里生成 SQL 和 API，再通过集成碰企业数据，回退的是 Superblocks 应用版本，不是宿主服务版本。
- 「生成多版之后由 AI 自己读数并提议下一版、产运再决定」这一步，没有一份带曝光日志和业务结果的公开闭环。Coframe 最接近，但读数和再生成的责任在他们的人和算法，客户看到的是批准关口，不是一套可核对的建议记录。

## 引用 / 摘录

- 来源：https://x.com/jladuval/status/2055097572101099781 （2026-05-15 09:26，亚洲/上海）
  > Introducing Rough Features. Rough Features is the first step towards malleable software. Give your users the ability to add their own features without affecting your codebase.
  > 链接卡片：A feature builder, sandboxed inside your product. Engineers define the contract; users build inside it.

- 来源：https://rough.app/how-it-works
  > Define capabilities. One-time setup: define what Features can do, with schemas and sample data.
  > The user tests with sample data. Preview changes aren’t saved.
  > The user makes this build the live version of the Feature.
  > Rough gives you control over which users and accounts can see which features. You can even build a feature internally and enable it for a particular customer.
  > The capabilities you provide to the Rough SDK are the only bridge out of the sandbox. Your existing permission checks run as the signed-in user.

- 来源：https://rough.app/docs/getting-started/react/expose-data
  > The Builder uses `outputSample` to preview Features before they’re published. Use made-up values, never customer data or secrets. Rough receives your schemas and samples, not the implementation code. Published Features call the implementation to access real data; the sample isn’t a fallback for a failing request.
  > The implementation runs in the browser, inside your app. Don’t import a database client or server-only module into it.

- 来源：https://rough.app/docs
  > Don't add write capabilities without asking.

- 来源：https://rough.app/blog/plugin-system-or-app-marketplace
  > When your customers employ developers who want to integrate deeply, when partners will build whole products on top of yours, or when an extension needs to run on your servers. A plugin platform and customer-built features can sit side by side: one for developers, one for everyone else.

- 来源：https://rough.app/privacy
  > Published Feature files, including source archives, are served from public URLs without access control. Anyone with a URL can retrieve them. Do not put secrets or confidential information in prompts, samples or generated code.

- 来源：https://help.shopify.com/en/manual/shopify-admin/productivity-tools/sidekick
  > Sidekick works with your store's data and presents changes for your review before applying them.

- 来源：https://help.shopify.com/en/manual/online-store/themes/customizing-themes/theme-editor/shopify-magic
  > Sidekick writes the result directly into your theme, so you can review it, edit it, and save it without leaving the editor.
  > Review all generated text and code before you publish it.

- 来源：https://help.shopify.com/en/manual/ai-powered-tools/sidekick/generate-apps
  > After you install a generated app, you can review its permissions and uninstall it as you would for any other app.
  > Sidekick can only access your store's Admin API, which includes the following elements: Orders, Products, Customers, Discounts, Content (such as metaobjects, files, menus, and blog posts), and Analytics.
  > Generated apps only work within the Shopify admin. They aren't visible to customers and can't access functions or use data outside the Shopify admin, such as themes, checkout, or customer account apps.
  > Only the staff member who generated an app can edit it with Sidekick.

- 来源：https://x.com/itsHujjat/status/1897804071240908945 （2025-03-07 08:18，亚洲/上海）
  > Shopify Sidekick is available in Theme Customiser now. Merchants can customise sections by just asking sidekick.

- 来源：https://x.com/ddsvibeacademy/status/2118087153574113301 （2026-11-05 05:05，亚洲/上海）
  > Shopify Sidekick in the theme editor, checked against the theme files. One vague prompt changed 14 settings, with 5 shared by every page. A scoped link edit pointed at an unpublished collection. 14 listed, 14 written.

- 来源：https://www.coframe.com/post/1-5m-profit-for-l-nutra
  > Dozens of variants shipped in four months. 21% conversion lift on winning variants. $1.5M+ incremental annualized profit projected from deployed wins.
  > Experiments ran in Intelligems to optimize for profit per visitor, not only CVR.
  > Brand and growth owners approved variants in-app so the voice stayed consistent.

- 来源：https://www.coframe.com/answers/do-ai-ab-testing-tools-work
  > Is the figure for every test, or only for winning variants? Is it measured or projected? Is the time frame stated? What was it compared against? Who reported it?
  > L.A.B. Golf's case study reports a 30% conversion lift in four months. Coframe reported it, and the page gives no baseline and does not say whether the 30% covers every variant or only winners.
  > The costly bugs are broken behavior. A form that stops submitting, an analytics event that stops firing, or a link that loses its tracking parameters can skew a test or hurt revenue while nothing looks wrong on screen.
  > The final launch approval stays with you.

- 来源：https://x.com/joshpxyne/status/2120391343239565612 （2026-11-11 13:41，亚洲/上海）
  > Yes we always have a global holdout in addition to experiment-level holdouts!

- 来源：https://docs.superblocks.com/development-lifecycle/deploy/version-control
  > Track versions as Clark checkpoints. Preview a version before it goes live. Publish a version to production. Roll back by publishing an earlier version. Undeploy an app so end users cannot access it.
  > End users of the app will now see the earlier version the next time they refresh or load the app.

- 来源：https://www.builder.io/c/docs/ab-data-models
  > To track A/B test variations, Builder uses a cookie named `builder.tests.{builderId}`.
  > The `testRatio` sub-property indicates the percentage of time each variation should be shown.

- 来源：https://x.com/ConfigCat/status/2076685377956385009 （2026-07-13 23:09，亚洲/上海）
  > Put AI-generated features behind a feature flag, start with 1% of users, and keep a kill switch ready.

- 来源：https://x.com/fabrice_mayrand/status/2037516260565463288 （2026-03-27 21:05，亚洲/上海）
  > AI can improve the conversion rate of your website 30%+. Keak scans your page, spots opportunities, and makes changes to increase conversions. Built-in A/B testing helps it learn from every experiment and keep improving.

## 后续

- 向 Rough 要一份命名客户：接入后第几次功能发布不再经过宿主发版，写 capability 有没有上生产，以及他们如何知道哪个账号看见了哪个构建。
- 向 Coframe 或 L-Nutra 要实验设计：分母、对照、21% 的统计区间，以及 150 万美元投影的公式。在此之前，汇报页只保留「厂商故事、胜出变体、投影利润」。
- 选一个雪鸮试点区块，只开放一条只读 capability 和一条已有的写 capability，把 Superblocks 的 checkpoint 和 Builder 的变体 cookie 做成自己的版本记录。不要在试点里新增服务端逻辑。
- 用 Sidekick 那次「14 项设置、5 项全站共用」作为验收用例：笼统指令必须被区块边界拦住，发布前要有 diff。
