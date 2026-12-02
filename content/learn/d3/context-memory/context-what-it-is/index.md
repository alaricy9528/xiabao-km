---
title: 上下文工程：每一步只把该看的放进窗口
publish: true
description: 模型一次调用只读得到本次请求里的 token。上下文工程站在任务与模型之间，负责装配这份输入：裁、挪、取、隔四条根本路线，记忆是跨调用那一层，而省 token 并不等于省成本。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>上下文工程与智能体记忆</span> / 知识文章</div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-08 · 上下文工程与智能体记忆</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-02</span>
    </div>
    <h1>上下文工程：每一步只把该看的放进窗口</h1>
    <p class="ka-art-lede">窗口有限，而且越满越钝。Agent 要做长任务，就必然积累记录，于是「这一步该让它看见什么」从提示词技巧变成一层独立的装配——它决定模型看得见什么，不决定模型会什么。</p>
  </div>
  <h2 class="ka-art-h2">01 窗口在中间，模型只看得到这一格</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 1 · 装配发生在窗口之外</div>
    <svg class="fig-w" viewBox="0 0 640 316" role="img" aria-label="架构定位：任务与工具产出记录，记录可以写进窗口外的外部存储；上下文窗口居中，模型只读得到窗口里递进来的内容">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">模型只看得到窗口里那一格</text>
      <rect class="ka-fblock" x="16" y="44" width="170" height="96" rx="9"/>
      <text class="ka-ftitle" x="32" y="74">任务与工具</text>
      <text class="ka-ftext" x="32" y="102">每轮产出文件、</text>
      <text class="ka-ftext" x="32" y="126">命令输出、搜索结果</text>
      <rect class="ka-fblock" x="16" y="164" width="170" height="96" rx="9"/>
      <text class="ka-ftitle" x="32" y="194">外部存储</text>
      <text class="ka-ftext" x="32" y="222">文件、笔记、数据库</text>
      <text class="ka-fsmall" x="32" y="246">留在窗口之外</text>
      <rect class="ka-fblock" x="222" y="44" width="190" height="216" rx="10"/>
      <text class="ka-ftitle" x="238" y="76" style="fill: var(--ka-cyan)">上下文窗口</text>
      <text class="ka-ftext" x="238" y="106">有限预算</text>
      <text class="ka-ftext" x="238" y="130">越满越钝</text>
      <text class="ka-fsmall" x="238" y="166">这一步只装</text>
      <text class="ka-fsmall" x="238" y="188">当下要用的</text>
      <text class="ka-fsmall" x="238" y="224">其余留在窗口外</text>
      <rect class="ka-fblock" x="448" y="44" width="176" height="216" rx="10"/>
      <text class="ka-ftitle" x="464" y="76">模型</text>
      <text class="ka-ftext" x="464" y="106">一次调用</text>
      <text class="ka-ftext" x="464" y="130">只看窗口</text>
      <text class="ka-fsmall" x="464" y="166">递进来什么</text>
      <text class="ka-fsmall" x="464" y="188">就照着干什么</text>
      <text class="ka-fsmall" x="464" y="224">看不见窗口之外</text>
      <path d="M186 92h24" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.6"/>
      <path d="M212 87l8 5-8 5z" fill="var(--ka-cyan)" opacity="0.6"/>
      <path d="M101 140v18" stroke="var(--ka-cyan)" stroke-width="1.6" stroke-dasharray="4 4" opacity="0.5"/>
      <path d="M96 156l5 8 5-8z" fill="var(--ka-cyan)" opacity="0.5"/>
      <path d="M186 212h24" stroke="var(--ka-cyan)" stroke-width="1.6" stroke-dasharray="4 4" opacity="0.5"/>
      <path d="M212 207l8 5-8 5z" fill="var(--ka-cyan)" opacity="0.5"/>
      <path d="M412 152h26" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.6"/>
      <path d="M440 147l8 5-8 5z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="16" y="272" width="608" height="34" rx="10"/>
      <text class="ka-ftext" x="36" y="294">记录不会自动走进模型视野，装配是窗口之外的一层决定</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 600" role="img" aria-label="架构定位：任务与工具产出记录，上下文窗口居中并高亮，模型只读得到窗口里递进来的内容，其余记录留在窗口外的外部存储">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">模型只看得到窗口里那一格</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="100" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-amber)">任务与工具</text>
      <text class="ka-ftitle" x="32" y="102">每轮都在产出记录</text>
      <text class="ka-ftext" x="32" y="128">文件、命令输出、搜索结果</text>
      <path d="M169 144l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="158" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="186" style="fill: var(--ka-cyan)">上下文窗口</text>
      <text class="ka-ftitle" x="32" y="220">这一步只装当下要用的</text>
      <text class="ka-ftext" x="32" y="246">有限预算，越满越钝</text>
      <path d="M169 274l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="288" width="332" height="100" rx="9"/>
      <text class="ka-fnum" x="32" y="316" style="fill: var(--ka-green)">模型</text>
      <text class="ka-ftitle" x="32" y="350">只看窗口里那一格</text>
      <text class="ka-ftext" x="32" y="376">递进来什么就照着干什么</text>
      <path d="M169 392l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="406" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="434" style="fill: var(--ka-amber)">外部存储</text>
      <text class="ka-ftitle" x="32" y="468">其余留在窗口之外</text>
      <text class="ka-ftext" x="32" y="494">需要时按位置读回来</text>
      <rect class="ka-fblock" x="14" y="530" width="332" height="58" rx="10"/>
      <text class="ka-fsay" x="32" y="556">装配发生在窗口之外</text>
      <text class="ka-ftext" x="32" y="578">记录不会自己走进模型视野</text>
    </svg>
    <div class="ka-fcap">图注：任务与工具的产出、窗口外的存储、有限的窗口、只读窗口的模型，四块依次排开；窗口是唯一入口，装进去什么由窗口之外决定。</div>
  </div>
  <div class="ka-art-note">
    <p>任务与工具每轮都在产出记录：读过的文件、跑过的命令、搜到的页面。它们不会自动进入模型视野——模型只读得到本次请求里的窗口。窗口有预算，装得越多每段分到的注意力越少，Anthropic 称之为 context rot。装配只能发生在窗口之外。</p>
  </div>
  <h2 class="ka-art-h2">02 四条路线：裁、挪、取、隔</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 2 · 四种腾地方的方式</div>
    <svg class="fig-w" viewBox="0 0 640 326" role="img" aria-label="四条路线对照：裁是把历史摘要成短记录留在窗口内，挪是写到窗口外的文件按需读回，取是按当前问题检索片段，隔是拆进独立窗口的子代理只回传结论">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">四条路线，四种腾地方的方式</text>
      <rect class="ka-fblock" x="16" y="44" width="140" height="180" rx="9"/>
      <text class="ka-fnum" x="32" y="74" style="fill: var(--ka-cyan)">01 裁</text>
      <text class="ka-ftitle" x="32" y="106">压缩历史</text>
      <text class="ka-ftext" x="32" y="136">摘要成短记录</text>
      <text class="ka-ftext" x="32" y="160">留在窗口里</text>
      <text class="ka-fsmall" x="32" y="196">代价：细节与</text>
      <text class="ka-fsmall" x="32" y="216">约束会被抹平</text>
      <rect class="ka-fblock" x="172" y="44" width="140" height="180" rx="9"/>
      <text class="ka-fnum" x="188" y="74" style="fill: var(--ka-cyan)">02 挪</text>
      <text class="ka-ftitle" x="188" y="106">卸载出去</text>
      <text class="ka-ftext" x="188" y="136">写进文件与笔记</text>
      <text class="ka-ftext" x="188" y="160">按位置读回</text>
      <text class="ka-fsmall" x="188" y="196">代价：多一次</text>
      <text class="ka-fsmall" x="188" y="216">读取与判断</text>
      <rect class="ka-fblock" x="328" y="44" width="140" height="180" rx="9"/>
      <text class="ka-fnum" x="344" y="74" style="fill: var(--ka-cyan)">03 取</text>
      <text class="ka-ftitle" x="344" y="106">按需检索</text>
      <text class="ka-ftext" x="344" y="136">不常驻窗口</text>
      <text class="ka-ftext" x="344" y="160">按当前问题取</text>
      <text class="ka-fsmall" x="344" y="196">代价：取错就</text>
      <text class="ka-fsmall" x="344" y="216">白跑一段</text>
      <rect class="ka-fblock" x="484" y="44" width="140" height="180" rx="9"/>
      <text class="ka-fnum" x="500" y="74" style="fill: var(--ka-cyan)">04 隔</text>
      <text class="ka-ftitle" x="500" y="106">拆开隔离</text>
      <text class="ka-ftext" x="500" y="136">子任务各自</text>
      <text class="ka-ftext" x="500" y="160">用干净窗口</text>
      <text class="ka-fsmall" x="500" y="196">代价：协调</text>
      <text class="ka-fsmall" x="500" y="216">与信息损耗</text>
      <rect class="ka-fblock" x="16" y="240" width="608" height="34" rx="10"/>
      <text class="ka-ftext" x="36" y="262">四条路线不是替代关系，按任务形态挑一条主路线</text>
      <rect class="ka-fblock" x="16" y="286" width="608" height="30" rx="9"/>
      <text class="ka-fsay" x="36" y="306">选错形态比选错参数更贵</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 626" role="img" aria-label="四条路线对照：裁是摘要历史留在窗口内，挪是写到窗口外按需读回，取是按当前问题检索片段，隔是拆进独立窗口只回传结论">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">四条路线</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">01 裁</text>
      <text class="ka-ftitle" x="32" y="104">摘要成短记录</text>
      <text class="ka-ftext" x="32" y="130">留在窗口里继续用，细节会丢</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-cyan)">02 挪</text>
      <text class="ka-ftitle" x="32" y="232">写到窗口外</text>
      <text class="ka-ftext" x="32" y="258">需要时按位置读回，多一次判断</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-cyan)">03 取</text>
      <text class="ka-ftitle" x="32" y="360">按问题检索</text>
      <text class="ka-ftext" x="32" y="386">不常驻，取错就白跑一段</text>
      <path d="M169 410l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="424" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="452" style="fill: var(--ka-cyan)">04 隔</text>
      <text class="ka-ftitle" x="32" y="488">拆进独立窗口</text>
      <text class="ka-ftext" x="32" y="514">只回传结论，协调有损耗</text>
      <rect class="ka-fblock" x="14" y="552" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="580">四条路线按形态挑</text>
      <text class="ka-ftext" x="32" y="602">多轮走压缩，并行走子代理</text>
    </svg>
    <div class="ka-fcap">图注：裁、挪、取、隔四点依次展开，每一点都跟着一条代价；越往后越依赖外部结构，也越要求判断准确。</div>
  </div>
  <div class="ka-art-note">
    <p>裁是把历史摘要成短记录留在窗口里，代价是细节与约束被抹平；挪是写进窗口外的文件，需要时按位置读回；取是让内容不常驻、按当前问题检索；隔是把子任务放进独立窗口，只回传结论。</p>
    <p>它们不是替代关系。多轮交互走压缩，里程碑式迭代走笔记，可并行的探索走子代理——选错形态比选错参数更贵。</p>
  </div>
  <h2 class="ka-art-h2">03 记忆是跨调用那一层</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 3 · 中间隔着一次读入</div>
    <svg class="fig-w" viewBox="0 0 640 316" role="img" aria-label="记忆与上下文的分工：长期记忆决定跨会话留什么，读入策略决定这次挑哪几条，本次窗口决定装下的才有用">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">记忆与上下文隔着一次读入</text>
      <rect class="ka-fblock" x="16" y="44" width="190" height="140" rx="10"/>
      <text class="ka-ftitle" x="32" y="74" style="fill: var(--ka-cyan)">长期记忆</text>
      <text class="ka-ftext" x="32" y="104">跨会话留存什么</text>
      <text class="ka-fsmall" x="32" y="132">写时压缩</text>
      <text class="ka-fsmall" x="32" y="154">还是读时策展</text>
      <path d="M208 114h12" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.6"/>
      <path d="M220 109l8 5-8 5z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="230" y="44" width="180" height="140" rx="10"/>
      <text class="ka-ftitle" x="246" y="74" style="fill: var(--ka-amber)">读入策略</text>
      <text class="ka-ftext" x="246" y="104">这次挑哪几条</text>
      <text class="ka-fsmall" x="246" y="132">按当前问题取</text>
      <text class="ka-fsmall" x="246" y="154">不是全量搬</text>
      <path d="M412 114h12" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.6"/>
      <path d="M424 109l8 5-8 5z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="434" y="44" width="190" height="140" rx="10"/>
      <text class="ka-ftitle" x="450" y="74" style="fill: var(--ka-green)">本次窗口</text>
      <text class="ka-ftext" x="450" y="104">装下的才有用</text>
      <text class="ka-fsmall" x="450" y="132">没读进来的</text>
      <text class="ka-fsmall" x="450" y="154">这次等于不存在</text>
      <rect class="ka-fblock" x="16" y="204" width="608" height="44" rx="10"/>
      <text class="ka-ftext" x="36" y="232">记忆管留什么，上下文工程管这次拿什么</text>
      <rect class="ka-fblock" x="16" y="260" width="608" height="40" rx="10"/>
      <text class="ka-fsay" x="36" y="285">记错会一直错，拿错只错这一次</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 490" role="img" aria-label="记忆与上下文的分工：长期记忆决定跨会话留什么，读入策略决定这次挑哪几条，本次窗口决定装下的才有用">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">记忆与上下文隔着一次读入</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="100" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">长期记忆</text>
      <text class="ka-ftitle" x="32" y="102">跨会话留什么</text>
      <text class="ka-ftext" x="32" y="128">写时压缩，或读时策展</text>
      <path d="M169 144l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="158" width="332" height="100" rx="9"/>
      <text class="ka-fnum" x="32" y="186" style="fill: var(--ka-amber)">读入策略</text>
      <text class="ka-ftitle" x="32" y="220">这次挑哪几条</text>
      <text class="ka-ftext" x="32" y="246">按当前问题取，不是全量搬</text>
      <path d="M169 262l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="276" width="332" height="100" rx="9"/>
      <text class="ka-fnum" x="32" y="304" style="fill: var(--ka-green)">本次窗口</text>
      <text class="ka-ftitle" x="32" y="338">装下的才有用</text>
      <text class="ka-ftext" x="32" y="364">没读进来的等于不存在</text>
      <rect class="ka-fblock" x="14" y="392" width="332" height="84" rx="10"/>
      <text class="ka-fsay" x="32" y="418">记忆管留什么</text>
      <text class="ka-ftext" x="32" y="442">上下文工程管这次拿什么</text>
      <text class="ka-fsmall" x="32" y="464">记错一直错，拿错只这次错</text>
    </svg>
    <div class="ka-fcap">图注：长期记忆、读入策略、本次窗口依次衔接；前一层决定后一层的可选范围，而窗口只对自己装下的那部分负责。</div>
  </div>
  <div class="ka-art-note">
    <p>记忆与上下文之间隔着一次「读入」。长期记忆解决跨会话留存什么——写时压缩还是读时策展；上下文工程解决这一次往窗口拿哪几条。前者错了会一直错，后者错了只错这一次。这层也不牢：遗忘基准 Bemula 测了六个主流记忆系统，没有一个能端到端通过超过 1.5% 的遗忘请求。</p>
  </div>
  <h2 class="ka-art-h2">04 三个容易搞反的地方</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 4 · 省字不等于省事</div>
    <svg class="fig-w" viewBox="0 0 640 354" role="img" aria-label="三个常见误读：省 token 不等于省成本因为读取 KV 缓存占 API 成本八成以上，记得多不等于记得好因为大而全的记忆反而命中差，上下文不等于记忆因为前者是一次输入后者是跨次存储">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">三个容易搞反的地方</text>
      <rect class="ka-fblock" x="16" y="44" width="196" height="196" rx="10"/>
      <text class="ka-fsmall" x="32" y="74">以为</text>
      <text class="ka-ftitle" x="32" y="104">省 token</text>
      <text class="ka-ftext" x="32" y="132">就等于省成本</text>
      <text class="ka-fsmall" x="32" y="170">实际</text>
      <text class="ka-ftext" x="32" y="198">读 KV 缓存占 82.4%</text>
      <text class="ka-fsmall" x="32" y="222">改历史就要重算</text>
      <rect class="ka-fblock" x="222" y="44" width="196" height="196" rx="10"/>
      <text class="ka-fsmall" x="238" y="74">以为</text>
      <text class="ka-ftitle" x="238" y="104">记得多</text>
      <text class="ka-ftext" x="238" y="132">就等于记得好</text>
      <text class="ka-fsmall" x="238" y="170">实际</text>
      <text class="ka-ftext" x="238" y="198">413 个文件拿 1 个徽章</text>
      <text class="ka-fsmall" x="238" y="222">9 个文件拿了 4 个</text>
      <rect class="ka-fblock" x="428" y="44" width="196" height="196" rx="10"/>
      <text class="ka-fsmall" x="444" y="74">以为</text>
      <text class="ka-ftitle" x="444" y="104">上下文</text>
      <text class="ka-ftext" x="444" y="132">就是记忆</text>
      <text class="ka-fsmall" x="444" y="170">实际</text>
      <text class="ka-ftext" x="444" y="198">一次调用的输入</text>
      <text class="ka-fsmall" x="444" y="222">对跨调用的存储</text>
      <rect class="ka-fblock" x="16" y="260" width="608" height="44" rx="10"/>
      <text class="ka-ftext" x="36" y="288">判断标准是任务成功率与可复现性，不是 token 数字本身</text>
      <rect class="ka-fblock" x="16" y="310" width="608" height="34" rx="10"/>
      <text class="ka-fsay" x="36" y="332">省下来的字，要能换回做对的概率</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 620" role="img" aria-label="三个常见误读：省 token 不等于省成本，记得多不等于记得好，上下文不等于记忆">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">三个容易搞反的地方</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="150" rx="10"/>
      <text class="ka-fnum" x="32" y="70" style="fill: var(--ka-cyan)">① 省 token</text>
      <text class="ka-ftitle" x="32" y="102">不等于省成本</text>
      <text class="ka-ftext" x="32" y="130">读 KV 缓存占 API 成本 82.4%</text>
      <text class="ka-fsmall" x="32" y="154">改历史就要重算缓存</text>
      <text class="ka-fsmall" x="32" y="176">压缩本身也有代价</text>
      <rect class="ka-fblock" x="14" y="202" width="332" height="150" rx="10"/>
      <text class="ka-fnum" x="32" y="232" style="fill: var(--ka-amber)">② 记得多</text>
      <text class="ka-ftitle" x="32" y="264">不等于记得好</text>
      <text class="ka-ftext" x="32" y="292">413 个文件只拿 1 个徽章</text>
      <text class="ka-fsmall" x="32" y="316">9 个文件拿了 4 个</text>
      <text class="ka-fsmall" x="32" y="338">大而全反而拖慢命中</text>
      <rect class="ka-fblock" x="14" y="364" width="332" height="150" rx="10"/>
      <text class="ka-fnum" x="32" y="394" style="fill: var(--ka-green)">③ 上下文</text>
      <text class="ka-ftitle" x="32" y="426">不等于记忆</text>
      <text class="ka-ftext" x="32" y="454">上下文是一次调用的输入</text>
      <text class="ka-fsmall" x="32" y="478">记忆是跨调用的存储</text>
      <text class="ka-fsmall" x="32" y="500">中间隔着一次读入</text>
      <rect class="ka-fblock" x="14" y="526" width="332" height="76" rx="10"/>
      <text class="ka-fsay" x="32" y="552">判断标准是成功率</text>
      <text class="ka-ftext" x="32" y="576">不是 token 数字本身</text>
      <text class="ka-fsmall" x="32" y="596">省下来的字要换回做对的概率</text>
    </svg>
    <div class="ka-fcap">图注：三组都是「以为／实际」的对照，依次落在成本、命中、概念三处；共同点是拿字数当成了目标。</div>
  </div>
  <div class="ka-art-note">
    <p>省 token 不等于省成本。清华的 Cache Engineering 统计，API 成本里读取 KV 缓存占 82.4%，改历史就要重算。记得多也不等于记得好：Anthropic 一次实测里，413 个文件的记忆只拿到 1 个徽章，9 个文件拿到 4 个。</p>
    <p>另两条判据：检索侧越界会污染证据，AML 第一的 Resurface 只存原话、只交证据、不答题；单次评测不可靠，Adobe 同题跑十次，检索命中率在 50.9% 到 69.4% 之间漂移，过半分歧出在检索规划。</p>
  </div>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents" target="_blank" rel="noopener">Anthropic · Effective context engineering for AI agents</a>——注意力预算、context rot、压缩／笔记／子代理三条长任务路线；<a href="https://ai-pulse-lab.com/articles/2026-11-26/2611-34147" target="_blank" rel="noopener">arXiv 2611.34147（2026-11-25）</a>——模型通过上下文 API 自管压缩；<a href="https://cloud.tencent.com.cn/developer/article/2795067" target="_blank" rel="noopener">Agent Memory Leaderboard Cycle 2 · Resurface</a>——只交证据的检索契约；<a href="http://quidproquo.cc/posts/daily/2026-11-26-ai-agent-arxiv-digest" target="_blank" rel="noopener">AI Agent Arxiv Digest 2026-11-26</a>——Adobe agentic RAG 十次漂移与 MIMPA 共享记忆投毒。均于 2026-12-02 核验。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D3 智能体工程</div></a>
    <a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a>
  </nav>
</div>
