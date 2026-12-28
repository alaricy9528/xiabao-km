---
title: 评测门禁：把「能上」写成可复算的分数
publish: true
description: 一张图看懂评测门禁：一次门禁只回答「相对冻结基线有没有退步」；规则、模型、人工三种判分口径各有代价；冒烟、回归、发布三层门禁逐层加码；四组误读都出在拿一次分数当结论。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D4 AI 工程与平台</span> / <span>LLMOps 与上线运维</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-amber)">D4-06 · LLMOps 与上线运维</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-29</span>
    </div>
    <h1>评测门禁：把「能上」写成可复算的分数</h1>
    <p class="ka-art-lede">门禁不是「测过了」，而是把「这版能不能上」写成一条能复算的判定：固定题集、固定评分口径、对冻结基线算差，过线放行、不过线阻断。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 评测门禁：把「能上」写成可复算的分数<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1110" role="img" aria-label="评测门禁总览：01 一次门禁的四步与一张分数卡，比的是相对冻结基线有没有退步；02 规则、模型、人工三种判分口径的适合与盲点；03 冒烟、回归、发布三层门禁逐层加码；04 四组误读；底部结论是门禁不是测过了，是换一版能当场算出有没有退步">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="204" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 一次门禁跑四步，最后只回答一件事：比基线退没退</text>
<text class="ka-ftext" x="40" y="108">① 固定题集：题目清单与版本号一起冻结</text>
<text class="ka-ftext" x="40" y="144">② 逐题打分：规则、模型判分或人工金标</text>
<text class="ka-ftext" x="40" y="180">③ 对基线算差：新版 − 冻结基线，带误差棒</text>
<text class="ka-ftext" x="40" y="216">④ 过线放行：低于阈值阻断，豁免要留记录</text>
<rect class="ka-fblock" x="560" y="60" width="300" height="172" rx="8"/>
<rect x="561" y="70" width="4" height="152" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-fsmall" x="578" y="88" style="fill: var(--ka-onfill)">分数卡 · 示例</text>
<text class="ka-fbig" x="578" y="128">65.4%</text>
<text class="ka-fsmall" x="578" y="156" style="fill: var(--ka-onfill)">基线 62.0%　差值 +3.4pt</text>
<text class="ka-fsmall" x="578" y="178" style="fill: var(--ka-onfill)">样本 200 题　误差 ±3.5pt</text>
<text class="ka-fsmall" x="578" y="200" style="fill: var(--ka-onfill)">阈值 ≥60% 且不劣于基线</text>
<text class="ka-fsmall" x="578" y="222" style="fill: var(--ka-onfill)">差值落在误差内 = 判不了</text>
<text class="ka-fsmall" x="40" y="240" style="fill: var(--ka-onfill)">判的不是「模型会不会」，是「相对上一版有没有退步」</text>
<rect class="ka-fblock ka-fz-green" x="20" y="264" width="860" height="292" rx="12"/>
<text class="ka-fnum" x="40" y="294" style="fill: var(--ka-green)">02 三种判分口径：便宜、可复算、说得清，最多占两样</text>
<rect class="ka-fblock" x="40" y="308" width="820" height="68" rx="8"/>
<rect x="41" y="318" width="4" height="48" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="58" y="334">A 规则判分：精确匹配、正则、单测</text>
<text class="ka-fsmall" x="58" y="358" style="fill: var(--ka-onfill)">适合：答案唯一、格式固定的题　盲点：换个说法就判错，开放回答覆盖不了</text>
<rect class="ka-fblock" x="40" y="384" width="820" height="68" rx="8"/>
<rect x="41" y="394" width="4" height="48" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="58" y="410">B 模型判分：让模型按量表给回答打分</text>
<text class="ka-fsmall" x="58" y="434" style="fill: var(--ka-onfill)">适合：开放回答、大批量　盲点：位置、长度与自我偏好，须用人工金标校准</text>
<rect class="ka-fblock" x="40" y="460" width="820" height="68" rx="8"/>
<rect x="41" y="470" width="4" height="48" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="58" y="486">C 人工判分：标注者给标准答案</text>
<text class="ka-fsmall" x="58" y="510" style="fill: var(--ka-onfill)">适合：安全、拒答、高风险题　盲点：贵且慢，只能做校准与抽检</text>
<text class="ka-fsmall" x="40" y="546" style="fill: var(--ka-onfill)">模型判分当门禁前，先用一批人工金标测它和人判的一致率</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="572" width="860" height="284" rx="12"/>
<text class="ka-fnum" x="40" y="600" style="fill: var(--ka-amber)">03 三层门禁：越往后题越多、跑得越慢、拦得越死</text>
<rect class="ka-fblock" x="40" y="704" width="252" height="132" rx="8"/>
<rect x="41" y="714" width="4" height="112" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="730">提交时 · 冒烟</text>
<text class="ka-fsmall" x="56" y="754" style="fill: var(--ka-onfill)">20 题 · 分钟级</text>
<text class="ka-fsmall" x="56" y="774" style="fill: var(--ka-onfill)">拦：答错、格式崩</text>
<text class="ka-fsmall" x="56" y="794" style="fill: var(--ka-onfill)">谁跑：每次提交自动</text>
<text class="ka-fsmall" x="56" y="814" style="fill: var(--ka-onfill)">成本：几分钟</text>
<rect class="ka-fblock" x="308" y="672" width="252" height="164" rx="8"/>
<rect x="309" y="682" width="4" height="144" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="324" y="698">合并前 · 回归</text>
<text class="ka-fsmall" x="324" y="722" style="fill: var(--ka-onfill)">200 题 · 半小时</text>
<text class="ka-fsmall" x="324" y="742" style="fill: var(--ka-onfill)">拦：比基线退步超阈值</text>
<text class="ka-fsmall" x="324" y="762" style="fill: var(--ka-onfill)">谁跑：合并请求卡住</text>
<text class="ka-fsmall" x="324" y="782" style="fill: var(--ka-onfill)">成本：算力加一份题集</text>
<text class="ka-fsmall" x="324" y="802" style="fill: var(--ka-onfill)">留痕：分数贴进合并请求</text>
<rect class="ka-fblock" x="576" y="640" width="284" height="196" rx="8"/>
<rect x="577" y="650" width="4" height="176" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="592" y="666">发布前 · 全量</text>
<text class="ka-fsmall" x="592" y="690" style="fill: var(--ka-onfill)">500+ 题 + 人工抽检</text>
<text class="ka-fsmall" x="592" y="710" style="fill: var(--ka-onfill)">拦：安全拒答任一不过</text>
<text class="ka-fsmall" x="592" y="730" style="fill: var(--ka-onfill)">谁跑：发布单要签字</text>
<text class="ka-fsmall" x="592" y="750" style="fill: var(--ka-onfill)">例外：书面豁免并留痕</text>
<text class="ka-fsmall" x="592" y="770" style="fill: var(--ka-onfill)">复算：题集、脚本、版本</text>
<text class="ka-fsmall" x="592" y="790" style="fill: var(--ka-onfill)">成本：小时级 + 人工</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="872" width="860" height="166" rx="12"/>
<text class="ka-fnum" x="40" y="900" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="928" style="fill: var(--ka-onfill)">「跑一遍分数差不多」→ 没冻结基线、没算误差，差不差不多说不清</text>
<text class="ka-fsmall" x="56" y="958" style="fill: var(--ka-onfill)">「公开榜分数高」→ 榜是别人的题，门禁要用自己的题</text>
<text class="ka-fsmall" x="56" y="988" style="fill: var(--ka-onfill)">「看平均分就行」→ 安全、拒答、格式题要单列一票否决</text>
<text class="ka-fsmall" x="56" y="1018" style="fill: var(--ka-onfill)">「模型判分省事」→ 没用人工金标校准过，就不知道它错在哪</text>
<text class="ka-fsay" x="40" y="1078" style="fill: var(--ka-muted)">门禁不是「测过了」，是换一版能当场算出有没有退步</text>
    </svg>
    <div class="ka-fcap">图注：01 是一次门禁的四步与一张分数卡，02 是规则、模型、人工三种判分口径的适合与盲点，03 是冒烟、回归、发布三层门禁如何逐层加码，04 是四种常见说法；整幅讲的是门禁的结论必须能复算，而不是一次感觉不错的分数。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>四步与一张分数卡：门禁只判有没有退步</h2>
  <p class="ka-art-note">门禁只回答一件事：这一版相对冻结基线，是退步还是持平。题集、评分脚本、模型与提示版本要一起版本化，换一项，新旧分数就不可比。差值要和样本量一起看：两百道题上两三个百分点的差距，常落在误差棒里，判不了。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三种判分口径，最多占两样</h2>
  <p class="ka-art-note">三种口径各有代价：规则判分可复算但脆，换个说法就判错；模型判分便宜、能覆盖开放回答，但有位置与长度偏好，须用人工金标测一致率；人工最准也最贵，只做校准与高风险抽检。安全、拒答题单列一票否决，不混进平均分。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>三层门禁，逐层加码</h2>
  <p class="ka-art-note">三层不是重复跑，是逐层加码：冒烟题少、每次提交都跑，只拦明显坏版本；回归用固定题集对基线，退步超阈值卡合并；发布前跑全量并加人工抽检，安全题任一不过就阻断。豁免必须书面留痕，否则门禁会被「这次先上」磨没。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都拿一次分数当结论</h2>
  <p class="ka-art-note">四组误读的共同点是拿一次分数当结论：不冻基线就比不出退步，借公开榜的题测不到自己的长尾，只看平均分漏掉一票否决题，模型判分不校准就不知道错在哪。门禁成立的标准很朴素：同一份改动重跑一次，结论一样。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/2411.00640" target="_blank" rel="noopener">Anthropic，Adding Error Bars to Evals（arXiv:2411.00640）</a>（评测样本量与标准误）；<a href="https://github.com/openai/evals" target="_blank" rel="noopener">OpenAI Evals</a>（题集、评分器与对比口径）；<a href="https://arxiv.org/abs/2211.09110" target="_blank" rel="noopener">HELM（arXiv:2211.09110）</a>（多维评测与标准误报告）；<a href="https://www.oreilly.com/library/view/ai-engineering/9781098166298/" target="_blank" rel="noopener">Chip Huyen，AI Engineering</a>（评测驱动开发与门禁）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d4/llmops/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">LLMOps 与上线运维</div></a>
    <a class="next" href="learn/d4/llmops/llmops-what-it-is/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">LLMOps：上线之后，运维到底在运什么</div></a>
  </nav>
</div>
