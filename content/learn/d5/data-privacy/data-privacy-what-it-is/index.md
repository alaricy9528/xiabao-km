---
title: 数据隐私与公开范围：来源、授权、公开、留存四道关
publish: true
description: 一张图看懂数据进入 AI 系统前后要过的四道关：来源有没有权利凭据、凭哪条依据授权处理、能给谁看、留存到何时；四道关各留一份可查的核验记录，隐私边界、版权两头、公开分档、留存删除四条路线各有取舍，四种误读都出在把合规压成一张同意书。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D5 AI 治理与安全</span> / <span>数据隐私、版权与公开范围</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-rot)">D5-02 · 数据隐私、版权与公开范围</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-26</span>
    </div>
    <h1>数据隐私与公开范围：来源、授权、公开、留存四道关</h1>
    <p class="ka-art-lede">一份资料能不能进模型、能不能给外部看，很少是「能 / 不能」一道题。真正可查的答案来自四道关：从哪来、凭什么处理、能给谁看、留到何时。每一关不靠口头拍板，而是留一条记录——谁核验的、依据是什么、结论落在哪。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 四道关：来源、授权、公开、留存<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1128" role="img" aria-label="数据隐私与公开范围总览：01 一条数据要过的四道关——来源、授权、公开、留存；02 每道关要回答的问题与留下的核验记录；03 隐私边界、版权两头、公开分档、留存删除四条路线各自的难处；04 四组误读；底部结论是数据合规不是一张同意书，是四道关各留一条可查记录">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="176" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 一条数据进来，要过四道关</text>
<rect class="ka-fblock" x="40" y="88" width="193" height="96" rx="8"/>
<rect x="41" y="98" width="4" height="68" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="56" y="118">① 来源</text>
<text class="ka-fsmall" x="56" y="146" style="fill: var(--ka-onfill)">哪来的、能不能用</text>
<text class="ka-fsmall" x="56" y="168" style="fill: var(--ka-onfill)">要有权利凭据</text>
<rect class="ka-fblock" x="249" y="88" width="193" height="96" rx="8"/>
<rect x="250" y="98" width="4" height="68" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="265" y="118">② 授权</text>
<text class="ka-fsmall" x="265" y="146" style="fill: var(--ka-onfill)">凭什么处理它</text>
<text class="ka-fsmall" x="265" y="168" style="fill: var(--ka-onfill)">写清用途范围</text>
<rect class="ka-fblock" x="458" y="88" width="193" height="96" rx="8"/>
<rect x="459" y="98" width="4" height="68" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="474" y="118">③ 公开</text>
<text class="ka-fsmall" x="474" y="146" style="fill: var(--ka-onfill)">能给谁看</text>
<text class="ka-fsmall" x="474" y="168" style="fill: var(--ka-onfill)">按最低可见范围</text>
<rect class="ka-fblock" x="667" y="88" width="193" height="96" rx="8"/>
<rect x="668" y="98" width="4" height="68" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="683" y="118">④ 留存</text>
<text class="ka-fsmall" x="683" y="146" style="fill: var(--ka-onfill)">留到什么时候</text>
<text class="ka-fsmall" x="683" y="168" style="fill: var(--ka-onfill)">到期连副本删</text>
<text class="ka-fsmall" x="40" y="208" style="fill: var(--ka-onfill)">四道关前后相接：前一关没过，后面的核验都建在沙子上；每过一关留一份记录</text>
<rect class="ka-fblock ka-fz-green" x="20" y="236" width="860" height="384" rx="12"/>
<text class="ka-fnum" x="40" y="264" style="fill: var(--ka-green)">02 每道关问什么、留下什么记录</text>
<text class="ka-fsmall" x="56" y="296" style="fill: var(--ka-onfill)">四道关</text>
<text class="ka-fsmall" x="170" y="296" style="fill: var(--ka-onfill)">要回答的问题</text>
<text class="ka-fsmall" x="470" y="296" style="fill: var(--ka-onfill)">留下的核验记录</text>
<rect class="ka-fblock" x="40" y="306" width="820" height="48" rx="8"/>
<rect x="41" y="315" width="4" height="30" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="56" y="336">① 来源</text>
<text class="ka-fsmall" x="170" y="336" style="fill: var(--ka-onfill)">这份数据从哪来、能不能用</text>
<text class="ka-fsmall" x="470" y="336" style="fill: var(--ka-onfill)">来源清单与权利凭据（合同 / 授权 / 公开声明）</text>
<rect class="ka-fblock" x="40" y="362" width="820" height="48" rx="8"/>
<rect x="41" y="371" width="4" height="30" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="56" y="392">② 授权</text>
<text class="ka-fsmall" x="170" y="392" style="fill: var(--ka-onfill)">凭哪条处理、能用来做什么</text>
<text class="ka-fsmall" x="470" y="392" style="fill: var(--ka-onfill)">用途与处理范围说明 + 同意或法定依据</text>
<rect class="ka-fblock" x="40" y="418" width="820" height="48" rx="8"/>
<rect x="41" y="427" width="4" height="30" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="56" y="448">③ 公开</text>
<text class="ka-fsmall" x="170" y="448" style="fill: var(--ka-onfill)">能给谁看、能不能对外发</text>
<text class="ka-fsmall" x="470" y="448" style="fill: var(--ka-onfill)">公开档位（内部 / 外发 / 公开）与审批签字</text>
<rect class="ka-fblock" x="40" y="474" width="820" height="48" rx="8"/>
<rect x="41" y="483" width="4" height="30" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="56" y="504">④ 留存</text>
<text class="ka-fsmall" x="170" y="504" style="fill: var(--ka-onfill)">留多久、到期怎么删</text>
<text class="ka-fsmall" x="470" y="504" style="fill: var(--ka-onfill)">保留期限 + 删除验证（副本、索引、日志）</text>
<text class="ka-fsmall" x="40" y="552" style="fill: var(--ka-onfill)">记录不是写给别人看的说明书，是出事时能自证的凭据</text>
<text class="ka-fsmall" x="40" y="580" style="fill: var(--ka-onfill)">没留记录的核验等于没做：换了人、隔了半年就说不清</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="636" width="860" height="270" rx="12"/>
<text class="ka-fnum" x="40" y="664" style="fill: var(--ka-amber)">03 四条根本路线：隐私、版权、公开、留存各有难处</text>
<rect class="ka-fblock" x="40" y="676" width="402" height="86" rx="8"/>
<rect x="41" y="686" width="4" height="66" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="702">A 隐私边界</text>
<text class="ka-fsmall" x="56" y="726" style="fill: var(--ka-onfill)">能不能识别到具体的人</text>
<text class="ka-fsmall" x="56" y="746" style="fill: var(--ka-onfill)">去标识能复原，就仍算个人信息</text>
<rect class="ka-fblock" x="458" y="676" width="402" height="86" rx="8"/>
<rect x="459" y="686" width="4" height="66" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="474" y="702">B 版权两头</text>
<text class="ka-fsmall" x="474" y="726" style="fill: var(--ka-onfill)">训练语料与模型输出各看什么</text>
<text class="ka-fsmall" x="474" y="746" style="fill: var(--ka-onfill)">输入看授权，输出看独创与相似</text>
<rect class="ka-fblock" x="40" y="770" width="402" height="86" rx="8"/>
<rect x="41" y="780" width="4" height="66" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="796">C 公开分档</text>
<text class="ka-fsmall" x="56" y="820" style="fill: var(--ka-onfill)">内部 / 有限外发 / 公开发布</text>
<text class="ka-fsmall" x="56" y="840" style="fill: var(--ka-onfill)">对外发布最严，默认不公开</text>
<rect class="ka-fblock" x="458" y="770" width="402" height="86" rx="8"/>
<rect x="459" y="780" width="4" height="66" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="474" y="796">D 留存删除</text>
<text class="ka-fsmall" x="474" y="820" style="fill: var(--ka-onfill)">存多久、删得干净吗</text>
<text class="ka-fsmall" x="474" y="840" style="fill: var(--ka-onfill)">到期副本、索引、日志一起清</text>
<text class="ka-fsmall" x="40" y="886" style="fill: var(--ka-onfill)">四条路线不是选一条，而是同一份数据在四个环节各过一次</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="922" width="860" height="152" rx="12"/>
<text class="ka-fnum" x="40" y="952" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="984" style="fill: var(--ka-onfill)">「有了同意就能随便用」→ 同意限定用途与范围</text>
<text class="ka-fsmall" x="470" y="984" style="fill: var(--ka-onfill)">「打码就等于匿名」→ 能复原、能认出人就仍算</text>
<text class="ka-fsmall" x="56" y="1020" style="fill: var(--ka-onfill)">「内部系统不算公开」→ 外发给合作方也算外流</text>
<text class="ka-fsmall" x="470" y="1020" style="fill: var(--ka-onfill)">「模型生成内容没版权」→ 输出也可能与既有作品相似</text>
<text class="ka-fsay" x="40" y="1114" style="fill: var(--ka-muted)">数据合规不是一张同意书，是四道关各留一条可查记录</text>
    </svg>
    <div class="ka-fcap">图注：01 是一条数据要过的四道关，02 是每道关要回答的问题与留下的核验记录，03 是隐私边界、版权两头、公开分档、留存删除四条路线的难处，04 是四种常见说法；整幅讲的是数据从哪来、能怎么用、给谁看、留多久都要留下可查的记录。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>四道关：来源、授权、公开、留存</h2>
  <p class="ka-art-note">数据进系统前常被压成一句「合不合规」，拆开是四个前后相接的问题：来源有没有凭据、处理有没有依据、能给谁看、留到哪一天。前一关没过，后面的核验都建在沙子上，单靠一份同意书顶不住。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>每道关问什么，留下什么记录</h2>
  <p class="ka-art-note">四道关各留一份记录，不是合写一句承诺：来源留清单与凭据，授权留用途范围和依据，公开留档位与签字，留存留期限与删除验证。记录的可查性比措辞漂亮更重要，换了人、隔了半年也能对上。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>四条根本路线，各有各的难处</h2>
  <p class="ka-art-note">隐私边界难在识不识别得到人，去标识后仍可能复原；版权难在两头，训练语料看授权与合理使用，模型输出看独创与相似；公开难在默认值的取舍；留存难在副本与索引能否一起清掉，拖到最后才发现删不干净。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都把四道关压成一张同意书</h2>
  <p class="ka-art-note">四组误读都来自把数据处理当成一次性动作：同意一次就无限使用、打码就等于匿名、内部系统就不算外流、生成内容天然无版权风险。判断回到四道关的记录上，而不是靠感觉或口头保证，记录缺哪一环就补哪一环。</p>
  <div class="ka-art-src">
    <p>来源：<a href="http://www.npc.gov.cn/npc/c2/c30834/202108/t20210820_313088.html" target="_blank" rel="noopener">《中华人民共和国个人信息保护法》</a>（合法性基础、敏感个人信息单独同意、去标识化与匿名化定义）；<a href="https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm" target="_blank" rel="noopener">《生成式人工智能服务管理暂行办法》</a>（训练数据合法来源、尊重知识产权、提供者责任）；<a href="https://eur-lex.europa.eu/eli/reg/2024/1689/oj" target="_blank" rel="noopener">欧盟《人工智能法案》</a>（通用模型版权合规政策与训练数据摘要）；<a href="https://www.nist.gov/itl/ai-risk-management-framework" target="_blank" rel="noopener">NIST AI 风险管理框架</a>；<a href="https://www.iso.org/standard/81230.html" target="_blank" rel="noopener">ISO/IEC 42001:2023</a>；<a href="https://www.copyright.gov/ai/" target="_blank" rel="noopener">美国版权局 AI 与版权资料</a>。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d5/data-privacy/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">数据隐私、版权与公开范围</div></a>
    <a class="next" href="learn/d5/permission-audit/authorize-gate-evidence/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">授权、闸门、证据：把 agent 的动作分成三段时间</div></a>
  </nav>
</div>
