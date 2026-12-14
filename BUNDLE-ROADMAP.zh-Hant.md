# TeXNova 套件分類與發行路線

本頁追蹤資源的規格、驗收和公開進度。「已分類」僅代表已排入計畫。公開可下載的正式 Bundle 以 [catalog.json](catalog.json) 為準。初次建立本頁時，這些分類均尚無核准的公開 Bundle。

## 首批與擴充順序

| 批次 | Bundle 或使用情境 | 預定內容 | 驗收方式 | 公開狀態 |
| --- | --- | --- | --- | --- |
| 1A | TeX 基礎 | 程式隨附的 TeX 引擎、LaTeX 格式、標準文件類別、基礎字型與編譯依賴 | 無系統 TeX 的測試機離線編譯基礎稿 | 規劃 |
| 1A | AMS 數學與定理 | amsmath、amsfonts、amssymb、amsthm 及實際依賴 | 多行對齊、巢狀 aligned、定理、符號與公式編號 | 規劃 |
| 1A | 繁中與 CJK | XeLaTeX 的 xeCJK／fontspec 及實際依賴，C 路徑原始 TTF 與 B 路徑轉換字型獨立盤點 | 同一繁中數學稿分別測 XeLaTeX、NovaTeX B 和 C，逐路標示能力 | 規劃 |
| 1A | 數學書與論文 | book、article、目錄、定理與證明、摘要、表格、腳註、引用與基本書目工具 | 一份多章繁中數學書與一份論文，驗證公式、目錄、跨檔引用、表格及書目 | 規劃 |
| 1A | STEM 基礎 | siunitx、mhchem、graphicx、TikZ／PGFPlots 及實際依賴 | 驗收物理單位、化學反應式、原稿中的插圖、科研資料曲線，逐引擎記錄結果 | 規劃 |
| 1B | Memo 範本 | 繁中／英文備忘錄、日期、標題、正文 | 從範本開新檔，修改、儲存及離線編譯，保留原範本 | 規劃 |
| 1B | Exam 與 Quiz 範本 | 正式試卷與短測驗，包含題號、分數、作答空間、教師答案版及對應文件類別 | 驗證學生版不包含答案、教師版可顯示答案、中英文題目及公式 | 規劃 |
| 2 | STEM 擴充與進階繪圖 | circuitikz、進階 TikZ 繪圖及其他領域套件，依可驗收的用途拆包 | 電路圖和進階科研插圖各有基準稿 | 規劃 |
| 3 | 進階書目、出版與字型 | BibLaTeX／Biber、索引、出版社範本、可散布字族 | 逐類測引用、索引和指定輸出版面 | 規劃 |

Memo、Exam、Quiz、Book 是使用者可選的文件範本分類。每份範本另列需要的引擎和 Bundle。已由基礎環境提供的依賴只記錄一次。原生 B／C 與相容引擎各自通過驗收才標為支援。

## 分類、相依與寫作配置

Texifier 官方 iOS 畫面顯示了必備基礎包、推薦與額外字型、字型工具、Plain TeX、額外 LaTeX／圖形、語言，以及音樂、遊戲、人文、出版等用途。語言包可獨立安裝，包含 CJK、日文、韓文及多種其他語言。套件清單也顯示相依包及含相依的安裝空間。官方畫面是部分清單，這裡以可確認的結構作為參考。[Bundle Manager 畫面](https://www.texifier.com/static/media/showcase/docs/apps/workspace/typesetting/bundle-manager/bundle-manager_ios_iphone.png) · [語言與用途畫面](https://www.texifier.com/static/media/showcase/docs/apps/workspace/typesetting/bundle-manager/bundle-languages_ios_iphone.png) · [相依明細](https://www.texifier.com/static/media/showcase/docs/apps/workspace/typesetting/bundle-manager/bundle-music-uninstalled_ios_iphone.png)

| 層級 | TeXNova 的規劃 |
| --- | --- |
| 安裝層 | 必備基礎、首批推薦、專用擴充。另記內建、可下載、已下載、已安裝與有更新等狀態。 |
| 資源類型 | 引擎與格式、LaTeX／Plain TeX 宏包、文件類別、字型與字型工具、書目／索引工具、範本與測件。 |
| 用途與語言 | 以數學、學術出版、STEM、圖表、教學等用途與繁中等語言作為標籤。同一包只需要維護一份檔案和版本，可出現在多個入口。 |
| 寫作配置 | 數學書、研究論文、繁中 STEM 稿是首批配置。每種配置由已盤點的 Bundle 組成，範本負責提供初稿。 |

正式 Bundle 索引後續須讓每個 Bundle 指定相依 Bundle 與相容版本，並可由缺少的檔名（例如 amsmath.sty）反查提供它、且適用於目前引擎的平台包。只有當相依和目標引擎的代表稿均通過，才算該寫作配置可用。目前公布的是分類架構和驗收順序，尚無合格資產變更。

## 每一類怎麼完成並公開

1. 為每類維護同一筆追蹤紀錄，從「規劃」更新到「資源盤點」「已建置」「已驗收」「已公開」。紀錄包含主責、卡點、對應測稿、依賴和下一步，同一版本沿用一筆紀錄。
2. 先核對來源、可散布授權、引擎、最低程式版本和相依項目。用該類代表稿跑乾淨環境與離線驗收，記錄平台、引擎、產物及缺口。Windows／macOS 的平台支援以其實機結果為準。
3. 一類通過後就公開該類的使用說明、測稿與已核准資源，透過這個倉庫或其 GitHub Release 供下載。公開資料列實際檔名、版本、包內內容、上游來源、授權、適用引擎、相依項目、位元組大小和 SHA-256。其他類別的進度不阻擋這一類。
4. 需要程式內下載時，將驗收過的資源封成可獨立版本化的 Bundle，使用固定 Bundle ID 和遞增發行序號，放入適用平台的 Release，並更新帶簽章的索引。程式與 Bundle 各自版本化。
5. App 可從「說明 → 檢查更新」查看可用版本及內容。下載時驗證簽章、檔案大小和 SHA-256。下載失敗時保留既有離線資源。安裝／啟用本身須另外通過相依與版本切換驗收，完成後介面才能顯示「已安裝」。

介面參考 [Texifier 的 Bundle Manager](https://www.texifier.com/docs/apps/typesetting/typesetters/texpadtex/bundle-management) 的按需取得、相依與空間顯示，以及 [File → New From Template](https://www.texifier.com/docs/apps/workspace/menu-items) 的範本入口。上表為 TeXNova 自己的分類與驗收順序。
