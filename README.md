# fw-init-config

Claude framework 的 distribution repo。存放透過短指令載入 Claude chat 的規範文件。

## 檔案

| 檔案 | 版本 | 載入指令 | 用途 |
|------|------|---------|------|
| `handoff-snippet-for-other-chats.md` | v1.1 | `/fw-init` | Base marker schema — ChatBriefing block、ArchiveReady/ArchivePending markers、預設 CA 行為 |
| `ca-advisor-mode.md` | v1.0-draft | `/fw-advisor` | Advisor 行為總綱 — briefing 寫作 guidelines、information flow discipline、reconnaissance discipline |
| `fw-handoff-protocol.md` | v1.0 | `/fw-handoff` | `/fw-handoff` short-trigger 的行為規範 — fetch 後 CA 進入 [ChatBriefing] 產出 binding 狀態,先 readback 規則再產 briefing |

## 使用方式

新 chat 開始時,貼入對應短指令載入規範:

- `/fw-init` — 每個新 chat 的第一動作(default)
- `/fw-advisor` — opt-in,當 chat 需要主動寫 briefing / 判斷衝突 / 跨環境 ship 時使用

兩個指令不互斥;`/fw-advisor` 是 `/fw-init` 的 superset。
短指令能運作的前提是該 Project 已完成下方 §Project 背景資訊設定。

## Project 背景資訊設定(claude.ai)

每個 claude.ai Project 建立時,把本 repo 的規範 URL 加進 **背景資訊**
(Project 設定 → 背景資訊 → 新增):

```
https://jeavins.github.io/fw-init-config/handoff-snippet-for-other-chats.md
https://jeavins.github.io/fw-init-config/ca-advisor-mode.md
https://jeavins.github.io/fw-init-config/fw-handoff-protocol.md
```

加完之後,該 Project 的任何新 chat 直接打短指令即可,不需要再貼網址。

### 為什麼需要這一步

claude.ai 的 web fetch 有 provenance(來源)規則:只能抓取**已出現在對話脈絡中**
的 URL — 使用者訊息、client-side tool 結果、先前 web_search / web_fetch 結果。
**只出現在 system prompt 的 URL 不能抓**,這是資料外洩防護。

個人偏好設定(Instructions for Claude)是注入 system prompt 的。因此把 URL 寫在
偏好裡的做法已失效 — 短指令本身仍然有效(CA 讀得到、認得),但「去抓偏好裡那個
URL」這一步會被擋。

Project 的三個欄位中:

| 欄位 | 是否為合法來源 |
|------|--------------|
| 指示 | ❌ system prompt 區 |
| 記憶 | ❌ system prompt 區 |
| **背景資訊** | ✅ 實測可用(2026-12-04) |

不要把規範**內容**複製進「指示」。那會讓每個 Project 各持一份副本並各自漂移,
正好破壞本 repo 作為單一來源的設計。背景資訊只放 URL,規範本體每次現抓。

### 維護

- 規範**內容**改版 → 不需要動任何 Project,每次都是現抓最新版
- **新增規範檔**(新的短指令)→ 所有 Project 的背景資訊都要補上新 URL
- Project 外的臨時 chat → 手動把 URL 貼進第一則訊息,效力及於整個 session

## Mirror 規則

本 repo 的文件與 `claude-dev-framework/tools/` 保持同步,每次 fw repo 版本號 bump 時更新。
