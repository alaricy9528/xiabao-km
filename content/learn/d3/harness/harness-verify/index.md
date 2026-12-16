---
title: 验证闭环：谁来判断这一步做对了
publish: true
description: 一张图看懂智能体执行循环里的验证环节：生成轨交产物、验证轨按事先写好的判据核对，在判决口放行或打回。判据分程序、模型评审、人工三档，成本与可信度相反；自评不算数、测试全绿不等于做完、评审会偏爱自信答案、越严越会卡住正常动作，这四组误读都出在判据不独立。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体架构与执行循环</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-01 · 智能体架构与执行循环</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-17</span>
    </div>
    <h1>验证闭环：谁来判断这一步做对了</h1>
    <p class="ka-art-lede">智能体跑一步，最贵的不是想，是判断。模型生成一个动作很容易，难的是知道它对不对。验证闭环就是执行循环里那道独立核对：拿事先写好的判据去查产出物，合格放行，不合格带着原因打回。这道环节缺位，循环跑得越快，错得越远。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 从两条轨道到判决口，再到三档判据<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1064" role="img" aria-label="验证闭环总览：01 生成轨与验证轨的分工；02 两条轨道并行、每步交接产物并在判决口放行或打回，底部是判定顺序；03 程序判据、模型评审、人工签字三档的强项与代价；04 四组误读；底部结论是验证不是让模型再想一遍，是让外部证据说了算">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="168" rx="12"/>
<text class="ka-fnum" x="40" y="72" style="fill: var(--ka-cyan)">01 要换掉的问题：出卷人和阅卷人是同一个</text>
<rect class="ka-fblock" x="40" y="84" width="820" height="48" rx="8"/>
<rect x="41" y="92" width="4" height="32" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="115">生成轨：模型按目标改文件、调工具，再交产物</text>
<text class="ka-fsmall" x="844" y="114" text-anchor="end" style="fill: var(--ka-onfill)">自评常偏向自己</text>
<rect class="ka-fblock" x="40" y="138" width="820" height="48" rx="8"/>
<rect x="41" y="146" width="4" height="32" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="169">验证轨：拿事先写好的判据核对产物，给出结论</text>
<text class="ka-fsmall" x="844" y="168" text-anchor="end" style="fill: var(--ka-onfill)">它不参与动笔</text>
<text class="ka-fsmall" x="40" y="202" style="fill: var(--ka-onfill)">关键不是多检查一遍，是核对的人手里有模型改不了的依据</text>
<rect class="ka-fblock ka-fz-green" x="20" y="228" width="860" height="380" rx="12"/>
<text class="ka-fnum" x="40" y="258" style="fill: var(--ka-green)">02 核心机制：两条轨道并行，在判决口对账</text>
<rect class="ka-fblock" x="40" y="276" width="560" height="78" rx="10"/>
<text class="ka-fsmall" x="54" y="296" style="fill: var(--ka-onfill)">生成轨：动手</text>
<rect class="ka-fblock" x="52" y="306" width="136" height="36" rx="8"/>
<text class="ka-fsmall" x="120" y="329" text-anchor="middle">目标与约束</text>
<line x1="190" y1="324" x2="210" y2="324" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M210 317 L222 324 L210 331 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="222" y="306" width="162" height="36" rx="8"/>
<text class="ka-fsmall" x="303" y="329" text-anchor="middle">模型改文件 / 调工具</text>
<line x1="386" y1="324" x2="406" y2="324" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M406 317 L418 324 L406 331 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="418" y="306" width="170" height="36" rx="8"/>
<text class="ka-fsmall" x="503" y="329" text-anchor="middle">产出物：代码与动作</text>
<rect class="ka-fblock" x="40" y="372" width="560" height="78" rx="10"/>
<text class="ka-fsmall" x="54" y="392" style="fill: var(--ka-onfill)">验证轨：核对</text>
<rect class="ka-fblock" x="52" y="402" width="136" height="36" rx="8"/>
<text class="ka-fsmall" x="120" y="425" text-anchor="middle">取出事先判据</text>
<line x1="190" y1="420" x2="210" y2="420" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M210 413 L222 420 L210 427 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="222" y="402" width="162" height="36" rx="8"/>
<text class="ka-fsmall" x="303" y="425" text-anchor="middle">跑检查 / 按表打分</text>
<line x1="386" y1="420" x2="406" y2="420" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M406 413 L418 420 L406 427 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="418" y="402" width="170" height="36" rx="8"/>
<text class="ka-fsmall" x="503" y="425" text-anchor="middle">放行，或打回</text>
<line x1="120" y1="342" x2="120" y2="360" stroke="var(--ka-cyan)" stroke-width="2.5" stroke-dasharray="5 3"/>
<path d="M112 360 L128 360 L120 372 Z" fill="var(--ka-cyan)"/>
<line x1="303" y1="342" x2="303" y2="360" stroke="var(--ka-cyan)" stroke-width="2.5" stroke-dasharray="5 3"/>
<path d="M295 360 L311 360 L303 372 Z" fill="var(--ka-cyan)"/>
<line x1="503" y1="342" x2="503" y2="360" stroke="var(--ka-cyan)" stroke-width="2.5" stroke-dasharray="5 3"/>
<path d="M495 360 L511 360 L503 372 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="620" y="282" width="240" height="168" rx="10"/>
<rect x="621" y="292" width="4" height="148" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="638" y="312">判决口</text>
<text class="ka-fsmall" x="638" y="342">放行：证据齐、判据过</text>
<text class="ka-fsmall" x="638" y="368">打回：写明哪条没过</text>
<text class="ka-fsmall" x="638" y="394">升级：判据不够用</text>
<text class="ka-fsmall" x="638" y="428" style="fill: var(--ka-amber)">打回不带原因就是白重试</text>
<rect class="ka-fblock" x="40" y="498" width="820" height="94" rx="10"/>
<text class="ka-ftext" x="56" y="526">判决口按固定顺序走，从便宜到贵</text>
<text class="ka-fsmall" x="56" y="552" style="fill: var(--ka-onfill)">先跑确定性检查，再看语义质量，最后才问人</text>
<text class="ka-fsmall" x="56" y="574" style="fill: var(--ka-onfill)">打回写清没过哪一条；同处两次不过就停下换路；自评不计入放行</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="624" width="860" height="242" rx="12"/>
<text class="ka-fnum" x="40" y="654" style="fill: var(--ka-amber)">03 三条路线：判据从哪来，各自的代价</text>
<rect class="ka-fblock" x="40" y="668" width="820" height="54" rx="8"/>
<rect x="41" y="676" width="4" height="38" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="58" y="692">程序判据｜测试、编译、类型、schema、退出码</text>
<text class="ka-fsmall" x="58" y="714" style="fill: var(--ka-onfill)">便宜、可复算、不讨好；能判对不对，判不了好不好</text>
<rect class="ka-fblock" x="40" y="728" width="820" height="54" rx="8"/>
<rect x="41" y="736" width="4" height="38" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="58" y="752">模型评审｜按评分表逐条对证据打分</text>
<text class="ka-fsmall" x="58" y="774" style="fill: var(--ka-onfill)">能评主观质量，会偏向自信答案；要抽样对照人工校准</text>
<rect class="ka-fblock" x="40" y="788" width="820" height="54" rx="8"/>
<rect x="41" y="796" width="4" height="38" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="58" y="812">人工签字｜只在不可逆与越权的动作前设闸</text>
<text class="ka-fsmall" x="58" y="834" style="fill: var(--ka-onfill)">最贵、难规模化；留给人做取舍，不做逐条复核</text>
<text class="ka-fsmall" x="40" y="858" style="fill: var(--ka-onfill)">判据越自动越省，但自动只能证明你事先写下的条件。</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="882" width="860" height="116" rx="12"/>
<text class="ka-fnum" x="40" y="910" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="938" style="fill: var(--ka-onfill)">自评通过就算数 → 判据要来自外部</text>
<text class="ka-fsmall" x="474" y="938" style="fill: var(--ka-onfill)">测试全绿＝做完 → 只覆盖写了的用例</text>
<text class="ka-fsmall" x="56" y="966" style="fill: var(--ka-onfill)">评审模型不会错 → 要抽样对照人工</text>
<text class="ka-fsmall" x="474" y="966" style="fill: var(--ka-onfill)">验证越严越好 → 卡住正常动作就得改</text>
<text class="ka-fsay" x="40" y="1032" style="fill: var(--ka-muted)">验证不是让模型再想一遍，是让外部证据说了算</text>
    </svg>
    <div class="ka-fcap">图注：01 是生成与验证混在一起的代价，02 是两条轨道在判决口的对账流程，03 是三类判据各自的强项与盲区，04 是四种流传较广的说法；整幅讲的是执行循环怎样用独立证据接住模型的产出。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>自己出卷又自己阅卷，分数一定偏高</h2>
  <p class="ka-art-note">模型解释自己为什么做对了，读起来最有说服力，也最不可信——它对自己刚写的内容有天然偏好。验证环节所以要从生成里拆出来：只读产物与判据，不读它对自己的辩护，也不把它说「完成了」当成信号。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>两条轨在判决口对账，打回要带原因</h2>
  <p class="ka-art-note">生成轨只负责动手交产物，验证轨只负责按判据核对，两者在检查点汇合。打回时写明没过哪一条，下一轮才有的放矢；同一处连着两次不过，说明路走错了，换路比原样重试省。判据写不出来，这一步就不该全自动。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>三档判据，成本与可信度正好相反</h2>
  <p class="ka-art-note">程序判据最便宜也最硬，能反复重算，却只认写下的条件；模型评审能评价好坏，代价是会偏爱自信的答案，越刷分越容易偏离真实质量，得拿人工标样校准；人最贵，留给不可逆的取舍。顺序是先自动，验不了才升级。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都把验证当成了态度问题</h2>
  <p class="ka-art-note">自评、测试全绿、评审模型、越严越好，这四种说法缺的都不是更认真的态度，而是独立判据与覆盖范围：测试只覆盖写了的用例，评审只在被抽样核对过的地方可信。判据过严同样会卡住正常动作，也要按打回率回头调。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/2310.01798" target="_blank" rel="noopener">Huang 等《Large Language Models Cannot Self-Correct Reasoning Yet》</a>（自我纠错在推理任务上的局限）；<a href="https://arxiv.org/abs/2401.10020" target="_blank" rel="noopener">Yuan 等《Self-Rewarding Language Models》</a>（模型自评的偏好偏差）；<a href="https://arxiv.org/abs/2210.10770" target="_blank" rel="noopener">Gao 等《Scaling Laws for Reward Model Overoptimization》</a>（评审分数涨而质量掉）；<a href="https://arxiv.org/abs/2305.20050" target="_blank" rel="noopener">Lightman 等《Let's Verify Step by Step》</a>（过程级验证）；<a href="https://arxiv.org/abs/2410.10934" target="_blank" rel="noopener">Chan 等《Agent-as-a-Judge》</a>（评审代理成本对照）；<a href="https://arxiv.org/abs/2305.11738" target="_blank" rel="noopener">Gou 等《CRITIC》</a>（外部工具参与核对）。均为 2022–2024 公开论文，链接于 2026-12-17 复核。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/harness/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">智能体架构与执行循环</div></a>
    <a class="next" href="learn/d4/llmops/llmops-what-it-is/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">LLMOps：上线之后，运维到底在运什么</div></a>
  </nav>
</div>
