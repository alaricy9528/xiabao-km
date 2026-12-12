---
title: 中断与恢复：长跑被打断之后，状态存在哪
publish: true
description: 一张图看懂长任务为什么接不上：打断不挑时机，进程、审批、时间窗都会切；断点处必须留下目标与约束、动作与副作用、待决分叉、外部版本四样，对话记录只存下了其中两样；接法只有两种，判据是这一步动过外部状态没有。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体运行时</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-02 · 智能体运行时</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-13</span>
    </div>
    <h1>中断与恢复：长跑被打断之后，状态存在哪</h1>
    <p class="ka-art-lede">任务一长，就一定会被打断：进程被杀、卡在等人签字、时间窗关上。能不能接着做，不取决于模型多聪明，取决于断点那一刻留下了什么。存下整段对话通常不够——真正决定成败的是已经落地的写操作和外部世界走到了哪一刻。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 断点处要留四样，接法只有两种<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 766" role="img" aria-label="中断与恢复总览：01 执行带被两处断口切成三段并标注三类打断源；02 断点处要留下的四样状态；03 重跑与续跑两种接法及判据；04 四组误读；底部结论是恢复的难点不在存，在让副作用只发生一次">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="150" rx="12"/>
<text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 打断落在哪一刻，不由你挑</text>
<rect class="ka-fblock" x="40" y="94" width="240" height="36" rx="6"/>
<rect x="40" y="94" width="4" height="36" rx="2" fill="var(--ka-muted)"/>
<text class="ka-fsmall" x="56" y="118" style="fill: var(--ka-muted)">已完成：改过三条记录</text>
<rect class="ka-fblock" x="310" y="94" width="240" height="36" rx="6"/>
<rect x="310" y="94" width="4" height="36" rx="2" fill="var(--ka-amber)"/>
<text class="ka-fsmall" x="326" y="118" style="fill: var(--ka-onfill)">跑到一半断了</text>
<rect class="ka-fblock" x="580" y="94" width="280" height="36" rx="6"/>
<rect x="580" y="94" width="4" height="36" rx="2" fill="var(--ka-muted)"/>
<text class="ka-fsmall" x="596" y="118" style="fill: var(--ka-muted)">还没开始：后面五步全空</text>
<polyline points="286,92 300,112 289,112 303,132" fill="none" stroke="var(--ka-muted)" stroke-width="2"/>
<polyline points="556,92 570,112 559,112 573,132" fill="none" stroke="var(--ka-muted)" stroke-width="2"/>
<text class="ka-fsmall" x="296" y="152" style="fill: var(--ka-onfill)">进程被杀</text>
<text class="ka-fsmall" x="566" y="152" style="fill: var(--ka-onfill)">等签字超时</text>
<text class="ka-fsmall" x="656" y="152" style="fill: var(--ka-onfill)">或压缩挤掉</text>
<text class="ka-fsmall" x="40" y="180" style="fill: var(--ka-onfill)">断口不挑时机：跑得动多久是时长上限，接得上才是能力</text>
<rect class="ka-fblock ka-fz-green" x="20" y="206" width="860" height="230" rx="12"/>
<text class="ka-fnum" x="40" y="238" style="fill: var(--ka-green)">02 断点处要留下四样</text>
<rect class="ka-fblock" x="40" y="250" width="400" height="76" rx="8"/>
<text class="ka-ftitle" x="56" y="272">目标与约束</text>
<text class="ka-fsmall" x="56" y="296" style="fill: var(--ka-onfill)">答应交付到哪一步</text>
<text class="ka-fsmall" x="56" y="316" style="fill: var(--ka-onfill)">哪些动作明令不许碰</text>
<rect class="ka-fblock" x="470" y="250" width="400" height="76" rx="8"/>
<text class="ka-ftitle" x="486" y="272">动作与副作用</text>
<text class="ka-fsmall" x="486" y="296" style="fill: var(--ka-onfill)">做过哪些写操作</text>
<text class="ka-fsmall" x="486" y="316" style="fill: var(--ka-onfill)">落到哪个系统的哪条记录</text>
<rect class="ka-fblock" x="40" y="334" width="400" height="76" rx="8"/>
<text class="ka-ftitle" x="56" y="356">待决分叉</text>
<text class="ka-fsmall" x="56" y="380" style="fill: var(--ka-onfill)">哪一步在等谁</text>
<text class="ka-fsmall" x="56" y="400" style="fill: var(--ka-onfill)">等到什么条件才放行</text>
<rect class="ka-fblock" x="470" y="334" width="400" height="76" rx="8"/>
<text class="ka-ftitle" x="486" y="356">外部版本</text>
<text class="ka-fsmall" x="486" y="380" style="fill: var(--ka-onfill)">对话之外的世界停在几点</text>
<text class="ka-fsmall" x="486" y="400" style="fill: var(--ka-onfill)">上游数据被人改过没有</text>
<text class="ka-fsmall" x="40" y="428" style="fill: var(--ka-onfill)">对话记录只存下第一样与第三样，副作用得靠检查点自己记</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="452" width="860" height="150" rx="12"/>
<text class="ka-fnum" x="40" y="484" style="fill: var(--ka-amber)">03 两种接法，判据在有没有动过外部状态</text>
<rect class="ka-fblock" x="40" y="494" width="350" height="82" rx="8"/>
<text class="ka-ftitle" x="56" y="520">重跑一遍</text>
<text class="ka-fsmall" x="56" y="544" style="fill: var(--ka-onfill)">只读任务可以做，代价是多烧一轮</text>
<text class="ka-fsmall" x="56" y="564" style="fill: var(--ka-onfill)">写操作重来，就是同一件事做两遍</text>
<rect class="ka-fblock" x="510" y="494" width="350" height="82" rx="8"/>
<text class="ka-ftitle" x="526" y="520">从检查点续</text>
<text class="ka-fsmall" x="526" y="544" style="fill: var(--ka-onfill)">动过外部状态，只能走这条</text>
<text class="ka-fsmall" x="526" y="564" style="fill: var(--ka-onfill)">要先写幂等键，续跑前对一次账</text>
<line x1="450" y1="494" x2="450" y2="576" stroke="var(--ka-amber)" stroke-width="1" opacity="0.4" stroke-dasharray="4 4"/>
<text class="ka-fsmall" x="40" y="592" style="fill: var(--ka-onfill)">判据只有一条：这一步动过外部状态没有；动过就不能重来</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="618" width="860" height="110" rx="12"/>
<text class="ka-fnum" x="40" y="648" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="674" style="fill: var(--ka-onfill)">存下对话就是存下状态 → 断点处缺的是副作用</text>
<text class="ka-fsmall" x="470" y="674" style="fill: var(--ka-onfill)">重跑一遍最省事 → 写操作做了两遍</text>
<text class="ka-fsmall" x="56" y="702" style="fill: var(--ka-onfill)">恢复等于重试 → 次数用完也没接上</text>
<text class="ka-fsmall" x="470" y="702" style="fill: var(--ka-onfill)">检查点越勤越好 → 写得比跑得还贵</text>
<text class="ka-ftext" x="40" y="756" style="fill: var(--ka-muted)">恢复的难点不在存，在让副作用只发生一次</text>
    </svg>
    <div class="ka-fcap">图注：01 是断口出现的位置与三类打断源，02 是断点处必须留下的四样，03 是重跑与续跑两条路和它们的判据，04 是常被混起来的四种说法；整幅讲的是「断点留下什么」，不是各框架的恢复接口。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>打断不按难度切，按时机切</h2>
  <p class="ka-art-note">三段不是按任务难度分的，是按打断点分的：进程被杀、卡在等签字、时间窗关上，都会把一段活切成两截。厂商标称的「可跑一天」只是时长上限，跑得动不等于接得上，行业基准里跨周目标的通过率只有两成七。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>最容易被漏掉的是副作用</h2>
  <p class="ka-art-note">四样里最容易漏的是副作用：那三条记录已经写进业务系统，重跑就会写第二遍。对话记录天然留下了目标和待决分叉，写操作与外部版本却要靠检查点自己记；记漏了，即使接上也是错的，因为世界已经不是断点前的那个世界。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>判据只有一条：动没动过外部状态</h2>
  <p class="ka-art-note">只读任务丢了可以重来，代价是多烧一轮；动过外部状态的那一步，重来就是重复执行。所以恢复的关键不在断点存在哪，而在给每个写操作一个幂等键，续跑时先对账再动手——对不上，就人工看一眼，而不是再跑一遍。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读的代价</h2>
  <p class="ka-art-note">以为存对话就是存状态，断点处缺的恰恰是副作用；以为重跑最省事，写操作做了两遍；以为恢复等于重试，次数用完也没接上；以为检查点越勤越好，写入的开销超过跑任务本身。这四种错的落点都在账单和事故记录里，不在日志里。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://news.qq.com/rain/a/20261212A02B4N00" target="_blank" rel="noopener">腾讯新闻 2026-12-12</a>（Meta PSIVal：37 个跨周场景、最强通过率 27.6%、虚拟时钟照走）；<a href="https://thecontext.dev/en/briefing/2026-12-12" target="_blank" rel="noopener">The Context 2026-12-12</a>（GPT-6.3 Astra 持久模式单任务 24 小时、价格不变，厂商自报口径）；<a href="https://thelatentdaily.com/digests/daily-digest-2026-12-12" target="_blank" rel="noopener">The Latent Daily 2026-12-12</a>（同一发布的独立摘要）；<a href="https://blog.csdn.net/u130130/article/details/172298617" target="_blank" rel="noopener">CSDN AI 日报 2026-12-12</a>（Mini-Frontier-Lab：29 项长程研发任务、最高成功率 3.4%，聚合转述）。PSIVal 为研究性评测，模拟环境成绩不等同现实可靠性。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/agent-modes/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">智能体运行时</div></a>
    <a class="next" href="learn/d3/agent-modes/agent-modes-knobs/" data-no-popover="true"><div class="kn">先看 →</div><div class="kt">三层控制：模式、计划与思考</div></a>
  </nav>
</div>
