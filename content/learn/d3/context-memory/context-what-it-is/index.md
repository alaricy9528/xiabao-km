---
title: 上下文工程：每一步只把该看的放进窗口
publish: true
description: 模型一次调用只读得到本次请求里的 token。上下文工程站在任务与模型之间装配这份输入：裁、挪、取、隔四条路线，记忆是跨调用那一层，而省 token 并不等于省成本。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>上下文工程与智能体记忆</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-08 · 上下文工程与智能体记忆</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-03</span>
    </div>
    <h1>上下文工程：每一步只把该看的放进窗口</h1>
    <p class="ka-art-lede">窗口有限，而且越满越钝。这一层决定模型看得见什么，不决定模型会什么。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 四个点位<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 600" role="img" aria-label="上下文工程一图总览：01 装配只能发生在窗口之外，任务与工具产出的记录要经过窗口才能到模型；02 四条路线裁、挪、取、隔，各写做法与代价；03 记忆在窗口之外一层，中间隔着一次读入；04 三组误读：省 token 不等于省成本、记得多不等于记得好、上下文不等于记忆">
      <text class="ka-fnum" x="20" y="30" style="fill: var(--ka-cyan)">01 装配只能发生在窗口之外</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="42" width="236" height="148" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="21" y="50" width="4" height="132" rx="2"/>
      <text class="ka-ftitle" x="34" y="76">任务 · 工具</text>
      <text class="ka-ftext" x="34" y="106" style="fill: var(--ka-onfill)">读过的文件</text>
      <text class="ka-ftext" x="34" y="132" style="fill: var(--ka-onfill)">跑过的命令</text>
      <text class="ka-ftext" x="34" y="158" style="fill: var(--ka-onfill)">搜到的页面</text>
      <text class="ka-fsmall" x="34" y="180" style="fill: var(--ka-onfill)">记录只会一直长</text>
      <path d="M262 108l13 9 -13 9z" style="fill: var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock ka-fz-cyan" x="300" y="42" width="300" height="148" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="301" y="50" width="4" height="132" rx="2"/>
      <text class="ka-ftitle" x="316" y="78" style="fill: var(--ka-cyan)">上下文窗口</text>
      <text class="ka-ftext" x="316" y="110" style="fill: var(--ka-text)">有预算：装得越多，</text>
      <text class="ka-ftext" x="316" y="136" style="fill: var(--ka-text)">每段分到的注意力越少</text>
      <text class="ka-fsmall" x="316" y="172" style="fill: var(--ka-onfill)">context rot</text>
      <path d="M616 108l13 9 -13 9z" style="fill: var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock ka-fz-cyan" x="654" y="42" width="226" height="148" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="655" y="50" width="4" height="132" rx="2"/>
      <text class="ka-ftitle" x="668" y="76">模型</text>
      <text class="ka-ftext" x="668" y="106" style="fill: var(--ka-onfill)">只读得到这一格</text>
      <text class="ka-fsmall" x="668" y="150" style="fill: var(--ka-onfill)">能力不变，</text>
      <text class="ka-fsmall" x="668" y="172" style="fill: var(--ka-onfill)">看得见什么由这层定</text>
      <text class="ka-fnum" x="20" y="216" style="fill: var(--ka-green)">02 四条路线</text>
      <rect class="ka-fblock ka-fzline-cyan" x="20" y="228" width="420" height="86" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="21" y="236" width="4" height="70" rx="2"/>
      <text class="ka-fbig" x="34" y="284" style="fill: var(--ka-cyan)">裁</text>
      <text class="ka-ftitle" x="86" y="262">压缩</text>
      <text class="ka-ftext" x="86" y="290" style="fill: var(--ka-onfill)">摘要成短记录 · 细节与约束被抹平</text>
      <rect class="ka-fblock ka-fzline-green" x="460" y="228" width="420" height="86" rx="9"/><rect class="ka-fbar ka-fbar-green" x="461" y="236" width="4" height="70" rx="2"/>
      <text class="ka-fbig" x="474" y="284" style="fill: var(--ka-green)">挪</text>
      <text class="ka-ftitle" x="526" y="262">外置</text>
      <text class="ka-ftext" x="526" y="290" style="fill: var(--ka-onfill)">写进窗口外文件 · 用时按位置读回</text>
      <rect class="ka-fblock ka-fzline-amber" x="20" y="322" width="420" height="86" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="21" y="330" width="4" height="70" rx="2"/>
      <text class="ka-fbig" x="34" y="378" style="fill: var(--ka-amber)">取</text>
      <text class="ka-ftitle" x="86" y="356">检索</text>
      <text class="ka-ftext" x="86" y="384" style="fill: var(--ka-onfill)">不常驻，按问题取 · 取错会污染证据</text>
      <rect class="ka-fblock ka-fzline-violet" x="460" y="322" width="420" height="86" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="461" y="330" width="4" height="70" rx="2"/>
      <text class="ka-fbig" x="474" y="378" style="fill: var(--ka-violet)">隔</text>
      <text class="ka-ftitle" x="526" y="356">分包</text>
      <text class="ka-ftext" x="526" y="384" style="fill: var(--ka-onfill)">子任务独立窗口 · 只把结论带回来</text>
      <text class="ka-fnum" x="20" y="440" style="fill: var(--ka-amber)">03 记忆在窗口之外一层</text>
      <rect class="ka-fblock ka-fz-amber" x="20" y="452" width="860" height="72" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="21" y="460" width="4" height="56" rx="2"/>
      <text class="ka-ftitle" x="40" y="484">长期记忆 · 跨会话</text>
      <text class="ka-fsmall" x="40" y="508" style="fill: var(--ka-onfill)">写时压缩，还是读时策展</text>
      <path d="M300 480l13 9 -13 9z" style="fill: var(--ka-amber)" opacity="0.6"/>
      <text class="ka-fsmall" x="316" y="494" style="fill: var(--ka-onfill)">一次读入</text>
      <text class="ka-ftitle" x="392" y="484">本次窗口 · 这一次</text>
      <text class="ka-fsmall" x="392" y="508" style="fill: var(--ka-onfill)">只决定拿哪几条进来</text>
      <text class="ka-ftext" x="648" y="478" style="fill: var(--ka-text)">前者错了会一直错，</text>
      <text class="ka-ftext" x="648" y="504" style="fill: var(--ka-text)">后者错了只错这一次</text>
      <text class="ka-fnum" x="20" y="556" style="fill: var(--ka-violet)">04 三组误读</text>
      <text class="ka-fsmall" x="20" y="584" style="fill: var(--ka-onfill)">省 token ≠ 省成本 · KV 占 82.4%</text>
      <text class="ka-fsmall" x="330" y="584" style="fill: var(--ka-onfill)">记得多 ≠ 记得好 · 413 文件 1 徽章</text>
      <text class="ka-fsmall" x="660" y="584" style="fill: var(--ka-onfill)">上下文 ≠ 记忆 · 隔着一次读入</text>
    </svg>
    <div class="ka-fcap">图注：01 到 03 依次讲位置、四条路线和上一层的关系；04 单独列出三组最容易被当成同义词的概念。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>装配只能发生在窗口之外</h2>
  <p class="ka-art-note">任务和工具每轮都在产出记录：读过的文件、跑过的命令、搜到的页面。它们不会自动进入模型视野 —— 模型只读得到本次请求里的窗口。窗口有预算，装得越多每段分到的注意力越少。所以装配这一步，只能在窗口之外做。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>四条路线：裁、挪、取、隔</h2>
  <p class="ka-art-note">裁是把历史摘要成短记录，代价是细节与约束被抹平；挪是写进窗口外的文件，用时按位置读回；取是让内容不常驻、按当前问题检索；隔是把子任务放进独立窗口，只回传结论。它们不是替代关系 —— 多轮交互走压缩，里程碑迭代走笔记，可并行的探索走子代理。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>记忆是跨调用那一层</h2>
  <p class="ka-art-note">记忆与上下文之间隔着一次「读入」。长期记忆解决跨会话留存什么，上下文工程解决这一次拿哪几条进来。前者错了会一直错，后者错了只错这一次 —— 这层也不牢，遗忘基准里没有哪个记忆系统能端到端通过。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>三个容易搞反的地方</h2>
  <p class="ka-art-note">省 token 不等于省成本：改历史就要重算 KV 缓存，而缓存读取占了账单的大头。记得多也不等于记得好：一次实测里 413 个文件的记忆只换回 1 个徽章。上下文更不等于记忆：中间隔着一次有损的读入。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents" target="_blank" rel="noopener">Anthropic · Effective context engineering for AI agents</a>——注意力预算、context rot、压缩／笔记／子代理三条长任务路线；<a href="https://ai-pulse-lab.com/articles/2026-11-26/2611-34147" target="_blank" rel="noopener">arXiv 2611.34147（2026-11-25）</a>——模型通过上下文 API 自管压缩；<a href="https://cloud.tencent.com.cn/developer/article/2795067" target="_blank" rel="noopener">Agent Memory Leaderboard Cycle 2 · Resurface</a>——只交证据的检索契约；<a href="http://quidproquo.cc/posts/daily/2026-11-26-ai-agent-arxiv-digest" target="_blank" rel="noopener">AI Agent Arxiv Digest 2026-11-26</a>——Adobe agentic RAG 十次漂移与 MIMPA 共享记忆投毒。均于 2026-12-02 核验。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/context-memory/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">上下文工程与智能体记忆</div></a>
    <a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a>
  </nav>
</div>
