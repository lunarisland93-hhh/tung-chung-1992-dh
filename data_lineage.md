# 東涌七村互動地圖資料血緣與核實狀態說明（Data Lineage）

本文件說明 `15_gis_and_frontend_data/` 內各檔案欄位的資料來源、人工核實狀態與使用限制。

## 一、資料來源對照表

| 輸出檔案 | 對應欄位 | 來源檔案 | 人工核實狀態 |
| :--- | :--- | :--- | :--- |
| `villages_coordinates_final.csv` | `village_id`, `village_name_zh/en`, `latitude_wgs84`, `longitude_wgs84` | 村落主表與街道底圖人工校正 WGS84 座標 | 全部 7 條村已完成校正並標記 `human_verified` |
| `villages.geojson` | `FeatureCollection` (`features: 7`) | 僅讀取 `verification_status = human_verified` 列 | 目前 7 筆可定位點（SLP, HLP, HKW, SHLP, MJC, SMJ, LJT） |
| `landmarks.geojson` | `FeatureCollection` (`features: 14`) | 空間線索與使用者人工校正 WGS84 座標 | 收錄 10 處人文地標與 4 處「村民住宅」（鄭滿洪家、李老太家、何福林家、戴先生家），並串接口述受訪者與親屬關係 |
| `unmapped_villages.csv` | `village_id`, `interviewee_ids`, `quote_ids`, `spatial_clues_available` | `14_interviewee_index/interviewees.csv` + 空間線索 | 全部 7 條村已完成定位，目前為 0 筆未定位 |
| `village_analysis.json` | `interviewees`, `quotes`, `top_terms`, `collocates`, `voyant_url`, `vosviewer_url` | `14_interviewee_index/` + `07_voyant_structured/` + `13_vosviewer_networks_v3/` | 文本、受訪者、Voyant 連結及 7 村 WGS84 座標均已串接；VOSviewer Online 待上傳公開網址 |
| `index.html` | 互動地圖、1982 歷史底圖、右側口述原文閱讀面板 | 整合 `villages.geojson`、`landmarks.geojson`、`T03D02_完整轉錄.txt` | 已串接村民住宅與大村莊之受訪者口述原文、親屬關係及無門牌受訪者（如何金娣）村級定位 |

## 二、嚴格資料限制
1. **零虛構座標**：只有 `human_verified` WGS84 經緯度才會寫入 `villages.geojson` 與 `landmarks.geojson`。未知門牌之受訪者（如上嶺皮何金娣、受訪者 A）維持「村級定位（village-level）」，不虛構住宅點位。
2. **未定位資料保留原則**：所有未標註住宅的受訪者皆完整保留於村落彈窗與右側原文閱讀面板中，確保故事不被遺漏。
3. **文字探勘限制**：詞頻與共現強度不得直接推論為因果關係、真實社會網絡強度或地理距離。
