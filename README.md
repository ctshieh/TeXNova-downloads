# TeXNova Downloads

TeXNova 的公開下載目錄和套件散布來源。GitHub Releases 存放核准發行的程式和套件。目前索引為空，未提供 Alpha 6 安裝檔或可下載套件。

[套件分類與發行路線](BUNDLE-ROADMAP.zh-Hant.md)記錄各類的驗收與公開進度。

## 套件索引

catalog.json 以獨立識別碼與發行序號記錄桌面程式及各 bundle。每項列出預覽路徑或適用引擎、最低程式發行序號、平台、發行通道、實際資產檔名、位元組大小、SHA-256，以及逐一列出的內含套件、版本、來源網址和授權。

- 分類包含桌面程式、編譯引擎、數學、STEM、繪圖、書目、繁中／CJK、B 路徑轉換字型、C 路徑原始字型和範本。
- B、C 字型分開散布。公開前核對來源、原檔 SHA-256、轉換後的內容與授權。B 須確認檔案內部使用的字型名，C 類的原始 TTF 保留下載時的檔名、大小寫及內容。
- 安裝包核對 Qt／PDFium 等內附元件通知與授權，Windows、macOS 依各自實機驗收結果發布。

## 索引格式與簽章

Entry fields: id, kind (app or bundle), category, name, version, revision (increasing integer per component), channel, platform, engines, minAppRevision, description, tag, fileName, bytes, sha256, and contents. Each item in contents has name, version, license and sourceUrl (HTTPS). B and C font entries also include sourceSha256 and fontName.

Use B and C for the corresponding NovaTeX preview paths. Engines may also list LaTeX, pdfLaTeX, XeLaTeX and LuaLaTeX. Only platform-independent bundles use platform any.

The desktop verifies a detached RSA-3072 or stronger SHA-256 PKCS#1 v1.5 signature in catalog.json.sig (Base64) over the exact catalog.json bytes. Trusted public keys are pinned in the desktop build as Base64 DER SubjectPublicKeyInfo. The private release key stays outside this repository. Any nonempty catalog requires a valid signature. Downloaded assets must also match the listed size and SHA-256.

## Release procedure

1. Build and test the artifact. Verify redistribution terms and include notices in the asset. Record the component inventory and asset hashes.
2. Publish only approved artifacts to a versioned GitHub Release. Use new tags and asset names for new revisions. Keep previous release assets available.
3. Add the entries and their detached signature to main together. Read back the public catalog and verify a download through the native app.
4. The update menu downloads and verifies files for manual installation. A failed download leaves the previous local version and offline resources available.
