# Netflix Movies and TV Shows 數據探索與趨勢分析

> **專案摘要**：透過 Python 探索 Netflix 平台收錄的 8,807 部電影與電視節目，解析內容類型比例、主要製作國家分布、近年上架趨勢及分級結構。

 **專案網站**：https://github.com/xuanyu0728/0153B002.netflixs-and-TV-shows
 
 **資料來源**：[Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows)  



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

##  資料預覽（前 3 筆資料）

| show_id | type | title | director | cast | country | date_added | release_year | rating | duration | listed_in | description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `s1` | Movie | Dick Johnson Is Dead | Kirsten Johnson | *NaN* | United States | September 25, 2021 | 2020 | PG-13 | 90 min | Documentaries | As her father nears the end of his life, filmmaker Kirsten Johnson stages his death in inventive and comical ways to help them both face the inevitable. |
| `s2` | TV Show | Blood & Water | *NaN* | Ama Qamata, Khosi Ngema, Gail Mabalane... | South Africa | September 24, 2021 | 2021 | TV-MA | 2 Seasons | International TV Shows, TV Dramas, TV Mysteries | After crossing paths at a party, a Cape Town teen sets out to prove whether a private-school swimming star is her sister who was abducted at birth. |
| `s3` | TV Show | Ganglands | Julien Leclercq | Sami Bouajila, Tracy Gotoas, Samuel Jouy... | *NaN* | September 24, 2021 | 2021 | TV-MA | 1 Season | Crime TV Shows, International TV Shows, TV Action & Adventure | To protect his family from a powerful drug lord, skilled thief Mehdi and his expert team of robbers are pulled into a violent and deadly turf war. |


---

## 3. 資料前處理與分析方法 (Methodology)
使用 Python `pandas` 進行資料清理與特徵工程，並以 `matplotlib` 與 `seaborn` 繪製視覺化圖表：
1. **遺失值處理**：針對 `director`（約 30% 缺失）、`cast`（約 9% 缺失）與 `country` 欄位中的空值填補為 `"Unknown"`，避免刪除大量有效片單紀錄。
2. **時間格式轉換**：將字串格式的 `date_added` 轉換為標準 `datetime` 型別，並萃取出 `year_added`（上架年份）與 `month_added`（上架月份）以觀察平台引進節奏。
3. **多值欄位拆分**：針對包含多個國家的 `country` 欄位與多重標籤的 `listed_in` 欄位，進行字串分割（`split`）與展開（`explode`），以精準統計各國與各類型的實際產量。
4. **片長數值化**：將 `duration` 依照 `Movie`（提取分鐘數）與 `TV Show`（提取季數）分開轉換為整數型態，進行分布統計。
###  資料健檢與基礎統計摘要 ( [test_pandas.ipynb](test_pandas.ipynb) 實測結果)

透過 Python `pandas` 對原始資料集進行結構檢視與缺漏值清理後，整理出以下核心數據摘要：

* **資料筆數變化**：原始資料共 **8,807 筆**，移除 `date_added`（上架日期）缺漏的 10 筆資料後，保留 **8,797 筆**有效時間序列資料進行趨勢分析。
* **缺漏值分布概況**：

| 欄位名稱 | 缺漏筆數 | 處理方式 |
| :--- | :---: | :--- |
| `director`（導演） | 2,634 筆 | 填補為 `"Unknown"`，保留作品紀錄 |
| `cast`（演員陣容） | 825 筆 | 填補為 `"Unknown"`，保留作品紀錄 |
| `country`（製作國家） | 831 筆 | 填補為 `"Unknown"`，統計前十大國家時排除 |
| `date_added`（上架日期） | 10 筆 | 刪除該列，確保年份趨勢統計準確 |
| `rating`（年齡分級） | 4 筆 | 填補為 `"Not Rated"` |

## 片長數值化轉換結果預覽
| Title | Type | Date Added | Year Added | Month Added | Duration (Min / Seasons) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Dick Johnson Is Dead | Movie | 2021-09-25 | 2021 | 9 | **90** (min) |
| Blood & Water | TV Show | 2021-09-24 | 2021 | 9 | **2** (Seasons) |
| Ganglands | TV Show | 2021-09-24 | 2021 | 9 | **1** (Season) |
| Jailbirds New Orleans | TV Show | 2021-09-24 | 2021 | 9 | **1** (Season) |
| Kota Factory | TV Show | 2021-09-24 | 2021 | 9 | **2** (Seasons) |

* **近五年（2017–2021）每年新增作品數量統計**：

| 上架年份 | 新增作品總數 | 趨勢說明 |
| :---: | :---: | :--- |
| **2017** | 1,188 部 | 全球化擴張起飛期 |
| **2018** | 1,649 部 | 持續高速成長 |
| **2019** | **2,016 部** | **歷年上架數量最高峰** |
| **2020** | 1,879 部 | 受疫情影響略微趨緩，仍維持高檔 |
| **2021** | 1,498 部 | 資料收錄至 2021 年 9 月止 |
---

| **1. 電影與影集上架月份分布** | **2. 最熱門前 10 大影片類型** |
| ----- | ----- |
| [![01_content_additions_by_month](images/01_content_additions_by_month.png)](images/01_content_additions_by_month.png) | [![02_top_10_genres](images/02_top_10_genres.png)](images/02_top_10_genres.png) |
| **3. 電影片長（分鐘）分布** | **4. 影集季數分布** |
| [![03_movie_durations_distribution](images/03_movie_durations_distribution.png)](images/03_movie_durations_distribution.png) | [![04_tv_show_seasons_distribution](images/04_tv_show_seasons_distribution.png)](images/04_tv_show_seasons_distribution.png) |uanyu0728/0153B002.netflixs-and-TV-shows/blob/main/images/04_tv_show_seasons_distribution.png) |
---

## 4. 關鍵分析結果與圖表 (Key Findings & Visualizations)

###  發現一：電影佔比高達 70%，但影集比重逐年攀升
在全部 8,807 部作品中，**電影（Movie）佔 70%（6,131 部）**，**電視節目（TV Show）佔 30%（2,676 部）**。雖然電影在總量上仍佔絕對多數，但從近年上架趨勢來看，影集的成長斜率明顯高於電影，顯示平台對長線追劇黏著度的重視。

*圖 1：Netflix 平台電影與電視節目數量及佔比分布*
  ![type_distribution](images/type_distribution.png)
---

###  發現二：2016 年起片庫進入爆發期，2019 年達到新增高峰
觀察 `date_added` 分布，Netflix 在 2015 年以前每年新增作品僅數十至百餘部；自 **2016 年**啟動全球化擴張後，每年上架數量大幅躍升（2016–2020 年間每年均新增超過 1,000 至 2,000 部以上作品），而超過 **80% 的片庫（7,093 部）** 都是 2011 年後發行的近代作品。

*圖 2：2008 至 2021 年 Netflix 每年新增作品數量趨勢*
![yearly_growth](images/yearly_growth.png)
---

###  發現三：美國與印度為前兩大內容來源，分級以成人向（TV-MA）為主
* **國家分布**：**美國（約 32%）** 穩居最大內容產出國，其次為 **印度（約 11%）** 與英國，反映 Netflix 積極深耕南亞市場的策略。
* **內容分級**：前兩大分級為 **`TV-MA`（成人觀眾，約 36%）** 與 **`TV-14`（14 歲以上，約 25%）**，兩者合計超過六成，顯示平台主力受眾鎖定在青少年與成年族群；影集長度則以 **1 季（佔整體作品 20%）** 為大宗。


*圖 3：前十大內容製作國家與年齡分級分布統計*
![country_rating](images/country_rating.png)
---
## 5.我可以解釋的程式碼

### 1. 讀取 CSV 文件

```python
df = pd.read_csv('/content/netflix_titles.csv')
```
這段程式碼讀取 CSV 檔案並將表格儲存在名為 df 的 pandas DataFrame 中。
### 2. 顯示前三筆資料
```python
display(df.head(3))
```
此操作會選取資料集的前 3 筆紀錄並顯示出來。
### 3. 顯示分析圖表
```python
display(Image(filename='/content/type_distribution.png'))
```
這段程式碼會將儲存在 /content/ 路徑下的圖片（例如影片類型分佈圖）直接顯示在 notebook 裡。

---
## 6.我如何使用 GenAI
我請GenAI 解釋如何使用 pandas 讀取 CSV 檔案以及透過 IPython.display 顯示圖片。然後我檢查了程式碼與圖片路徑，確保我能解釋它的功能。

---
## 7.我學到了什麼
我學會如何讀取 CSV 檔案、檢視資料表前幾筆內容、在 notebook 中載入圖片、組織 GitHub 儲存庫以及用自己的語言解釋 Python 程式碼。

---
## 8.筆記本

[開啟 Jupyter Notebook](notebook/netflixs%20and%20TV%20shows.ipynb)

## 9.我的 Colab 筆記本

提交的筆記本可在此處查看：

[打開我的 Jupyter Notebook]((https://colab.research.google.com/drive/1Kbo_An8AP_ojXG9UUNtYFNnxQ9iTSY2-#scrollTo=6sRZGO-zRbv5))

> 請確保 Google 雲端硬碟共用設定設為 *「擁有連結的任何人 → 檢視者」*，以便您的老師可以開啟筆記本。

## 10.專案示範影片

提交的學生程式碼倉庫還應包含一段示範專案的筆記型電腦螢幕錄製影片（MP4 格式）。影片中，請簡單展示 GitHub 的 README 文件，開啟/執行 notebook，解釋圖中的兩張圖，並至少解釋一個程式碼區塊。

範例檔名：`video/project_demo.mp4`
