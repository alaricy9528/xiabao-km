---
title: 切块与上下文补全：检索只认块，块读得懂才答得出
publish: true
description: 一张图看懂切块形态：检索只认块，块切多大、在哪切、每块补什么决定检索上限；语境头先补语境再嵌入，小检大供小块命中返回父块，三组误读一并拆开。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D2 知识工程</span> / <span>知识加工与消费链路</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-violet)">D2-04 · 知识加工与消费链路</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-25</span>
    </div>
    <h1>切块与上下文补全：检索只认块，块读得懂才答得出</h1>
    <p class="ka-art-lede">检索、排序、引用、计费都按块算。切缝一落，主语和前提就可能被切进相邻的块；这篇只讲三件事：块切多大、在哪切、切碎后靠什么补回来。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 一条原文被切四块，三个旋钮与两条补全路线<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1056" role="img" aria-label="切块与上下文补全总览：01 检索只认块，一条原文被切成四块；02 三个旋钮——切多大、在哪切、补什么；03 两条补全路线——语境头与小检大供；04 三组误读；页脚结论是切块不是预处理，是给检索定最小单位">
<text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">块 → 检索单位</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="200" rx="12"/>
<text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 检索只认块，不认整篇</text>
<rect class="ka-fblock" x="40" y="90" width="820" height="76" rx="8"/>
<rect class="ka-fblock" x="48" y="100" width="194" height="56" rx="6"/>
<text class="ka-ftext" x="60" y="122">差旅报销</text>
<text class="ka-fsmall" x="60" y="146" style="fill: var(--ka-muted)">标准与审批</text>
<rect class="ka-fblock" x="251" y="100" width="194" height="56" rx="6"/>
<text class="ka-ftext" x="263" y="122">超标处理</text>
<text class="ka-fsmall" x="263" y="146" style="fill: var(--ka-muted)">谁批、走哪条</text>
<rect class="ka-fblock" x="454" y="100" width="194" height="56" rx="6"/>
<text class="ka-ftext" x="466" y="122">审批链</text>
<text class="ka-fsmall" x="466" y="146" style="fill: var(--ka-muted)">财务与总监</text>
<rect class="ka-fblock" x="657" y="100" width="194" height="56" rx="6"/>
<text class="ka-ftext" x="669" y="122">附件与例外</text>
<text class="ka-fsmall" x="669" y="146" style="fill: var(--ka-muted)">凭证要求</text>
<text class="ka-fsmall" x="40" y="192" style="fill: var(--ka-onfill)">块是检索、排序、引用、计费的最小单位——切到哪，检索就只能到哪</text>
<text class="ka-fsmall" x="40" y="216" style="fill: var(--ka-onfill)">太小切断主语，太大把答案稀释</text>
<rect class="ka-fblock ka-fz-green" x="20" y="260" width="860" height="290" rx="12"/>
<text class="ka-fnum" x="40" y="292" style="fill: var(--ka-green)">02 三个旋钮：切多大、在哪切、补什么</text>
<rect class="ka-fblock" x="40" y="306" width="264" height="200" rx="8"/><rect class="ka-fbar ka-fbar-green" x="41" y="318" width="4" height="176" rx="2"/>
<text class="ka-ftitle" x="60" y="336">切多大（粒度）</text>
<text class="ka-fsmall" x="60" y="372" style="fill: var(--ka-muted)">小块 ≈200 token：好命中</text>
<text class="ka-fsmall" x="60" y="398" style="fill: var(--ka-muted)">大块语境全，答案易稀释</text>
<text class="ka-fsmall" x="60" y="424" style="fill: var(--ka-muted)">粒度跟着问法走：问细切细</text>
<rect class="ka-fblock" x="318" y="306" width="264" height="200" rx="8"/><rect class="ka-fbar ka-fbar-green" x="319" y="318" width="4" height="176" rx="2"/>
<text class="ka-ftitle" x="338" y="336">在哪切（边界）</text>
<text class="ka-fsmall" x="338" y="372" style="fill: var(--ka-muted)">按标题·段落·表格边界切</text>
<text class="ka-fsmall" x="338" y="398" style="fill: var(--ka-muted)">定长切配 10–20% 重叠</text>
<text class="ka-fsmall" x="338" y="424" style="fill: var(--ka-muted)">别把主语与前提切断</text>
<rect class="ka-fblock" x="596" y="306" width="264" height="200" rx="8"/><rect class="ka-fbar ka-fbar-green" x="597" y="318" width="4" height="176" rx="2"/>
<text class="ka-ftitle" x="616" y="336">补什么（上下文）</text>
<text class="ka-fsmall" x="616" y="372" style="fill: var(--ka-muted)">每块前置一句语境头</text>
<text class="ka-fsmall" x="616" y="398" style="fill: var(--ka-muted)">小块建索引、挂父块</text>
<text class="ka-fsmall" x="616" y="424" style="fill: var(--ka-muted)">邻块拼回去一起看</text>
<text class="ka-fsmall" x="40" y="538" style="fill: var(--ka-onfill)">三样定完，才轮到 embedding、关键字检索与重排选型</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="566" width="860" height="254" rx="12"/>
<text class="ka-fnum" x="40" y="598" style="fill: var(--ka-amber)">03 补全两招：贴语境头 与 小检大供</text>
<rect class="ka-fblock" x="40" y="612" width="400" height="150" rx="8"/><rect class="ka-fbar ka-fbar-amber" x="41" y="624" width="4" height="126" rx="2"/>
<text class="ka-ftitle" x="60" y="642">① 语境头：先补语境再嵌入</text>
<text class="ka-fsmall" x="60" y="674" style="fill: var(--ka-muted)">每块前置 1–2 句由全文生成的语境</text>
<text class="ka-fsmall" x="60" y="700" style="fill: var(--ka-muted)">top-20 失败率 5.7%→3.7%（-35%）</text>
<text class="ka-fsmall" x="60" y="726" style="fill: var(--ka-muted)">再配 BM25 与重排：降到 1.9%</text>
<rect class="ka-fblock" x="460" y="612" width="400" height="150" rx="8"/><rect class="ka-fbar ka-fbar-amber" x="461" y="624" width="4" height="126" rx="2"/>
<text class="ka-ftitle" x="480" y="642">② 小检大供：小块命中大块作答</text>
<text class="ka-fsmall" x="480" y="674" style="fill: var(--ka-muted)">小块建索引，命中后返回父块/邻块</text>
<text class="ka-fsmall" x="480" y="700" style="fill: var(--ka-muted)">late chunking：先整篇编码再池化</text>
<text class="ka-fsmall" x="480" y="726" style="fill: var(--ka-muted)">块级命中，答案仍带全文语境</text>
<text class="ka-fsmall" x="40" y="798" style="fill: var(--ka-onfill)">层次摘要树（递归聚类再摘要）是同一思路的延伸：检索细、供给粗</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="836" width="860" height="150" rx="12"/>
<text class="ka-fnum" x="40" y="868" style="fill: var(--ka-violet)">04 三组误读</text>
<text class="ka-fsmall" x="40" y="894" style="fill: var(--ka-onfill)">块越小越准——切断主语和前提，命中的块答不了题</text>
<text class="ka-fsmall" x="40" y="918" style="fill: var(--ka-onfill)">切缝丢的关系模型能补——生成只能猜，查不到就是编</text>
<text class="ka-fsmall" x="40" y="942" style="fill: var(--ka-onfill)">换更强 embedding 能补救——块里没有的信息它检不出来</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="1002" width="860" height="38" rx="10"/>
<text class="ka-ftitle" x="44" y="1029">切块不是预处理，是给检索定最小单位：切多大、在哪切、每块补什么</text>
</svg>
    <div class="ka-fcap">图注：01 是一条原文被切成四块后的样子，02 是定切法的三个旋钮，03 是切碎后的两条补全路线，04 是常被混起来的三组说法；整幅是「块图 + 三旋钮 + 两路线」，不是切块参数操作说明。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>检索只认块，不认整篇</h2>
  <p class="ka-art-note">检索、排序、引用和计费都以块为单位，模型拿到的永远只有被命中的那几块。所以切到哪，检索就只到哪：切缝以外的前因后果，后面的召回、重排、改写都补不回来。切块是给检索定最小单位，不是把文档收拾整齐。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三个旋钮，定完才谈选型</h2>
  <p class="ka-art-note">三样都不该拍脑袋定：粒度先看问题有多细，边界优先顺着文档结构走，重叠只为兜住跨缝的半句话。三样定完，embedding、关键字检索和重排才有讨论的地基——否则调任何一项，都是在给错的切法打补丁。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>补全两招：语境头与小检大供</h2>
  <p class="ka-art-note">两招解决同一件事：块读起来不自足。语境头让每块带上全文坐标；小检大供让命中回到父块，答案不蜷在碎片里。Anthropic 公开实验里，语境头配 BM25 与重排，把 top-20 失败率从 5.7% 压到 1.9%。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>三组最常被混起来的说法</h2>
  <p class="ka-art-note">块小不等于准：切碎了主语和前提，命中了也答不出。切缝丢的关系模型补不回来，它只会按上下文猜一个最像的。换更强 embedding 也无济于事——向量检的是块里已有的内容，块里没有的，它检不出来。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/news/contextual-retrieval" target="_blank" rel="noopener">Anthropic：Contextual Retrieval</a>（语境头与 35%/49%/67% 失败率降幅）；<a href="https://arxiv.org/abs/2409.15699" target="_blank" rel="noopener">Late Chunking 论文</a>（先整篇编码再按块池化）；<a href="https://python.langchain.com/docs/how_to/parent_document_retriever/" target="_blank" rel="noopener">LangChain：Parent Document Retriever</a>（小块检索、返回父块）；<a href="https://arxiv.org/abs/2401.18059" target="_blank" rel="noopener">RAPTOR 论文</a>（递归摘要树）；<a href="https://arxiv.org/abs/2005.11401" target="_blank" rel="noopener">RAG 原始论文</a>（检索到的文档作为生成条件）。均于 2026-12-25 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d2/knowledge-pipeline/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">知识加工与消费链路</div></a>
    <a class="next" href="learn/d2/knowledge-pipeline/processing-chain/" data-no-popover="true"><div class="kn">姐妹篇 →</div><div class="kt">知识加工链路：切成什么样，就只能答什么样的问题</div></a>
  </nav>
</div>
