---
title: 上下文压缩：摘要留下的与丢掉的是什么
publish: true
description: 一张图看懂上下文压缩的去留机制：长轨迹进压缩器后分成留下、丢掉、留指针三份；三种触发决定谁在定去留；丢掉的东西靠摘要、确定性指针或窗口外文件补回——可恢复性才是压缩成败的分水岭。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>上下文工程与智能体记忆</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-08 · 上下文工程与智能体记忆</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-21</span>
    </div>
    <h1>上下文压缩：摘要留下的与丢掉的是什么</h1>
    <p class="ka-art-lede">窗口装不下整段历史，模型就看不到超出部分。压缩动作只干一件事：把旧轨迹分成留下、丢掉与留指针三份；何时压、谁来定去留、丢掉的东西还能不能回来，决定它是省了 token 还是丢了依据。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 上下文压缩的去留：留什么、丢什么、丢了怎么回来<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1040" role="img" aria-label="上下文压缩总览：01 长轨迹进压缩器后分三份去向，留下进摘要、丢掉不再进、留指针可回查；02 三种触发，阈值触发、模型自决 AutoCompact、溢出兜底；03 三种压法的留下与代价对照；04 四组误读；底部结论是压缩不是把历史变短，是决定哪些依据还能回来">
      <text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">长轨迹 → 短摘要</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="268" rx="12"/>
      <text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 压缩做什么：一条长轨迹，三份去向</text>
      <rect class="ka-fblock" x="44" y="92" width="200" height="168" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="45" y="102" width="4" height="26" rx="2"/>
      <text class="ka-ftext" x="62" y="122">压缩前的窗口</text>
      <text class="ka-fsmall" x="62" y="152" style="fill: var(--ka-muted)">任务目标与约束</text>
      <text class="ka-fsmall" x="62" y="178" style="fill: var(--ka-muted)">读过的文件与命令</text>
      <text class="ka-fsmall" x="62" y="204" style="fill: var(--ka-muted)">工具回执与报错</text>
      <text class="ka-fsmall" x="62" y="230" style="fill: var(--ka-muted)">被否决的路线</text>
      <line x1="250" y1="176" x2="274" y2="176" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="288,176 274,165 274,187" fill="var(--ka-cyan)"/>
      <rect class="ka-fblock" x="294" y="128" width="148" height="96" rx="10"/>
      <text class="ka-ftitle" x="368" y="162" text-anchor="middle">压缩器</text>
      <text class="ka-fsmall" x="368" y="190" text-anchor="middle" style="fill: var(--ka-muted)">摘要 · 丢弃</text>
      <text class="ka-fsmall" x="368" y="212" text-anchor="middle" style="fill: var(--ka-muted)">留指针</text>
      <line x1="448" y1="176" x2="472" y2="176" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="486,176 472,165 472,187" fill="var(--ka-cyan)"/>
      <rect class="ka-fblock" x="492" y="92" width="368" height="52" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="493" y="100" width="4" height="36" rx="2"/>
      <text class="ka-fsmall" x="508" y="123">留下·进摘要</text>
      <text class="ka-fsmall" x="618" y="123" style="fill: var(--ka-onfill)">结论、约束、决策理由、未完成步骤</text>
      <rect class="ka-fblock" x="492" y="150" width="368" height="52" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="493" y="158" width="4" height="36" rx="2"/>
      <text class="ka-fsmall" x="508" y="181">丢掉·不进</text>
      <text class="ka-fsmall" x="618" y="181" style="fill: var(--ka-onfill)">重复输出、原始长日志、被否决路线</text>
      <rect class="ka-fblock" x="492" y="208" width="368" height="52" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="493" y="216" width="4" height="36" rx="2"/>
      <text class="ka-fsmall" x="508" y="239">留指针·可回查</text>
      <text class="ka-fsmall" x="618" y="239" style="fill: var(--ka-onfill)">文件路径、命令、可回查的位置</text>
      <text class="ka-fsmall" x="40" y="292" style="fill: var(--ka-onfill)">去留按任务相关性分，不按字数平摊——压错一份，后面每一步都在缺依据</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="326" width="860" height="250" rx="12"/>
      <text class="ka-fnum" x="40" y="358" style="fill: var(--ka-green)">02 什么时候压：触发方式决定谁在定去留</text>
      <rect class="ka-fblock" x="38" y="376" width="266" height="164" rx="10"/>
      <rect class="ka-fbar ka-fbar-green" x="39" y="386" width="4" height="26" rx="2"/>
      <text class="ka-ftext" x="54" y="408">阈值触发</text>
      <text class="ka-fsmall" x="54" y="434" style="fill: var(--ka-muted)">窗口快满时触发压缩</text>
      <text class="ka-fsmall" x="54" y="458" style="fill: var(--ka-muted)">被动，可预期在那一轮</text>
      <text class="ka-fsmall" x="54" y="482" style="fill: var(--ka-muted)">常拖到剩余格数不够</text>
      <text class="ka-fsmall" x="54" y="506" style="fill: var(--ka-muted)">连摘要本身都快放不下</text>
      <text class="ka-fsmall" x="54" y="530" style="fill: var(--ka-muted)">代价：去留由规则决定</text>
      <rect class="ka-fblock" x="316" y="376" width="266" height="164" rx="10"/>
      <rect class="ka-fbar ka-fbar-green" x="317" y="386" width="4" height="26" rx="2"/>
      <text class="ka-ftext" x="332" y="408">模型自决·AutoCompact</text>
      <text class="ka-fsmall" x="332" y="434" style="fill: var(--ka-muted)">模型学会何时压、留什么、怎么续</text>
      <text class="ka-fsmall" x="332" y="458" style="fill: var(--ka-muted)">先用判断修正过的轨迹微调</text>
      <text class="ka-fsmall" x="332" y="482" style="fill: var(--ka-muted)">再以任务成败做奖励</text>
      <text class="ka-fsmall" x="332" y="506" style="fill: var(--ka-muted)">SWE-bench Verified +9.2 分</text>
      <text class="ka-fsmall" x="332" y="530" style="fill: var(--ka-muted)">SWE-PolyBench +5.0 分</text>
      <rect class="ka-fblock" x="594" y="376" width="266" height="164" rx="10"/>
      <rect class="ka-fbar ka-fbar-green" x="595" y="386" width="4" height="26" rx="2"/>
      <text class="ka-ftext" x="610" y="408">溢出兜底</text>
      <text class="ka-fsmall" x="610" y="434" style="fill: var(--ka-muted)">窗口溢出才触发压缩</text>
      <text class="ka-fsmall" x="610" y="458" style="fill: var(--ka-muted)">规则或固定摘要器接手</text>
      <text class="ka-fsmall" x="610" y="482" style="fill: var(--ka-muted)">只求不崩，不求留对</text>
      <text class="ka-fsmall" x="610" y="506" style="fill: var(--ka-muted)">16K 窄窗口最先走到</text>
      <text class="ka-fsmall" x="610" y="530" style="fill: var(--ka-muted)">代价：该留的按位置丢</text>
      <text class="ka-fsmall" x="40" y="562" style="fill: var(--ka-onfill)">三档常叠着用：平时阈值、能自决的模型自己压、溢出交给兜底——谁定去留，谁就得知道什么不能丢</text>
      <rect class="ka-fblock ka-fz-amber" x="20" y="584" width="860" height="262" rx="12"/>
      <text class="ka-fnum" x="40" y="616" style="fill: var(--ka-amber)">03 丢掉之后：可不可恢复决定压缩成败</text>
      <text class="ka-fsmall" x="56" y="642" style="fill: var(--ka-onfill)">压法</text>
      <text class="ka-fsmall" x="250" y="642" style="fill: var(--ka-onfill)">留下什么</text>
      <text class="ka-fsmall" x="560" y="642" style="fill: var(--ka-onfill)">代价与补救</text>
      <rect class="ka-fblock" x="38" y="650" width="824" height="46" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="39" y="658" width="4" height="30" rx="2"/>
      <text class="ka-ftext" x="56" y="679">摘要成文</text>
      <text class="ka-fsmall" x="250" y="679" style="fill: var(--ka-onfill)">结论、约束、决策理由</text>
      <text class="ka-fsmall" x="560" y="679" style="fill: var(--ka-onfill)">数字、路径、报错被抹，关键项原样摘</text>
      <rect class="ka-fblock" x="38" y="704" width="824" height="46" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="39" y="712" width="4" height="30" rx="2"/>
      <text class="ka-ftext" x="56" y="733">留确定性指针</text>
      <text class="ka-fsmall" x="250" y="733" style="fill: var(--ka-onfill)">位置与回查路径</text>
      <text class="ka-fsmall" x="560" y="733" style="fill: var(--ka-onfill)">训练免费、附指针，恢复再读一次</text>
      <rect class="ka-fblock" x="38" y="758" width="824" height="46" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="39" y="766" width="4" height="30" rx="2"/>
      <text class="ka-ftext" x="56" y="787">外置成文件笔记</text>
      <text class="ka-fsmall" x="250" y="787" style="fill: var(--ka-onfill)">窗口外的外部状态</text>
      <text class="ka-fsmall" x="560" y="787" style="fill: var(--ka-onfill)">不占窗口，回来自己找，找不到等于丢</text>
      <text class="ka-fsmall" x="40" y="828" style="fill: var(--ka-onfill)">可恢复的压缩才敢压狠：摘要留结论，指针留退路，文件留原文</text>
      <rect class="ka-fblock ka-fz-violet" x="20" y="860" width="860" height="126" rx="12"/>
      <text class="ka-fnum" x="40" y="892" style="fill: var(--ka-violet)">04 四组误读</text>
      <text class="ka-fsmall" x="40" y="920" style="fill: var(--ka-onfill)">压得越短越省——压丢约束与状态，返工更贵</text>
      <text class="ka-fsmall" x="458" y="920" style="fill: var(--ka-onfill)">摘要替代原文——结论还在，数字与路径没了</text>
      <text class="ka-fsmall" x="40" y="952" style="fill: var(--ka-onfill)">压缩只是成本项——它是正确性项，留错就缺依据</text>
      <text class="ka-fsmall" x="458" y="952" style="fill: var(--ka-onfill)">模型自己会记得——跨调用不读回就等于不在</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="994" width="860" height="36" rx="10"/>
      <text class="ka-ftitle" x="44" y="1018">压缩不是把历史变短，是决定哪些依据还能回来——摘要留结论，指针留退路</text>
    </svg>
    <div class="ka-fcap">图注：01 是一条长轨迹被压缩器分成留下、丢掉、留指针三份去向；02 是阈值、模型自决与溢出兜底三种触发各自谁来定去留；03 是摘要、确定性指针、外置文件三种压法留下什么、代价与补救；04 是常被打包成一句「压短省钱」的几种误读；整幅讲的是压缩的去留机制与可恢复性，不是参数清单。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>压缩不是变短，是分三份去向</h2>
  <p class="ka-art-note">窗口装不下整段历史，超出的部分模型根本读不到；压缩就是替它决定哪几段进、哪几段出。去留按任务相关性分，不是按字数平摊——结论与约束占得少，却决定后面每一步往哪走。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>谁在决定去留：三种触发</h2>
  <p class="ka-art-note">阈值触发只看剩余格数，不知道哪段还有用；拖到快满才压，连摘要都放不下。模型自决把何时压、留什么、怎么续变成可训练策略：用判断修正轨迹微调，再以任务成败奖励；窄与宽窗口都受益，去留信息来自任务本身。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>丢掉之后：能不能回来</h2>
  <p class="ka-art-note">摘要丢细节没错，错在把数字、路径、报错栈也当可丢项——它们恰恰是下一步的判据。留指针训练免费：按语义代价从低到高移除，再给移走部分附确定性指针可回原处恢复；代价是再读一次，值不值得回查按任务掂量。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读的代价</h2>
  <p class="ka-art-note">四组误读都源于把压缩当长度问题。它其实是依据问题：压错一项，模型不会报错，只会基于缺前提的摘要继续做，错误在几步后才显形。可恢复性与分类规则要提前设计，不能等窗口满了交给固定摘要器。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents" target="_blank" rel="noopener">Anthropic：Effective context engineering for AI agents</a>（compaction 作为长程智能体的核心上下文手段）；<a href="https://arxiv.org/abs/2610.02163" target="_blank" rel="noopener">arXiv:2610.02163</a>（AutoCompact：模型自决何时压、留什么、怎么续，判断修正轨迹微调 + 任务成败奖励）；<a href="https://www.wakib.ai/en/articles/new-method-lets-ai-agents-forget-context-then-recall-it-20261216" target="_blank" rel="noopener">Context Bookmarking</a>（Kim、Cheang、Ramanathan、Deoras，2026-12-08 arXiv，训练免费、确定性指针可恢复）；<a href="https://ainews.leverageai.com.au/case/nvidia-model-driven-context-management" target="_blank" rel="noopener">NVIDIA：Model-driven context management</a>（2026-11-25 arXiv，GPT 每次压缩中位缩 3.7 倍、19% 压缩后回查归档）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/context-memory/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">上下文工程与智能体记忆</div></a>
    <a class="next" href="learn/d3/context-memory/context-what-it-is/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">上下文工程：每一步只把该看的放进窗口</div></a>
  </nav>
</div>
