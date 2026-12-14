---
layout: post
title: "我們在打造真正於正式環境中運行的 AI Agent 時學到的事"
date: 2026-12-14 09:00:00 +0800
tags: [AI, Agents, 正式環境, LLM]
description: "在 demo 中讓 LLM 呼叫工具只要一個下午；要讓 agent 無人看管地執行、控制預算、安全收場，則要長得多。七個走出原型後最重要的心得，附上線前檢查清單。"
translation: true
original_title: "What We Learned Building AI Agents That Actually Run in Production"
original_platform: DEV Community
---

在展示（demo）中讓 LLM 呼叫一個工具，只需要一個下午。要讓 agent 在無人看管的情況下執行、控制在預算之內，而且出錯時能安全收場，則要花上長得多的時間。我們為不同團隊做過代理式 AI（agentic AI）開發專案。以下是走出原型階段之後，我們覺得最重要的幾項心得。

## 1. Agent 只是一個帶有規則的迴圈

拋開各種框架，大多數 agent 看起來都是這樣：觀察狀態、詢問模型下一步該做什麼、執行工具、記錄結果，然後重複這個過程，直到完成為止。

```python
MAX_STEPS = 8
ALLOWED_TOOLS = {"search_orders", "issue_refund"}

def run_agent(goal, llm, tools):
    state = {"goal": goal, "history": []}

    for step in range(MAX_STEPS):
        action = llm.decide(state)  # 工具名稱 + 參數，或 "finish"

        if action.name == "finish":
            return action.result

        if action.name not in ALLOWED_TOOLS:
            raise PermissionError(f"Blocked tool: {action.name}")

        if action.requires_approval:
            wait_for_human(action)

        result = tools[action.name](**action.args)
        log(step, action, result)
        state["history"].append((action, result))

    raise TimeoutError("Step budget exhausted")
```

有三個細節比你選用哪個模型更重要：硬性的步數上限（step limit）、明確的工具允許清單（tool allowlist），以及針對高風險動作的人工核准關卡（human approval gate）。從第一天就把它們加上，不要等到第一起事故發生之後才補。

## 2. 像設計公開 API 一樣設計工具

我們除錯過的 agent 失敗案例，大多數追根究柢都出在工具設計草率，而不是模型能力不足。

- 工具的用途要窄。`issue_refund(order_id, amount)` 勝過通用的 `run_sql(query)`。
- 驗證每一個參數。把模型輸出視為不受信任的輸入。
- 回傳簡潔、結構化的結果。龐大的 JSON 資料塊會浪費 token，也會讓模型混淆。
- 讓錯誤訊息容易看懂。清楚的訊息能讓 agent 在下一步自我修正。

## 3. 把記憶當成一項設計決策

把所有內容都附加到提示詞（prompt）裡，一開始還行得通。但隨著脈絡（context）越來越長，成本會跟著攀升，模型也會漏看埋在中間的細節。請把記憶分成幾個層次：

- **工作記憶（working memory）**：目前任務的狀態，保持精簡
- **情節記憶（episodic memory）**：過去各次執行的摘要，只在相關時才檢索
- **知識**：文件與資料，透過檢索（retrieval）存取

## 4. 記錄一切

當 agent 行為異常時，你需要知道它看到了什麼，以及它為什麼選擇那個動作。每一步都要記錄提示詞、所選的工具、參數、結果、token 用量與延遲。等到第一次有某次執行在第六步出錯時，這些投資就回本了。

## 5. 像評估軟體一樣評估

Agent 的行為具有非確定性（non-deterministic），所以「它成功過一次」說明不了什麼。建立一個小型評估集（evaluation set），收錄貼近實際情況、且已知正確結果的任務。每次變更提示詞、工具或模型時，都要執行這個評估集。追蹤成功率、每項任務的步數、每項任務的成本，以及需要人工介入的頻率。

## 6. 從一開始就留意成本

每一步都會重新傳送脈絡，因此 token 用量會迅速倍增。分析師也注意到了這一點。Gartner 表示，組織將需要證明 AI 支出能帶來商業價值，並建議透過治理、配額與監控，將 token 用量與價值指標連結起來。實務上，這代表要設定每次執行的預算、使用快取，並在簡單的步驟改用較小的模型。

## 7. 從小處著手，再逐步擴展

Gartner 預測，到 2027 年底，超過 40% 的代理式 AI 專案將被取消，並指出原因包括成本不斷攀升、商業價值不明確，或風險控管不足。許多失敗案例背後都有同一個模式：太早自動化太多事情。挑選一個有明確成功指標的工作流程，加上防護機制（guardrails）後上線，衡量成效，然後再擴大範圍。

這也是許多團隊會尋求外部協助的時候。我們自己的[代理式 AI 開發服務（agentic ai development services）](https://www.codestoresolutions.com/agentic-ai-development-services/)通常也是這樣起步：一個工作流程、一個指標，以及一個內建防護機制的試行專案（pilot）。無論你是自行開發，還是與合作夥伴一起打造，評估標準和資料的主導權都要握在自己手上。

## 上線前檢查清單

- ☐ 對步數、時間與花費設定硬性上限
- ☐ 建立工具允許清單，並驗證輸入
- ☐ 不可逆的動作須經人工核准
- ☐ 逐步（step-level）記錄與追蹤（tracing）
- ☐ 每次變更都會執行的評估集
- ☐ Agent 卡住時有明確的備援方案（fallback）

## 結語

模型只是 agent 的一部分。可靠性來自圍繞著模型的工程：範圍受限的工具、審慎的記憶設計、可觀測性（observability），以及嚴謹的評估。把 agent 當成其他任何正式環境（production）系統來對待，它們就不會那麼神祕了。

對你來說，在正式環境中運行 agent 最困難的部分是什麼？歡迎在留言區告訴我們。

---

<p class="note">譯註：原文貼上時程式碼縮排跑掉，這裡依原意整理成一個完整區塊，邏輯未改動，只翻譯了註解。tool allowlist 譯為「工具允許清單」，human approval gate 譯為「人工核准關卡」，episodic memory 譯為「情節記憶」，guardrails 譯為「防護機制」，fallback 譯為「備援方案」，agentic AI 譯為「代理式 AI」。原文第 7 節第二段為作者所屬公司的服務推廣，照原文翻譯並保留連結。原文未註明作者，版權屬於原作者。</p>
