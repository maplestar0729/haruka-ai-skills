---
name: commit
description: 使用者透過任何介面執行 /commit 或呼叫 commit 技能時，除非明確限縮範圍，預設提交目標 Git repo 的全部可提交變更，使用繁體中文 Conventional Commit；不自行 push。
---

# Git 提交

先讀[共用工作原則](../_shared/context.md)。

## 觸發與授權

使用者當次執行 `/commit` 或呼叫 `commit` 技能，即授權 `git add` 與 `git commit`。所有執行環境（harness）適用同一規則，不依賴平台名稱、指令格式、語言、檔案路徑或固定措辭。介面將使用者的技能呼叫展開為「讀取並遵循技能」等指示時，仍是執行請求。

未明確限縮範圍時，直接依下列流程檢查並提交目標 repo 的全部可提交變更，不要求重輸指令、補充「並提交」或再次確認預設範圍。

僅引用範例、閱讀、解釋、討論、審查或修改技能，不構成提交授權。一般「提交」、實作／交付計畫、查看 diff、工具可用或 policy allow 也不等於呼叫本技能。

## 提交流程

1. 確認使用者目標及適用 `AGENTS.md` 指向的真實 Git repo；工作區非 Git 不把其他 repo 或巢狀 checkout 混入。用 `git status --short`、必要 diff 與現有 staged／untracked 內容確認實際變更。能唯一定位就不再詢問，真正不明時只確認目標。
2. 明確要求全部或未限縮時納入此 repo 全部可提交變更（已追蹤新增／修改／刪除及未忽略的未追蹤），包含使用者、其他 Session 及先前工作留下的變更，不因來源不同而排除或再詢問；使用者限縮時尊重範圍，不借既有 index 混入未授權內容，不清掉使用者 staging。若無法安全分離才回報。
3. 檢查待提交內容及 staged diff，含新檔、憑證、token、私密資料、意外產物及衝突；遇敏感或未獲准內容停下說明，不輸出秘密、不自行刪檔。沒可提交變更不建空 commit。
4. 以 `<type>(<scope>): <繁體中文描述>`（標題 ≤72 字元）寫 Conventional Commit，scope 依實際內容；需要才用內文補原因。執行非互動 commit，確認 hash、訊息及剩餘狀態；不自行 push、amend、改歷史、切分支或部署。
