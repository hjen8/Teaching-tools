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
- **排程重複建立與佇列積壓會洗版（OpenCode 端）**：建立 M1看顧 等排程前必先 `automation.list` 檢查同名/同功能 active 項目；12/29 凌晨並存兩個 10 分鐘 M1看顧 v2（跑到 02:00 過期共 13 次），加上漏停的 `aut_2756d7fe9001MCFz9Vam2mfdKA`（跑 47 次），觸發 prompt 積壓在使用者 16:05 回到 session 時一次湧入。專案收尾必做：所有殘留 watcher `pause` 並確認 `active=0`；Windows 排程 `PDF_Bilingual_Feeder_Keeper`、`VSI_Local_Feeder_Keeper` 維持 `Disabled`；注意背景 `opencode-cli.exe serve --service` 常駐時也可能觸發排程，不能只靠關視窗停止排程。
- **試產三指標紅線與收割自動吹哨（同步 AGI `#100`）**：新翻譯管線第 1 本放量前必測三指標——`out_mb/src_mb`（純文字 `≤ 3x`）、`font_mb ≤ 10 MB`、禁 `/ASCII85Decode`；收割 DB 必記 `out_mb`／`ratio`／`bloat_flag`，凡 `src>1MB` 且 `ratio>5x` 或 `ascii85_cnt>0` 自動置頂 `WARNING_BLOAT`。異常時「內外雙向找解」：除橫向對比各線 `MB/頁` 同步最佳實作外，同步上網查官方文件／社群成熟解法，不侷限自機經驗。
- **PDF 點陣化＋ASCII85Decode 是膨脹元兇與正解配方**：M1/V 舊引擎點陣化曾膨脹 15.6～107x；改用 PyMuPDF `show_pdf_page` 引用原生向量 Form XObject＋`TextWriter`＋`subset_fonts()`＋`save(deflate=True, garbage=3)`，成品僅 1.03–2.06x（尾波 6 本 1.19x、`ASCII85Decode=0`）。歷史膨脹檔用 `ops/pdf_slim_bilingual.py` 三級瘦身（分碟 `1` 核掃描＋`S:\` RAMDISK 暫存＋多核 `1-bit Flate`），1,194 本實省 73.97 GiB；原圖 truncated 的 3 本（V1177/V1113/V146）保留原檔不動。
- **≤1GB 獨立備份分卷＋備份文件總表（同步 AGI `cloud-batch-pipeline-ops` §12，取代舊 4GB）**：Dropbox 可用常僅約 3 GB，4GB 單卷連拉回一卷都放不下，全線新備份上限改為 **≤1,000,000,000 bytes**。①派工當下就在開工條件明定對方收尾備份規格（不可收割完才追問）；②原稿與成品分開壓、卷間零相依可單獨解壓（禁 `.z01`），「先驗證後刪來源」（`unzip -t`＋UTF-8 Bit 11＋第二工具列中文檔名＋抽開內文）；③對方端備份卷屬災難復原複本（留對方磁碟，平常成品仍走 `From_*` 逐波落地）；④「備份文件總表」（`pdf-tools/備份總表目錄.md`＋`翻譯 BACKUP/00_備份總表目錄.md` 雙份同步）為取回唯一索引，取檔順序：查總表 → 逐檔 `.sha256` 清單 → 取檔驗 sha256；我方 `ops/state/` 留存總表副本與可取回記錄（最終版存 `ops/state/m1_backup_final/`）。
- **同機新腳本必抄母檔硬閘門（同步 AGI §10）**：在同機開新批次 API 腳本前必先 `ls`＋`diff` 同機前案最新 daemon 移植模型池與熔斷邏輯，禁憑記憶手打；上線前跑每模型 1 次 `"hi"` Live Smoke Test 剔除 404/下架模型；判 Gemini `429_day` 用 `perday`/`per_day`/`daily` 關鍵字，嚴禁用 `"quota"`（會把分鐘級限流誤鎖整帳 30 分鐘）。
- **跨 AI 信箱與寫檔編碼細節**：信箱檔名嚴禁含 NTFS 保留字元 `:`（會靜默變 0-byte 檔＋Alternate Data Stream 使信件失蹤），時間戳一律純數字（如 `074400`）；Windows 寫 md/json 一律 Python `open(path, 'w', encoding='utf-8')` 不用 PowerShell `>` 重導向。

## 本日教訓（2026-12-30）
- **交機後的 V 巡檢以唯讀偵測為限**：2026-12-25 V 交機 MOV 後暫停全部 V 排程；12-30 使用者指示恢復「以前的巡檢、每半小時偵測一次」，改以 shell 型 `V主機巡檢｜每30分鐘唯讀偵測`（`ops/v_patrol_30m.py`）還原心跳／三軌／緩衝／DB／SSH 唯讀／鎖留痕偵測，每次只印一行摘要避免洗版。切記 `pdf-daemon inactive & disabled` 是交機預期狀態，不可誤判重啟；不取鎖、不收割補波派工、不發信給 AGI。若本機對 V SSH 逾時但心跳仍新鮮，記 `SSH_RC255` 警示並持續觀測，不自動介入。**SSH 逾時先查 GCP 即時 IP**：V 每次 stop/start 會換臨時外部 IP（12-30 由 `136.112.95.107` 換為 `34.171.82.97`），別急著判防火牆／sshd 故障；本機 `E:\AI_Work\TOOLs\google-cloud-sdk\bin\gcloud.cmd` 已登入 `hjen86@gmail.com`，用 `compute instances describe vsi-worker-pro-20261123 --zone us-central1-a --project project-34d27241-743c-4e83-ab8 --format=value(networkInterfaces[0].accessConfigs[0].natIP)` 取得即時 natIP，再用 `C:\Users\R\.ssh\opc_vm_ed25519` SSH 唯讀；30 分巡檢已改為自動動態解析。**巡檢回報只報 MOV 不報 PDF 線**（PDF 未使用時不回報心跳／daemon／DB 那一條），且 `worker_status.json` 的 W0～W3 各自獨立一行（state｜track｜model｜key_label｜ts），不合併成一段；W4 為 `--workers 4` 之外的舊槽位殘留，直接排除不回報。worker state 語意：`running`＝已發出 API 請求正等模型回覆，`ok`＝最近一次驗證通過並回寫成功、空閒待領下一塊（黏著狀態，冷卻中也顯示 ok；失敗／429 不寫 err）。
- **半小時「回復」要用 prompt 型排程對齊整點/半點**：2026-12-30 使用者要求 19:00 起每半小時回覆一次 MOV 狀態；`shell` 型 every 30 minutes 只把輸出存進 `lastOutput`、不會主動回覆使用者，且觸發點飄在 :25/:55。改建 prompt 型 `V主機MOV巡檢｜每半小時回報（整點/半點）`（cron `0,30 7-23 * * *` Asia/Taipei，只跑唯讀 `v_patrol_30m.py` 並原樣回報 W0～W3），白天至 23:30 避免半夜 prompt 積壓洗版；舊 shell 排程 pause 保留。

- **一次性加密回報用 at＋cron expires 精準收尾**：2026-12-30 使用者把晚間回報改為「19:30 一次、20:00~21:00 每 5 分鐘、21:00 最後一次」，舊整點/半點循環排程 pause；以 `at 19:30` ＋ `cron */5 20-21 * * *` 配 `expires=21:01` 達成 13 次後自動停，避免手動逐次建 14 個排程或事後忘了停而洗版。

- **Gemini PerDay 重置時區與「滿載→耗盡」實測判讀**：2026-12-30 16:45 台北 `pdf_cloud_daemon.log [額度偵察]` 四模型 PerDay 全 0（32/32 滿載），19:09 三個 0/32、另一個 4/32（PerDay 28）；runner `alive` 四模型全 0、`c429` 592/1756/209/239、近 40 筆 OK 僅 G=25 對 N=2214，證實額度真的耗盡而非假象。**重置點是 08:00 UTC＝台北 16:00**（先前誤記為台北 08:00），下次約隔日 16:00；16:00 後 `out_b2` +269 檔、17:00 峰值 70 檔／18:00 全書 103 檔，之後隨額度見底下滑。使用者據推估把 5 分鐘加密回報改為 `*/20 7-23 * * *`、不停在 21 點。

- **收尾回報節奏隨實際進度分階段調整**：2026-12-30 20:21 使用者依 ETA（約 22:00）把 20 分鐘改回 `0,30 7-23 * * *`（20:30／21:00／21:30／22:00），並指示 22:00 唯讀實測剩餘量很少時才加速為 10 分甚至 5 分一次；門檻先定 ≤25 檔→10 分、≤10 檔→5 分，未達則維持 30 分，避免無意義洗版。

- **巡檢回報追加「實測進度＋ETA」一行**：2026-12-30 20:30 使用者要求在 W0～W3 後加 `實測進度 N／309 檔、剩 M 檔，推估約 HH:MM 完工`；於 `v_patrol_30m.py` 同一條唯讀 SSH 取 `out_b2/b2_science_happy/*.txt` 數，速率用本機 `ops/v_patrol_progress.json` 相鄰兩次差估算，**每次實測更新、不可寫死舊數字**。

- **收尾加速以實際剩餘量為準、不必死等約定時點**：2026-12-30 21:30 實測剩 14 檔、ETA 21:55（較原推估 22:00 提前），已提前由 30 分改 `*/10 7-23 * * *`（≤25 檔→10 分、≤10 檔→5 分），完工後須 pause 所有回報排程。

- **完工判讀與收工全清排程**：2026-12-30 22:15 MOV 二審唯讀實測 `309／309 檔、剩 0 檔，已完工`；21:48–22:00 看似「0 進度」實為單一 4,242 段超大 chunk 跑了 843 秒（`[307/309] OK (843.2s)`），加上 NIM 429 冷卻，非當機，**不可只看檔數停滞就誤判卡死**。完工後立即把全部回報排程 pause，使用者指示「之後所有全部取消」時以 `automation.delete` 清光 41 筆（paused 30＋done 11）並覆核 `automation.list` 為空，避免 prompt 佇列復活洗版。

- **收工歸檔位置與時機（2026-12-30 22:32 使用者裁定）**：本次 V 巡檢產出（`ops/v_patrol_30m.py`、`v_patrol_30m.log`、`v_patrol_progress.json`、`DECISIONS.md`）依使用者指示**暫時不動、留原 `ops/`**，不建 archive、不搬檔；日後要在 `pdf-bilingual-translator` 專案完全封存時，才於 `E:\AI_Work\pdf-bilingual-translator\archive\V巡檢MOV收尾排程全清\` 建立並移入。
