# 物資收據整合查詢（receipt-query）

CCRA 資訊部開發案。需求來源：2026-10-13 資訊部會議——捐贈者來電查收據時，物資、食物、7-11、好康抱抱等各類收據分散，要一個整合查詢。
業務單位提供原始資料（Excel 總檔）、收據樣本與希望的查詢方式後開始（約 11 月）。
**本 repo 公開，Issues 全世界看得到**（熊哥 2026-10-14：「公開 issues 可以避開內部資訊，搭配 Planner 處理」）。
Issue 只寫功能、需求與技術決定；**不寫**：主機 IP、內部網段、帳號密碼與金鑰、同工或捐贈者姓名與個資、真實收據資料。
這些細節放 CCRA Planner「資訊部共同事務」對應的票，Issue 內只寫「細節見 Planner 票 <前 8 碼>」。

## 開發專案流程（資訊主任 2026-11-10 定）

新功能、新服務、別的部門提出的開發請求，一律照這個順序，**主任同意前不答應、不承諾日期、不動手**：

1. **收到需求**：回覆「收到，整理需求與建議給主任確認」。
2. **評估，第一題必問：會不會給辦公室以外的人使用？**
   - 只有同工用 → 內部主機，可走 Zero Trust／協會帳號登入。
   - 有外部人員 → 正式版放外部主機（獨立網址、獨立資料庫），不走 Zero Trust，要自建登入、資料隔離與保存期限；內部只放測試版。
   - 一併列出：使用人數與裝置、是否涉及個資或位置資料、離線需求、時程、費用（含第三方 API 額度）、可用的現成工具。
3. **送主任判斷**：需求＋評估＋建議做法，主任同意（並採納他的建議）才開工。
4. **開工**：開 Planner 票並寫明「檢查人」（新服務兩位），Issue 只寫功能與技術決定。
5. **上線前**：檢查人驗收通過、留下驗收紀錄，才給使用者網址。

理由：這一題沒有在一開始問清楚，事後才發現要給外部人員用，就得補登入、換主機、改架構。

## 改完必跑（固定驗證指令）

目前只有規格文件、還沒有程式：

    git diff --check origin/main

- 成功判準：沒有輸出、exit 0（沒有行尾空白與衝突標記）。
- 第一支程式進 repo 時，同一個 commit 把這段換成實際的驗證指令（語法檢查＋`tests/` 測試），並建 `tests/`。

## 出事時

- 上線後照共用分級：一級（服務停擺、捐贈者個資外洩或遺失）當班回滾止血、立刻報資訊主任、事後一頁檢討；二級當天開票；三級排一般票。上線時在這節補上回滾方式、log 位置與回滾後先查哪一項。
- **先寫重現測試再修**：線上出 bug，先在 `tests/` 寫一題會重現錯誤、目前會失敗的測試並 commit，再修到通過。這題留著累積成回歸題庫，之後每次改程式先跑全部題目。修 bug 不靠刪測試、放寬斷言或跳過。

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (ccra-tw/receipt-query), via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/` at the repo root, created lazily. See `docs/agents/domain.md`.
