---
title: Transformer：一句话里谁该看谁，一遍算完
publish: true
description: 一张图看懂 Transformer 的自注意力：每个词变出 Query、Key、Value，用 Query 给全句所有词打分，再按权重把内容加起来。整句并行换掉了串行等待，也换来长度平方增长的成本；位置编码、多头分工与 KV 缓存是配套的三条补丁，四组误读都出在把权重当成了结论。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>Transformer 与注意力</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-02 · Transformer 与注意力</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-16</span>
    </div>
    <h1>Transformer：一句话里谁该看谁，一遍算完</h1>
    <p class="ka-art-lede">循环网络按词挨个算，句子越长，开头的含义传到后面就越薄。Transformer 换了做法：让每个词在同一次计算里给全句所有词打分，再按分数把内容加起来。这一换带来了并行训练，也带来了随长度平方增长的打分表；后面关于上下文长度、延迟与显存的账，都要从这张表算起。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 从 Q/K/V 到权重矩阵，再到三条补丁<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 996" role="img" aria-label="Transformer 总览：01 循环网络串行等待与注意力整句并行对照；02 每个词变出 Q/K/V、Query 对 Key 打分、按权重汇总 Value 的三步流程与 5×5 权重矩阵；03 位置编码、多头与平方成本三条补丁；04 四组误读；底部结论是注意力不判断对错，只决定这一次把多少比重分给谁">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="152" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 要换掉的问题：串行等待与全句并行</text>
<rect class="ka-fblock" x="40" y="88" width="400" height="72" rx="8"/>
<rect x="41" y="98" width="4" height="52" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="114">循环网络：一个词接一个词</text>
<text class="ka-fsmall" x="58" y="142" style="fill: var(--ka-onfill)">第 5 个词要等前 4 个算完，远的信息越传越薄</text>
<rect class="ka-fblock" x="460" y="88" width="400" height="72" rx="8"/>
<rect x="461" y="98" width="4" height="52" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="478" y="114">注意力：整句同时算</text>
<text class="ka-fsmall" x="478" y="142" style="fill: var(--ka-onfill)">任意两词一步直达，长距离也是 1 步</text>
<text class="ka-fsmall" x="40" y="182" style="fill: var(--ka-onfill)">区别不在聪明，在于路径长度：串行要等，注意力只看一次</text>
<rect class="ka-fblock ka-fz-green" x="20" y="208" width="860" height="430" rx="12"/>
<text class="ka-fnum" x="40" y="238" style="fill: var(--ka-green)">02 核心机制：三步算出每个词的权重</text>
<rect class="ka-fblock" x="40" y="252" width="248" height="98" rx="8"/>
<rect x="41" y="262" width="4" height="78" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="56" y="280">① 每个词变三份</text>
<text class="ka-fsmall" x="56" y="304" style="fill: var(--ka-onfill)">Query 问：该找谁</text>
<text class="ka-fsmall" x="56" y="324" style="fill: var(--ka-onfill)">Key 答：能对上谁</text>
<text class="ka-fsmall" x="56" y="344" style="fill: var(--ka-onfill)">Value：真被选中给的内容</text>
<line x1="292" y1="300" x2="320" y2="300" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M320 292 L332 300 L320 308 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="332" y="252" width="248" height="98" rx="8"/>
<rect x="333" y="262" width="4" height="78" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="348" y="280">② 打分：Query 对 Key</text>
<text class="ka-fsmall" x="348" y="304" style="fill: var(--ka-onfill)">Query 与每个 Key 做点积</text>
<text class="ka-fsmall" x="348" y="324" style="fill: var(--ka-onfill)">除缩放系数，再 softmax 归一</text>
<text class="ka-fsmall" x="348" y="344" style="fill: var(--ka-onfill)">得到分给全句的比重</text>
<line x1="584" y1="300" x2="612" y2="300" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M612 292 L624 300 L612 308 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="624" y="252" width="236" height="98" rx="8"/>
<rect x="625" y="262" width="4" height="78" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="640" y="280">③ 按权重汇总 Value</text>
<text class="ka-fsmall" x="640" y="304" style="fill: var(--ka-onfill)">权重当系数，把每个词的</text>
<text class="ka-fsmall" x="640" y="324" style="fill: var(--ka-onfill)">Value 加权相加，得到新表示</text>
<text class="ka-fsmall" x="640" y="344" style="fill: var(--ka-onfill)">再送进前馈层，一层算完</text>
<rect class="ka-fblock" x="40" y="364" width="820" height="204" rx="10"/>
<text class="ka-ftext" x="60" y="392">注意力权重矩阵：5 个词的一次打分</text>
<rect x="64" y="402" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.18"/>
<rect x="96" y="402" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.12"/>
<rect x="128" y="402" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="160" y="402" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.08"/>
<rect x="192" y="402" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.52"/>
<rect x="64" y="434" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.30"/>
<rect x="96" y="434" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.42"/>
<rect x="128" y="434" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="160" y="434" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="192" y="434" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="64" y="466" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.55"/>
<rect x="96" y="466" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.15"/>
<rect x="128" y="466" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.12"/>
<rect x="160" y="466" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.08"/>
<rect x="192" y="466" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="64" y="498" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="96" y="498" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.08"/>
<rect x="128" y="498" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="160" y="498" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.62"/>
<rect x="192" y="498" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="64" y="530" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.12"/>
<rect x="96" y="530" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.15"/>
<rect x="128" y="530" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.10"/>
<rect x="160" y="530" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.18"/>
<rect x="192" y="530" width="28" height="28" rx="4" fill="var(--ka-cyan)" fill-opacity="0.45"/>
<rect x="61" y="463" width="162" height="34" rx="6" fill="none" stroke="var(--ka-green)" stroke-width="2.5"/>
<text class="ka-ftext" x="256" y="420">每一行是一个词对全句的分配</text>
<text class="ka-fsmall" x="256" y="448" style="fill: var(--ka-onfill)">每行加起来都是 100%：多给谁就少给谁</text>
<text class="ka-fsmall" x="256" y="476" style="fill: var(--ka-onfill)">行里最深的那格，就是它主要取内容的词</text>
<text class="ka-fsmall" x="256" y="504" style="fill: var(--ka-onfill)">不靠递传：任意两词的距离都只有一步</text>
<text class="ka-fsmall" x="256" y="532" style="fill: var(--ka-onfill)">n 个词互相打分共 n×n 格，这就是平方账</text>
<text class="ka-fsmall" x="40" y="604" style="fill: var(--ka-onfill)">打分表一长，时间和显存都按平方涨：这是上下文长度最硬的约束</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="650" width="860" height="168" rx="12"/>
<text class="ka-fnum" x="40" y="680" style="fill: var(--ka-amber)">03 三条补丁：位置、多头与成本</text>
<rect class="ka-fblock" x="40" y="694" width="260" height="108" rx="8"/>
<rect x="41" y="704" width="4" height="88" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="720">① 位置：顺序得外挂</text>
<text class="ka-fsmall" x="56" y="744" style="fill: var(--ka-onfill)">注意力本身不分先后</text>
<text class="ka-fsmall" x="56" y="764" style="fill: var(--ka-onfill)">得另注入位置：正弦、学习式</text>
<text class="ka-fsmall" x="56" y="784" style="fill: var(--ka-onfill)">与旋转位置编码（RoPE）</text>
<rect class="ka-fblock" x="320" y="694" width="260" height="108" rx="8"/>
<rect x="321" y="704" width="4" height="88" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="336" y="720">② 多头：多组视角并行</text>
<text class="ka-fsmall" x="336" y="744" style="fill: var(--ka-onfill)">一组权重专看一种关系</text>
<text class="ka-fsmall" x="336" y="764" style="fill: var(--ka-onfill)">头之间常有冗余</text>
<text class="ka-fsmall" x="336" y="784" style="fill: var(--ka-onfill)">共享 KV 的头更省显存与带宽</text>
<rect class="ka-fblock" x="600" y="694" width="260" height="108" rx="8"/>
<rect x="601" y="704" width="4" height="88" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="616" y="720">③ 成本：长度按平方涨</text>
<text class="ka-fsmall" x="616" y="744" style="fill: var(--ka-onfill)">打分格数 n×n：长度翻倍涨四倍</text>
<text class="ka-fsmall" x="616" y="764" style="fill: var(--ka-onfill)">KV 缓存省的是重复计算</text>
<text class="ka-fsmall" x="616" y="784" style="fill: var(--ka-onfill)">滑窗与稀疏各拿覆盖范围换省</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="830" width="860" height="116" rx="12"/>
<text class="ka-fnum" x="40" y="860" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="886" style="fill: var(--ka-onfill)">权重高＝模型理解了 → 那只是这一次的配比</text>
<text class="ka-fsmall" x="470" y="886" style="fill: var(--ka-onfill)">头越多越强 → 头可冗余，共享 KV 更省</text>
<text class="ka-fsmall" x="56" y="916" style="fill: var(--ka-onfill)">上下文越长越聪明 → 平方变贵，中间信息被稀释</text>
<text class="ka-fsmall" x="470" y="916" style="fill: var(--ka-onfill)">它会读懂语法书 → 学到的只是统计关联</text>
<text class="ka-fsay" x="40" y="978" style="fill: var(--ka-muted)">注意力不判断对错，只决定这一次把多少比重分给谁</text>
    </svg>
    <div class="ka-fcap">图注：01 是两种序列建模在路径长度上的差别，02 是从 Q/K/V 到权重矩阵的三步，03 是位置、多头与成本的补丁，04 是四种常见说法；整幅讲的是注意力如何用一张打分表换来并行、也换来平方成本。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>注意力换掉的是串行，不是理解</h2>
  <p class="ka-art-note">循环网络把历史压进一个隐状态，越远越薄，第 n 个词还得等前 n-1 个算完。注意力让每个词直接连到任意词，路径恒为一步，所以能整句并行训练；代价是整句要同时摆进显存，长度从这一刻起就是成本。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>Q、K、V 各管一件事：问、认、给</h2>
  <p class="ka-art-note">为何一个词要三份向量：它去找别人时用 Query，被别人找时用 Key，被选中后交出的才是 Value。权重经 softmax 归一，是分配而非打分——全句比重之和固定，多给谁就少给谁。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>位置、多头、降本：三条补丁围着同一笔账</h2>
  <p class="ka-art-note">注意力对顺序天然迟钝，打乱句子结果一样，位置得另加。多头把一次分配拆成多组看不同关系，但头之间有冗余，共享 Key、Value 的头反而省缓存。平方成本是结构性的，滑窗与稀疏是拿「不全看」换长度。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都把权重当成了结论</h2>
  <p class="ka-art-note">权重只是这一次的分配，不是因果解释，热力图漂亮不代表模型靠它得出结论；头越多越强在共享 KV 面前不成立；上下文拉长除了贵，还会让中间信息被稀释；它算对语法靠的是统计规律，不是内置一本语法书。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/1706.03762" target="_blank" rel="noopener">Vaswani 等《Attention Is All You Need》</a>（自注意力与多头结构）；<a href="https://arxiv.org/abs/1911.02150" target="_blank" rel="noopener">Shazeer《Fast Transformer Decoding》</a>（多查询共享 KV 头）；<a href="https://arxiv.org/abs/2305.13245" target="_blank" rel="noopener">Ainslie 等 GQA</a>（分组查询注意力）；<a href="https://arxiv.org/abs/2104.09864" target="_blank" rel="noopener">Su 等 RoPE</a>（旋转位置编码）；<a href="https://arxiv.org/abs/2205.14135" target="_blank" rel="noopener">Dao 等 FlashAttention</a>（分块降低显存读写）。均为 2017–2023 原始论文，链接于 2026-12-16 复核。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d1/transformer/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">Transformer 与注意力</div></a>
    <a class="next" href="learn/d1/model-selection/capability-tier/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">模型选型：把任务对到能力分层上</div></a>
  </nav>
</div>
