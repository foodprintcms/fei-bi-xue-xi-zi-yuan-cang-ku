# Agentic coding

飛比學習資源倉庫分類索引：4 個頻道、14 條已收藏影片。所有連結都係完整 URL。

- 主索引：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/index.md
- 互動版：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/
- llms.txt：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/llms.txt

## Matt Pocock（Agentic coding，@mattpocockuk，已收藏 8 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/5.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/5.md
- YouTube：https://www.youtube.com/@mattpocockuk

你睇過佢訪問 Lauren；佢自己頻道講 skills、grill-me、spec-driven，係「點將方法寫成 agent 跟到嘅流程」，同 pstack 互相印證。

- [New Skills! v1.2 brings /wait-what, /writing-for-agents, and fixes /grill-me](https://www.youtube.com/watch?v=gaDdrDdczO4)（11:37 · 2026-08） — /writing-for-agents 講點寫 agent 真係跟到嘅指令、grill 改成按依賴圖分輪問，係 skills 設計本身嘅第一手講解。
- [New Skills! v1.3 brings /pr, /implement-spec, and /retro](https://www.youtube.com/watch?v=BsJGo1wFTvQ)（14:33 · 2026-10） — /implement-spec 按 spec 嘅依賴圖平行派工、/retro 由 session 學嘢改環境，正中你想學嘅 spec 落地同 self-improving loop。
- [/wayfinder: Nothing is too big to plan anymore](https://www.youtube.com/watch?v=F3lL98Pj90o)（15:08 · 2026-07） — 大到一個 session 問唔完嘅工作點拆成 decision tickets 跨 session 規劃，係 orchestration 同 planning 嘅 skills 設計範例。
- [Don't waste time on specs: /prototype instead](https://www.youtube.com/watch?v=n0VhIVtviC0)（10:58 · 2026-07） — 對 spec-driven 提出反方觀點：問唔清嘅高保真問題用 throwaway prototype 答，幫你校準 spec 要寫到邊個程度。
- [I stopped using /grill-me for coding. Here’s what I use instead:](https://www.youtube.com/watch?v=6BB6exR8Zd8)（15:16 · 2026-05） — 由 grill-me 進化到 grill-with-docs，將共同語言同決策寫入 glossary／ADR，係需求澄清加 agent 長期記憶嘅實作。
- [9 Things People Get Wrong With My /grill-* skills](https://www.youtube.com/watch?v=UzMNBN6xLLA)（13:27 · 2026-05） — 講 grill 問需求時嘅 scope、主動參與同邊啲問題問唔出要轉 prototype，幫你判斷開工前問到幾清楚先夠。
- [mattpocock/skills: A complete AI Coding workflow, end-to-end](https://www.youtube.com/watch?v=M6mYodf0dJM)（17:16 · 2026-05） — 成套 skills 點串成 grill-with-docs→to-spec→to-tickets→implement→review 流程，係將方法寫成 agent 跟到嘅流程嘅第一手示範。
- [Watch me ship a 21,000-line feature with mattpocock/skills](https://www.youtube.com/watch?v=jVBlkOF8sHk)（1:09:29 · 2026-11） — 真實大功能由 grill 問清需求、寫 spec 同 tickets、平行 implement 到 retro 全程實演，正好同 pstack 嘅驗證同流程思維互相印證。

## IndyDevDan（Agentic coding，@IndyDevDan，已收藏 0 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/6.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/6.md
- YouTube：https://www.youtube.com/@IndyDevDan

Claude Code 實作派：hooks、sub-agents、多 agent 監察，片長片、跟住做得到。你個 coordinator／worker 分工喺佢度有好多對照做法。

暫時未收藏影片。

## Cole Medin（Agentic coding，@ColeMedin，已收藏 6 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/7.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/7.md
- YouTube：https://www.youtube.com/@ColeMedin

context engineering、agent memory、software factory 實作。你學完「先唔好起工廠」，佢係真係起緊工廠嗰派，啱嚟睇兩邊論點點撞。

- [Context Engineering 101 - The Simple Strategy to 100x AI Coding](https://www.youtube.com/watch?v=Mk87sFlUG28) — Cole 講 context engineering 本源——點預先組織規則、例子、約束同驗證俾 agent，減少佢亂估，係你學 context 設計嘅基礎片。
- [I Love the Karpathy LLM Wiki but it Doesn't Scale. Here's What Does.](https://www.youtube.com/watch?v=R-5_2nsF_ZM)（2026-07） — 分清個人 markdown wiki 同 production agent 嘅 context layer＋短期／長期 memory 取捨，幫你判斷記憶架構幾時要由檔案升級做資料庫。
- [Let Your AI Agent Do ITS OWN Harness Engineering (Here's How)](https://www.youtube.com/watch?v=TVhhmhvCovg)（2026-10） — 兩條 self-improving loop——唔肯定就 escalate 俾人教、再由 traces 提議改 rules/skills 由人批准——正係你想學由失敗學嘢又唔失控嘅設計。
- [I Built Self-Evolving Claude Code Memory w/ Karpathy's LLM Knowledge Bases](https://www.youtube.com/watch?v=7huCP6RkcY4)（2026-04） — 用 hooks 將每次 session 喺 context compaction 前沉澱成 daily log 再編譯入 wiki，示範 self-evolving memory 點落地而唔使 vector DB。
- [Your AI Second Brain Is Slowly Rotting (Here's How to Fix It)](https://www.youtube.com/watch?v=xOFkpf9KgKg)（2026-08） — 講 memory 用耐咗點變 stale／互相矛盾，同用 state vs event 分類去修，係你學 memory 維護同避免越記越偏嘅核心一課。
- [My Claude Code Second Brain Saves Me 25+ Hours a Week (Steal It)](https://www.youtube.com/watch?v=TNUPV_hMCo0) — 完整拆解佢自己 second brain 嘅 memory 分層、core memory files、daily logs 同 Current State/Log，正好用嚟對照你設計長期記憶同邊啲記邊啲唔記。

## Theo – t3.gg（Agentic coding，@t3dotgg，已收藏 0 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/8.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/8.md
- YouTube：https://www.youtube.com/@t3dotgg

工具同模型雷達，出片密、意見尖。唔係深挖型，係快速知「新工具值唔值得花時間學」，慳返逐個試嘅時間。

暫時未收藏影片。
