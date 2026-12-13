---
title: LLMOps：上线之后，运维到底在运什么
publish: true
description: 一张图看懂模型上线后运维对象变了：行为不是固定值，所以要把「能上」写成可复算的门禁、用真实流量灰度验证、持续观测漂移与代价，并且永远退得回上一个已知好版本；三条路线要按序上，四组误读的代价都落在复盘里。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D4 AI 工程与平台</span> / <span>LLMOps 与上线运维</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-amber)">D4-06 · LLMOps 与上线运维</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-14</span>
    </div>
    <h1>LLMOps：上线之后，运维到底在运什么</h1>
    <p class="ka-art-lede">软件上线后，同一份二进制对同样的输入必然给同样的输出，所以运维盯的是进程、端口和错误率。模型不是这样：输入是开放式文本，质量是分布不是布尔值，供应商换了权重、用户的问题漂了，同一个版本昨天答对今天答歪。运维对象因此从「进程还活着」换成「行为还在允诺范围内」，而这件事靠一条闭环，不靠盯人。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 三道闸门挡住变更，一条回路保证退得回<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 820" role="img" aria-label="LLMOps 总览：01 模型上线与软件上线的三条差异；02 发布前门禁、发布中灰度、发布后观测三段闸门与回滚回路；03 版本门禁、灰度影子、成本延迟三条路线及其代价；04 四组误读；底部结论是上线的判据不是跑通了，而是退得回去">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="120" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 为什么模型上线不是软件上线</text>
<rect class="ka-fblock" x="40" y="92" width="262" height="34" rx="6"/>
<rect x="40" y="99" width="4" height="20" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-fsmall" x="56" y="114" style="fill: var(--ka-onfill)">输入是开放文本，样例盖不住</text>
<rect class="ka-fblock" x="330" y="92" width="262" height="34" rx="6"/>
<rect x="330" y="99" width="4" height="20" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-fsmall" x="346" y="114" style="fill: var(--ka-onfill)">质量是分布，不是布尔值</text>
<rect class="ka-fblock" x="620" y="92" width="262" height="34" rx="6"/>
<rect x="620" y="99" width="4" height="20" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-fsmall" x="636" y="114" style="fill: var(--ka-onfill)">同一版本，行为随上下文漂移</text>
<text class="ka-fsmall" x="40" y="150" style="fill: var(--ka-onfill)">运维对象从「进程还活着」换成「行为还在允诺范围内」</text>
<rect class="ka-fblock ka-fz-green" x="20" y="176" width="520" height="440" rx="12"/>
<text class="ka-fnum" x="40" y="206" style="fill: var(--ka-green)">02 一条闭环：三道闸门，一个回路</text>
<rect class="ka-fblock" x="44" y="220" width="440" height="76" rx="8"/>
<rect x="45" y="230" width="4" height="56" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftitle" x="64" y="252">发布前 · 评测门禁</text>
<text class="ka-fsmall" x="64" y="276" style="fill: var(--ka-onfill)">把「能上」写成一套可复算的分数，不降才放行</text>
<path d="M264 296v10" style="stroke: var(--ka-cyan); stroke-width: 2; fill: none" opacity="0.7"/>
<path d="M258 306l6 12 6-12z" style="fill: var(--ka-cyan)" opacity="0.75"/>
<rect class="ka-fblock" x="44" y="312" width="440" height="76" rx="8"/>
<rect x="45" y="322" width="4" height="56" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftitle" x="64" y="344">发布中 · 灰度与影子</text>
<text class="ka-fsmall" x="64" y="368" style="fill: var(--ka-onfill)">先给一小撮真实流量，影子只记录不给人看</text>
<path d="M264 388v10" style="stroke: var(--ka-cyan); stroke-width: 2; fill: none" opacity="0.7"/>
<path d="M258 398l6 12 6-12z" style="fill: var(--ka-cyan)" opacity="0.75"/>
<rect class="ka-fblock" x="44" y="404" width="440" height="76" rx="8"/>
<rect x="45" y="414" width="4" height="56" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftitle" x="64" y="436">发布后 · 观测与告警</text>
<text class="ka-fsmall" x="64" y="460" style="fill: var(--ka-onfill)">盯输入漂移、拒绝率、单任务代价与人工接管率</text>
<path d="M484 442H506V258H494" style="stroke: var(--ka-green); stroke-width: 1.6; fill: none" opacity="0.8" stroke-dasharray="5 4"/>
<path d="M496 251l-10 7 10 7z" style="fill: var(--ka-green)" opacity="0.85"/>
<text class="ka-fsmall" x="44" y="516" style="fill: var(--ka-onfill)">回路只有一条判据：退得回上一个已知好版本</text>
<text class="ka-fsmall" x="44" y="548" style="fill: var(--ka-onfill)">退不回去，前两道闸门等于白设</text>
<text class="ka-fsmall" x="44" y="580" style="fill: var(--ka-onfill)">闸门挡的是变更，事故几乎都发生在放量之后</text>
<rect class="ka-fblock ka-fz-amber" x="548" y="176" width="332" height="440" rx="12"/>
<text class="ka-fnum" x="568" y="206" style="fill: var(--ka-amber)">03 三条根本路线</text>
<rect class="ka-fblock" x="564" y="220" width="300" height="104" rx="8"/>
<rect x="565" y="232" width="4" height="80" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftitle" x="582" y="252">① 版本与门禁</text>
<text class="ka-fsmall" x="582" y="276" style="fill: var(--ka-onfill)">管三样版本：提示词、模型、索引</text>
<text class="ka-fsmall" x="582" y="298" style="fill: var(--ka-onfill)">每次变更跑固定题集，不降才上</text>
<text class="ka-fsmall" x="582" y="320" style="fill: var(--ka-onfill)">代价：题集会腐化，得定期换血</text>
<rect class="ka-fblock" x="564" y="332" width="300" height="104" rx="8"/>
<rect x="565" y="344" width="4" height="80" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftitle" x="582" y="364">② 灰度与影子</text>
<text class="ka-fsmall" x="582" y="388" style="fill: var(--ka-onfill)">拿真实流量小步验证，而不是样例</text>
<text class="ka-fsmall" x="582" y="410" style="fill: var(--ka-onfill)">影子先跑一遍，只比结果不给人看</text>
<text class="ka-fsmall" x="582" y="432" style="fill: var(--ka-onfill)">代价：坏体验会真的发生一次</text>
<rect class="ka-fblock" x="564" y="444" width="300" height="104" rx="8"/>
<rect x="565" y="456" width="4" height="80" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftitle" x="582" y="476">③ 成本与延迟</text>
<text class="ka-fsmall" x="582" y="500" style="fill: var(--ka-onfill)">缓存、路由、裁上下文、批处理</text>
<text class="ka-fsmall" x="582" y="522" style="fill: var(--ka-onfill)">省下的钱可能换成质量下降</text>
<text class="ka-fsmall" x="582" y="544" style="fill: var(--ka-onfill)">代价：必须跟评测绑着看</text>
<text class="ka-fsmall" x="568" y="584" style="fill: var(--ka-onfill)">三条按序上，不是三选一</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="628" width="860" height="130" rx="12"/>
<text class="ka-fnum" x="40" y="658" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="684" style="fill: var(--ka-onfill)">LLMOps 就是 MLOps → 版本行为不可复现</text>
<text class="ka-fsmall" x="470" y="684" style="fill: var(--ka-onfill)">有日志就算监控 → 记出错，不记变差</text>
<text class="ka-fsmall" x="56" y="712" style="fill: var(--ka-onfill)">回滚等于复原 → 缓存与会话还停在新版</text>
<text class="ka-fsmall" x="470" y="712" style="fill: var(--ka-onfill)">A/B 能当闸门 → 只会比，不判够不够</text>
<text class="ka-ftext" x="40" y="792" style="fill: var(--ka-muted)">上线真正的判据，不是跑通了，是退得回去</text>
    </svg>
    <div class="ka-fcap">图注：01 是模型上线与软件上线的三处差异，02 是三段闸门与它们共用的回滚支路，03 是三条路线各自管什么、代价在哪，04 是常被混起来的四种说法；整幅讲的是「运维对象变成了行为」，不是工具链选型。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>行为不可复现，才是运维的分水岭</h2>
  <p class="ka-art-note">软件的风险是「没跑到那段代码」，模型的风险是「跑到了，但答得不一样」。同一份权重，换个输入分布、换个上下文长度，分数就能掉一截；供应商在后台换权重，你的版本号甚至没变。所以第一件事不是加监控，而是先有一个能复算的基线——没有基线，「变差了」只是一句感觉。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三道闸门各判一件事，别互相替</h2>
  <p class="ka-art-note">门禁判「这次变更该不该上」，它只看固定题集，不看流量；灰度判「放出去会不会扎到人」，它只回答真实分布下有没有新错；观测判「放出去之后有没有慢慢变坏」，它管的是几周后才显形的漂移。三者混用就会出现典型场面：灰度分数不错就以为质量稳了，其实题集里根本没有那类问题。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>三条路线有先后，跳过第一条就是赌</h2>
  <p class="ka-art-note">没有门禁的灰度只是随机试错，因为你说不出「这一版比上一版好在哪」；没有观测的省钱看不出代价，缓存命中率涨了，答错率也在涨。所以顺序是门禁、灰度、再谈钱。留出集的意义也在这里：公开验证集上刷出来的高分，换到没见过的查询上常常不作数，评测的分数要按留出查询算。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四种误读，全落在复盘文档里</h2>
  <p class="ka-art-note">把 LLMOps 当 MLOps，会漏掉行为回归这一整类问题；以为有日志就有监控，等用户说「最近答得不对」才知道；回滚完发现缓存、索引、会话还停在新版，等于只退了一半；拿 A/B 当闸门，比出了差异，却没人能回答「这个分数够不够上」。四件事的共同点是：出事之后才被想起。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/2612.16984" target="_blank" rel="noopener">arXiv 2612.16984</a>《Can Coding Agents Build Search Engines?》（北京智源等，2026-12-10：47 个容器化任务、公开验证集开发、私有留出查询评分；榜首 52.7 分，账单 $1,154.29 对开源最高 27.6 分、$16.61）；<a href="https://clauday.com/article/8be03225-963c-4292-ae85-a6e49d2f7a8d" target="_blank" rel="noopener">clauday 2026-12-11</a> 与 <a href="https://www.ozercemkelahmet.com/articles/search-engine-bench-coding-agents-retrieval-budgets" target="_blank" rel="noopener">ozerc 2026-12-11</a> 两篇独立解读（榜单与成本）；EY《Trust in Agentic AI》（与 Oxford Economics 合作，1,754 名高管，12-11 见报）：41% 允许智能体做出或批准实质业务决策、21% 发起金融交易、仅 6% 能对多数智能体做到监控—发现—恢复、65% 只能急停，自报数据、非审计标准；<a href="https://segmentfault.com/a/1190000048460339" target="_blank" rel="noopener">AI225 日报 2026-12-13</a>（聚合转述）：检索网关把查询理解环节的搜索成本压掉 98%+。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d4/llmops/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">LLMOps 与上线运维</div></a>
    <a class="next" href="learn/d4/workflow/workflow-model-step/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">智能流程自动化：模型只占流程里的一格</div></a>
  </nav>
</div>
