# 🎬 Netflix Movies and TV Shows 數據探索與趨勢分析

> **專案摘要**：透過 Python 探索 Netflix 平台收錄的 8,807 部電影與電視節目，解析內容類型比例、主要製作國家分布、近年上架趨勢及分級結構。

🔗 **專案網站**：https://github.com/xuanyu0728/0153B002.netflixs-and-TV-shows
📊 **資料來源**：[Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows)  


---

## 1. 專案背景與目標 (Project Overview)
隨著串流影音平台競爭加劇，Netflix 的內容庫策略不斷演變。本專案針對截止至 2021 年 9 月的 Netflix 公開片單數據進行探索性資料分析（EDA），旨在回答以下四個核心問題：
1. **內容類型比例**：Netflix 平台上的電影（Movie）與電視節目（TV Show）各自佔多少比例？近年是否更偏向投資影集？
2. **全球內容版圖**：哪些國家是 Netflix 最大的內容供應來源？（例如美國、印度等主要市場的佔比差異）
3. **上架與發行趨勢**：平台每年的新增片量在何時出現爆發性成長？
4. **受眾與分級定位**：平台上哪種年齡分級（如 `TV-MA`、`TV-14`）的內容最多？

---

## 2. 資料來源與欄位說明 (Dataset)
* **資料來源**：由 Shivam Bansal 整理並發布於 [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)（CC0 授權）。
* **資料規模**：共計 **8,807 筆**不重複作品資料、**12 個**欄位，收錄上架時間涵蓋 **2008 年至 2021 年 9 月**（原始發行年份橫跨 1925 年至 2021 年）。

| 欄位名稱 | 資料型態 | 說明 |
| :--- | :--- | :--- |
| `show_id` | String | 每部作品的唯一識別碼（`s1` ~ `s8807`） |
| `type` | String | 作品類型：`Movie`（電影）或 `TV Show`（電視節目） |
| `title` | String | 電影或電視節目的名稱 |
| `director` | String | 導演姓名（約有 30% 遺失值） |
| `cast` | String | 參與演出的主要演員名單（約有 9% 遺失值） |
| `country` | String | 作品的製作國家或地區 |
| `date_added` | Datetime | 作品正式上架至 Netflix 的日期 |
| `release_year` | Integer | 作品實際首映或發行的年份 |
| `rating` | String | 電視或電影分級（如 `TV-MA`、`TV-14`、`PG-13`） |
| `duration` | String | 總片長（電影以分鐘 `min` 計算，影集以季數 `Seasons` 計算） |
| `listed_in` | String | 作品所屬的類型標籤（如 Dramas、Comedies、Documentaries） |
| `description` | String | 作品劇情簡介 |

## 🔍 資料預覽（前 3 筆資料）

| show_id | type | title | director | cast | country | date_added | release_year | rating | duration | listed_in | description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `s1` | Movie | Dick Johnson Is Dead | Kirsten Johnson | *NaN* | United States | September 25, 2021 | 2020 | PG-13 | 90 min | Documentaries | As her father nears the end of his life, filmmaker Kirsten Johnson stages his death in inventive and comical ways to help them both face the inevitable. |
| `s2` | TV Show | Blood & Water | *NaN* | Ama Qamata, Khosi Ngema, Gail Mabalane... | South Africa | September 24, 2021 | 2021 | TV-MA | 2 Seasons | International TV Shows, TV Dramas, TV Mysteries | After crossing paths at a party, a Cape Town teen sets out to prove whether a private-school swimming star is her sister who was abducted at birth. |
| `s3` | TV Show | Ganglands | Julien Leclercq | Sami Bouajila, Tracy Gotoas, Samuel Jouy... | *NaN* | September 24, 2021 | 2021 | TV-MA | 1 Season | Crime TV Shows, International TV Shows, TV Action & Adventure | To protect his family from a powerful drug lord, skilled thief Mehdi and his expert team of robbers are pulled into a violent and deadly turf war. |


---

## 3. 資料前處理與分析方法 (Methodology)
使用 [Python](test_pandas.py) `pandas` 進行資料清理與特徵工程，並以 `matplotlib` 與 `seaborn` 繪製視覺化圖表：
1. **遺失值處理**：針對 `director`（約 30% 缺失）、`cast`（約 9% 缺失）與 `country` 欄位中的空值填補為 `"Unknown"`，避免刪除大量有效片單紀錄。
2. **時間格式轉換**：將字串格式的 `date_added` 轉換為標準 `datetime` 型別，並萃取出 `year_added`（上架年份）與 `month_added`（上架月份）以觀察平台引進節奏。
3. **多值欄位拆分**：針對包含多個國家的 `country` 欄位與多重標籤的 `listed_in` 欄位，進行字串分割（`split`）與展開（`explode`），以精準統計各國與各類型的實際產量。
4. **片長數值化**：將 `duration` 依照 `Movie`（提取分鐘數）與 `TV Show`（提取季數）分開轉換為整數型態，進行分布統計。

