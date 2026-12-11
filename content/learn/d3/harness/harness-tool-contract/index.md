---
title: 工具契约：一个终端能顶掉二十几个工具
publish: true
description: 一张图看懂动作空间该开多大：一条从「一个通用入口」到「几十个专用工具」的宽度光谱，两端的实测都在，差别只在三笔账——定义成本、选择成本与表达成本方向相反，所以最优宽度随模型能力移动。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体架构与执行循环</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-violet)">D3-01 · 智能体架构与执行循环</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-11</span>
    </div>
    <h1>工具契约：一个终端能顶掉二十几个工具</h1>
    <p class="ka-art-lede">给智能体开动作空间，最容易犯的错是「能想到的都包成工具」。工具是要写进上下文、每轮重发的，多一个就多一份固定开销，还多一个选错的可能。反过来只留一个通用入口也不是免费：组合的责任全落回模型。宽度没有标准答案，只有三笔账怎么摊。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 从通用入口到专用工具，三笔账方向相反<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 850" role="img" aria-label="动作空间宽度总览：01 一条宽度光谱，左端一个通用入口、右端几十个专用工具，两端都有实测；02 三笔账随宽度反向移动——定义成本与选择成本越往后越贵，表达成本越往后越省；03 折中做法是把核心工具常驻、扩展工具按需加载，并把前缀冻结；04 四组误读；底部结论是宽度按一次调用能表达多少意图定">
<text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">越往后，专用工具越多</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="210" rx="12"/>
<text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 一条宽度光谱：两端都有人真在用</text>
<rect class="ka-fblock" x="40" y="88" width="300" height="76" rx="8"/>
<text class="ka-ftitle" x="56" y="116">一个通用入口</text>
<text class="ka-fsmall" x="56" y="140" style="fill: var(--ka-muted)">1 个 bash，前缀 0.35K token</text>
<text class="ka-fsmall" x="56" y="160" style="fill: var(--ka-muted)">200 词说明，不规定流程</text>
<rect class="ka-fblock" x="560" y="88" width="300" height="76" rx="8"/>
<text class="ka-ftitle" x="576" y="116">几十个专用工具</text>
<text class="ka-fsmall" x="576" y="140" style="fill: var(--ka-muted)">Codex CLI：23 入口、15.1K</text>
<text class="ka-fsmall" x="576" y="160" style="fill: var(--ka-muted)">Gemini CLI：16 工具、9.5K</text>
<line x1="70" y1="186" x2="830" y2="186" stroke="var(--ka-cyan)" stroke-width="3"/>
<circle cx="70" cy="186" r="8" fill="var(--ka-cyan)"/>
<circle cx="830" cy="186" r="8" fill="var(--ka-cyan)"/>
<circle cx="323" cy="186" r="4" fill="var(--ka-cyan)" opacity="0.45"/>
<circle cx="450" cy="186" r="4" fill="var(--ka-cyan)" opacity="0.45"/>
<circle cx="577" cy="186" r="4" fill="var(--ka-cyan)" opacity="0.45"/>
<text class="ka-fsmall" x="70" y="210" text-anchor="middle" style="fill: var(--ka-onfill)">窄</text>
<text class="ka-fsmall" x="830" y="210" text-anchor="middle" style="fill: var(--ka-onfill)">宽</text>
<text class="ka-fsmall" x="450" y="210" text-anchor="middle" style="fill: var(--ka-onfill)">同一批能力，拆法不同</text>
<text class="ka-fsmall" x="40" y="238" style="fill: var(--ka-onfill)">两端都有胜出的实测：窄端省定义，宽端省步数——宽度是刻度，不是能力</text>
<rect class="ka-fblock ka-fz-green" x="20" y="268" width="860" height="210" rx="12"/>
<text class="ka-fnum" x="40" y="300" style="fill: var(--ka-green)">02 三笔账，随宽度往相反方向走</text>
<text class="ka-ftext" x="56" y="342">定义成本</text>
<rect x="200" y="326" width="400" height="24" rx="6" fill="var(--ka-green)"/>
<text class="ka-fsmall" x="616" y="342" style="fill: var(--ka-onfill)">越往后越贵：schema 每轮重发</text>
<text class="ka-ftext" x="56" y="386">选择成本</text>
<rect x="200" y="370" width="290" height="24" rx="6" fill="var(--ka-green)"/>
<text class="ka-fsmall" x="506" y="386" style="fill: var(--ka-onfill)">越往后越贵：候选多了容易选错</text>
<text class="ka-ftext" x="56" y="430">表达成本</text>
<rect class="ka-fzline-green" x="200" y="414" width="170" height="24" rx="6" fill="none" stroke="var(--ka-green)" stroke-width="2" stroke-dasharray="5 4"/>
<text class="ka-fsmall" x="386" y="430" style="fill: var(--ka-onfill)">越往后越省：一个意图一步到位</text>
<text class="ka-fsmall" x="56" y="462" style="fill: var(--ka-onfill)">两笔往上、一笔往下，最优宽度落在模型能力与任务形态上，没有通用数字</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="492" width="860" height="200" rx="12"/>
<text class="ka-fnum" x="40" y="524" style="fill: var(--ka-amber)">03 折中：把定义拆成常驻与按需</text>
<rect class="ka-fblock" x="40" y="534" width="380" height="88" rx="8"/>
<text class="ka-ftitle" x="56" y="564">核心工具常驻</text>
<text class="ka-fsmall" x="56" y="590" style="fill: var(--ka-muted)">文件、搜索、终端，每轮都在</text>
<rect class="ka-fblock" x="480" y="534" width="380" height="88" rx="8"/>
<text class="ka-ftitle" x="496" y="564">扩展工具按需</text>
<text class="ka-fsmall" x="496" y="590" style="fill: var(--ka-muted)">只给目录与检索入口，用到再取定义</text>
<rect class="ka-fblock" x="40" y="636" width="820" height="44" rx="8"/>
<text class="ka-fsmall" x="56" y="656" style="fill: var(--ka-onfill)">M4 上 40 道题的受控实验：输入 1016k → 545k token，成本降 44%</text>
<text class="ka-fsmall" x="56" y="674" style="fill: var(--ka-onfill)">通过率 88.5% → 93.0%；前缀冻结再省 95.9% 未缓存 token</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="706" width="860" height="108" rx="12"/>
<text class="ka-fnum" x="40" y="736" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="762" style="fill: var(--ka-onfill)">工具越多＝能力越强 → 能力在模型，多出的定义是固定税</text>
<text class="ka-fsmall" x="470" y="762" style="fill: var(--ka-onfill)">一个 bash 什么都能干 → 只在模型能写对脚本时</text>
<text class="ka-fsmall" x="56" y="790" style="fill: var(--ka-onfill)">少给工具＝省 token → 省的是定义，代价是调用次数</text>
<text class="ka-fsmall" x="470" y="790" style="fill: var(--ka-onfill)">窄了就没有约束 → 约束从接口挪到模型自律</text>
<text class="ka-ftext" x="40" y="838" style="fill: var(--ka-muted)">宽度按一次调用能表达多少意图定，不按工具数量定</text>
    </svg>
    <div class="ka-fcap">图注：01 是同一件事的两种极端做法在真实项目里的位置，02 是把两类成本与一类成本摊开看方向，03 是现在的折中做法与它省下的量，04 是常被混起来的四种说法；整幅讲的是「宽度怎么定」，不是工具清单的写法。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>两端都不是新鲜事</h2>
  <p class="ka-art-note">Codex 那 3.3K 词规则（rg 优先、并行读取）在替模型做策略：对弱模型是拐杖，对强模型是笼子。Freehand 只留一个通用入口，把策略、执行、记忆全退回模型——胜负取决于它能否自己拆命令。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三笔账算不出同一个方向</h2>
  <p class="ka-art-note">定义成本是每轮都要付的固定税；选择成本是概率题，候选翻倍、选错的几率也涨；表达成本是步数题。前两笔随宽度涨、第三笔随宽度降，所以没有通用数字——同一个宽度，强模型算得过，弱模型算不过。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>折中改的是付费时机</h2>
  <p class="ka-art-note">延迟加载改的是付费时机：查一次工具目录也要成本，但它发生在小范围，比每轮塞进全部 schema 便宜得多。前缀冻结更进一步——工具声明一动，缓存前缀就断，之后全按未缓存计费，变更只能以追加消息通知。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读的代价</h2>
  <p class="ka-art-note">把工具数量当能力，模型升级后还会继续加，账单先涨、准确率不动；以为一个 bash 万能，换到弱模型就退化成乱试命令；把省定义当成省 token，常换来调用次数翻倍；不把工具定义当上下文，压缩时先砍它。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/2612.02442" target="_blank" rel="noopener">arXiv:2612.02442</a>（Freehand：八个 harness 的干预审计、11 个设置对照与订票案例，预印本作者自报）；<a href="https://news.qq.com/rain/a/20261209A0ER4300" target="_blank" rel="noopener">腾讯新闻 2026-12-09</a>（MiniMax M4 技术报告：工具搜索延迟加载、前缀冻结与 40 题受控实验，聚合转述）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/harness/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">智能体架构与执行循环</div></a>
    <a class="next" href="learn/d3/mcp/mcp-what-it-is/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">MCP 到底约定了什么</div></a>
  </nav>
</div>
