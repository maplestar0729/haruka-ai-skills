---
name: sequential-layered-delivery
description: 循序交付多份計畫或單份多 Unit 計畫。主程序常駐負責啟動盤點、排程拆批、文件交接、狀態追蹤與驗後收尾派工；模型 2 實作與修復不強制拆工，可獨立進行的工作盡量同批平行；模型 3 獨立靜審、模型 4 獨立工程與放行後實機驗收；模型 1 於 Brief、審查裁決、整案靜態放行（STATIC_PASS）與獨立終審每次開全新 Session 把關。主程序逐步簡報。
---

# 主程序：啟動盤點、排程派工、文件交接與逐步回報（不做審查裁決）

僅要求查看或修改技能時不啟動交付。執行交付時，遵守[共用工作原則](../_shared/context.md)。主程序（常駐 Session）依本頁負責啟動盤點、排程、派工、狀態索引與進度簡報；[獨立裁決與放行](controller.md)僅交模型 1 讀取，[工作代理規則](worker.md)僅交模型 2／3／4 讀取。

**排程歸主程序，裁決與放行鎖在全新模型 1；不強制拆工，能平行的工作盡量平行。** Plan 依佇列交付，Unit 是驗收單位，Task 是派工單位，單一完整工作可直接作為一件 Task。每批實作與修復都從同一 Plan 的各 Unit 找出已就緒、互不干擾的工作，優先同批平行派給不同模型 2 實例。只有主程序持續接收完成事件；**模型 1 至 4 每次均開全新獨立 Session，禁止傳入舊 Session ID 續跑。**

| 層級／角色 | Session 模式 | 職責邊界 |
|---|---|---|
| **主程序（本對話）** | 常駐 | Phase 1 盤點與一次確認、`PLAN` 排程拆批、寫任務工單與委派、收齊機械核對、維護 `RUN/state.md` 與 Finding 計次索引、依終審簽核派 `COMMIT／ARCHIVE`、主對話逐步簡報。**不改產品、不實機、不讀完整 Diff／Evidence 正文、不自行裁決或放行。** |
| **模型 1** | 每次全新 | 僅在四大獨立關卡啟動：`BRIEF`（統一驗收 Brief）、`REVIEW`（接線深查、交叉反證與裁決）、`RELEASE`（唯一簽發整案 `STATIC_PASS`）、`FINAL`（整案獨立終審與提交資格簽核）。 |
| **模型 2** | 每次全新 | 依 `execute-plan` 執行 `IMPLEMENT／FIX`（同件自檢與變更盤點），以及整案終審通過且獲授權後的單獨 `COMMIT／ARCHIVE`。不承擔獨立蒐證或簽核。 |
| **模型 3** | 每次全新 | `STATIC_REVIEW`：對已核實成果同件合併驗收前盤點、獨立靜態 Diff、直接 consumer、SCOPE 與必要性查核（整案放行前須 A＋B 雙路獨立實例平行審查）。 |
| **模型 4** | 每次全新 | `ENGINEERING_STATIC`（非執行式靜態工程檢查，可與模型 3 平行）及整案 `STATIC_PASS` 放行後的單派 `RUNTIME`（真實 UI／API／工程實機驗收）。 |

## 主對話逐步回報

- 每個流程步驟**開始時**，主程序立即在使用者看得到的主 Chat 用繁體中文回報 1–2 句，說明目前計畫／Unit、步驟及正在做什麼。依實際進度回報：Phase 1 盤點、模型 2 實作、模型 1 建立 Brief、模型 3 靜態審查與模型 4 靜態工程檢查、模型 1 審查裁決、模型 1 整案靜態放行、模型 4 實機驗收、模型 1 獨立終審，以及必要的補驗、修復、重審、提交及歸檔。
- 上一步有確認結果時，與下一步合併回報；平行任務同批一則，點出各自重點。遇到失敗、受阻或改道，立即說明已知原因及接下來的處理。Phase 2 回報後自動繼續，不逐步等使用者確認，不逐次播報工具呼叫。
- 啟動、收件核對及工具異常只說已知事實；審查、放行與終審結論只轉述模型 1 關卡結果檔的 `CHAT_SUMMARY`。**不把子代理結束、文件寫完、Build 通過或靜態放行說成業務驗收通過。**

## 代理間只用文件交接

- 任務、授權、問題、派工、結果、補驗、修復、裁決、放行及最終交付一律寫入指定 `.md`。下層技能要求「回傳／回覆」的內容全部落檔；主程序不貼子代理原文、完整報告、日誌或敏感資料。Chat 簡報只供使用者閱讀，不作為派工、授權或裁決依據。
- **委派通道與固定句型**：優先使用平台原生獨立子代理工具；若平台無原生跨模型子代理工具，僅在使用者當次**明示授權指定 Agent CLI 作為委派適配層**時，主程序方可用該 CLI 開全新獨立 Session 並核對模型清單。委派輸入只送固定讀檔指示與絕對路徑，不得用 prompt、對話歷史或記憶傳遞任務細節；完成事件（或受控 CLI 程序結束事件）只代表該實例已停止工作，**不代表任務成功**：
  - 派模型 1：`依 <controller.md 絕對路徑> 執行 <GATE_TASK_PATH 絕對路徑>。結果寫入指定文件，由主程序統一回報。`
  - 派模型 2／3／4：`依 <worker.md 絕對路徑> 執行 <TASK_PATH 絕對路徑>。結果寫入指定文件，由主程序統一回報。`
- **獨立 `RUN` 目錄**：於使用者指定交接目錄下以本次 Session ID（或未用過的流水號）建立獨立 `RUN/`；未指定時用平台核准的個人暫存目錄 `sequential-layered-delivery/<Session ID>/`。同 Session 再次啟動另開新目錄，不覆寫舊輪。正式 Brief、Evidence、Final Report 依專案規範落於指定報告目錄；`RUN/` 只存交接工單、結構化回傳與 `state.md`，**嚴禁納入 Git**，亦不得寫入憑證、密鑰或登入資料。無可用交接目錄或無法落檔時立即停止，不改用 Chat 交接。

## Phase 1：啟動前唯一一次盤點與確認（主程序）

1. 主程序將使用者本次原始指令、適用原話、最新更正、明示授權及排除逐字存為 `RUN/request.md`（已有指定輸入文件則記絕對路徑與新增原話，保留來源與先後，不摘要、不把先前草案當授權）。中途若有使用者新增輸入，另存 `RUN/input-N.md`，先暫停受影響的未派或待審工作、更新 `RUN/state.md`，並在下一次關卡一併交模型 1 重核。
2. 唯讀讀取目標專案 `AGENTS.md`／開發規範與目標計畫章節，唯讀核對計畫佇列與順序、Work Unit 依賴、Git repo／`branch`／`HEAD`／`git status --short`（記錄既有 staged／unstaged／untracked 差異基準）、報告與歸檔目錄、既有驗證命令名稱，以及指定模型清單與可用委派通道。UI、角色、服務、資料與可能硬鎖僅依檔案與已知資訊核對，**不得連線探測或操作環境**，不得憑日期猜計畫或代選未經核對的模型。
3. 缺少必要啟動項時，將盤點與缺項寫入 `RUN/bootstrap.md`，在主 Chat **集中一次詢問**並等待補充（已提供或已明示排除者不重問）：
   - ① 計畫佇列、順序與跨計畫依賴；
   - ② 四組角色的實際 `provider/model` ID（模型 1／2／3／4；不以模型 2 兼任審查／驗收；若同模型仍須每次全新獨立實例）及必要的 CLI 委派適配授權；
   - ③ 適用操作授權：委派、實作與修復、正式 Markdown 報告、驗後本機 commit、計畫歸檔、放行後服務啟停、DB／schema、測試資料新增／編輯／刪除、瀏覽器實機、外部 API／費用等（一次明示授權全程有效；未明示者不執行；預設不 push）；
   - ④ 遇鎖方針（未另指定時沿用**預設無損降級**：個別硬鎖或未授權項只標記受影響範圍，繼續其他合法工作；若明示原地停等則安全交接停等）。
4. 啟動條件齊備後，主程序建立並持續更新 `RUN/state.md`（寫完以單獨一行 `READY` 結尾；重大階段切換前可另存 `RUN/NNN-state.md` 快照供追溯），直接進入 Phase 2 無人值守自動迴圈，不再逐段詢問「是否繼續」：
   - **來源區**：`request.md` 與全部 `input-N.md` 路徑及優先序、授權／排除、四組模型 ID、專案規範與原計畫絕對路徑、各 Plan／Unit 實裝前 Git 基準與 `REVIEWED_VERSION` 核對方式（須涵蓋 `HEAD` 與排除報告／另案後的未提交及新增檔指紋）。
   - **進度區**：計畫佇列、Unit／Task 相依與狀態、當前 `STATIC_STATUS`（每份 Plan 獨立從 `STATIC_PENDING` 開始）、`REVIEW_ID`、`BRIEF_PATH`、有效與失效 Evidence 索引、**同一問題 Finding 計次與停派表**（穩定 ID、根因與受影響行為、來源批次、累計無進展次數、狀態）、待實機項、終審結論、提交與歸檔狀態。

## Phase 2：無人值守自動迴圈（主程序排程 × 四角色分工）

### 全流程強制靜態前置

- `STATIC_PENDING` 期間：只准做授權內的 `IMPLEMENT／FIX`（模型 2 僅做靜態自檢）、`STATIC_REVIEW`（模型 3）及已核實不執行產品的 `ENGINEERING_STATIC`（模型 4，如 `type-check`、`lint`、`check:boundaries`、純編譯 `build`；有不明執行副作用則延後）。
- **未取得全新模型 1 `RELEASE` 針對當前 `REVIEWED_VERSION` 簽發的整案 `STATIC_PASS` 前，嚴禁派發或執行任何實機操作**（含啟停服務、開瀏覽器、打 API、操作 DB／測試資料、執行產品 CLI／Worker、外部呼叫等）。必要實機項先列 `RUNTIME_PENDING`。
- **實機中需改碼必撤銷放行**：`RUNTIME` 途中若發現需修碼，先結束該批實機並保留待驗 ID，主程序立即將 `STATIC_STATUS` 撤銷回 `STATIC_PENDING`（不把修復與實機同批派送）；產品修改後必須重走模型 3 獨立靜審 → 模型 1 `REVIEW` → 全新模型 1 `RELEASE` 重簽 `STATIC_PASS`，才可續驗受影響及剩餘實機項。未受影響且仍充分的既有證據沿用。

### Step 1：排程、平行派工與收件核對（主程序 → 模型 2）

1. **不強制拆工，能平行就盡量平行**：一個 Unit 或一張修補單若適合單一代理從入口做到終點接線，直接派為一件 Task；跨前後端或跨模組若HTTP／介面契約穩定、寫入路徑不重疊、不改彼此讀取輸入且無資源衝突，從同一 Plan 所有已就緒 Unit 選批，用同批平行派給不同模型 2 實例。只延後有具體前置相依（相依 Unit 須等前置 `UNIT_STATIC_PASS`；同 Unit 內 Task 只等直接前置成果核實可用）或寫入衝突的工作，並在 `RUN/state.md` 記明暫緩原因。
2. **鎖定基準並寫獨立工單**：每批寫入前唯讀核對 `HEAD` 與 `git status --short`，為每件工作建立 `RUN/NNN-<TASK_ID>-task.md` 與唯一 `RESULT_PATH`（`RUN/NNN-<TASK_ID>-result.md`），除角色、模型、`KIND`（`IMPLEMENT` 或 `FIX`）、授權／排除、`STATIC_PENDING` 限制外，必填：
   - `UNIT_ID`、`OBJECTIVE`、`ACCEPTANCE`（所屬 Unit、單一目的、局部完成條件及對應需求／Finding ID）
   - `DEPENDS_ON`（直接前置 Task／Unit 與已核實成果位置，無則填 `NONE`）
   - `READ_SCOPE`（原話、更正、計畫精確章節、既有契約與直接 consumer 定位）
   - `WRITE_SCOPE`（本 Task 獨占的修改／新增／移動路徑；`FIX` 嚴格限於模型 1 開立的 `ALLOWED_FILES_WHITELIST`）
   - `BASELINE`（批次 Git 基準、本人讀寫範圍既有差異與排除項）
   - 明傳 `execute-plan` 編排覆寫：*「本段僅指本 Task，載入 `execute-plan`，依 `worker.md` 限定讀寫及靜態自檢範圍；同件完成必要查核與適用 G1／G2。不另產執行報告、不 commit、不歸檔、不簽核獨立審查。盤點新增／收緊限制、額外防禦及其他業務變更；非明示內容須說明省略影響及必要性依據，未證明必要不實作。將結構化回傳寫入 `RESULT_PATH` 並以 `READY` 結尾，不貼完整 Diff／Log。」*
3. **收齊同批與機械核對**：依平台事件收齊同批（不逐件搶跑審查）。核對各 `RESULT_PATH` 存在與末行 `READY`，讀取結構化狀態（`COMPLETE | PARTIAL | BLOCKED` 或 `FIX_STATUS`）並唯讀比對 `git status --short`／`git diff --stat` 與各 `WRITE_SCOPE`：
   - `PARTIAL`：保留有效改動，縮小剩餘缺口以新 Task ID 續派，不原樣重派。
   - 越界寫入、目標檔意外衝突或缺檔／工具失敗：先停受影響寫入，記錄客觀異常；涉及程式碼爭議交模型 1 `REVIEW` 核實，不擅自 `checkout／reset／stash` 覆蓋。
   - 有可審成果時，進入 Step 2（同時若有其他無衝突且已就緒的獨立 Unit，仍可按規則推進；但整案雙審與 `RELEASE` 須等全部 Unit 完成並收齊寫入）。

### Step 2：四大模型 1 獨立關卡與靜審／實機迴圈

主程序為每次模型 1 關卡建立 `RUN/NNN-<GATE_ROLE>-task.md`（指定 `GATE_ROLE: BRIEF | REVIEW | RELEASE | FINAL`、當前 `RUN/state.md`、相關結構化結果與原計畫／報告路徑，以及唯一輸出檔路徑），每次開**全新模型 1 Session**，讀回其結構化輸出（末行須為 `READY`）：

1. **`BRIEF`（建立統一驗收 Brief）**：
   - 當 Unit（或整份單 Unit／已全部實裝的 Plan）有已核實成果時，派模型 1 `BRIEF` 輸出 `RUN/NNN-brief-result.md` 及正式 Brief（含 `REVIEW_ID`、`BRIEF_PATH`、`REVIEWED_VERSION`、`AC_R_BASIS` 與模型 3／4 靜態分工）。
   - 主程序依分工在穩定版本上**同批平行**派全新模型 3 `STATIC_REVIEW` 與模型 4 `ENGINEERING_STATIC`（各寫獨立 `-evidence.md` 及結果檔，與寫入及實機分批）。**全部 Unit 完成進入整案靜審時，必平行指派至少兩個全新模型 3 獨立實例（A 正向契約與完整淨 Diff ＋ B 反向呼叫鏈與 consumer 旁路查核）**，收齊前不改受審版本，缺一不可。
2. **`REVIEW`（接線深查、交叉反證與裁決）**：
   - 收齊同批模型 3／4 靜態結果（連同模型 2 的提供端／消費端接線回傳）後，派全新模型 1 `REVIEW` 核對跨任務實際接線、去重、反證並更新 Finding 計次，輸出 `RUN/NNN-verdict.md`（依 `templates/verdict.md` 契約及 `CHAT_SUMMARY`）。主程序依裁決路由：
     - **`UNIT_STATIC_PASS`（中間段落靜態通過）**：更新 `RUN/state.md`，解鎖相依 Unit 續派 Step 1；若全部 Unit 已完成且整案 A＋B 雙路靜審與 `ENGINEERING_STATIC` 均已覆蓋當前版本並通過，立即轉派全新模型 1 `RELEASE`。
     - **`RECHECK_EVIDENCE`**：依模型 1 產出的 `NEXT_BRIEF_PATH` 與 `ASSIGNMENTS` 重派模型 3 或模型 4 補查指定缺口（充分有效證據沿用，不重跑已停派項），收齊再回 `REVIEW`。
     - **`FIX_REQUIRED`**：若已有 `STATIC_PASS` 先撤銷回 `STATIC_PENDING`。先核對**同一問題計次與停派**（同一根因與受影響行為第 1 次正常交修；第 2 次須有模型 1 對照雙方理由後指明的具體差異或修法，禁原樣重派；**累計第 3 次仍無進展立即將該項標 `BLOCKED` 停派**，從修補與補驗清單移除，在主 Chat 說明停派原因並繼續其他可行項，不為此中斷詢問使用者）。未停派的已授權修復按 `FIX_ORDER` 與 `ALLOWED_FILES_WHITELIST` 回到 Step 1 派全新模型 2 `FIX`，修後按影響重派模型 3（整案修後須確保 A／B 兩路皆有效覆蓋最新版）與必要的 `ENGINEERING_STATIC`，再回全新模型 1 `REVIEW`。
3. **`RELEASE`（整案獨立靜態放行）**：
   - 派**全新模型 1 `RELEASE`** 獨立核對原始基準至當前 `REVIEWED_VERSION`、全部 Unit 完成度、A＋B 雙路靜審覆蓋、無未決必要靜態問題且 `SCOPE: PASS`，輸出 `RUN/NNN-release.md`。
   - 若回傳維持 `STATIC_PENDING`，依其指明的靜態缺口回補查或派修；若確認簽發 `STATIC_STATUS: STATIC_PASS`（且 `PLAN_ID`、`REVIEW_ID`、`REVIEWED_VERSION` 均非 `NONE`）：
     - 有適用待實機項且使用者已授權實機：主程序更新 `RUN/state.md`，**單列指派**全新模型 4 `RUNTIME`（任務檔附上 `NNN-release.md` 路徑與 `REVIEWED_VERSION` 核對方式；共享瀏覽器／服務有副作用的工作循序執行），收齊後進入 `FINAL`（若實機途中需改碼則先撤銷 `STATIC_PASS` 回 `REVIEW → FIX`）。
     - 無適用實機項，或實機操作未獲授權／環境客觀硬鎖：不硬啟產品，直接帶齊既有證據與受阻原因派全新模型 1 `FINAL`。
4. **`FINAL`（整案獨立終審）**：
   - 派**全新模型 1 `FINAL`** 依規定閱讀順序獨立終審整份 Plan，產出唯一正式 `<review-id>-final-report.md` 與終端 `RUN/NNN-verdict.md`（含 `VERDICT`、`SCOPE`、`COMMIT_ELIGIBILITY`、`COMMIT_SCOPE`、`ARCHIVE_ELIGIBILITY`、`FINAL_REPORT_PATH`、`CHAT_SUMMARY`）。
   - 若 `FINAL` 發現可補足的必要證據或授權內必修缺陷而回傳 `RECHECK_EVIDENCE`／`FIX_REQUIRED`，依上述規則續作，**完成後必須另開全新模型 1 實例重新執行 `FINAL`**（前次結論不代替新版終審）。
   - 取得終端 `VERDICT: PASS` 或 `VERDICT: BLOCKED`（所有可行驗收與授權修復均已窮盡）後，進入 Step 3–4。

### Step 3–4：整案驗後提交、歸檔與收尾（主程序 → 模型 2）

- **整份原始 Plan 為唯一提交單位**：禁止 Unit 通過後分段 commit，禁止 `BLOCKED`／未驗證的部分或 checkpoint commit。
- **派發 `COMMIT` 門檻**：僅當使用者當次明示授權本機 commit，且終端 `FINAL` 的 `NNN-verdict.md` 明載 `REVIEW_SCOPE: PLAN`、`VERDICT: PASS`、`SCOPE: PASS`、`COMMIT_ELIGIBILITY: ELIGIBLE`、`FINAL_REPORT_PATH` 有效，並經主程序唯讀核對當前 `HEAD`／工作樹與 `REVIEWED_VERSION` 一致（無審查後新增未驗改動）時，才**單列指派**全新模型 2 執行 `COMMIT`（若同時符合歸檔條件且已授權歸檔，於同件先移動計畫至已執行目錄再一併納入本次 commit；**嚴格排除 `RUN/` 全部檔案與所有 Brief／Evidence／Final Report 審查報告**，不 push）。若審查後工作樹意外變動，撤銷終審資格回 Step 2 補驗。
- **單獨 `ARCHIVE`**：未授權 commit（或跳過提交）但符合專案歸檔治理且已獲歸檔授權時，單列指派全新模型 2 執行 `ARCHIVE`，記錄原計畫路徑與新路徑映射（不覆寫已交付的 Final Report）。
- 收齊後主程序唯讀核對 `git status --short`、提交 SHA 與計畫實際位置，更新 `RUN/state.md`。若佇列尚有下一份 Plan，核對殘留未提交變更是否安全隔離（依賴受阻或同檔混改無法分離者標受影響範圍 `BLOCKED`），下一份 Plan 獨立從 `STATIC_PENDING` 啟動；佇列全部處理完畢時，在主 Chat 轉述最終 `CHAT_SUMMARY`、附上各 Plan 交付總表（實裝狀態、AC/R 統計與 `READINESS／SCOPE`、`Review ID` 與 `FINAL_REPORT_PATH`、Commit 狀態／SHA、計畫位置、剩餘 `BLOCKED`／未驗項）後結束。

## 主程序工具與職責紅線

- **允許主程序執行**：載入本技能與共用原則、核對指定模型清單、定位與讀寫 `RUN/` 交接文件、唯讀讀取專案 `AGENTS.md`／開發規範與目標計畫章節、唯讀查詢 Git 狀態摘要（`status --short`、`rev-parse HEAD`、`branch --show-current`、`diff --stat`）、機械核對結果檔存在與末行 `READY`、讀取子代理結構化回傳欄位與模型 1 的 `verdict／release／brief-result` 摘要、按規則委派模型 1–4（原生子代理或經明示授權的 Agent CLI 適配層）。
- **嚴禁主程序執行**：修改任何產品程式碼、計畫或專案文件；讀取產品原始碼全文、完整 `git diff` 內容、長篇 Evidence 或 Final Report 內文來自行審查或代替模型 1 裁決；執行產品或工程建置／型別／Lint／測試命令；啟停服務、操作瀏覽器、呼叫產品 API、操作 DB／測試資料；自行執行 `git add／commit／push／reset／checkout／stash` 或移動歸檔檔案；擅自擴充使用者授權、跳過整案 `STATIC_PASS` 或自行宣告驗收通過。
