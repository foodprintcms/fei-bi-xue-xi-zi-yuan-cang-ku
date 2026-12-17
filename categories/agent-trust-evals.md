# Agent 信任、身份、evals

飛比學習資源倉庫分類索引：4 個頻道、15 條已收藏影片。所有連結都係完整 URL。

- 主索引：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/index.md
- 互動版：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/
- llms.txt：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/llms.txt

## AI Engineer（Agent 信任、身份、evals，@aidotengineer，已收藏 7 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/1.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/1.md
- YouTube：https://www.youtube.com/@aidotengineer

大會 talk 合集，Lauren Tan 本人嗰條就係呢度出。原講者、唔係二手轉述，副類別闊到 agent 架構、evals、context engineering。

- [Model Whisperers: How Evals and Prompts Shape Agent Behavior](https://www.youtube.com/watch?v=xyL2Ltkh-SA) — Google 團隊分享生產級 agent evals 點做 trace 分析、LLM judge 校準同 critique loop，幫你判斷 agent 係咪真係做啱而唔係齋睇分數。
- [Everything Is a Rollout](https://www.youtube.com/watch?v=jRCpXUjz4CI) — Laude Institute 講點將 eval 設計成 environment 加 verifier 嘅 rollout，係你想學 evals 實作同 verification 嘅第一手方法。
- [1,000 Claude Agents Formalized Fermat's Last Theorem — Lance Martin, Anthropic](https://www.youtube.com/watch?v=wrfbI5eyLAI)（2026-11） — Anthropic 第一手講千個 agent 點自組織 orchestration，同埋 dreaming 點修正被污染嘅 memory，兩大原子理論一次過睇晒。
- [Improving Agents is a Data Mining Problem — Vivek Trivedy, LangChain](https://www.youtube.com/watch?v=CvRngaQZQ3Y)（20 min · 2026-08） — LangChain 應用研究負責人講點由 traces 挖失敗、做 evals 同 continual learning，係 self-improving loop 點避免越學越偏嘅實作框架。
- [Lessons from Studying Every Memory System — Shlok Khemani, Independent](https://www.youtube.com/watch?v=5ZGyKWjQDr0)（19 min · 2026-08） — 逆向拆解 ChatGPT、Claude、Gemini 嘅 memory 設計同取捨，直接幫你諗長期記憶應該記乜、點更新先唔會記錯。
- [Closing the Agentic Loop — Kent C. Dodds](https://www.youtube.com/watch?v=Zo4hSRXD1Ww)（2026-12） — 佢親身示範點用 verification、限制 blast radius 同 friction log 閉合 agentic loop，係 proof by evidence 落地嘅完整例子。
- [Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory](https://www.youtube.com/watch?v=PEkRWqhBbl4)（15 min · 2026-12） — Factory 核心 agent 團隊第一手講點用 checkpoint 同可量度質素俾 agent 逐級賺取自主權，正中你學管理 agent 權限嘅方向。

## Latent Space（Agent 信任、身份、evals，@LatentSpacePod，已收藏 8 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/2.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/2.md
- YouTube：https://www.youtube.com/@LatentSpacePod

AI engineer 圈嘅長訪談，成日問到「點驗證、點 scale、邊度會爆」。俾你睇其他團隊點行 trust ladder，唔使淨係跟 Lauren 一個版本。

- [The AI Memory Problem: Why Long Context Isn’t Enough — Dan Biderman, Engram Co-founder & CEO](https://www.youtube.com/watch?v=jhpmMTus5a0)（49:44 · 2026-07） — 拆解 long context、RAG 同 compaction 點解會爆、乜嘢應該入 weights 乜嘢留文字，係 agent memory 設計嘅第一手取捨。
- [Exo: Harnesses should see their own code and logs — Alex Krentsel, UC Berekeley / Google Research](https://www.youtube.com/watch?v=5lFD-34dhqE)（2026-08） — 講點分開 executor、受保護 harness 同 sandbox，等 agent 安全咁改自己又唔漏 secrets，正中 self-improving 同權限隔離。
- [How Arca Handles a $100,000 Tax Bill With AI and Human Approval — Aman Singh](https://www.youtube.com/watch?v=KM3VQZKjpiY)（26:05 · 2026-10） — 十日長流程點靠 persistent memory、guardrails、audit 同人手批准高風險動作，仲有員工 feedback 變 evals 嘅 self-improving loop。
- [Recursive Language Models — Alex Zhang, MIT PhD](https://www.youtube.com/watch?v=kog7mwsDqnk)（1:43 · 2026-10） — 深入拆 harness、context offloading、recursive subagents 同 swarm 邊度浪費，幫你諗 orchestration 唔係淨係堆多幾個 agent。
- [Building Legal Agents When You Can't See the Data — Jacob Lauritzen, CTO of Legora](https://www.youtube.com/watch?v=bJBEFzlKPoQ)（1:07 · 2026-11） — 睇唔到用戶 traces 嗰陣點用模擬世界同 eval team 去改進 agent，係 verification 同私隱邊界好實在嘅案例。
- [How Clay Builds GTM Agents — Jeff Barg, Head of AI](https://www.youtube.com/watch?v=qjPcaZf_plo)（1:12:23 · 2026-11） — 實作派講 evals 飽和、手砌 agent infra、scale 時邊度爆同點解 agent 仲 debug 唔到自己啲 traces，唔係齋講願景。
- [Why AI Agents Are Turning Into Bots — Lauren Tan & Matt Palmer](https://www.youtube.com/watch?v=wyM8cSv85hk)（1:02 · 2026-12） — Lauren 親身講 always-on bot 有自己部電腦、入 Slack 同會議、skills 點盲測評分同 harness 仲負責啲乜，啱你設計同管理常駐 agent。
- [How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest](https://www.youtube.com/watch?v=RCHv_id4yJU)（56:35 · 2026-12） — 第一手講點用 sandbox、verifier 同「eval 個 eval」去驗證 agent，仲有點樣將品味變 rubric，正係你學 verification 同 proof by evidence 嗰套。

## LangChain（Agent 信任、身份、evals，@LangChain，已收藏 0 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/3.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/3.md
- YouTube：https://www.youtube.com/@LangChain

唔係叫你用佢 framework，而係佢哋講 agent observability、evals、LangGraph 狀態管理好實在——「點知 agent 做得啱唔啱」嗰套語言。

暫時未收藏影片。

## Machine Learning Street Talk（Agent 信任、身份、evals，@MachineLearningStreetTalk，已收藏 0 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/4.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/4.md
- YouTube：https://www.youtube.com/@MachineLearningStreetTalk

研究員長訪談，專挑 hype 毛病，講 safety 同模型能力邊界。啱「唔好自圓其說」嘅態度，幫你分辨證據同 marketing。

暫時未收藏影片。
