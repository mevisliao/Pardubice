# 校園場景資料來源與授權紀錄

本專案的校園骨架優先使用可公開查驗、可記錄授權的資料。Google Maps／Street View 僅作人工觀察，不下載、快取、嵌入或由其影像描摹 3D 模型。

## 目前採用

### OpenStreetMap

- 用途：道路、人行路徑、建築物輪廓、校園設施與地點標籤。
- 授權：Open Database License (ODbL) 1.0。
- 署名：`© OpenStreetMap contributors`。
- 來源：https://www.openstreetmap.org/copyright
- 使用注意：如發布由 OSM 資料形成的衍生資料庫，需依 ODbL 提供相應授權與署名。

### Overture Maps

- 用途：補充建築物與交通資料；每個資料層仍須檢查來源欄位與個別授權。
- 授權：通常為 CDLA Permissive v2；部分來源可能要求 ODbL 或 CC BY 4.0。
- 來源：https://github.com/OvertureMaps/data
- 授權說明：https://docs.overturemaps.org/attribution/

### University of Pardubice 官方資料

- `Pavilon B, Studentská 200`：用於確認 Pavilion B 的正式名稱與地址。
- 校園圖：用於人工核對建築與道路的相對關係，不直接將圖片當作遊戲資產。
- 官方聯絡資料：https://www.upce.cz/kontakty-a-provozni-doba
- 校園地圖：https://www.upce.cz/kde/mapka.html
- 授權狀態：官方資料可作位置核對；若要重新發布校園圖或由其直接製作衍生資產，需另向學校確認許可。

## 建模規則

1. 由 OSM／Overture 取得的向量幾何，保留來源、版本日期與授權。
2. Pavilion B 外觀由本專案自行建模，不匯入 Google 街景影像或模型。
3. 任何無法確認授權的照片、模型、材質或高度資料不進入發布版本。
4. 後續新增資料須在此文件記錄來源、授權、取得日期與用途。
