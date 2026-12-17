# 飛比學習資源倉庫

公開互動版：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/

## 我嘅學習方向（2026-12-17 定）

唔係學點寫 code，係點設計、管理、使用 AI Agent。

1. 原子理論整合：Memory Management、Orchestration、Planning、Self-improving、Verification、Proof by evidence
2. 平台落地：Claude／Muse／Antigravity／OpenAI／國內 Harness，包 Claude Code、Claude Cowork、Antigravity Orchestration agent 等 feature
3. 新好用 Model：Muse Ember & Wunder、Seedance、Seed Audio、Gemini 4 等實測點用
4. Methodology／Skills：pstack、OpenSpec 等套落自己 workflow
5. 案例生態：實用案例、新聞、Cloud／Local VM for agent、pahud notes、OpenAB、豆包

已確認照搵四主題：Agent Memory 設計、Self-improving loop、國內 Harness／Agent 生態、Cloud／Local VM for agent。
共 20 個頻道、25 條已收藏影片（快照 2026-12-18）。

## Agent 信任、身份、evals

- [AI Engineer](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/1.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/1.md)）@aidotengineer，已收藏 7 條 — 大會 talk 合集，Lauren Tan 本人嗰條就係呢度出。原講者、唔係二手轉述，副類別闊到 agent 架構、evals、context engineering。
 - [Model Whisperers: How Evals and Prompts Shape Agent Behavior](https://www.youtube.com/watch?v=xyL2Ltkh-SA) — Google 團隊分享生產級 agent evals 點做 trace 分析、LLM judge 校準同 critique loop，幫你判斷 agent 係咪真係做啱而唔係齋睇分數。

 - [Everything Is a Rollout](https://www.youtube.com/watch?v=jRCpXUjz4CI) — Laude Institute 講點將 eval 設計成 environment 加 verifier 嘅 rollout，係你想學 evals 實作同 verification 嘅第一手方法。

 - [1,000 Claude Agents Formalized Fermat's Last Theorem — Lance Martin, Anthropic](https://www.youtube.com/watch?v=wrfbI5eyLAI) — Anthropic 第一手講千個 agent 點自組織 orchestration，同埋 dreaming 點修正被污染嘅 memory，兩大原子理論一次過睇晒。

 - [Improving Agents is a Data Mining Problem — Vivek Trivedy, LangChain](https://www.youtube.com/watch?v=CvRngaQZQ3Y) — LangChain 應用研究負責人講點由 traces 挖失敗、做 evals 同 continual learning，係 self-improving loop 點避免越學越偏嘅實作框架。

 - [Lessons from Studying Every Memory System — Shlok Khemani, Independent](https://www.youtube.com/watch?v=5ZGyKWjQDr0) — 逆向拆解 ChatGPT、Claude、Gemini 嘅 memory 設計同取捨，直接幫你諗長期記憶應該記乜、點更新先唔會記錯。

 - [Closing the Agentic Loop — Kent C. Dodds](https://www.youtube.com/watch?v=Zo4hSRXD1Ww) — 佢親身示範點用 verification、限制 blast radius 同 friction log 閉合 agentic loop，係 proof by evidence 落地嘅完整例子。

 - [Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory](https://www.youtube.com/watch?v=PEkRWqhBbl4) — Factory 核心 agent 團隊第一手講點用 checkpoint 同可量度質素俾 agent 逐級賺取自主權，正中你學管理 agent 權限嘅方向。

- [Latent Space](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/2.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/2.md)）@LatentSpacePod，已收藏 8 條 — AI engineer 圈嘅長訪談，成日問到「點驗證、點 scale、邊度會爆」。俾你睇其他團隊點行 trust ladder，唔使淨係跟 Lauren 一個版本。
 - [The AI Memory Problem: Why Long Context Isn’t Enough — Dan Biderman, Engram Co-founder & CEO](https://www.youtube.com/watch?v=jhpmMTus5a0) — 拆解 long context、RAG 同 compaction 點解會爆、乜嘢應該入 weights 乜嘢留文字，係 agent memory 設計嘅第一手取捨。

 - [Exo: Harnesses should see their own code and logs — Alex Krentsel, UC Berekeley / Google Research](https://www.youtube.com/watch?v=5lFD-34dhqE) — 講點分開 executor、受保護 harness 同 sandbox，等 agent 安全咁改自己又唔漏 secrets，正中 self-improving 同權限隔離。

 - [How Arca Handles a $100,000 Tax Bill With AI and Human Approval — Aman Singh](https://www.youtube.com/watch?v=KM3VQZKjpiY) — 十日長流程點靠 persistent memory、guardrails、audit 同人手批准高風險動作，仲有員工 feedback 變 evals 嘅 self-improving loop。

 - [Recursive Language Models — Alex Zhang, MIT PhD](https://www.youtube.com/watch?v=kog7mwsDqnk) — 深入拆 harness、context offloading、recursive subagents 同 swarm 邊度浪費，幫你諗 orchestration 唔係淨係堆多幾個 agent。

 - [Building Legal Agents When You Can't See the Data — Jacob Lauritzen, CTO of Legora](https://www.youtube.com/watch?v=bJBEFzlKPoQ) — 睇唔到用戶 traces 嗰陣點用模擬世界同 eval team 去改進 agent，係 verification 同私隱邊界好實在嘅案例。

 - [How Clay Builds GTM Agents — Jeff Barg, Head of AI](https://www.youtube.com/watch?v=qjPcaZf_plo) — 實作派講 evals 飽和、手砌 agent infra、scale 時邊度爆同點解 agent 仲 debug 唔到自己啲 traces，唔係齋講願景。

 - [Why AI Agents Are Turning Into Bots — Lauren Tan & Matt Palmer](https://www.youtube.com/watch?v=wyM8cSv85hk) — Lauren 親身講 always-on bot 有自己部電腦、入 Slack 同會議、skills 點盲測評分同 harness 仲負責啲乜，啱你設計同管理常駐 agent。

 - [How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest](https://www.youtube.com/watch?v=RCHv_id4yJU) — 第一手講點用 sandbox、verifier 同「eval 個 eval」去驗證 agent，仲有點樣將品味變 rubric，正係你學 verification 同 proof by evidence 嗰套。

- [LangChain](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/3.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/3.md)）@LangChain，已收藏 0 條 — 唔係叫你用佢 framework，而係佢哋講 agent observability、evals、LangGraph 狀態管理好實在——「點知 agent 做得啱唔啱」嗰套語言。
- [Machine Learning Street Talk](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/4.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/4.md)）@MachineLearningStreetTalk，已收藏 0 條 — 研究員長訪談，專挑 hype 毛病，講 safety 同模型能力邊界。啱「唔好自圓其說」嘅態度，幫你分辨證據同 marketing。
## Agentic coding

- [Matt Pocock](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/5.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/5.md)）@mattpocockuk，已收藏 0 條 — 你睇過佢訪問 Lauren；佢自己頻道講 skills、grill-me、spec-driven，係「點將方法寫成 agent 跟到嘅流程」，同 pstack 互相印證。
- [IndyDevDan](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/6.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/6.md)）@IndyDevDan，已收藏 0 條 — Claude Code 實作派：hooks、sub-agents、多 agent 監察，片長片、跟住做得到。你個 coordinator／worker 分工喺佢度有好多對照做法。
- [Cole Medin](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/7.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/7.md)）@ColeMedin，已收藏 6 條 — context engineering、agent memory、software factory 實作。你學完「先唔好起工廠」，佢係真係起緊工廠嗰派，啱嚟睇兩邊論點點撞。
 - [Context Engineering 101 - The Simple Strategy to 100x AI Coding](https://www.youtube.com/watch?v=Mk87sFlUG28) — Cole 講 context engineering 本源——點預先組織規則、例子、約束同驗證俾 agent，減少佢亂估，係你學 context 設計嘅基礎片。

 - [I Love the Karpathy LLM Wiki but it Doesn't Scale. Here's What Does.](https://www.youtube.com/watch?v=R-5_2nsF_ZM) — 分清個人 markdown wiki 同 production agent 嘅 context layer＋短期／長期 memory 取捨，幫你判斷記憶架構幾時要由檔案升級做資料庫。

 - [Let Your AI Agent Do ITS OWN Harness Engineering (Here's How)](https://www.youtube.com/watch?v=TVhhmhvCovg) — 兩條 self-improving loop——唔肯定就 escalate 俾人教、再由 traces 提議改 rules/skills 由人批准——正係你想學由失敗學嘢又唔失控嘅設計。

 - [I Built Self-Evolving Claude Code Memory w/ Karpathy's LLM Knowledge Bases](https://www.youtube.com/watch?v=7huCP6RkcY4) — 用 hooks 將每次 session 喺 context compaction 前沉澱成 daily log 再編譯入 wiki，示範 self-evolving memory 點落地而唔使 vector DB。

 - [Your AI Second Brain Is Slowly Rotting (Here's How to Fix It)](https://www.youtube.com/watch?v=xOFkpf9KgKg) — 講 memory 用耐咗點變 stale／互相矛盾，同用 state vs event 分類去修，係你學 memory 維護同避免越記越偏嘅核心一課。

 - [My Claude Code Second Brain Saves Me 25+ Hours a Week (Steal It)](https://www.youtube.com/watch?v=TNUPV_hMCo0) — 完整拆解佢自己 second brain 嘅 memory 分層、core memory files、daily logs 同 Current State/Log，正好用嚟對照你設計長期記憶同邊啲記邊啲唔記。

- [Theo – t3.gg](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/8.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/8.md)）@t3dotgg，已收藏 0 條 — 工具同模型雷達，出片密、意見尖。唔係深挖型，係快速知「新工具值唔值得花時間學」，慳返逐個試嘅時間。
## 平台第一手

- [Anthropic](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/9.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/9.md)）@anthropic-ai，已收藏 0 條 — Claude Code、MCP、agent 設計原則嘅源頭，講者多數係起嗰套系統嘅工程師。你用緊 Muse，呢度係官方 doctrine，同實際體驗對照最有價值。
- [Google for Developers](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/10.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/10.md)）@GoogleDevelopers，已收藏 0 條 — Antigravity、Gemini、ADK、MCP 官方教學。你學緊 Antigravity，官方片補返第三方教學冇講嘅設計意圖，例如點解要有 Artifacts 俾人審。
- [AWS Developers](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/11.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/11.md)）@awsdevelopers，已收藏 0 條 — 你豆包講課已經入咗 AWS re:Invent 同 Partner Keynote，證明對「agent 入企業」有興趣；呢個頻道比主頻道技術啲，講 Bedrock、agent 入 production。
- [OpenAI](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/12.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/12.md)）@OpenAI，已收藏 0 條 — 偏 product marketing，學習密度低；入選係做「官方雷達」：Codex 同 agent 產品方向一有變，第一手知，唔使經二手標題黨。睇嗰陣要打折。
## Use case 同生意

- [Y Combinator](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/13.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/13.md)）@ycombinator，已收藏 0 條 — Lightcone 嗰條 Lauren + Roman 就係呢度。副類別闊到創業、產品、AI-native 公司點運作，啱睇「bot 做同事」喺真公司點落地。
- [Greg Isenberg](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/14.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/14.md)）@GregIsenberg，已收藏 0 條 — AI 生意點子同 lean 公司實作，出片密。啱你內容工廠嗰條線：點將 agent 變成一盤細生意，而唔係玩具。
- [Nate Herk](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/15.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/15.md)）@nateherk，已收藏 0 條 — n8n + Claude 自動化實作，片多、跟做型。你起空間同自動化嗰陣，呢度好多現成 workflow 骨架可以偷師再改。
- [Olivio Sarikas](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/16.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/16.md)）@OlivioSarikas，已收藏 0 條 — AI 圖像／影片 workflow 實作派，本地模型、ComfyUI、生成工具深挖。你做 AI 影片嗰條線，呢度係少數真係落手調參數、唔係齋展示成品嘅頻道。
## 底層同廣角

- [Dwarkesh Patel](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/17.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/17.md)）@dwarkeshpatel，已收藏 0 條 — 前沿人物長訪談，準備功夫深、會追問前提。每個月抽一兩條，校準自己對 AI 發展嘅大圖像，唔好淨係睇工具層。
- [Yannic Kilcher](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/18.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/18.md)）@YannicKilcher，已收藏 0 條 — 逐段拆 paper，專講方法企唔企得住。你學 verification 嘅精神，其實同佢拆論文係同一種肌肉。
- [ByteByteGo](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/19.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/19.md)）@ByteByteGo，已收藏 0 條 — 系統設計圖解：queue、cache、分散式系統。你啲空間同 watcher 越起越大，呢啲底層概念會開始咬人，早啲識好過出事先學。
- [LiveOverflow](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/20.html)（[Markdown](https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/20.md)）@LiveOverflow，已收藏 4 條 — 安全研究實作，示範系統點俾人攻破。你成日諗權限邊界、prompt injection、bot 唔可以自己擴權，呢度俾你攻擊者視角，係信任設計嘅另一半。
 - [How OpenAI got hacked with an image](https://www.youtube.com/watch?v=gjHh9g7yo9Y) — 真實攻擊鏈由圖片解析漏洞一路打到員工 ChatGPT／Codex 帳戶同內部 repo，示範 token scope 同 agent 連接權限冇隔離好會有幾大後果。

 - [Defending LLM - Prompt Injection](https://www.youtube.com/watch?v=VbNPZ1n6_vY) — 講防禦要當 LLM 輸出係不可信輸入、限制輸出形狀同隔離用戶 context，係權限隔離同 blast radius 設計嘅實用框架。

 - [Accidental LLM Backdoor - Prompt Tricks](https://www.youtube.com/watch?v=h74oXb4Kk8k) — 逐招拆 context switching、長輸入壓過 system instruction 等手法，幫你諗 agent 讀外部內容時邊啲位最易俾人騎劫。

 - [Attacking LLM - Prompt Injection](https://www.youtube.com/watch?v=Sv5OLj2nVAQ) — 用攻擊者視角講清 prompt injection 點解係指令同不可信資料混埋一齊嘅結構問題，正係你設計 agent 信任邊界要先明嘅底層原理。
