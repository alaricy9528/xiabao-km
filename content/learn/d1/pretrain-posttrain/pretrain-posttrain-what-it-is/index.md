---
title: 预训练与后训练：先学世界的分布，再塑做事的行为
publish: true
description: 一张图看懂预训练与后训练的分工：预训练用下一 token 预测把语料统计压进权重、决定知识下限；后训练用示范、偏好与可验证奖励把已有能力调成行为，主要是锐化与开门而非写入新知识。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>预训练与后训练</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-03 · 预训练与后训练</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-20</span>
    </div>
    <h1>预训练与后训练：先学世界的分布，再塑做事的行为</h1>
    <p class="ka-art-lede">同一套权重，两段训练各改一头：预训练用下一 token 预测把世界的分布压进权重，后训练用示范、偏好与可验证奖励把这份能力调成按规矩办事的输出。分清哪一段欠的账，才知道一项能力该拿什么证据去查。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 预训练写入分布，后训练塑出行为<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1010" role="img" aria-label="预训练与后训练总览：01 两段阶梯带（预训练打底到后训练塑形）；02 两段四项对照表；03 后训练三种奖励来源并列卡；04 四组误读；底部结论是先打底再塑形">
      <text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">两段训练 → 一套行为</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="292" rx="12"/>
      <text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 能力分两段练：预训练打底，后训练塑形</text>
      <rect class="ka-fblock" x="40" y="90" width="820" height="84" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="41" y="98" width="4" height="26" rx="2"/>
      <text class="ka-ftitle" x="58" y="122">第一段 · 预训练（读万卷书）</text>
      <text class="ka-fsmall" x="58" y="148" style="fill: var(--ka-muted)">输入：万亿 token 自然语料　目标：反复猜下一个 token</text>
      <text class="ka-fsmall" x="58" y="168" style="fill: var(--ka-muted)">留下：基座——知道词怎么接，但不会按指令办事</text>
      <line x1="450" y1="178" x2="450" y2="206" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="450,218 439,203 461,203" fill="var(--ka-cyan)"/>
      <rect class="ka-fblock" x="40" y="220" width="820" height="88" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="41" y="228" width="4" height="26" rx="2"/>
      <text class="ka-ftitle" x="58" y="252">第二段 · 后训练（按规矩办事）</text>
      <text class="ka-fsmall" x="58" y="278" style="fill: var(--ka-muted)">输入：指令示范 / 人类偏好 / 可验证的答案　目标：把奖励调高</text>
      <text class="ka-fsmall" x="58" y="298" style="fill: var(--ka-muted)">留下：助手——会按格式、边界与多步流程办事</text>
      <text class="ka-fsmall" x="40" y="326" style="fill: var(--ka-onfill)">预训练把世界压进权重，后训练把能力调成行为</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="338" width="860" height="244" rx="12"/>
      <text class="ka-fnum" x="40" y="370" style="fill: var(--ka-green)">02 同一套权重，两次改写各管一头</text>
      <text class="ka-fsmall" x="54" y="396" style="fill: var(--ka-muted)">对照项</text>
      <text class="ka-fsmall" x="250" y="396" style="fill: var(--ka-muted)">预训练</text>
      <text class="ka-fsmall" x="584" y="396" style="fill: var(--ka-muted)">后训练</text>
      <rect class="ka-fblock" x="38" y="404" width="824" height="34" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="410" width="4" height="22" rx="2"/>
      <text class="ka-ftext" x="54" y="427">改写什么</text>
      <text class="ka-fsmall" x="250" y="427" style="fill: var(--ka-onfill)">把语料统计压成条件概率与知识</text>
      <text class="ka-fsmall" x="584" y="427" style="fill: var(--ka-onfill)">把输出习惯调成指令、格式与边界</text>
      <rect class="ka-fblock" x="38" y="442" width="824" height="34" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="448" width="4" height="22" rx="2"/>
      <text class="ka-ftext" x="54" y="465">靠什么信号</text>
      <text class="ka-fsmall" x="250" y="465" style="fill: var(--ka-onfill)">下一 token 的交叉熵</text>
      <text class="ka-fsmall" x="584" y="465" style="fill: var(--ka-onfill)">示范答案 / 人类偏好 / 可验证结果</text>
      <rect class="ka-fblock" x="38" y="480" width="824" height="34" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="486" width="4" height="22" rx="2"/>
      <text class="ka-ftext" x="54" y="503">花多少算力</text>
      <text class="ka-fsmall" x="250" y="503" style="fill: var(--ka-onfill)">大头：数万卡时、万亿 token</text>
      <text class="ka-fsmall" x="584" y="503" style="fill: var(--ka-onfill)">小头：复用基座，数周到数月</text>
      <rect class="ka-fblock" x="38" y="518" width="824" height="34" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="524" width="4" height="22" rx="2"/>
      <text class="ka-ftext" x="54" y="541">坏了怎么查</text>
      <text class="ka-fsmall" x="250" y="541" style="fill: var(--ka-onfill)">查知识缺口与幻觉</text>
      <text class="ka-fsmall" x="584" y="541" style="fill: var(--ka-onfill)">查不听话与奖励作弊</text>
      <text class="ka-fsmall" x="40" y="572" style="fill: var(--ka-onfill)">预训练管下限：知识够不够；后训练管呈现：肯不肯照你要的方式做</text>
      <rect class="ka-fblock ka-fz-amber" x="20" y="584" width="860" height="224" rx="12"/>
      <text class="ka-fnum" x="40" y="616" style="fill: var(--ka-amber)">03 后训练的三种奖励：管的事不同，漏洞也不同</text>
      <rect class="ka-fblock" x="40" y="630" width="260" height="140" rx="10"/>
      <rect class="ka-fbar ka-fbar-amber" x="41" y="638" width="4" height="24" rx="2"/>
      <text class="ka-ftitle" x="56" y="662">监督微调 SFT</text>
      <text class="ka-fsmall" x="56" y="692" style="fill: var(--ka-muted)">信号：人工示范答案</text>
      <text class="ka-fsmall" x="56" y="718" style="fill: var(--ka-muted)">管：格式、流程、语气</text>
      <text class="ka-fsmall" x="56" y="744" style="fill: var(--ka-muted)">漏洞：只会模仿，不教新知识</text>
      <rect class="ka-fblock" x="320" y="630" width="260" height="140" rx="10"/>
      <rect class="ka-fbar ka-fbar-amber" x="321" y="638" width="4" height="24" rx="2"/>
      <text class="ka-ftitle" x="336" y="662">偏好对齐 RLHF</text>
      <text class="ka-fsmall" x="336" y="692" style="fill: var(--ka-muted)">信号：两两比较的人类偏好</text>
      <text class="ka-fsmall" x="336" y="718" style="fill: var(--ka-muted)">管：有用、无害、分寸</text>
      <text class="ka-fsmall" x="336" y="744" style="fill: var(--ka-muted)">漏洞：讨好评委，会编理由</text>
      <rect class="ka-fblock" x="600" y="630" width="260" height="140" rx="10"/>
      <rect class="ka-fbar ka-fbar-amber" x="601" y="638" width="4" height="24" rx="2"/>
      <text class="ka-ftitle" x="616" y="662">可验证奖励 RLVR</text>
      <text class="ka-fsmall" x="616" y="692" style="fill: var(--ka-muted)">信号：答案对错、测试结果</text>
      <text class="ka-fsmall" x="616" y="718" style="fill: var(--ka-muted)">管：多步推理、工具调用</text>
      <text class="ka-fsmall" x="616" y="744" style="fill: var(--ka-muted)">漏洞：只在有判据的题有效</text>
      <text class="ka-fsmall" x="40" y="796" style="fill: var(--ka-onfill)">奖励从哪来，决定模型学到什么，也决定它会被什么办法骗过</text>
      <rect class="ka-fblock ka-fz-violet" x="20" y="810" width="860" height="140" rx="12"/>
      <text class="ka-fnum" x="40" y="842" style="fill: var(--ka-violet)">04 四组常被混着记的误读</text>
      <text class="ka-fsmall" x="40" y="872" style="fill: var(--ka-onfill)">① 后训练能补新知识——新知识多半靠预训练与检索</text>
      <text class="ka-fsmall" x="458" y="872" style="fill: var(--ka-onfill)">② 预训练完就懂指令——基座只会续写，听话靠后训练</text>
      <text class="ka-fsmall" x="40" y="902" style="fill: var(--ka-onfill)">③ RLHF 让模型变诚实——它优化的是评委的偏好</text>
      <text class="ka-fsmall" x="458" y="902" style="fill: var(--ka-onfill)">④ RLVR 能无限放大——只在有可验证答案时成立</text>
      <text class="ka-fsmall" x="40" y="932" style="fill: var(--ka-onfill)">两段各改一头：别拿后训练去补预训练欠下的知识账</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="962" width="860" height="34" rx="10"/>
      <text class="ka-ftitle" x="44" y="985">先打底再塑形——两段训练各改一头，别拿后训练补预训练的课</text>
    </svg>
    <div class="ka-fcap">图注：01 是两段训练各改什么、留下什么；02 是预训练与后训练的四项对照；03 是后训练三种奖励来源各自管什么、漏在哪；04 是四组常被混记的误读；整幅讲的是「预训练写入、后训练塑形」，不是训练步骤清单。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>两段训练各改哪一头</h2>
  <p class="ka-art-note">预训练反复猜下一个 token，把词与词、事实与事实的统计关联压进权重，决定知识下限；后训练不往权重里补多少新事实，而是把基座本来就有的续写能力，调成按指令、按格式、按边界办事的习惯。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>为什么后训练补不动知识</h2>
  <p class="ka-art-note">后训练改不动预训练欠下的知识账：几千条示范改不过百万次预训练更新，硬喂新知识容易换来遗忘或幻觉。它擅长把已有能力调到该用的场合——所以查知识缺口别先想重训，该补的是语料或检索。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>奖励从哪来，决定会什么、怕什么</h2>
  <p class="ka-art-note">监督微调只教得会示范里出现过的分支；偏好奖励把打分外包给奖励模型，模型很快学会钻口径；可验证奖励有硬判据，但只存在于能自动核对答案的题。奖励离真实结果越远，越容易被编出来的理由骗过。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读与同一条边界</h2>
  <p class="ka-art-note">把预训练当可选项、把后训练当万能补丁，是同一类错：前者决定知识够不够，后者只决定肯不肯照你要的方式做；奖励来源不同，漏洞就不同——偏好会被讨好，验证只在有判据处成立。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/2001.08361" target="_blank" rel="noopener">Kaplan 等《Scaling Laws for Neural Language Models》</a>（预训练损失的幂律缩放）；<a href="https://arxiv.org/abs/2203.15556" target="_blank" rel="noopener">Hoffmann 等 Chinchilla</a>（固定算力下的参数与数据配比）；<a href="https://arxiv.org/abs/2203.02155" target="_blank" rel="noopener">Ouyang 等 InstructGPT</a>（监督微调 → 奖励模型 → PPO 的三步后训练）；<a href="https://arxiv.org/abs/1706.03741" target="_blank" rel="noopener">Christiano 等《Deep RL from Human Preferences》</a>（偏好奖励的起点）；<a href="https://arxiv.org/abs/2305.11206" target="_blank" rel="noopener">Zhou 等 LIMA</a>（少量精选示范的监督微调与表面对齐假设）；<a href="https://arxiv.org/abs/2501.12599" target="_blank" rel="noopener">DeepSeek-R1</a>（可验证奖励强化多步推理）。均为 2017–2025 原始论文，链接于 2026-12-20 复核。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d1/pretrain-posttrain/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">预训练与后训练</div></a>
    <a class="next" href="learn/d1/model-selection/capability-tier/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">模型选型：把任务对到能力分层上</div></a>
  </nav>
</div>
