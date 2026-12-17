---
title: 治理框架落地：把原则翻成责任、分级与复核
publish: true
description: 一张图看懂 AI 治理框架怎么从文件落到台账：按用途与影响定风险档位，给每个系统写一位具名负责人，按档位决定上线要谁签字、要什么证据，再定下定期复核与重评触发。合规、管理体系与风险清单三条驱动路线各有强弱；四种误读都出在把治理当文档、把一次审批当通行证。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D5 AI 治理与安全</span> / <span>AI 治理框架落地</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-rot)">D5-01 · AI 治理框架落地</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-18</span>
    </div>
    <h1>治理框架落地：把原则翻成责任、分级与复核</h1>
    <p class="ka-art-lede">多数团队的治理停在「应当评估风险」这句话上：文件有了、会议开了，系统却照旧上线。框架落地的差别不在原则写得多全，而在每套系统都有四个可查的答案——它属于哪一档、谁签字负责、上线前谁批准、上线后多久重看一次。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 从三处脱节到四格台账，再到三条路线<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 990" role="img" aria-label="AI 治理框架落地总览：01 原则停在文件、责任挂在部门、复核停在口头的三处脱节；02 分级看用途与影响、定责到具名负责人、按档审批上线、定期复核回写档位的四格与各自产出物；03 合规驱动、管理体系驱动与风险清单驱动三条路线的强弱；04 四组误读；底部结论是治理框架不是文件，是每一级都有人签字、有日期重看">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="152" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 原则为什么落不了地</text>
<rect class="ka-fblock" x="40" y="88" width="266" height="72" rx="8"/>
<rect x="41" y="98" width="4" height="52" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="56" y="116">原则停在文件里</text>
<text class="ka-fsmall" x="56" y="144" style="fill: var(--ka-onfill)">条款写得全，没落到某个系统</text>
<rect class="ka-fblock" x="317" y="88" width="266" height="72" rx="8"/>
<rect x="318" y="98" width="4" height="52" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="333" y="116">责任挂在部门上</text>
<text class="ka-fsmall" x="333" y="144" style="fill: var(--ka-onfill)">出事找不到签字的人</text>
<rect class="ka-fblock" x="594" y="88" width="266" height="72" rx="8"/>
<rect x="595" y="98" width="4" height="52" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="610" y="116">复核停在口头上</text>
<text class="ka-fsmall" x="610" y="144" style="fill: var(--ka-onfill)">上线后模型改了没人重看</text>
<text class="ka-fsmall" x="40" y="182" style="fill: var(--ka-onfill)">落不了地不是缺制度，是每一条都没有具体的签字人与复核日期</text>
<rect class="ka-fblock ka-fz-green" x="20" y="212" width="860" height="320" rx="12"/>
<text class="ka-fnum" x="40" y="240" style="fill: var(--ka-green)">02 一套可执行的框架：四格，每格都有产出物</text>
<rect class="ka-fblock" x="40" y="252" width="193" height="136" rx="8"/>
<rect x="41" y="262" width="4" height="116" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="54" y="282">① 分级</text>
<text class="ka-fsmall" x="54" y="312" style="fill: var(--ka-onfill)">看用途与影响</text>
<text class="ka-fsmall" x="54" y="338" style="fill: var(--ka-onfill)">不看参数多大</text>
<text class="ka-fsmall" x="54" y="364" style="fill: var(--ka-onfill)">定出风险档位</text>
<line x1="233" y1="320" x2="241" y2="320" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M241 313 L251 320 L241 327 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="249" y="252" width="193" height="136" rx="8"/>
<rect x="250" y="262" width="4" height="116" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="263" y="282">② 定责</text>
<text class="ka-fsmall" x="263" y="312" style="fill: var(--ka-onfill)">一位具名负责人</text>
<text class="ka-fsmall" x="263" y="338" style="fill: var(--ka-onfill)">一位复核签字人</text>
<text class="ka-fsmall" x="263" y="364" style="fill: var(--ka-onfill)">权力与后果对上</text>
<line x1="442" y1="320" x2="450" y2="320" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M450 313 L460 320 L450 327 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="458" y="252" width="193" height="136" rx="8"/>
<rect x="459" y="262" width="4" height="116" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="472" y="282">③ 审批</text>
<text class="ka-fsmall" x="472" y="312" style="fill: var(--ka-onfill)">按档定上线条件</text>
<text class="ka-fsmall" x="472" y="338" style="fill: var(--ka-onfill)">谁有权放行写清</text>
<text class="ka-fsmall" x="472" y="364" style="fill: var(--ka-onfill)">留测试与审查证据</text>
<line x1="651" y1="320" x2="659" y2="320" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<path d="M659 313 L669 320 L659 327 Z" fill="var(--ka-cyan)"/>
<rect class="ka-fblock" x="667" y="252" width="193" height="136" rx="8"/>
<rect x="668" y="262" width="4" height="116" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="681" y="282">④ 复核</text>
<text class="ka-fsmall" x="681" y="312" style="fill: var(--ka-onfill)">定周期与触发条件</text>
<text class="ka-fsmall" x="681" y="338" style="fill: var(--ka-onfill)">改版换用途重评</text>
<text class="ka-fsmall" x="681" y="364" style="fill: var(--ka-onfill)">结论写回档位</text>
<rect x="40" y="400" width="193" height="38" rx="19" fill="var(--ka-green)" fill-opacity="0.16" stroke="var(--ka-green)" stroke-width="1.5"/>
<text class="ka-fsmall" x="136" y="425" text-anchor="middle" style="fill: var(--ka-onfill)">产出：档位卡</text>
<rect x="249" y="400" width="193" height="38" rx="19" fill="var(--ka-green)" fill-opacity="0.16" stroke="var(--ka-green)" stroke-width="1.5"/>
<text class="ka-fsmall" x="345" y="425" text-anchor="middle" style="fill: var(--ka-onfill)">产出：责任页</text>
<rect x="458" y="400" width="193" height="38" rx="19" fill="var(--ka-green)" fill-opacity="0.16" stroke="var(--ka-green)" stroke-width="1.5"/>
<text class="ka-fsmall" x="554" y="425" text-anchor="middle" style="fill: var(--ka-onfill)">产出：放行单</text>
<rect x="667" y="400" width="193" height="38" rx="19" fill="var(--ka-green)" fill-opacity="0.16" stroke="var(--ka-green)" stroke-width="1.5"/>
<text class="ka-fsmall" x="763" y="425" text-anchor="middle" style="fill: var(--ka-onfill)">产出：复核日历</text>
<text class="ka-fsmall" x="40" y="474" style="fill: var(--ka-onfill)">复核若发现用途或影响变了，就回到第 ① 格重新定档</text>
<text class="ka-fsmall" x="40" y="500" style="fill: var(--ka-onfill)">框架是一条转起来的回路：分级定责在前，审批放行在中，复核把结论写回档位</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="548" width="860" height="206" rx="12"/>
<text class="ka-fnum" x="40" y="576" style="fill: var(--ka-amber)">03 三条驱动路线：合规、管理体系、风险清单</text>
<rect class="ka-fblock" x="40" y="590" width="820" height="46" rx="8"/>
<rect x="41" y="598" width="4" height="30" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="619">合规驱动：对齐法规与国标条款</text>
<text class="ka-fsmall" x="400" y="619" style="fill: var(--ka-onfill)">强在外部有标尺，弱在逐条追易停在纸面</text>
<rect class="ka-fblock" x="40" y="643" width="820" height="46" rx="8"/>
<rect x="41" y="651" width="4" height="30" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="672">管理体系：ISO/IEC 42001 的循环</text>
<text class="ka-fsmall" x="400" y="672" style="fill: var(--ka-onfill)">强在持续改进，弱在文档与内审负担重</text>
<rect class="ka-fblock" x="40" y="696" width="820" height="46" rx="8"/>
<rect x="41" y="704" width="4" height="30" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="725">风险清单：NIST AI RMF 的分步走</text>
<text class="ka-fsmall" x="400" y="725" style="fill: var(--ka-onfill)">强在贴着系统，弱在分档仍靠人判断</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="770" width="860" height="152" rx="12"/>
<text class="ka-fnum" x="40" y="800" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="832" style="fill: var(--ka-onfill)">治理就是写一本制度文件 → 制度与系统成两张皮</text>
<text class="ka-fsmall" x="470" y="832" style="fill: var(--ka-onfill)">分级按参数规模 → 小模型干高风险用途反而漏管</text>
<text class="ka-fsmall" x="56" y="868" style="fill: var(--ka-onfill)">过一次审批就完事 → 换版本、换用途都不重评</text>
<text class="ka-fsmall" x="470" y="868" style="fill: var(--ka-onfill)">负责人写成部门 → 出事没人能签字也无人被追</text>
<text class="ka-fsay" x="40" y="970" style="fill: var(--ka-muted)">治理框架不是文件，是每一级都有人签字、有日期重看</text>
    </svg>
    <div class="ka-fcap">图注：01 是原则落不了地的三处脱节，02 是分级、定责、审批、复核四格与各自产出物，03 是三条驱动路线的强弱，04 是四种常见说法；整幅讲的是治理框架如何从文件变成一张有人签字、有日期重看的台账。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>落不了地，缺的是节点与日期</h2>
  <p class="ka-art-note">治理文本常停在「应当评估风险」，没写清谁在哪个节点签字、依据什么档位、多久重看一次。三处脱节里最容易被跳过的是复核：模型换了版本、用途从内部草稿扩到对外发布，风险档位已经变了，台账还停在立项那天。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>分级是入口，后面三格由档位决定</h2>
  <p class="ka-art-note">按用途（对谁、做什么决定）与影响（可逆性、波及范围）定档，不按参数规模。档位定下，后三格的强度跟着走：谁签字、上线交什么测试与审查证据、多久复核一次；用途或影响变了，就回到分级重定档。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>三条路线各有强项，多数团队叠着用</h2>
  <p class="ka-art-note">合规驱动给外部标尺，清楚但易停在纸面；管理体系驱动靠计划—执行—检查—改进循环，能持续但内审重；风险清单驱动贴着系统走，灵活却靠人判断。多数团队先用清单摸清系统，再对标条款补记录，最后用体系固定节奏。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都把治理当成一次性动作</h2>
  <p class="ka-art-note">把治理当文档工程，制度与系统成两张皮；按参数规模分级，小模型干高风险用途反而漏管；一次审批当终身通行证，换版本换用途都不重评；负责人写成部门，出事无人能签字也无人被追。负责人要具名到人。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.nist.gov/itl/ai-risk-management-framework" target="_blank" rel="noopener">NIST AI 风险管理框架（AI RMF 1.0）</a> 与生成式 AI 画像；<a href="https://www.iso.org/standard/81230.html" target="_blank" rel="noopener">ISO/IEC 42001:2023</a>（AI 管理体系）；<a href="https://eur-lex.europa.eu/eli/reg/2024/1689/oj" target="_blank" rel="noopener">欧盟《人工智能法案》</a>（风险分级与高风险义务）；<a href="https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm" target="_blank" rel="noopener">《生成式人工智能服务管理暂行办法》</a>（分类分级监管与备案）；光明网 2026-12-16（GB/T 46800—2025、GB/T 47863—2026 两项国标发布）；网信上海 2026-12-16（上海新增 12 款备案、累计 225 款）；陆家嘴财经早餐 2026-12-17（美国众议院民主党公布《AI 权利法案》框架十项原则）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d5/gov-framework/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">AI 治理框架落地</div></a>
    <a class="next" href="learn/d5/permission-audit/authorize-gate-evidence/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">授权、闸门、证据：把 agent 的动作分成三段时间</div></a>
  </nav>
</div>
