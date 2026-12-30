---
title: 微调定制：改行为叠一层，补知识靠检索
publish: true
description: 一张图看懂微调定制：托管、自部署、端侧三条路线上再叠一层定制；全量、LoRA·QLoRA、蒸馏三条做法各改多少参数；提示词、检索、微调的分工；微调不是往模型里灌知识。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>大模型全景</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-01 · 大模型全景</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-31</span>
    </div>
    <h1>微调定制：改行为叠一层，补知识靠检索</h1>
    <p class="ka-art-lede">微调不是重造一个模型，而是在选好的底座路线上再叠一层：用自己的数据改它的行为与格式；补事实与术语，仍交给检索。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 微调定制：改行为叠一层，补知识靠检索<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1120" role="img" aria-label="微调定制总览：01 三层叠带把业务输出、定制层、底座路线叠在一起；02 全量微调、LoRA·QLoRA、蒸馏特化三条路线各改多少参数；03 提示词、检索增强、微调三种手法的分工；04 四组误读；底部结论是定制不是把模型重造一遍，改行为叠一层，补知识走检索">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="252" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 定制不是换路线，是在已选路线上再叠一层</text>
<rect class="ka-fblock" x="40" y="92" width="540" height="54" rx="8"/>
<rect x="41" y="102" width="4" height="34" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="115">业务输出：格式服从 · 术语口吻 · 判别边界</text>
<text class="ka-fsmall" x="58" y="137" style="fill: var(--ka-onfill)">要的就是这一层的差别</text>
<rect class="ka-fblock" x="40" y="166" width="540" height="54" rx="8"/>
<rect x="41" y="176" width="4" height="34" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="189">定制层：全量微调 / LoRA·QLoRA / 蒸馏特化</text>
<text class="ka-fsmall" x="58" y="211" style="fill: var(--ka-onfill)">只用自己的数据再训练，不换底座</text>
<rect class="ka-fblock" x="40" y="240" width="540" height="40" rx="8"/>
<rect x="41" y="246" width="4" height="28" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="267">底座路线：托管 API / 自部署 / 端侧</text>
<text class="ka-fsmall" x="604" y="108" style="fill: var(--ka-onfill)">自下而上：底座 → 定制 → 输出</text>
<text class="ka-fsmall" x="604" y="138" style="fill: var(--ka-onfill)">定制层叠在任一路线上</text>
<text class="ka-fsmall" x="604" y="168" style="fill: var(--ka-onfill)">托管、自部署、端侧都能叠</text>
<text class="ka-fsmall" x="604" y="198" style="fill: var(--ka-onfill)">换了路线不必重选定制方式</text>
<text class="ka-fsmall" x="40" y="282" style="fill: var(--ka-onfill)">底座路线决定能不能拿到、放在哪；定制层只决定输出像不像你要的那一个</text>
<rect class="ka-fblock ka-fz-green" x="20" y="316" width="860" height="246" rx="12"/>
<text class="ka-fnum" x="40" y="346" style="fill: var(--ka-green)">02 三条定制路线：改多少参数、要什么、适合谁</text>
<rect class="ka-fblock" x="40" y="364" width="260" height="128" rx="8"/>
<rect x="41" y="374" width="4" height="44" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="58" y="392">全量微调</text>
<text class="ka-fsmall" x="58" y="420" style="fill: var(--ka-onfill)">改全部参数</text>
<text class="ka-fsmall" x="58" y="446" style="fill: var(--ka-onfill)">千条级示范 + 多卡</text>
<text class="ka-fsmall" x="58" y="472" style="fill: var(--ka-onfill)">差异大、自有基座</text>
<rect class="ka-fblock" x="320" y="364" width="260" height="128" rx="8"/>
<rect x="321" y="374" width="4" height="44" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="338" y="392">LoRA · QLoRA</text>
<text class="ka-fsmall" x="338" y="420" style="fill: var(--ka-onfill)">只训低秩增量矩阵</text>
<text class="ka-fsmall" x="338" y="446" style="fill: var(--ka-onfill)">约 0.1%–1% 参数，单卡</text>
<text class="ka-fsmall" x="338" y="472" style="fill: var(--ka-onfill)">最常用，可多套插拔</text>
<rect class="ka-fblock" x="600" y="364" width="260" height="128" rx="8"/>
<rect x="601" y="374" width="4" height="44" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="618" y="392">蒸馏特化</text>
<text class="ka-fsmall" x="618" y="420" style="fill: var(--ka-onfill)">大模型教小模型</text>
<text class="ka-fsmall" x="618" y="446" style="fill: var(--ka-onfill)">换成本与延迟</text>
<text class="ka-fsmall" x="618" y="472" style="fill: var(--ka-onfill)">能力压进小模型</text>
<text class="ka-fsmall" x="40" y="522" style="fill: var(--ka-onfill)">改动量：全量 100% → LoRA 约 0.1%–1% → 蒸馏 重训一个小模型</text>
<text class="ka-fsmall" x="40" y="546" style="fill: var(--ka-onfill)">改得越少越便宜、越容易回滚；改得越多越灵活，也越容易洗掉原有能力</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="582" width="860" height="262" rx="12"/>
<text class="ka-fnum" x="40" y="612" style="fill: var(--ka-amber)">03 三种手法分工：改输入、补知识、改行为</text>
<rect class="ka-fblock" x="40" y="626" width="820" height="56" rx="8"/>
<rect x="41" y="634" width="4" height="40" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="648">提示词</text>
<text class="ka-fsmall" x="178" y="648" style="fill: var(--ka-onfill)">改输入、不改权重：格式与流程约束，换一版立刻生效</text>
<text class="ka-fsmall" x="178" y="670" style="fill: var(--ka-onfill)">代价：约束一多就不稳，管不住模型的内在倾向</text>
<rect class="ka-fblock" x="40" y="688" width="820" height="56" rx="8"/>
<rect x="41" y="696" width="4" height="40" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="710">检索增强</text>
<text class="ka-fsmall" x="178" y="710" style="fill: var(--ka-onfill)">补事实与术语：能更新、能追到来源，随时改库</text>
<text class="ka-fsmall" x="178" y="732" style="fill: var(--ka-onfill)">代价：检索不到的东西它理解不了，也不改做事方式</text>
<rect class="ka-fblock" x="40" y="750" width="820" height="56" rx="8"/>
<rect x="41" y="758" width="4" height="40" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="772">微调</text>
<text class="ka-fsmall" x="178" y="772" style="fill: var(--ka-onfill)">改行为与判别：格式服从、口吻、该拒就拒</text>
<text class="ka-fsmall" x="178" y="794" style="fill: var(--ka-onfill)">代价：要示范数据与评测集，更新慢、易遗忘、知识会过期</text>
<text class="ka-fsmall" x="40" y="830" style="fill: var(--ka-onfill)">顺序：先提示、再检索，两者都补不齐才轮到微调</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="862" width="860" height="170" rx="12"/>
<text class="ka-fnum" x="40" y="892" style="fill: var(--ka-violet)">04 四组误读，都把微调当成万能工具</text>
<text class="ka-fsmall" x="56" y="920" style="fill: var(--ka-onfill)">「微调=把知识灌进模型」→ 灌进去的事实会过期、会编，知识走检索</text>
<text class="ka-fsmall" x="56" y="950" style="fill: var(--ka-onfill)">「数据越多越好」→ 千条干净示范常胜过万条噪声</text>
<text class="ka-fsmall" x="56" y="980" style="fill: var(--ka-onfill)">「微调完就不用测」→ 冻结评测集，盯住格式服从与通用能力两头</text>
<text class="ka-fsmall" x="56" y="1010" style="fill: var(--ka-onfill)">「换基座还能接着用」→ 基座一升级，适配层多半要重训重测</text>
<text class="ka-fsay" x="40" y="1092" style="fill: var(--ka-muted)">定制不是把模型重造一遍：改行为叠一层，补知识走检索</text>
    </svg>
    <div class="ka-fcap">图注：01 用三层叠带说明定制是叠在已选路线上的那一层，02 是三条定制路线各改多少参数、要什么，03 是提示词、检索增强、微调三种手法的分工，04 是四种常见说法；整幅讲的是改行为靠微调、补知识靠检索。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>定制不是换路线，是在路线上再叠一层</h2>
  <p class="ka-art-note">托管、自部署、端侧是拿到模型的三条路，微调是选完路之后再叠的一层：它不换底座，只用自己的数据把输出往目标拉。同一套定制数据通常能挂在不同路线上跑，换了路线不必重选定制方式。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三条定制路线：改多少参数、要什么、适合谁</h2>
  <p class="ka-art-note">全量微调改全部参数，最灵活，数据与显存最贵，容易洗掉原有能力；LoRA 冻结原权重只训一对低秩增量，单卡能跑、可多套插拔；蒸馏把大模型输出教给小模型，换成本与延迟不换新能力。选哪条看要改的行为面。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>三种手法分工：改输入、补知识、改行为</h2>
  <p class="ka-art-note">三件事别混：格式与流程约束先写进提示词，立刻生效；事实与术语靠检索补，能更新、能追来源；只有模型稳定地不按那样做事——该拒没拒、格式总跑偏——才轮到微调改行为。顺序反了，常是在解决检索能解决的问题。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都把微调当成万能工具</h2>
  <p class="ka-art-note">微调给的是行为，不是知识库：当知识灌，事实过期就会编。数据看质不看量。上线前冻结评测集，不然丢了通用能力看不见。基座升级后旧适配层多半失效，重测成本要提前算。四问下来，先做提示和检索。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/2106.09685" target="_blank" rel="noopener">LoRA（arXiv:2106.09685）</a>（冻结权重、低秩增量微调）；<a href="https://arxiv.org/abs/2305.14314" target="_blank" rel="noopener">QLoRA（arXiv:2305.14314）</a>（量化基座上做低秩微调）；<a href="https://arxiv.org/abs/2203.02155" target="_blank" rel="noopener">InstructGPT（arXiv:2203.02155）</a>（指令微调改行为分布）；<a href="https://arxiv.org/abs/2305.11206" target="_blank" rel="noopener">LIMA（arXiv:2305.11206）</a>（少量高质量示范的作用）；<a href="https://huggingface.co/docs/peft/index" target="_blank" rel="noopener">Hugging Face PEFT 文档</a>（参数高效微调常见做法）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d1/llm-landscape/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">大模型全景</div></a>
    <a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a>
  </nav>
</div>
