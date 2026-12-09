---
title: 知识召回：答不对，往往在取回那一步就错了
publish: true
description: 一张图看懂召回与生成的分工：候选池里的数量一层层锐减，判据一层层变贵。词面、稠密与混合三种召回各管一类问法，两段式把便宜的召回做宽、把贵的重排做窄；池子里没有的东西，后面三步都补不回来。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D2 知识工程</span> / <span>知识召回与 RAG</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-violet)">D2-05 · 知识召回与 RAG</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-10</span>
    </div>
    <h1>知识召回：答不对，往往在取回那一步就错了</h1>
    <p class="ka-art-lede">答案不对有两种来源：取回的那几段里根本没有答案，或者答案在里面但没排到前面。前一种换模型、改提示词都无效，后一种才轮到重排与上下文。召回这一步的价值，是决定后面还剩多少可选的余地。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 从候选池到答案的五层收窄<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 836" role="img" aria-label="知识召回总览：01 一条漏斗把候选池经召回、重排、上下文收窄到答案，数量级从十万级降到两三段；02 三种召回各管一类问法——精确串用词面、同义说法用稠密、多条件问句用混合加查询改写；03 两段式的预算——召回便宜所以取宽，重排昂贵所以取窄；04 四组误读；底部结论是先量取回有没有取到，再调提示词">
<text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">取回 → 作答</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="284" rx="12"/>
<text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 一条漏斗：数量锐减，判据逐层变贵</text>
<rect class="ka-fblock" x="40" y="88" width="820" height="36" rx="8"/><rect class="ka-fbar ka-fbar-cyan" x="41" y="96" width="4" height="20" rx="2"/>
<text class="ka-ftitle" x="56" y="112">候选池</text>
<text class="ka-fsmall" x="140" y="112" style="fill: var(--ka-muted)">全库切片都在里面</text>
<text class="ka-fsmall" x="844" y="112" text-anchor="end" style="fill: var(--ka-muted)">十万级</text>
<rect class="ka-fblock" x="120" y="134" width="660" height="36" rx="8"/><rect class="ka-fbar ka-fbar-cyan" x="121" y="142" width="4" height="20" rx="2"/>
<text class="ka-ftitle" x="136" y="158">召回</text>
<text class="ka-fsmall" x="200" y="158" style="fill: var(--ka-muted)">词面与语义各扫一遍</text>
<text class="ka-fsmall" x="764" y="158" text-anchor="end" style="fill: var(--ka-muted)">几十条</text>
<rect class="ka-fblock" x="220" y="180" width="460" height="36" rx="8"/><rect class="ka-fbar ka-fbar-cyan" x="221" y="188" width="4" height="20" rx="2"/>
<text class="ka-ftitle" x="236" y="204">重排</text>
<text class="ka-fsmall" x="300" y="204" style="fill: var(--ka-muted)">逐条细读，重新定序</text>
<text class="ka-fsmall" x="664" y="204" text-anchor="end" style="fill: var(--ka-muted)">几条</text>
<rect class="ka-fblock" x="300" y="226" width="340" height="36" rx="8"/><rect class="ka-fbar ka-fbar-cyan" x="301" y="234" width="4" height="20" rx="2"/>
<text class="ka-ftitle" x="316" y="250">上下文</text>
<text class="ka-fsmall" x="402" y="250" style="fill: var(--ka-muted)">按预算拼进提示</text>
<text class="ka-fsmall" x="624" y="250" text-anchor="end" style="fill: var(--ka-muted)">两三段</text>
<rect class="ka-fblock" x="390" y="272" width="120" height="32" rx="8"/>
<text class="ka-ftitle" x="450" y="294" text-anchor="middle">答案</text>
<text class="ka-fsmall" x="40" y="322" style="fill: var(--ka-onfill)">漏在最外层，后面三步都补不回：池子里没有，生成只能猜</text>
<rect class="ka-fblock ka-fz-green" x="20" y="336" width="860" height="188" rx="12"/>
<text class="ka-fnum" x="40" y="368" style="fill: var(--ka-green)">02 三种召回，各管一类问法</text>
<text class="ka-fsmall" x="56" y="392" style="fill: var(--ka-muted)">问法长什么样</text>
<text class="ka-fsmall" x="330" y="392" style="fill: var(--ka-muted)">该用哪种</text>
<text class="ka-fsmall" x="560" y="392" style="fill: var(--ka-muted)">漏在哪</text>
<rect class="ka-fblock" x="38" y="400" width="824" height="38" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="408" width="4" height="22" rx="2"/>
<text class="ka-ftext" x="56" y="424">要某个编号、型号或人名</text>
<text class="ka-fsmall" x="330" y="424" style="fill: var(--ka-onfill)">词面（倒排索引）</text>
<text class="ka-fsmall" x="560" y="424" style="fill: var(--ka-onfill)">换个说法就取不到</text>
<rect class="ka-fblock" x="38" y="442" width="824" height="38" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="450" width="4" height="22" rx="2"/>
<text class="ka-ftext" x="56" y="466">意思相近、说法不同</text>
<text class="ka-fsmall" x="330" y="466" style="fill: var(--ka-onfill)">稠密（向量语义）</text>
<text class="ka-fsmall" x="560" y="466" style="fill: var(--ka-onfill)">数字与专名被抹平</text>
<rect class="ka-fblock" x="38" y="484" width="824" height="38" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="492" width="4" height="22" rx="2"/>
<text class="ka-ftext" x="56" y="508">一句话里带两个条件</text>
<text class="ka-fsmall" x="330" y="508" style="fill: var(--ka-onfill)">混合＋查询改写</text>
<text class="ka-fsmall" x="560" y="508" style="fill: var(--ka-onfill)">两跳关系单轮补不上</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="532" width="860" height="120" rx="12"/>
<text class="ka-fnum" x="40" y="564" style="fill: var(--ka-amber)">03 两段式的预算：便宜的做宽，贵的做窄</text>
<text class="ka-ftext" x="40" y="590">召回</text>
<rect x="90" y="576" width="560" height="18" rx="9" fill="var(--ka-amber)"/>
<text class="ka-fsmall" x="660" y="590" style="fill: var(--ka-muted)">扫全库，十毫秒级</text>
<text class="ka-ftext" x="40" y="622">重排</text>
<rect x="90" y="608" width="180" height="18" rx="9" fill="var(--ka-amber)"/>
<text class="ka-fsmall" x="280" y="622" style="fill: var(--ka-muted)">逐条过模型，几百毫秒级</text>
<text class="ka-fsmall" x="40" y="642" style="fill: var(--ka-onfill)">预算不平均分：先把漏的概率压下去，再用贵的判据纠顺序</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="660" width="860" height="128" rx="12"/>
<text class="ka-fnum" x="40" y="692" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="40" y="714" style="fill: var(--ka-onfill)">RAG 不等于向量库——词面召回也是召回</text>
<text class="ka-fsmall" x="40" y="734" style="fill: var(--ka-onfill)">召回率高不等于答得对——取到了没读懂照样错</text>
<text class="ka-fsmall" x="40" y="754" style="fill: var(--ka-onfill)">切分与结构化不在这步——那是加工链路的事</text>
<text class="ka-fsmall" x="40" y="774" style="fill: var(--ka-onfill)">重排救不回没取到的——池子里没有，后面全是猜</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="794" width="860" height="34" rx="10"/>
<text class="ka-ftitle" x="44" y="817">先量取回有没有取到，再调提示词</text>
</svg>
    <div class="ka-fcap">图注：01 是同一批问题在四道关口上数量递减的形状，02 是按问法分流的三种召回，03 是两段式各自的成本量级，04 是常被混起来的几种说法；整幅讲的是「谁在上游决定下限」，不是检索系统的配置清单。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>先分两种答错，再决定改哪里</h2>
  <p class="ka-art-note">取回的几段里没有答案，属于上游缺失；答案在里面却没进前列，属于排序失误。两者表现一样，修法相反：前者要扩池子、改问法，后者才轮到重排与上下文压缩。改提示词对前一种无效，只会让模型更自信地编。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>问题形态决定用哪种召回</h2>
  <p class="ka-art-note">倒排索引保得住编号、条款号与人名，因为它是逐字匹配；向量把句子压成方向，同义与口语能对上，代价是数字与专名被抹平。混合不是取平均，是两路各取一批再合并，漏的概率相乘下降；代价是池子变脏，重排要多干活。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>两段式靠成本差成立</h2>
  <p class="ka-art-note">算相似度是批量矩阵运算，逐条判相关性要跑一次前向，两者差了两个量级，所以分配只能一宽一窄。省召回、加长提示，等于把噪声一起喂进去，让模型在无关段落里找线索；反过来在十万条上重排，延迟与费用都撑不住。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读的实际代价</h2>
  <p class="ka-art-note">把这四组混起来，症状都表现为「模型不行」：买了向量库就宣布上了 RAG，词面查询全废；只盯召回率，答错仍归因于模型；切分截断了整段却在检索侧反复调参；池子里明明没有原文，还指望重排与提示词补出来。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/news/contextual-retrieval" target="_blank" rel="noopener">Anthropic：Contextual Retrieval</a>（切块上下文与词面＋语义混合检索的召回失败率对照）；<a href="https://arxiv.org/abs/2005.11401" target="_blank" rel="noopener">arXiv:2005.11401</a>（RAG 原始设定：检索器与生成器分工）；<a href="https://arxiv.org/abs/2312.10997" target="_blank" rel="noopener">arXiv:2312.10997</a>（RAG 综述：召回、重排与评测的分层）；<a href="https://dl.acm.org/doi/10.1145/1571941.1572114" target="_blank" rel="noopener">Cormack et al., SIGIR 2009</a>（多路召回合并的排序融合）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d2/recall/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">知识召回与 RAG</div></a>
    <a class="next" href="learn/d2/knowledge-pipeline/processing-chain/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">知识加工链路：切成什么样，就只能答什么样的问题</div></a>
  </nav>
</div>
