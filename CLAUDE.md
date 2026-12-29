# Teaching-tools — 班級工具總專案

## 工作模式
- 進度與最近更動都在 Obsidian：`D:\Dropbox\Brain\Teaching-tools\工作筆記.md`
- **加新工具**：在 `E:\OpenCode\tools\<工具名>\` 下建立
- **收工 SOP**：
  1. 歸納本次工作內容，建議一個資料夾名稱（例：「PPT教材 自動比對 更新」）
  2. 等用戶同意後，在 `E:\OpenCode\archive\` 下建立該資料夾
  3. 將本次工作產出的檔案（腳本、報表、設定檔等）移入該資料夾
  4. **原始素材檔**（如原始 PPT、Word 等來源檔案）：
     - 先判斷是否對後續測試、修改腳本有保留價值
     - 若有 → 一併移入 archive 資料夾
     - 若無 → 詢問用戶是否要刪除
  5. **産出結果檔**（如腳本產出的更新版 PPT）：
     - 提醒用戶自行搬到對應的教材目錄，不放入 repo
  6. 自動 commit + push + 更新工作筆記
- **PPT/Word 比對工作流程**：每次交付新舊 PPT + 新 Word 檔，必須產出兩個結果：
  1. **修改前後對照表**（HTML，左右對照格式，左舊右新，不含 Shape/ID 內部資訊）
  2. **新 PPT**（套用文字更新 + 頁碼校正）
- **開工**：讀工作筆記、檢查 git 狀態、建議下一步
- AI 功能用 Gemini 免費 API（環境變數 GEMINI_API_KEY）或本地 Ollama（gemma4:e4b）

## 三個家
- 🐙 **GitHub**：`hjen8/Teaching-tools`（公開）
- 📘 **Obsidian**：`E:\Brain\Teaching-tools\工作筆記.md`
- 🔥 **Firebase**：`my-teaching-tools-4dd75`（asia-east1）

## ⚠️ 雙倉同步規則

工具原始碼放在 `E:\OpenCode\tools\`（GitHub 版），對應的說明筆記在 Obsidian `E:\Brain\Teaching-tools\工作筆記.md`。兩份同步修改，只推 GitHub。

## 工具清單

| 工具名稱 | 位置 | 狀態 | 說明 |
|---------|------|------|------|
| （尚無） | | | |

## 工作注意事項
- 學生資料一律去識別化（只用座號 + 班級代號）
- commit 訊息寫清楚做了什麼 + 為什麼
- 收工前說「收工」
- 每次工作結束前，將本次學到的經驗記錄到「本日教訓」區塊，才算是完整的收工

## 本日教訓（2026-05-20）
- **頁碼偏移量**：不要硬編碼（如 195），改為從 PPT 動態偵測首個頁碼作為基準
- **HTML 報表格式**：左右對照（左舊右新），移除 Shape/ID、純數字投影片編號等內部資訊
- **文字檔輸出**：用 Python 的 `open(path, 'w', encoding='utf-8')` 寫入，不用 PowerShell `>` redirect（會變 UTF-16 LE 亂碼）
- **檔案命名**：對照表統一命名為「修改前後對照表.html」

## 本日教訓（2026-12-25）
- **交機先停排程**：V 停用交機 MOV（`pdf-daemon inactive & disabled`）時，須第一時間暫停所有 V 相關排程（四班巡檢、輕巡、16:05 守衛 v2、16:25 通報、補波、收割），避免 inactive 誤判或自動重啟干擾接手專案；用 `paused` 保留、不急著刪除。
- **Windows 主控台編碼**：排程 shell _print 含 ✅ 等 emoji 時會遭 cp950 `UnicodeEncodeError`（16:25 通報 12/25 failed）；腳本须設 `PYTHONIOENCODING=utf-8` 或避免 emoji 輸出。
- **收尾波防重複派工**：AGI 改歸書單（3 本掃瞄版轉 M1）後，23:00 備料排程的「依額度自動選書」可能與 DB 既有 pending 重疊；23:50 開工又依赖 `m1_dispatch_<wave>.json`＋`m1_go_message_<wave>_draft.md`，交接時要核對書單與草稿產出。
- **手動收信仍須一發實測**：AGI 信箱輪詢 paused 期間，收信後仍以 DB／信號檔實測核對，任何變動必寫 `ops/OPC_A_*`＋`sent_to_agi` 去重＋更新 `updated_by/last_checked_at`。
- **開機自啟拆除要留備份**：移除 `Startup\OpenCode.lnk` 前先備份到 archive 並記 SHA256；有些「開機就執行」其实是 OpenCode 自啟讓 automation 復活，须同時核 Run 鍵、排程 Feeder Keeper 與 V daemon，避免誤以為已全清。

## 本日教訓（2026-12-29）
- **排程重複建立會洗版**：建立 M1看顧 等排程前必先 `automation.list` 檢查同名/同功能 active 項目；昨夜並存兩個 10 分鐘 M1看顧 v2，產生 13+ 筆佇列訊息在恢復會話時一次湧入。專案收尾第一步就是把殘留 active watcher 全部 `pause` 並確認 `active=0`。
- **PDF 點陣化＋ASCII85Decode 是膨脹元兇**：M1/V 舊引擎曾膨脹 15.6～107x；改用 PyMuPDF `show_pdf_page` 引用原生向量 Form XObject＋`TextWriter`＋`subset_fonts()`＋`save(deflate=True, garbage=3)`，成品僅 1.03–2.06x（尾波 6 本 1.19x、`ASCII85Decode=0`）。歷史膨脹檔可用 `ops/pdf_slim_bilingual.py` 三級瘦身（1,194 本實省 73.97 GiB）。
- **Dropbox 額度與備份卷分離**：Dropbox 可用常僅約 3 GB，派工原稿/成品放 Dropbox 週轉、備份大包留 M1/M2 本機並用「備份文件總表＋逐檔 .sha256 清單」索引取回；備份卷上限統一 ≤1,000,000,000 bytes。
