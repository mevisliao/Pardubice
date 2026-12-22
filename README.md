# Pardubice Campus Explorer

依照 `01_campus_city_scene_plan.md` 建立的第一版 Web 校園探索原型。

目前包含 Dormitory Pavilion B、周邊道路與人行路徑、植栽、路燈、入口，以及一個明確標示為「待盤點」的定位物件；未虛構尚未確認的校園地點。瀏覽器支援 WASD／方向鍵移動、滑鼠旋轉與滾輪縮放。

地圖資料與授權紀錄請參閱 [DATA_SOURCES.md](DATA_SOURCES.md)。

本機預覽：`python -m http.server 8000`，再開啟 `http://localhost:8000`。Three.js 目前由 CDN 載入；正式建模前仍須盤點地點、確認座標與記錄資產授權。
