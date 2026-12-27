# 《傷寒論文字攷》及續篇四冊（伊藤鳳山，千葉大學附屬圖書館亥鼻分館，國書 300054849） / Shōkanron mojikō and Supplement — Philological Notes on the Shanghan lun (1851, 1853)

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25430626)

本版由 AI 參照原圖補校 2 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

伊藤鳳山的《傷寒論文字攷》及續篇以漢文考訂《傷寒論》的字義、篇題與舊注。千葉大學所藏四冊的兩張扉頁分題嘉永四年（1851）與嘉永六年（1853）。例如正篇卷首先討論書題中的「卒病」與「雜病」，可供追索江戶時代醫家如何引用舊籍、辨別異文。

全四冊 165 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

In Shōkanron mojikō and its supplement, Itō Hōzan examines the wording, chapter titles and commentaries of the Shanghan lun. The title leaves of this four-volume Chiba University copy bear the dates 1851 and 1853. The opening discussion of two readings in the title offers evidence for the use of earlier sources in Edo-period medical philology.

All 165 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300054849-shokanron-mojiko/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25429523) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054849) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054849/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054849-shokanron-mojiko)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 正篇上、下冊正文起於 012、047 左面，續篇起於 090、128 左面。檢索篇名可看 007–011 及 086–089 的目錄。跋文見 079–080 及 161–162。
- 003、083 扉頁橫題各自記年。校者兩行小字合列。044 右面與 043 重複，僅記後攝差異。印章、透字及書眉參照 frames.tsv 的幅註。

第 160 幅卷末原刻「傷寒論文字攷卷之下終」，省去「續」字，照錄。第 035 幅右五的字形為厥包角，第 066 幅右三為左魚右臣，第 077 幅右三、右五各有一處口旁字未定，均以 □ 留位。版心兩側互補，印文和版心分記。

The ending at frame 160 omits the character for the supplement. Four unencoded or unresolved readings occupy their own positions in frames 035, 066 and 077. The frame notes describe the visible components.

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點，雙行小註合讀，姓名及引文小字以圓括號保留，正文疑讀照留。○、●、。及頓點保留原書句讀，點形及辨讀可能有別。均照原書，不另加現代句讀。 共 2827 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。小字中的人名和篇名也以圓括號顯示。欄內獨立的甲、乙、丙、丁視為返點，與角形記號（└、┘）一樣只收入逐欄本。細部請核對逐欄本及原圖。

For contents consult 007–011 and 086–089. The four parts begin at 012 L, 047 L, 090 L and 128 L. Compare title leaves 003 and 083. The postscripts appear at 079–080 and 161–162.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 13269 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 77 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 77 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份 AI 讀稿分開保存，再對照原圖逐欄覆核，附校訂紀錄。逐欄本區分訓點、雙行夾注與原書句讀，印記另見幅註。</p><p>Two separate AI readings were checked against the images. A decision log is included. Columns retain reading marks, paired lines of commentary and printed punctuation. Frame notes describe seals.</p>

## Notes

<p>千葉大學藏 72472–72475。正、續篇各分上下兩冊。第 44 幅右面重攝第 43 幅右面，同葉只錄一次。第 160 幅原刻卷尾省「續」字。四處未辨字見第 35、66、77 幅。資料集不含掃描。僅供歷史研究。</p><p>Source DOI 10.20730/300054849, shelfmarks 72472–72475. Each work occupies two volumes. The repeated right side of frame 044 is transcribed at 043 only. The end title of frame 160 omits the supplement designation. Four unresolved characters appear in frames 035, 066 and 077. Scans are excluded. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《傷寒論文字攷》及續篇四冊（伊藤鳳山，千葉大學附屬圖書館亥鼻分館，國書 300054849） / Shōkanron mojikō and Supplement — Philological Notes on the Shanghan lun (1851, 1853)*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300054849-shokanron-mojiko/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054849-shokanron-mojiko/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
