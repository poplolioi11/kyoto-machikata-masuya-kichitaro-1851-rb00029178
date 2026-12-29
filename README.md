# 京都大學附屬圖書館藏《寺請状之事（舛屋吉太郎）》包紙與養春院證書（嘉永四年，RB00029178）

A Kyoto temple certificate for Masuya Kichitarō and its wrapper, 1851 (Kyoto University Main Library, RB00029178)

**v0.2.0 · 曲宸宇 / Chu, Chen-Yu** · [ORCID](https://orcid.org/0009-0003-9738-6914)

嘉永四年九月，京都養春院為租屋者出具寺請狀。包紙下段把戶主和租客的姓名並排寫在一道折痕旁，本紙則先寫街道方位和戶主，再另起一行說明借宅者的身分。本資料集分開轉錄包紙與本紙，保留舛、升等異寫疑點，也記錄責任條款的跨欄讀序及圓印與署名重疊的位置。

A wrapper places the names of a Kyoto landlord and tenant beside a fold. The certificate inside gives the address and landlord first, then identifies the tenant on the next line. This edition of the ninth-month certificate of 1851 follows both surfaces. It records uncertainty about the spelling of the tenant’s name, the continuation of a clause across columns and the location of the circular seal under the temple signature.

## 查讀順序 / Reading the documents

| 影幅 | Document | 館藏定位 |
| --- | --- | --- |
| [p001](https://rmda.kulib.kyoto-u.ac.jp/iiif/RB00029178/canvas/p1) | 包紙 · Wrapper | GB/374/キ1/F-103 |
| [p002](https://rmda.kulib.kyoto-u.ac.jp/iiif/RB00029178/canvas/p2) | 寺請狀 · Certificate | GB/374/キ1/F-103 |

2 幅，20 個轉錄單元，30 筆疑讀，1 筆缺口。此數量按標記計，不能推算字元正確率。

2 image(s), 20 transcription units, 30 uncertainty annotations and 1 gaps. Annotation counts do not measure character accuracy.

以同一組固定影像作兩次互不參照的 AI 讀錄，兩稿分別保存後逐幅對圖，核對欄序、署名、印記，以及兩次讀錄相同但仍可能誤判的字。辨讀使用 Google Gemini 經 Antigravity 執行，整理及圖文查核由 OpenAI Codex 輔助。保留疑讀與缺口，未經人工全文校勘。

Google Gemini via Antigravity produced two independent readings of the same source material. After the readings were frozen, each image was checked against both accounts, including agreements, column order, signatures and seals. OpenAI Codex assisted with verification and editing. Uncertain readings remain explicit. The transcription has not undergone full human collation.

## 檔案 / Files

- `document.json` 依影幅列出欄位、來源、位置及疑讀。Use the column ID and canvas link to locate a reading.
- `text.txt` 保留各層文字。`text-reading.txt` 依讀序顯示文書文字，另層標籤及印記見原字版。引用前請先查 NOTES.md 的逐欄疑讀表。See NOTES.md for the annotated readings before quoting.
- `text.tei.xml` 以 pb、seg 連結影幅和欄號。The TEI and JSON share column identifiers.
- `source-annotations.tsv` 僅列另編碼的原件句讀，無獨立編碼時只留表頭。Seals are separate text units or described in the image notes.
- `NOTES.md`、`METHODS.md`、`RIGHTS.md` 記錄底本、限制和權利。See these files for scope, method and rights.
- `CITATION.cff`、`SHA256SUMS` 提供引用資訊和檔案檢查碼。Cite the version and column. Check the extracted files with `shasum -a 256 -c SHA256SUMS`.

[京都大学附属図書館所蔵 / Source](https://rmda.kulib.kyoto-u.ac.jp/item/rb00029178) · [IIIF](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00029178/manifest.json) · [訂正 / Corrections](https://github.com/poplolioi11/kyoto-machikata-masuya-kichitaro-1851-rb00029178/issues)

訂正請附欄號、影幅與字形依據。For corrections, identify the column, source image and visible evidence.
