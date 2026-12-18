# 底層同廣角

飛比學習資源倉庫分類索引：4 個頻道、11 條已收藏影片。所有連結都係完整 URL。

- 主索引：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/index.md
- 互動版：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/
- llms.txt：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/llms.txt

## Dwarkesh Patel（底層同廣角，@dwarkeshpatel，已收藏 0 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/17.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/17.md
- YouTube：https://www.youtube.com/@dwarkeshpatel

前沿人物長訪談，準備功夫深、會追問前提。每個月抽一兩條，校準自己對 AI 發展嘅大圖像，唔好淨係睇工具層。

暫時未收藏影片。

## Yannic Kilcher（底層同廣角，@YannicKilcher，已收藏 7 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/18.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/18.md
- YouTube：https://www.youtube.com/@YannicKilcher

逐段拆 paper，專講方法企唔企得住。你學 verification 嘅精神，其實同佢拆論文係同一種肌肉。

- [On the Biology of a Large Language Model (Part 1)](https://www.youtube.com/watch?v=mU3g2YPKlsA)（54:04 · 2025-04） — 拆 Anthropic 點用證據追蹤模型內部機制，幫你理解 verification 唔止睇輸出、仲要 proof by evidence。
- [[GRPO Explained] DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://www.youtube.com/watch?v=bAWV_yrqx4w)（1:08:59 · 2025-01） — 深入拆 GRPO 點用可驗證 reward 推 reasoning，連繫到 self-improving loop 點避免越學越偏。
- [GSM-Symbolic: Understanding the Limitations of Mathematical Reasoning in Large Language Models](https://www.youtube.com/watch?v=Bs6eyNQjGpo)（37:06 · 2024-10） — 逐段質疑 benchmark 點證明模型真推理定 pattern matching，係你做 evals 同 verification 設計嘅好教材。
- [[Video Response] What Cloudflare's code mode misses about MCP and tool calling](https://www.youtube.com/watch?v=0bpYCxv2qhw)（13:19 · 2025-10） — 直接講 MCP 同 tool calling 設計漏咗咩，啱你落地設計 agent 工具介面同 orchestration 時避坑。
- [[Paper Analysis] On the Theoretical Limitations of Embedding-Based Retrieval (Warning: Rant)](https://www.youtube.com/watch?v=zKohTkN0Fyk)（48:57 · 2025-10） — 質疑 embedding retrieval 嘅理論上限同 benchmark 證據，提醒你設計 agent 記憶檢索時唔好盲信向量搜尋。
- [Context Rot: How Increasing Input Tokens Impacts LLM Performance (Paper Analysis)](https://www.youtube.com/watch?v=hpC4qjWu_aY)（37:49 · 2025-07） — 用實驗證據拆長 context 點解越塞越差，直接幫你做 context 壓縮同 context engineering 嘅取捨判斷。
- [Titans: Learning to Memorize at Test Time (Paper Analysis)](https://www.youtube.com/watch?v=v67plFw1nMw)（32:31 · 2025-12） — 逐段拆 test-time 長期記憶點寫入同遺忘，正對你 Agent Memory 點設計、邊啲記邊啲唔記嘅主線，仲質疑 novelty claim。

## ByteByteGo（底層同廣角，@ByteByteGo，已收藏 0 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/19.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/19.md
- YouTube：https://www.youtube.com/@ByteByteGo

系統設計圖解：queue、cache、分散式系統。你啲空間同 watcher 越起越大，呢啲底層概念會開始咬人，早啲識好過出事先學。

暫時未收藏影片。

## LiveOverflow（底層同廣角，@LiveOverflow，已收藏 4 條）

- 頻道頁：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/20.html
- Markdown：https://foodprintcms.github.io/fei-bi-xue-xi-zi-yuan-cang-ku/channels/20.md
- YouTube：https://www.youtube.com/@LiveOverflow

安全研究實作，示範系統點俾人攻破。你成日諗權限邊界、prompt injection、bot 唔可以自己擴權，呢度俾你攻擊者視角，係信任設計嘅另一半。

- [How OpenAI got hacked with an image](https://www.youtube.com/watch?v=gjHh9g7yo9Y) — 真實攻擊鏈由圖片解析漏洞一路打到員工 ChatGPT／Codex 帳戶同內部 repo，示範 token scope 同 agent 連接權限冇隔離好會有幾大後果。
- [Defending LLM - Prompt Injection](https://www.youtube.com/watch?v=VbNPZ1n6_vY)（17:11 · 2023-05） — 講防禦要當 LLM 輸出係不可信輸入、限制輸出形狀同隔離用戶 context，係權限隔離同 blast radius 設計嘅實用框架。
- [Accidental LLM Backdoor - Prompt Tricks](https://www.youtube.com/watch?v=h74oXb4Kk8k)（12:06 · 2023-04） — 逐招拆 context switching、長輸入壓過 system instruction 等手法，幫你諗 agent 讀外部內容時邊啲位最易俾人騎劫。
- [Attacking LLM - Prompt Injection](https://www.youtube.com/watch?v=Sv5OLj2nVAQ)（13:22 · 2023-04） — 用攻擊者視角講清 prompt injection 點解係指令同不可信資料混埋一齊嘅結構問題，正係你設計 agent 信任邊界要先明嘅底層原理。
