---
title: 稀疏、稠密与混合召回：问法形态决定用哪路
publish: true
description: 一张图看懂稀疏、稠密与混合召回的分工：稀疏按词表记账、稠密按语义压维，混合不是取平均而是两路各取候选后按名次用 RRF 合账；问法形态决定哪路保底、哪路补充。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D2 知识工程</span> / <span>知识召回与 RAG</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-violet)">D2-05 · 知识召回与 RAG</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-19</span>
    </div>
    <h1>稀疏、稠密与混合召回：问法形态决定用哪路</h1>
    <p class="ka-art-lede">同一条问句，用错召回方式就会整批取不到：稀疏按词记账，逐字对上编号与条款号；稠密按义压维，能接同义与口语。混合不是把两路分数相加，而是各取一批、再按名次合账。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 稀疏、稠密与混合召回的分工与合账<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1058" role="img" aria-label="稀疏、稠密与混合召回总览：01 左右两本账对照稀疏（词表维度、BM25、逐字命中、换说法漏）与稠密（几百维、余弦、同义能对、数字抹平）；02 四行问法路由表；03 稀疏与稠密两份前四名次按 RRF k=60 合并；04 四组误读；底部结论是先按问法选路，再把两份名次合账">
      <text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">两本账 → 一份名次</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="268" rx="12"/>
      <text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 两种记账：稀疏记词，稠密记义</text>
      <rect class="ka-fblock" x="40" y="90" width="395" height="190" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="41" y="100" width="4" height="26" rx="2"/>
      <text class="ka-ftitle" x="58" y="122">稀疏账 · 倒排索引（BM25）</text>
      <text class="ka-fsmall" x="58" y="152" style="fill: var(--ka-muted)">点数 = 词表，绝大多数格为 0</text>
      <text class="ka-fsmall" x="58" y="180" style="fill: var(--ka-muted)">算分：词频饱和 × IDF × 长度归一</text>
      <text class="ka-fsmall" x="58" y="208" style="fill: var(--ka-muted)">强项：编号、人名、条款号逐字命中</text>
      <text class="ka-fsmall" x="58" y="236" style="fill: var(--ka-muted)">盲区：换个说法就漏</text>
      <rect class="ka-fblock" x="465" y="90" width="395" height="190" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="466" y="100" width="4" height="26" rx="2"/>
      <text class="ka-ftitle" x="483" y="122">稠密账 · 语义向量</text>
      <text class="ka-fsmall" x="483" y="152" style="fill: var(--ka-muted)">点数 = 几百维，每一维都非零</text>
      <text class="ka-fsmall" x="483" y="180" style="fill: var(--ka-muted)">算分：向量夹角余弦</text>
      <text class="ka-fsmall" x="483" y="208" style="fill: var(--ka-muted)">强项：同义、口语、跨语言能对上</text>
      <text class="ka-fsmall" x="483" y="236" style="fill: var(--ka-muted)">盲区：数字与专名被压进语义抹平</text>
      <text class="ka-fsmall" x="40" y="300" style="fill: var(--ka-onfill)">不是替代关系：一个记「出现过哪些词」，一个记「意思靠近谁」</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="326" width="860" height="274" rx="12"/>
      <text class="ka-fnum" x="40" y="358" style="fill: var(--ka-green)">02 先看问法：哪一路保底，哪一路补充</text>
      <text class="ka-fsmall" x="56" y="384" style="fill: var(--ka-muted)">问法长什么样</text>
      <text class="ka-fsmall" x="430" y="384" style="fill: var(--ka-muted)">先走哪路</text>
      <text class="ka-fsmall" x="600" y="384" style="fill: var(--ka-muted)">为什么</text>
      <rect class="ka-fblock" x="38" y="394" width="824" height="38" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="402" width="4" height="22" rx="2"/>
      <text class="ka-ftext" x="56" y="420">型号、编号、条款号</text>
      <text class="ka-fsmall" x="430" y="420" style="fill: var(--ka-onfill)">稀疏先保底</text>
      <text class="ka-fsmall" x="600" y="420" style="fill: var(--ka-onfill)">稀有词 IDF 高，逐字命中</text>
      <rect class="ka-fblock" x="38" y="438" width="824" height="38" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="446" width="4" height="22" rx="2"/>
      <text class="ka-ftext" x="56" y="464">意思相近、换个说法</text>
      <text class="ka-fsmall" x="430" y="464" style="fill: var(--ka-onfill)">稠密先取</text>
      <text class="ka-fsmall" x="600" y="464" style="fill: var(--ka-onfill)">同义靠近，字面可能零重合</text>
      <rect class="ka-fblock" x="38" y="482" width="824" height="38" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="490" width="4" height="22" rx="2"/>
      <text class="ka-ftext" x="56" y="508">编号 ＋ 语义条件</text>
      <text class="ka-fsmall" x="430" y="508" style="fill: var(--ka-onfill)">两路各取再合并</text>
      <text class="ka-fsmall" x="600" y="508" style="fill: var(--ka-onfill)">错法不重叠，一方漏一方补</text>
      <rect class="ka-fblock" x="38" y="526" width="824" height="38" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="534" width="4" height="22" rx="2"/>
      <text class="ka-ftext" x="56" y="552">新词、拼错、否定句</text>
      <text class="ka-fsmall" x="430" y="552" style="fill: var(--ka-onfill)">两路都弱，先改写</text>
      <text class="ka-fsmall" x="600" y="552" style="fill: var(--ka-onfill)">未登录词无统计，否定难进向量</text>
      <text class="ka-fsmall" x="40" y="586" style="fill: var(--ka-onfill)">混合会翻倍候选池，噪声与重排成本一起涨——先选路保底，再决定要不要合并</text>
      <rect class="ka-fblock ka-fz-amber" x="20" y="614" width="860" height="250" rx="12"/>
      <text class="ka-fnum" x="40" y="646" style="fill: var(--ka-amber)">03 融合：比名次，不比分数</text>
      <text class="ka-fsmall" x="56" y="672" style="fill: var(--ka-muted)">稀疏前四</text>
      <text class="ka-fsmall" x="330" y="672" style="fill: var(--ka-muted)">稠密前四</text>
      <text class="ka-fsmall" x="600" y="672" style="fill: var(--ka-muted)">合并后（RRF，k=60）</text>
      <rect class="ka-fblock" x="44" y="682" width="240" height="24" rx="6"/><text class="ka-fsmall" x="58" y="699">1　A</text>
      <rect class="ka-fblock" x="44" y="712" width="240" height="24" rx="6"/><text class="ka-fsmall" x="58" y="729">2　B</text>
      <rect class="ka-fblock" x="44" y="742" width="240" height="24" rx="6"/><text class="ka-fsmall" x="58" y="759">3　C</text>
      <rect class="ka-fblock" x="44" y="772" width="240" height="24" rx="6"/><text class="ka-fsmall" x="58" y="789">4　D</text>
      <rect class="ka-fblock" x="316" y="682" width="240" height="24" rx="6"/><text class="ka-fsmall" x="330" y="699">1　C</text>
      <rect class="ka-fblock" x="316" y="712" width="240" height="24" rx="6"/><text class="ka-fsmall" x="330" y="729">2　A</text>
      <rect class="ka-fblock" x="316" y="742" width="240" height="24" rx="6"/><text class="ka-fsmall" x="330" y="759">3　E</text>
      <rect class="ka-fblock" x="316" y="772" width="240" height="24" rx="6"/><text class="ka-fsmall" x="330" y="789">4　B</text>
      <rect class="ka-fblock" x="586" y="682" width="274" height="24" rx="6"/><text class="ka-fsmall" x="600" y="699">1　A　0.0325</text>
      <rect class="ka-fblock" x="586" y="710" width="274" height="24" rx="6"/><text class="ka-fsmall" x="600" y="727">2　C　0.0323</text>
      <rect class="ka-fblock" x="586" y="738" width="274" height="24" rx="6"/><text class="ka-fsmall" x="600" y="755">3　B　0.0318</text>
      <rect class="ka-fblock" x="586" y="766" width="274" height="24" rx="6"/><text class="ka-fsmall" x="600" y="783">4　E　0.0159</text>
      <rect class="ka-fblock" x="586" y="794" width="274" height="24" rx="6"/><text class="ka-fsmall" x="600" y="811">5　D　0.0156</text>
      <text class="ka-fsmall" x="40" y="846" style="fill: var(--ka-onfill)">分数不能直接相加——BM25 分与余弦不同量纲；1/(60+名次) 只保留相对次序</text>
      <rect class="ka-fblock ka-fz-violet" x="20" y="878" width="860" height="128" rx="12"/>
      <text class="ka-fnum" x="40" y="910" style="fill: var(--ka-violet)">04 四组误读</text>
      <text class="ka-fsmall" x="40" y="936" style="fill: var(--ka-onfill)">混合 ≠ 把两路向量拼成长条——常被一路主导</text>
      <text class="ka-fsmall" x="458" y="936" style="fill: var(--ka-onfill)">稠密能替关键词——编号与专名还得靠词面</text>
      <text class="ka-fsmall" x="40" y="964" style="fill: var(--ka-onfill)">RRF 分数不是概率——直接加权偏向量纲大的那路</text>
      <text class="ka-fsmall" x="458" y="964" style="fill: var(--ka-onfill)">稀疏已过时——SPLADE 可学扩展，BM25 仍强</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="1014" width="860" height="34" rx="10"/>
      <text class="ka-ftitle" x="44" y="1037">先按问法选路，再把两份名次合账——混合不是取平均</text>
    </svg>
    <div class="ka-fcap">图注：01 是两种召回各自怎么记账、各自漏在哪；02 是按问法形态选保底路与补充路；03 是两路各取前四名后用 RRF 按名次合并的算例；04 是常被混起来的几种说法；整幅讲的是「先选路、再合账」，不是检索参数清单。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>两本账：词怎么变成维度</h2>
  <p class="ka-art-note">差别在词怎么变成维度：稀疏的维度就是词表，只有出现过的词非零，只能匹配字面相同的词；稠密把整句压进几百维，训练让常一起出现的词靠近，能接同义与口语。代价各背一边：换说法漏、数字专名被抹平。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>问法先定路，再谈混合</h2>
  <p class="ka-art-note">编号条款号靠 IDF 放大权重，向量却容易把数字串压糊；口语问法没有一个词与原文重合，稀疏直接零命中。混合不是两路都取就完事：候选池翻倍，噪声与重排成本同涨，先定谁保底、谁补充，再决定合不合并。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>融合比名次，不比分数</h2>
  <p class="ka-art-note">BM25 是任意量纲，余弦在 0 到 1 之间，直接相加等于让数值大的那路独裁。按名次取 1/(60+名次) 只保留先后，压平头名差距；代价是丢掉领先幅度。要加权，先归一化或用可学习融合。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读的代价</h2>
  <p class="ka-art-note">把两路向量拼长条，常被一方主导；以为稠密替关键词，编号问题成批漏；把 RRF 分数当概率加权，调参与结果对不上；说稀疏过时，忘了 SPLADE 让稀疏带上扩展词，BM25 仍是 BEIR 强基线。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://dl.acm.org/doi/10.1561/1500000019" target="_blank" rel="noopener">Robertson &amp; Zaragoza, BM25 and Beyond</a>（词频饱和、IDF 与长度归一）；<a href="https://arxiv.org/abs/2104.08663" target="_blank" rel="noopener">arXiv:2104.08663</a>（BEIR：BM25 跨数据集强基线）；<a href="https://arxiv.org/abs/2107.05720" target="_blank" rel="noopener">arXiv:2107.05720</a>（SPLADE：学习型稀疏与查询扩展）；<a href="https://dl.acm.org/doi/10.1145/1571941.1572114" target="_blank" rel="noopener">Cormack et al., SIGIR 2009</a>（RRF 倒数排名融合）；<a href="https://arxiv.org/abs/2402.03216" target="_blank" rel="noopener">arXiv:2402.03216</a>（BGE M3：稠密、稀疏与多向量合训）；<a href="https://www.anthropic.com/news/contextual-retrieval" target="_blank" rel="noopener">Anthropic：Contextual Retrieval</a>（混合检索失败率对照）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d2/recall/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">知识召回与 RAG</div></a>
    <a class="next" href="learn/d2/recall/recall-ceiling/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">知识召回：答不对，往往在取回那一步就错了</div></a>
  </nav>
</div>
