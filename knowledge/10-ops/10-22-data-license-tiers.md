---
id: 10-22
title: 資料授權分級決定能放到哪裡：未標示或不允許公開的資料先不公開，向權利人確認
topic: 10-ops
kind: decision
scope: public
evidence: Implemented
stacks: [any]
tags: [授權, 政府資料開放授權條款, CC BY, ODbL, 未標示授權, 僅供瀏覽, 商業 API 條款, 個資, 衍生資料, HOLD]
---

## 原則
每份資料上線前先判斷授權分級，分級決定它能進公開 CDN、只能展示不能下載，還是不能公開。授權不明確或不允許公開的資料先不公開，也不要靠「藏起來的網址」，向權利人確認可公開後再上線。

## 症狀
- 來源頁寫「僅供瀏覽」或重利用條件未確認的資料，被放進公開目錄，任何人可直接下載原始檔。
- 衍生圖層的授權只寫了其中一個輸入的條件。

## 原因
- 授權條件分散在各來源頁，上線流程沒有統一欄位與關卡。

## 解法
1. **先分級**（以來源頁與條款原文為準，下表不是法律意見）：

| 種類 | 公開展示 | 下載／二次散布 | 要做什麼 |
|---|---|---|---|
| 政府資料開放授權條款第 1 版 | 可 | 可（含改作、再轉授權） | 依條款附件標示來源；官方說明與 CC BY 4.0 相容 |
| CC BY | 可 | 可 | 標示作者、來源、授權、是否修改 |
| CC BY-SA | 可 | 可，衍生品須同條款 | 標示並以相同條款釋出衍生品 |
| CC BY-NC | 非商業站可 | 限非商業 | 站台是否算商業不確定就當 HOLD |
| ODbL（OSM，見 [02-03](../02-basemaps/02-03-osm-data-license-vs-tile-policy.md)） | 可 | 可，衍生資料庫 share-alike | 標示「© OpenStreetMap contributors」 |
| 來源頁未標示 | 先不公開（見解法 2） | 未知 | 來源卡標「授權待確認」、留原始連結，向權利人確認 |
| 明示僅供瀏覽、不得重製、不得下載，或重利用條件未確認 | 不得放進公開檔案 | 否 | HOLD，向權利人確認 |
| 商業 API 條款（地點與地理編碼 [16-05](../16-spatial-analysis/16-05-geocoding-precision-and-routing.md)） | 依該服務條款 | 常禁止快取、另存、散布 | 只即時呼叫、不入庫；入庫前讀條款 |
| 含個資的開放資料（[07-14](../07-performance/07-14-open-data-pii-column-exclusion.md)） | 去除個資欄後 | 去除個資欄後 | 入庫時拿掉欄位 |
| 公司內部或客戶營運資料 | 否 | 否 | 不進任何發布管道，先問資料擁有者 |

衍生資料繼承**所有輸入中最嚴格**的條件；任一輸入是 HOLD，衍生品就是 HOLD。

2. **未標示授權先當不可公開**：來源卡標「授權待確認」、保留原始連結與取得日期，向權利人確認可公開後再上線。

## 怎麼偵測
- 通用：公開目錄或 CDN 同步清單出現授權欄為 HOLD 或未確認的檔案；來源卡缺授權欄。
- 搜尋：授權欄為 `HOLD|UNCONFIRMED` 的資料集，檔名出現在公開上傳清單內（any）。

## 出處
- 政府資料開放授權條款第 1 版（含第二條授權範圍、第三條標示、第四條與 CC BY 4.0 相容）：https://data.gov.tw/license ；ODbL 見 [02-03](../02-basemaps/02-03-osm-data-license-vs-tile-policy.md)。
- 相關卡：[02-03](../02-basemaps/02-03-osm-data-license-vs-tile-policy.md)、[07-14](../07-performance/07-14-open-data-pii-column-exclusion.md)、[10-03](10-03-pmtiles-range-cdn-cors.md)、[10-04](10-04-public-token-vs-secret.md)、[16-05](../16-spatial-analysis/16-05-geocoding-precision-and-routing.md)。
