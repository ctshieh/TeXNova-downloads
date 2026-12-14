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

## 首批日常使用清單

以下 11 項來自使用者後補的兩張畫面所涵蓋的使用需求。「常用文件工具」在兩張都有出現，只計一次。採用 TeXNova 自己的名稱。僅排版環境是隨程式的基本依賴，其餘項目可按需下載，裝好後可離線使用。

| TeXNova 名稱 | 首批驗收重點 |
| --- | --- |
| 排版環境與格式 | 無系統 TeX 時離線編譯標準 article／book，核對格式與基礎依賴。 |
| 繁中與漢字排版 | 繁中數學稿、CJK 標準宣告與字型載入。另有五款 cwTeX，B 的 NPF 與 C 的原始 TTF 分包，保留 TTF 原檔名。 |
| 常用字族 | 驗收常用文字與數學字族、字形及授權。 |
| 擴充字族 | 依字族拆分下載，逐包驗收，列出配套資源及容量。 |
| 阿拉伯文與波斯文排版 | 驗收連寫字形、由右至左，以及夾有數字或英文的混排。 |
| Plain TeX 擴充 | 以代表性的 Plain TeX 文件驗收格式、宏包與引擎。 |
| 學術寫作與出版 | 以數學書和論文驗收章節、摘要、目錄、出版社或學位論文樣式等各項宣告。 |
| 常用文件工具 | 以列表、表格、腳註、跨參考等真實使用情境核對每個內含宏包。 |
| 圖表與插圖 | 驗收插圖、繪圖套件、資料曲線，記錄格式與引擎限制。 |
| 公式與科學記法 | 驗收 AMS 公式、多行對齊、符號、科學單位與化學式。數學與科學可分成獨立的下載包。 |
| 引文與書目樣式 | 分別驗收 BibTeX 樣式和 BibLaTeX／Biber，核對引用與書目輸出。 |

先用「繁中數學書」及「STEM 研究論文」跑通排版環境、CJK、文件工具、AMS／STEM、圖表和書目，再沿用各類測稿完成其餘首批項目。每一包獨立完成驗收就可公開，列出內含套件、引擎、相依、授權與 SHA-256。首次排入本清單時，這 11 項是首批驗收範圍，並非已上架的 Bundle。

## 分類、相依與寫作配置

Texifier 官方 iOS 畫面顯示了必備基礎包、推薦與額外字型、字型工具、Plain TeX、額外 LaTeX／圖形、語言，以及音樂、遊戲、人文、出版等用途。語言包可獨立安裝，包含 CJK、日文、韓文及多種其他語言。套件清單也顯示相依包及含相依的安裝空間。官方畫面是部分清單，這裡以可確認的結構作為參考。[Bundle Manager 畫面](https://www.texifier.com/static/media/showcase/docs/apps/workspace/typesetting/bundle-manager/bundle-manager_ios_iphone.png) · [語言與用途畫面](https://www.texifier.com/static/media/showcase/docs/apps/workspace/typesetting/bundle-manager/bundle-languages_ios_iphone.png) · [相依明細](https://www.texifier.com/static/media/showcase/docs/apps/workspace/typesetting/bundle-manager/bundle-music-uninstalled_ios_iphone.png)

| 層級 | TeXNova 的規劃 |
| --- | --- |
| 安裝層 | 必備基礎、首批推薦、專用擴充。另記內建、可下載、已下載、已安裝與有更新等狀態。 |
| 資源類型 | 引擎與格式、LaTeX／Plain TeX 宏包、文件類別、字型與字型工具、書目／索引工具、範本與測件。 |
| 用途與語言 | 以數學、學術出版、STEM、圖表、教學等用途與繁中等語言作為標籤。同一包只需要維護一份檔案和版本，可出現在多個入口。 |
| 寫作配置 | 數學書、研究論文、繁中 STEM 稿是首批配置。每種配置由已盤點的 Bundle 組成，範本負責提供初稿。 |

正式 Bundle 索引後續須讓每個 Bundle 指定相依 Bundle 與相容版本，並可由缺少的檔名（例如 amsmath.sty）反查提供它、且適用於目前引擎的平台包。只有當相依和目標引擎的代表稿均通過，才算該寫作配置可用。目前公布的是分類架構和驗收順序，尚無合格資產變更。

## TeXNova 的資源名稱

以下名稱用於 TeXNova 下載目錄和套件管理。每個項目可依語言、引擎及用途篩選。資源可由不同寫作配置共用，不需要為每種文件複製一份套件。

| 中文 | English | 範圍與優先次序 |
| --- | --- | --- |
| 排版環境與格式 | Typesetting Runtimes and Formats | 首批。引擎、LaTeX 格式、基礎文件類別與基礎依賴。Plain TeX 可另列一包。 |
| 公式與定理 | Equations and Theorems | 首批。AMS 公式、矩陣、定理與數學符號。 |
| 學術寫作與出版 | Academic Writing and Typesetting | 首批做數學書與論文常用的章節、列表、表格和標題。出版社類別與學位論文樣式後續擴充。 |
| 引文、書目與索引 | Citations, References and Indexing | 首批做基本引用與書目。進階樣式與索引可各自下載。 |
| 科學記法 | Scientific Notation | 首批。單位、量綱與化學反應式。 |
| 圖表與插圖 | Figures and Data Plots | 首批做插圖和資料曲線。電路圖等進階圖形另包。 |
| 文字與語言 | Scripts and Language Settings | 首批繁中與 CJK。日文、韓文、阿拉伯文及其他語言依實際語言與引擎拆包。 |
| 字型資源 | Typeface Resources | B 路徑預轉字型、C 路徑原始字型、字型工具與配套資源各自列項。來源 TTF 保留原檔名與內容。 |
| 專業排版 | Specialist Typesetting | 人文、樂譜與棋譜等按用途擴充。 |
| 寫作範本 | Document Starters | 數學書、研究論文和繁中 STEM 優先；其他範本隨相依資源完成後加入。 |

介面上的分類名稱和 Bundle 名稱由 TeXNova 自行定義。LaTeX 套件的上游名稱、授權名稱、字型原檔名及檔案內部家族名稱按實際資料列出。

### CJK → cwTeX 字型支援（首批）

這個項目供寫作配置選配。CJK 排版套件和字型資源各自記錄依賴與版本。公開分類使用 cwtex，所屬分類為 cjk。首批規劃明體、楷體、黑體、圓體與仿宋，兩條路徑各自驗收及發行。

| Bundle 識別碼 | 分類及引擎 | 內容與驗收 |
| --- | --- | --- |
| cwtex-npf | fonts-b，NovaTeX B | 預轉 NPF 資源。逐款列出來源、轉換版本、原始檔與產物的 SHA-256、授權、實際檔名和內部字族識別名稱。以繁中稿確認字形涵蓋範圍。 |
| cwtex-ttf | fonts-c，NovaTeX C；XeLaTeX 另行驗收 | 原始 TTF 保留下載時的檔名、大小寫、內容與原授權。本批盤點的原檔為 cwming.ttf、cwkai.ttf、cwheib.ttf、cwyen.ttf、cwfs.ttf。XeLaTeX 範例以標準 xeCJK 語法引用實際檔名。 |

來源包、字型內部名稱與授權依實際檔案核對。cwTeX 和 cwTeX Q 分別追蹤。若稿件要求 cwTeX Q MingZH，保留該字型需求並提示缺件。兩條路徑的既有 Linux 測試是回歸基線，正式散布仍須完成相應的平台及授權驗收。這兩個識別碼為規劃中的 Bundle，尚未加入可下載資產清單。

## 每一類怎麼完成並公開

1. 為每類維護同一筆追蹤紀錄，從「規劃」更新到「資源盤點」「已建置」「已驗收」「已公開」。紀錄包含主責、卡點、對應測稿、依賴和下一步，同一版本沿用一筆紀錄。
2. 先核對來源、可散布授權、引擎、最低程式版本和相依項目。用該類代表稿跑乾淨環境與離線驗收，記錄平台、引擎、產物及缺口。Windows／macOS 的平台支援以其實機結果為準。
3. 一類通過後就公開該類的使用說明、測稿與已核准資源，透過這個倉庫或其 GitHub Release 供下載。公開資料列實際檔名、版本、包內內容、上游來源、授權、適用引擎、相依項目、位元組大小和 SHA-256。其他類別的進度不阻擋這一類。
4. 需要程式內下載時，將驗收過的資源封成可獨立版本化的 Bundle，使用固定 Bundle ID 和遞增發行序號，放入適用平台的 Release，並更新帶簽章的索引。程式與 Bundle 各自版本化。
5. App 可從「說明 → 檢查更新」查看可用版本及內容。下載時驗證簽章、檔案大小和 SHA-256。下載失敗時保留既有離線資源。安裝／啟用本身須另外通過相依與版本切換驗收，完成後介面才能顯示「已安裝」。

介面參考 [Texifier 的 Bundle Manager](https://www.texifier.com/docs/apps/typesetting/typesetters/texpadtex/bundle-management) 的按需取得、相依與空間顯示，以及 [File → New From Template](https://www.texifier.com/docs/apps/workspace/menu-items) 的範本入口。上表為 TeXNova 自己的分類與驗收順序。
