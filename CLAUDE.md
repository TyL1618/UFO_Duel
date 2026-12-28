# UFO Duel

俯視角回合制射擊 PWA：2–4 名玩家操控飛碟，在隨機地圖上輪流移動或射擊，子彈在硬牆/邊界無限反彈、命中軟牆則破壞。支援 1v1、3–4 人 FFA、快速配對、觀戰與單機。技術棧：React 18 + Vite + TypeScript + Tailwind + Supabase Realtime（Cloudflare 部署）。**本 repo 預設分支是 `master`。**

## 開發協作守則（來自 DEVDOC「〇」，最高優先）
1. **預設只討論、不動工**：使用者沒明確說「動工 / 開始 / 改吧 / 修」，一律只做分析與提議，不改任何 code；描述 bug 或列需求清單都只是討論。不確定就先問。
2. **一旦動工，強制收尾（缺一不可）**：①遊戲內更新日誌 `src/lib/changelog.ts` ②技術文件 `DEVDOC.md` ③`git push`。

## 開工 / 收工（兩台電腦輪流開發，靠 git 交接）
兩台電腦的 Claude 看不到對方的對話與本機記憶，**只有推上 GitHub 的內容對方才知道**。
- 開工：先 `git fetch`，工作目錄乾淨且落後就 `git pull --ff-only`，再看最近的 commit 與 `DEVDOC.md` 的「目前進度」（沒有這節就新增）。
- 收工：把做到哪、下一步、使用者的決定、試過失敗的做法寫進 `DEVDOC.md` 的「目前進度」（沒有這節就新增），跟程式一起 commit；還沒推送的要告訴使用者「另一台看不到」。
- 兩邊改到不一樣（分岔）或有來路不明的未提交改動：先問使用者，不要自己覆蓋、丟棄或 force push。
- 這個 repo 是公開的：不寫使用者的個人資料，也不寫公司或其他私人專案名稱。

## 怎麼跑 / 檢查
- `npm install`；`npm run dev`（Vite）；`npm run build`（`tsc && vite build`）；`npm run preview`。
- 沒有自動化測試。型別檢查（已驗證，不產生檔案）：`npx tsc --noEmit -p tsconfig.json`。連線/多人行為要人工開兩個視窗實測。
- Supabase 連線設定在 `.env`（本機、不進版控，**不要讀取或貼出內容**），欄位範本見 `.env.example`。
- 圖示：`node scripts/generate-icons.mjs`。`.github/workflows/supabase-keepalive.yml` 是 Supabase 保活排程。

## 地雷 / 刻意不做
- **`deploy.bat` 會 `git add -A` + commit + push**，等於整個工作樹直接上線；沒被明確要求不要執行，也別拿來「驗證」。部署走 push 後 Cloudflare 自動建置。
- 玩家身分是 N 人泛化（`PlayerId = 'p1'|'p2'|'p3'|'p4'`、`players[]` 決定回合順序、`ufos` 以 PlayerId 為鍵）；2 人遊戲行為需與舊版一致，別寫死成只有 p1/p2。
- 遊戲主體邏輯與狀態都在 `src/pages/Game.tsx`（動畫循環 `animStep`、回合結算 `endTurn`），連線用 Supabase Realtime broadcast + presence（事件表見 DEVDOC「十」）。
- 版本驗證：整裝室會比對 `GAME_VERSION`，不一致顯示警告；改連線協定時要同步版本。
- 手機：視窗高度鎖定、D-pad 可跨牆、觸控射擊取消等細節見 DEVDOC「十六」；改版面前先讀。
- DEVDOC「三十一、已知待修」列有未解的 race condition（`leaveGame`、`endTimer`、FFA 重整/再戰）。
- `BACKLOG.md`（待實作清單）、`BIZOPS.md`（營運收費策略討論）是討論紀錄，不是規格。

## DEVDOC 索引（`DEVDOC.md`，章節為中文數字）
- 〇 協作守則｜一 概述｜二 技術棧｜三 資料夾結構｜四 遊戲流程｜五 GameState｜六 子彈物理｜七 動畫循環｜八 回合結算｜九 武器規格
- 十 連線架構（Channel、Broadcast、Presence、斷線）｜十一 地圖｜十二 渲染層次｜十三 音效｜十四 結束畫面｜十五 單機｜十六 行動裝置
- 十七～三十四：各 Round 新增系統（血包、護盾、傳送門、表情、武器禁用、新武器、房間管理、優化）；三十一 已知待修
