---
title: 智能体评测与可靠性：把「跑成了」拆成成功率、停止与恢复
publish: true
description: 一张图看懂智能体评测与可靠性：评测对象是整条任务轨迹，先要能复跑；成功率分 pass@k 与 pass^k 两个口径；停止条件四条线与失败恢复三件事；四组误读都出在把一次跑通当常态。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体评测与可靠性</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-10 · 智能体评测与可靠性</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-30</span>
    </div>
    <h1>智能体评测与可靠性：把「跑成了」拆成成功率、停止与恢复</h1>
    <p class="ka-art-lede">智能体评测的对象不是一条回复，而是一整条任务轨迹：先能复跑，再量跑得成（成功率）、会停（停止条件）、坏了能回来（失败恢复）三件事。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 智能体评测与可靠性：把「跑成了」拆成成功率、停止与恢复<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1060" role="img" aria-label="智能体评测与可靠性总览：01 一棵树把一条任务轨迹分成跑得成、会停、坏了能回来三枝；02 pass@k 与 pass^k 两个成功率口径的读数条；03 停止条件四条线与失败恢复三件事；04 四组误读；底部结论是可靠不是一次跑成，是换一天还能跑成、会停、坏了能回来">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="236" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 智能体评测管整条任务轨迹，不是一条回复</text>
<rect class="ka-fblock" x="280" y="96" width="340" height="52" rx="8"/>
<rect x="281" y="106" width="4" height="32" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="296" y="118">一条任务轨迹</text>
<text class="ka-fsmall" x="296" y="138" style="fill: var(--ka-onfill)">冻结环境快照与评分器，换一天能复跑</text>
<path d="M450 148 V172 M160 172 H740 M160 172 V186 M450 172 V186 M740 172 V186" fill="none" stroke="var(--ka-cyan)" stroke-width="2"/>
<rect class="ka-fblock" x="36" y="186" width="248" height="66" rx="8"/>
<rect x="37" y="196" width="4" height="46" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="54" y="212">跑得成 · 成功率</text>
<text class="ka-fsmall" x="54" y="236" style="fill: var(--ka-onfill)">多次全过率 + 可复跑环境</text>
<rect class="ka-fblock" x="326" y="186" width="248" height="66" rx="8"/>
<rect x="327" y="196" width="4" height="46" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="344" y="212">会停 · 停止条件</text>
<text class="ka-fsmall" x="344" y="236" style="fill: var(--ka-onfill)">到线就停，该交回人就交回</text>
<rect class="ka-fblock" x="616" y="186" width="248" height="66" rx="8"/>
<rect x="617" y="196" width="4" height="46" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="634" y="212">坏了能回来 · 恢复</text>
<text class="ka-fsmall" x="634" y="236" style="fill: var(--ka-onfill)">断点续、可回滚、重做幂等</text>
<text class="ka-fsmall" x="40" y="270" style="fill: var(--ka-onfill)">同一条轨迹只量三件事：跑得成、会停、坏了能回来</text>
<rect class="ka-fblock ka-fz-green" x="20" y="296" width="860" height="206" rx="12"/>
<text class="ka-fnum" x="40" y="326" style="fill: var(--ka-green)">02 成功率报两个口径：能不能做到，和能不能每次都做到</text>
<rect class="ka-fblock" x="40" y="340" width="820" height="64" rx="8"/>
<rect x="41" y="350" width="4" height="44" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="58" y="364">pass@k · 能力上界：k 次里成 1 次就算过</text>
<text class="ka-fsmall" x="58" y="388" style="fill: var(--ka-onfill)">单次 88%，k=5 → 1 − 0.12⁵ ≈ 99.99%　回答：这模型会不会做</text>
<rect class="ka-fblock" x="40" y="412" width="820" height="64" rx="8"/>
<rect x="41" y="422" width="4" height="44" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="58" y="436">pass^k · 可交付：k 次全成才算过</text>
<text class="ka-fsmall" x="58" y="460" style="fill: var(--ka-onfill)">单次 88%，k=5 → 0.88⁵ ≈ 53%　回答：敢不敢写进对外承诺</text>
<text class="ka-fsmall" x="40" y="496" style="fill: var(--ka-onfill)">对外承诺引后一个数；两个数一起报，才分得清能力不足还是不稳定</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="518" width="860" height="298" rx="12"/>
<text class="ka-fnum" x="40" y="548" style="fill: var(--ka-amber)">03 停止条件管不越界，失败恢复管不白做</text>
<text class="ka-ftext" x="40" y="580">停止条件：四条线，到线就停</text>
<rect class="ka-fblock" x="40" y="592" width="195" height="72" rx="8"/>
<rect x="41" y="602" width="4" height="52" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="618">完成判定</text>
<text class="ka-fsmall" x="56" y="642" style="fill: var(--ka-onfill)">有证据才算做完</text>
<rect class="ka-fblock" x="250" y="592" width="195" height="72" rx="8"/>
<rect x="251" y="602" width="4" height="52" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="266" y="618">预算上限</text>
<text class="ka-fsmall" x="266" y="642" style="fill: var(--ka-onfill)">步数 / Token / 花费</text>
<rect class="ka-fblock" x="460" y="592" width="195" height="72" rx="8"/>
<rect x="461" y="602" width="4" height="52" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="476" y="618">连续失败</text>
<text class="ka-fsmall" x="476" y="642" style="fill: var(--ka-onfill)">同一步错 N 次即停</text>
<rect class="ka-fblock" x="670" y="592" width="195" height="72" rx="8"/>
<rect x="671" y="602" width="4" height="52" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="686" y="618">交回人</text>
<text class="ka-fsmall" x="686" y="642" style="fill: var(--ka-onfill)">越权 / 不可逆动作</text>
<text class="ka-ftext" x="40" y="690">失败恢复：三件事按顺序问</text>
<rect class="ka-fblock" x="40" y="702" width="263" height="72" rx="8"/>
<rect x="41" y="712" width="4" height="52" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="728">断点</text>
<text class="ka-fsmall" x="56" y="752" style="fill: var(--ka-onfill)">从哪一步续，状态落到可续处</text>
<rect class="ka-fblock" x="318" y="702" width="263" height="72" rx="8"/>
<rect x="319" y="712" width="4" height="52" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="334" y="728">回滚</text>
<text class="ka-fsmall" x="334" y="752" style="fill: var(--ka-onfill)">已做的动作能不能撤回</text>
<rect class="ka-fblock" x="596" y="702" width="263" height="72" rx="8"/>
<rect x="597" y="712" width="4" height="52" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="612" y="728">幂等</text>
<text class="ka-fsmall" x="612" y="752" style="fill: var(--ka-onfill)">重做不重复扣款、重复发</text>
<text class="ka-fsmall" x="40" y="800" style="fill: var(--ka-onfill)">没有幂等的重跑，比不跑更糟；到线不停只会多烧预算</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="832" width="860" height="170" rx="12"/>
<text class="ka-fnum" x="40" y="860" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="888" style="fill: var(--ka-onfill)">「跑通一次就算可靠」→ 单次 88%，连做五次全过只剩 53%</text>
<text class="ka-fsmall" x="56" y="918" style="fill: var(--ka-onfill)">「平均分高就稳」→ 长尾任务一次失败就前功尽弃，看分布不看均值</text>
<text class="ka-fsmall" x="56" y="948" style="fill: var(--ka-onfill)">「失败重跑就好」→ 没有幂等的重跑会重复扣款、重复发</text>
<text class="ka-fsmall" x="56" y="978" style="fill: var(--ka-onfill)">「评测就是问答题」→ 要考多步轨迹，环境与评分器一起冻结</text>
<text class="ka-fsay" x="40" y="1038" style="fill: var(--ka-muted)">可靠不是一次跑成，是换一天还能跑成、会停、坏了能回来</text>
    </svg>
    <div class="ka-fcap">图注：01 用一棵树把一条任务轨迹分成跑得成、会停、坏了能回来三枝，02 是 pass@k 与 pass^k 两个成功率口径的读法，03 是停止条件四条线与失败恢复三件事，04 是四种常见说法；整幅讲的是智能体可靠要能复跑、会停、能恢复，而不是一次成功。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>智能体评测管整条任务轨迹，不是一条回复</h2>
  <p class="ka-art-note">单轮问答只看一条回复，智能体却要对整条轨迹负责：换个环境、换个步数就换结果。环境快照、工具返回和模型调用要一起冻结、复跑同一条任务；跑成一次只是起点，后面三本账才决定能不能交付。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>成功率两个口径：能力上界与可交付</h2>
  <p class="ka-art-note">两个口径回答不同问题：能不能做到看 pass@k，能不能每次都做到看 pass^k。单次 88% 连做五次全过只剩约 53%；对外承诺该引后一个。两个数一起报，才分得清是能力不足还是不稳定。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>停止条件管不越界，失败恢复管不白做</h2>
  <p class="ka-art-note">停止线把任务框在预算内：完成要有证据，步数、花费、连续失败与越权动作各有一条线，到线就停、该交回人就交回。恢复要落在可续的状态上，重做前先问会不会重复扣款或重复发；没有幂等的重跑，比不跑更糟。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都把一次跑通当常态</h2>
  <p class="ka-art-note">四组误读都来自把一次当常态：一次跑通不代表能复现，均值掩盖长尾，重跑不设防会重复副作用，拿问答分数当任务分数。判据很朴素：换一个环境、隔一天再跑，成功率与停止、恢复表现仍在同一档，才谈得上可靠。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/2406.12045" target="_blank" rel="noopener">τ-bench（arXiv:2406.12045）</a>（pass^k 多次全过口径）；<a href="https://arxiv.org/abs/2308.03688" target="_blank" rel="noopener">AgentBench（arXiv:2308.03688）</a>（多环境任务评测）；<a href="https://arxiv.org/abs/2311.12983" target="_blank" rel="noopener">GAIA（arXiv:2311.12983）</a>（真实任务与可复跑验证）；<a href="https://www.anthropic.com/engineering/building-effective-agents" target="_blank" rel="noopener">Anthropic，Building effective agents</a>（验证闭环与停止条件）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/agent-reliability/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">智能体评测与可靠性</div></a>
    <a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a>
  </nav>
</div>
