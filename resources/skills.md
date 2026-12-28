# Agent Skills 学习清单

这份清单收集的是 Agent Skills 相关的仓库和资料。Skill 简单说就是给 AI 助手准备的“技能包”：一个文件夹，里面有一份 SKILL.md 说明书（写清楚这个技能是干什么的、什么时候用、按什么步骤做），有需要的话再带上脚本和参考资料。AI 助手碰到对口的任务时把说明书读进去，就能按固定的方法把事做完，不用每次从零交代。

这是第一批，先放最值得看的官方仓库、规范和几个精选合集，以后看到好的会继续往里加。链接都在 2026-11-26 核对过；第 11、12 条是 2026-12-06 新增并核对的，第 13、14 条是 2026-12-13 新增并核对的，第 15 条是 2026-12-20 新增并核对的，第 16 条是 2026-12-27 新增并核对的。

## 官方出处

### 1. anthropics/skills（Anthropic 官方技能仓库）

Anthropic 官方放出来的示例技能集合，一共十几个，创作文案、写代码、做文档、企业沟通都有。想搞懂“一个 skill 长什么样”，从这里看原版最靠谱，仓库里还带一份空白模板，照着改就能写自己的第一个 skill。

链接：https://github.com/anthropics/skills

### 2. Agent Skills 规范（agentskills.io）

Skill 这个格式的官方说明书：SKILL.md 开头那几行必填信息怎么写、文件夹怎么组织、为什么要“先看简介、用到时再读全文”（规范里管这叫渐进式披露）。内容不长，想自己动手写 skill 之前先把这一页看完，后面少走弯路。

链接：https://agentskills.io/specification

## 官方仓库里值得单独看的单个 skill

### 3. docx（文档技能，官方仓库内）

教 AI 助手创建和修改 Word 文档的技能，带脚本，是官方实际在用的文档能力背后的实现之一。同一个仓库的 skills 文件夹里还有 pdf、pptx、xlsx 三个姊妹技能，处理 PDF、PPT、Excel 的。这几个是目前能看到的“正经生产环境用的 skill”长什么样，想学 skill 怎么带脚本、怎么处理复杂文件，拆这几个看最直观。

链接：https://github.com/anthropics/skills/tree/main/skills/docx

### 4. skill-creator（官方仓库内）

一个“用来写 skill 的 skill”：你跟它说想做什么技能，它会一步步问清楚需求，帮你把 SKILL.md 搭出来，还带了测试和评估的脚本。现阶段不用真拿它干活，先把它的说明书读一遍，能学到官方认为一份好说明书应该交代哪些事。

链接：https://github.com/anthropics/skills/tree/main/skills/skill-creator

### 5. mcp-builder（官方仓库内）

教 AI 助手帮人搭建 MCP 服务器的技能，里面把“怎么把一个外部工具接给 AI 用”的流程写成了步骤。MCP 和工具调用是后面要学的内容，先收藏，等学到 Agent 和工具调用那部分再回来细看，会顺很多。

链接：https://github.com/anthropics/skills/tree/main/skills/mcp-builder

## 社区合集和成套技能库

### 6. superpowers（obra）

社区里很火的一套给编程助手用的技能库，一共十几个 skill，管的是干活的流程：写代码之前先讨论需求、出方案，再按计划一步步做、写测试、做检查。它的价值不在某个具体功能，而是示范了“怎么用一堆 skill 把 AI 的工作习惯管起来”，对理解 Agent 产品怎么设计流程很有参考意义。

链接：https://github.com/obra/superpowers

### 7. awesome-claude-skills（BehiSecc）

一个人工整理的 Claude Skills 精选目录，按文档处理、开发工具、数据分析、写作研究、科学工具等类别分好。适合当索引用：想找某个方向有没有现成 skill，先来这里翻，顺着链接去看原仓库。

链接：https://github.com/BehiSecc/awesome-claude-skills

### 8. awesome-llm-skills（mvanhorn）

同样是精选合集，范围比上面那个宽一点，不只收 Claude 的，还覆盖 Codex、Gemini CLI 等其他 AI 编程工具的 skill 和相关资源。想横向看看不同平台怎么做技能包、生态有什么差别，看这个。

链接：https://github.com/mvanhorn/awesome-llm-skills

### 9. awesome-agent-skills（mvanhorn）

这个合集只收录链接、不把别人的 skill 文件搬进自己仓库，条目都标了类型和支持的平台，分开发、数据、写作、创意、效率等类。它明确写了自己不是官方背书、收录不等于安全审核，这个态度也值得学：用社区 skill 之前先自己看一遍内容，别直接装。

链接：https://github.com/mvanhorn/awesome-agent-skills-1

### 10. pm-skills（phuryn，产品经理技能市场）

专门给产品经理用的技能合集，一共 72 个技能、42 条工作流，分 9 组：从发现新想法、定策略、写需求文档、排优先级、定指标，到规划上线，全是产品经理每天真会干的活。每个技能背后都是一套成熟的产品方法，等于把产品经理的工作手册写成了 AI 能直接照着用的说明书。

现阶段先收藏，不用急着装：等学到产品拆解、写需求文档那部分再回来翻。还有一个中文翻译版（65 个技能），读起来更顺，可以先看中文版弄明白它在干什么，再去看原版。

链接：https://github.com/phuryn/pm-skills
中文版：https://github.com/killvxk/pm-skills-zh

## 新增：官方插件市场与热门社区技能

### 11. claude-plugins-official（Anthropic 官方插件市场）

Anthropic 官方维护的插件市场，里面收的是 Anthropic 自己出的插件，一个插件可以带上若干个 skill。以前想找 skill 得一个个翻仓库，现在官方把自家的 skill 打包成插件放进了这个市场，等于有了一个统一的目录，找起来方便得多，质量也有官方背书。

现阶段先收藏，知道“以后找 skill 先来这个市场翻目录”就行。安装要用 Claude Code 里的插件命令，等学到 Agent、工具调用那部分再回来试。注意官方也在 README 里提醒：装任何插件之前先自己看一眼它包含什么，别直接装不信任的来源。

链接：https://github.com/anthropics/claude-plugins-official

### 12. mattpocock/skills（Matt Pocock 的个人技能库）

社区里星数最高的个人技能库之一（34 万星），作者是做编程教学的 Matt Pocock。它的特点是每个 skill 都很小、很专：比如有一个 skill 专门管“动手之前先逼 AI 把需求问清楚”，另一个专门管“写测试先写一个会失败的，再改到通过”。和 superpowers 那种成套的方法论不一样，这里更像一盒单件小工具，用哪个拿哪个。

对现阶段的意义不在装它干活——它全是给写代码用的——而是看它的设计思路：一个 skill 只管一件小事、写得越具体越好用。等学到 Agent、工具调用那部分，再回来读一两个 skill 的说明书，能直观感受到“好说明书”长什么样。现阶段只收藏。

链接：https://github.com/mattpocock/skills

## 新增：Skill 开始走出编程工具

### 13. Gemini in Chrome 的 Skills（Google 官方）

Google 把 Skill 带进了 Chrome 浏览器。2026-12-10 的更新后，可以直接在对话里描述一件常做的事，让 Gemini 帮着建成一个 skill；skill 还能带上参考文件（比如自己的写作风格说明、检查清单），在打开的网页对口时自动用上。做好的 skill 可以按开放的 SKILL.md 格式导入、导出，换到其他支持这个格式的工具里也能用。

这条对现阶段最实用：Chrome 里的 skill 只能放说明书和参考文件，不能放脚本，也就是不用写代码就能做第一个。适合拿来练手的例子是“把打开的几篇网页整理成固定格式的简报”或“按我的风格说明检查一稿”。注意这个功能还在逐步推送中，桌面版 Chrome、所在地区和账号类型都会影响能不能用上，暂时看不到入口也正常。

链接（Google 官方开发者博客，讲清了格式和导入导出方式）：https://developer.chrome.com/blog/skills-in-gemini-in-chrome

### 14. Skills over MCP（Anthropic 官方，2026-11-24 公开测试）

以前 MCP 解决的是“工具怎么登记上架”，AI 知道有哪些工具能用，但不知道一件具体的事该按什么步骤做好。Skills over MCP 是让提供工具的一方把 skill 和工具一起摆出来：工具说清“能做什么”，skill 说清“这件事怎么做才对”。AI 只在任务对口时才读这份 skill，skill 跟着服务方一起更新，用户不用再单独装一份。官方举的例子有 Shopify 帮商家搭网店、HubSpot 帮新客户上手。

现阶段不用动手装，理解这个分工就够了：以后做 Agent 产品，接入一个工具不算完，还要想清楚要不要连同“做事方法”一起提供。也要记住边界：skill 是服务方随时能改的说明书，还可能指挥 AI 执行操作，所以只连自己信任的服务，来源不明的不要随便接。

链接：https://claude.com/resources/articles/skills-over-mcp-tasks-and-more

### 15. NVIDIA 的已验证 Skill 与签名分发（NVIDIA 官方，2026-12-16）

Skill 越多，越要先问一句：这份说明书是谁发的、装到手里的还是不是原版、装上之后到底有没有用。NVIDIA 这次把这三件事做成了固定流程：先用它开源的 SkillEvaluator 检查质量、安全和实际效果，再给通过检查的 skill 或插件加上签名（可以理解成防伪封条），并附上测评报告。团队还可以把批准过的版本放进自己的内部货架，只让大家装审核过的那一版。

现阶段不用动手装，更不用看里面的操作细节。先记住这个判断顺序就够了：来源可不可信、内容有没有被改过、有没有测过效果。这正好接上评估和失败案例那几课——以后做 Agent 产品，允许用户装第三方 skill 时，产品要回答的也是这三个问题。

链接：https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/

### 16. google/skills（Google 官方技能仓库）

Google 官方维护的技能仓库，收的是教 AI 助手使用 Google 自家产品的说明书，覆盖 Google Cloud、Firebase、Gemini API、Google Ads 和数据分析等方向，Apache 2.0 协议。它不是这周才出现的新仓库，2026 年 4 月就发布了，这周目录还在持续扩充，也已经打包成插件供不同的 AI 编程工具使用，所以补进清单。

现阶段不用装，内容大多是云服务和开发场景，离日常工作比较远。值得看的是它的组织方式：一家大公司把自己几百个产品的用法拆成一本本小说明书，AI 助手碰到对口任务时只翻对应的那一本，而不是把所有文档一股脑塞进上下文。这和第 14 条 Skills over MCP 是同一个思路——工具说清能做什么，skill 说清怎么做才对。等以后做 Agent 产品、要接入某家平台时，先来这里翻目录，看官方自己是怎么拆的。

链接：https://github.com/google/skills

## 现阶段怎么用这份清单

不用挨个装。先把官方仓库和规范看一遍，弄明白 SKILL.md 的结构；再挑 docx 或 skill-creator 一个，把说明书从头读到尾，看看别人是怎么把一件复杂的事拆成步骤写给 AI 的。学完工具调用和 MCP 之后，可以回头看第 14 条，想清楚工具和 skill 的分工；想亲手做第一个 skill，优先试第 13 条那种不用写代码的。以后想往产品方向深挖，清单里的 pm-skills 是专门给产品经理准备的，等学到产品那部分再看。
