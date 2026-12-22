---
title: 交界契约：流程把一步交给模型，要写清哪四件事
publish: true
description: 一张图看懂流程与模型的交界契约：为什么交界处要有一张单、契约必写的四项（输入包、输出契约、失败语义、责任留痕）、契约挂在哪与怎么验，以及四组常见误读。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D4 AI 工程与平台</span> / <span>工作流与智能流程自动化</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-amber)">D4-02 · 工作流与智能流程自动化</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-23</span>
    </div>
    <h1>交界契约：流程把一步交给模型，要写清哪四件事</h1>
    <p class="ka-art-lede">流程引擎认状态、字段和回执，模型给的是概率性的自然语言。两者之间不垫一份可机器校验的契约，流程就只能读自由文本。这张图讲清交界处那张单要写哪四项、挂在哪、怎么验，以及四组常见误读。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 交界契约：输入包、输出契约、失败语义、责任留痕四项写清，流程才敢把一步交出去<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1200" role="img" aria-label="流程与模型交界契约总览：01 流程引擎与模型之间夹着一张交界契约单据，写着四项；02 四项各写什么、缺了会怎样；03 契约挂在步骤定义上、流程侧做契约测试、改版重跑；04 四组误读；底部结论是契约不是写给模型看的提示词，是流程验收这一步的凭据">
      <text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">流程与模型之间的一张单</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="316" rx="12"/>
      <text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 交界为什么要有契约：一边认回执，一边给概率</text>
      <rect class="ka-fblock" x="44" y="94" width="216" height="206" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="45" y="104" width="4" height="28" rx="2"/>
      <text class="ka-ftext" x="60" y="124">流程引擎</text>
      <text class="ka-fsmall" x="60" y="154" style="fill: var(--ka-muted)">认状态、字段、回执</text>
      <text class="ka-fsmall" x="60" y="180" style="fill: var(--ka-muted)">可重放、可回滚</text>
      <text class="ka-fsmall" x="60" y="206" style="fill: var(--ka-muted)">不读自由文本</text>
      <text class="ka-fsmall" x="60" y="240" style="fill: var(--ka-onfill)">决定下一步走哪</text>
      <text class="ka-fsmall" x="60" y="266" style="fill: var(--ka-onfill)">把这一步交出去</text>
      <line x1="266" y1="197" x2="288" y2="197" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="298,197 286,190 286,204" fill="var(--ka-cyan)"/>
      <rect class="ka-fblock" x="300" y="86" width="300" height="222" rx="10"/>
      <text class="ka-ftext" x="316" y="112">交界契约</text>
      <text class="ka-fsmall" x="430" y="112" style="fill: var(--ka-muted)">流程只认这张单</text>
      <rect class="ka-fblock" x="312" y="126" width="276" height="34" rx="6"/>
      <text class="ka-fsmall" x="324" y="148" style="fill: var(--ka-onfill)">输入包：字段、来源、时限</text>
      <rect class="ka-fblock" x="312" y="168" width="276" height="34" rx="6"/>
      <text class="ka-fsmall" x="324" y="190" style="fill: var(--ka-onfill)">输出契约：schema、枚举、证据</text>
      <rect class="ka-fblock" x="312" y="210" width="276" height="34" rx="6"/>
      <text class="ka-fsmall" x="324" y="232" style="fill: var(--ka-onfill)">失败语义：重试、回流程、转人工</text>
      <rect class="ka-fblock" x="312" y="252" width="276" height="34" rx="6"/>
      <text class="ka-fsmall" x="324" y="274" style="fill: var(--ka-onfill)">责任留痕：版本、摘要、审批</text>
      <line x1="600" y1="197" x2="626" y2="197" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="636,197 624,190 624,204" fill="var(--ka-cyan)"/>
      <rect class="ka-fblock" x="640" y="94" width="216" height="206" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="641" y="104" width="4" height="28" rx="2"/>
      <text class="ka-ftext" x="656" y="124">模型与 Agent</text>
      <text class="ka-fsmall" x="656" y="154" style="fill: var(--ka-muted)">每次输出都可能不同</text>
      <text class="ka-fsmall" x="656" y="180" style="fill: var(--ka-muted)">给语义、理由与建议</text>
      <text class="ka-fsmall" x="656" y="206" style="fill: var(--ka-muted)">不保证字段齐全</text>
      <text class="ka-fsmall" x="656" y="240" style="fill: var(--ka-onfill)">只做这一步的判断</text>
      <text class="ka-fsmall" x="656" y="266" style="fill: var(--ka-onfill)">按契约交回来</text>
      <text class="ka-fsmall" x="40" y="338" style="fill: var(--ka-onfill)">流程不信任自由文本，只信任校验通过的结构化回执</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="374" width="860" height="346" rx="12"/>
      <text class="ka-fnum" x="40" y="406" style="fill: var(--ka-green)">02 契约写清四项：少一项，交界就漏一项</text>
      <text class="ka-fsmall" x="56" y="434" style="fill: var(--ka-onfill)">项</text>
      <text class="ka-fsmall" x="210" y="434" style="fill: var(--ka-onfill)">写什么</text>
      <text class="ka-fsmall" x="600" y="434" style="fill: var(--ka-onfill)">缺了会怎样</text>
      <rect class="ka-fblock" x="38" y="444" width="824" height="56" rx="8"/>
      <rect class="ka-fbar ka-fbar-green" x="39" y="452" width="4" height="40" rx="2"/>
      <text class="ka-ftext" x="56" y="478">输入包</text>
      <text class="ka-fsmall" x="210" y="466" style="fill: var(--ka-onfill)">字段、必填、来源、预算与时限</text>
      <text class="ka-fsmall" x="210" y="488" style="fill: var(--ka-onfill)">缺的字段写明怎么补</text>
      <text class="ka-fsmall" x="600" y="466" style="fill: var(--ka-onfill)">模型靠猜上下文</text>
      <text class="ka-fsmall" x="600" y="488" style="fill: var(--ka-onfill)">超时与预算没人兜</text>
      <rect class="ka-fblock" x="38" y="504" width="824" height="56" rx="8"/>
      <rect class="ka-fbar ka-fbar-green" x="39" y="512" width="4" height="40" rx="2"/>
      <text class="ka-ftext" x="56" y="538">输出契约</text>
      <text class="ka-fsmall" x="210" y="526" style="fill: var(--ka-onfill)">固定 schema、枚举取值、证据字段</text>
      <text class="ka-fsmall" x="210" y="548" style="fill: var(--ka-onfill)">允许模型明确拒绝</text>
      <text class="ka-fsmall" x="600" y="526" style="fill: var(--ka-onfill)">输出解析不了</text>
      <text class="ka-fsmall" x="600" y="548" style="fill: var(--ka-onfill)">对了也没依据</text>
      <rect class="ka-fblock" x="38" y="564" width="824" height="56" rx="8"/>
      <rect class="ka-fbar ka-fbar-green" x="39" y="572" width="4" height="40" rx="2"/>
      <text class="ka-ftext" x="56" y="598">失败语义</text>
      <text class="ka-fsmall" x="210" y="586" style="fill: var(--ka-onfill)">格式错可换条件重试，内容错退回流程</text>
      <text class="ka-fsmall" x="210" y="608" style="fill: var(--ka-onfill)">设重试上限与超时</text>
      <text class="ka-fsmall" x="600" y="586" style="fill: var(--ka-onfill)">重试到死循环</text>
      <text class="ka-fsmall" x="600" y="608" style="fill: var(--ka-onfill)">错当成功放行</text>
      <rect class="ka-fblock" x="38" y="624" width="824" height="56" rx="8"/>
      <rect class="ka-fbar ka-fbar-green" x="39" y="632" width="4" height="40" rx="2"/>
      <text class="ka-ftext" x="56" y="658">责任留痕</text>
      <text class="ka-fsmall" x="210" y="646" style="fill: var(--ka-onfill)">模型与提示词版本、输入输出摘要</text>
      <text class="ka-fsmall" x="210" y="668" style="fill: var(--ka-onfill)">谁批的版本、何时改</text>
      <text class="ka-fsmall" x="600" y="646" style="fill: var(--ka-onfill)">出事回放不了</text>
      <text class="ka-fsmall" x="600" y="668" style="fill: var(--ka-onfill)">改版说不清</text>
      <text class="ka-fsmall" x="40" y="706" style="fill: var(--ka-onfill)">四项里最常漏的是失败语义与留痕：出错时是停下、重试还是找人，全靠它们</text>
      <rect class="ka-fblock ka-fz-amber" x="20" y="734" width="860" height="250" rx="12"/>
      <text class="ka-fnum" x="40" y="766" style="fill: var(--ka-amber)">03 契约写在哪：挂在步骤定义上，跟着流程版本走</text>
      <text class="ka-fsmall" x="40" y="792" style="fill: var(--ka-onfill)">写进提示词 = 口头约定，校验不到；挂到步骤定义 = 可校验、可回放、可版本化</text>
      <rect class="ka-fblock" x="38" y="806" width="258" height="118" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="39" y="814" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="54" y="834">① 写进步骤 schema</text>
      <text class="ka-fsmall" x="54" y="864" style="fill: var(--ka-muted)">输入输出结构挂在</text>
      <text class="ka-fsmall" x="54" y="888" style="fill: var(--ka-muted)">服务任务定义上</text>
      <rect class="ka-fblock" x="320" y="806" width="258" height="118" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="321" y="814" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="336" y="834">② 流程侧契约测试</text>
      <text class="ka-fsmall" x="336" y="864" style="fill: var(--ka-muted)">拿历史样本回放</text>
      <text class="ka-fsmall" x="336" y="888" style="fill: var(--ka-muted)">看能否解析与命中</text>
      <rect class="ka-fblock" x="602" y="806" width="258" height="118" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="603" y="814" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="618" y="834">③ 改版就重跑</text>
      <text class="ka-fsmall" x="618" y="864" style="fill: var(--ka-muted)">换模型或改提示词</text>
      <text class="ka-fsmall" x="618" y="888" style="fill: var(--ka-muted)">重跑样本再放行</text>
      <text class="ka-fsmall" x="40" y="958" style="fill: var(--ka-onfill)">契约和流程一起版本化：谁改、改了什么、哪次生效，都留在变更记录里</text>
      <rect class="ka-fblock ka-fz-violet" x="20" y="1000" width="860" height="128" rx="12"/>
      <text class="ka-fnum" x="40" y="1032" style="fill: var(--ka-violet)">04 四组误读</text>
      <text class="ka-fsmall" x="40" y="1060" style="fill: var(--ka-onfill)">提示词写了格式就算契约——提示词不是校验器</text>
      <text class="ka-fsmall" x="458" y="1060" style="fill: var(--ka-onfill)">schema 对了就安全——字段合法不等于内容对</text>
      <text class="ka-fsmall" x="40" y="1092" style="fill: var(--ka-onfill)">契约一次写好不用动——换模型就得重跑</text>
      <text class="ka-fsmall" x="458" y="1092" style="fill: var(--ka-onfill)">全用自然语言写也行——机器判不了，仍退回人工</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="1144" width="860" height="40" rx="10"/>
      <text class="ka-ftitle" x="44" y="1170">契约不是写给模型看的提示词，是流程验收这一步的凭据</text>
    </svg>
    <div class="ka-fcap">图注：01 是流程引擎与模型之间那张单的位置与四项字段；02 是四项各写什么、缺了会怎样；03 是契约挂在步骤定义上、靠样本回放做契约测试；04 是常把契约当文档的几组误读；整幅讲的是交界处怎么写一份机器能验收的约定，不是某个流程引擎的产品功能。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>交界为什么要有契约：一边认回执，一边给概率</h2>
  <p class="ka-art-note">流程引擎认状态、字段和回执，模型给的是概率性的自然语言。中间不垫一份双方都认的契约，流程就只能读自由文本，缺字段、超时、越权都拦不住。契约不约束模型怎么想，只把「这一步算不算交付」变成机器能判的事。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>契约写清四项：少一项，交界就漏一项</h2>
  <p class="ka-art-note">四项里最常漏的是失败语义与留痕。输入包写清字段、来源与时限；输出契约定死 schema、枚举与证据字段，并允许拒绝；失败语义分开格式错与内容错，前者重试、后者退回流程；留痕记模型与提示词版本，能回放。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>契约写在哪：挂在步骤定义上，跟着流程版本管</h2>
  <p class="ka-art-note">契约挂在步骤定义上，随流程版本管：写进提示词只是口头约定，校验不到；改成 schema 后，流程侧才能做契约测试——拿样本回放，看能否解析、枚举是否命中、拒绝是否当失败。换模型或改提示词要重跑。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读：契约不是文档</h2>
  <p class="ka-art-note">四组误读都源于把契约当文档。提示词写了格式不等于有校验；字段合法不等于内容对，证据字段与抽检要留；契约不是一次写好，模型换版就得重跑；全用自然语言写的要求，机器判不了，最后仍然退回人工。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/engineering/building-effective-agents" target="_blank" rel="noopener">Anthropic《Building effective agents》</a>（workflow 按预定义代码路径编排、agent 动态决定流程与工具的分界）；<a href="https://docs.temporal.io/activities" target="_blank" rel="noopener">Temporal Activities 文档</a>（确定性工作流与非确定性活动的边界、重试与超时）；<a href="https://openai.com/index/introduction-to-structured-outputs/" target="_blank" rel="noopener">OpenAI Structured Outputs</a>（按 JSON Schema 约束输出）；<a href="https://json-schema.org/" target="_blank" rel="noopener">JSON Schema</a>；<a href="https://www.omg.org/spec/BPMN/2.0/" target="_blank" rel="noopener">OMG BPMN 2.0</a>（Service Task 与流程变量）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d4/workflow/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">工作流与智能流程自动化</div></a>
    <a class="next" href="learn/d4/workflow/workflow-exception-branch/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">异常分支：流程里给「不确定」留一条路</div></a>
  </nav>
</div>
