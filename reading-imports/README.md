# 單字照片來源與匯入

照片位置（相對專案根目錄）：
- `word/新制多益補充單字/`：原 day1.png～day30.png，僅移動路徑，未新增單字。
- `word/新制多益基礎單字/`：原新制多益基礎單字 day1.jpg～day30.jpg，僅移動路徑，未新增單字。
- `word/國際學村閱讀題庫/Test 6/`：33 張已核對照片、144 個單字與片語。使用者確認這批是 Test 6，原 Test5 資料夾名稱為誤植，已修正。

- `word/國際學村閱讀題庫/Test 7/`：32 張已核對照片、128 個單字與片語。固定內部分類 32、source reading-test7。

- `word/國際學村閱讀題庫/Test 8/`：30 張已核對照片、149 個單字與片語。固定內部分類 33、source reading-test8。

reading-test8.json 記錄 Test 8 的照片、詞彙與來源。

reading-test7.json 記錄 Test 7 的照片、詞彙與來源。

reading-test6.json 記錄照片 SHA-256、詞彙、詞性、中文與題號。source-catalog.json 記錄各類照片的新位置與內容雜湊，未作為前端載入資料。

網站正式單字庫仍內嵌在 ../index.html 的 WORDS。閱讀 Test 6 固定使用內部分類 31、source reading-test6，不能變更既有識別碼，避免作答紀錄失聯。新 Test 使用新的固定分類碼與 source reading-testN、source_label 閱讀 TestN；區間選單會依資料自動增加，依 Test 號排序。

後續匯入先比對照片雜湊，只辨識新增／變更照片的螢光筆英文詞彙與片語；不收錄文法術語。變化形整理成原形，片語保留完整搭配。以 (day, word.lower()) 防止同分類重複，保留多處來源；相同英文跨分類仍分開統計。已檢查但無標記的照片也應記錄，避免反覆辨識。

新照片放好後，請在原 Codex 對話要求匯入，目前沒有自動掃描或排程。保留舊 WORDS 項目及紀錄識別碼，更新正式 index.html、本機預覽和匯入清單，驗證選題、續答、統計；未經指示不推送 GitHub。新字需部署後才會出現在手機正式網站；照片與來源清單不必上傳 Supabase。

## Day 單字來源拆分（2026-12-06）
基礎單字 837 筆、補充單字 1,219 筆。day-sources.json 保存來源對照；WORDS 的 source 分別為 day-basic、day-supplement，source_label 顯示「基礎單字 Day N」「補充單字 Day N」。所有既有 day|word 識別碼保持不變，作答、續答、字義覆寫與星級不需遷移，也不複製成績。來源選單保留基礎、補充、閱讀與全部來源；舊 days 範圍設定改為 basic，保留 Day 區間與題數。basic、supplement 可分開抽題。未來新增 Day 詞彙需同時標記正確來源，勿以資料夾名稱推測既有紀錄的新識別碼。

## 閱讀 Test 1～3（2026-12-10）
- `word/國際學村閱讀題庫/Test 1/`：45 張照片、375 個單字與片語。內部分類 34、來源 reading-test1；來源清單 reading-test1.json。
- `word/國際學村閱讀題庫/Test 2/`：44 張照片、358 個單字與片語。內部分類 35、來源 reading-test2；來源清單 reading-test2.json。
- `word/國際學村閱讀題庫/Test 3/`：33 張照片、259 個單字與片語。內部分類 36、來源 reading-test3；來源清單 reading-test3.json。
介面依 Test 號排序；Test 6～8 的既有分類碼不變。所有新增資料內嵌 WORDS，不新增 Supabase 資料表。
