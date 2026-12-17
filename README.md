# shipping_service
Demo service in microservice architecture

實驗室微服務架構示範中的出貨（Shipping）服務，負責訂單的出貨資料。以 CodeIgniter 4 撰寫，並透過 [`sdpmlab/codeigniter4-roadrunner`](https://github.com/SDPM-lab/Codeigniter4-Roadrunner) 在 RoadRunner 上執行；除一般 REST API 外，也提供分散式交易（DTM）實驗用的 `api/vDtm` 路由。可由 [Anser-Saga-Service-Demo](https://github.com/SDPM-lab/Anser-Saga-Service-Demo) 的 `ComplexCreateOrder` 編排器呼叫。

> **專案狀態**：最後一次提交為 2023-07-17，之後沒有再更新，目前不再維護。

## 技術組成

| 項目 | 內容 |
| --- | --- |
| 框架 | CodeIgniter 4（`codeigniter4/framework` `^4`），PHP `^7.3 \|\| ^8.0` |
| 伺服器 | RoadRunner（`sdpmlab/codeigniter4-roadrunner`，設定檔 `app/.rr.yaml`） |
| 容器 | `shipping-service`（`webdevops/php:8.1`，主機埠 `8085` 對應容器埠 `8080`） |
| 資料庫 | `shipping_DB`（PostgreSQL 11.12，主機埠 `8350`）、`shipping_test_DB`（PostgreSQL 11.12，主機埠 `8351`） |

## 指令

### 設定環境

將 `app/env` 複製為 `app/.env`，並取消 `DATABASE` 區段中 `database.default.*` 的註解，即可連線到 `shipping_DB` 容器。

`shipping-service` 容器啟動時會執行 `./rr serve`。`app/rr`（RoadRunner 執行檔）已在版本庫中，但未設定執行權限，若無法執行請先執行 `chmod +x app/rr`。

### 啟動開發環境

```bash
docker-compose up
```

### 關閉開發環境

```bash
docker-compose down
```

### 初始化安裝依賴（安裝依賴後須重啟容器）

```bash
docker-compose exec shipping-service composer install
docker-compose restart
```

### 遷移資料庫結構到最新

```bash
docker-compose exec shipping-service php spark migrate
```

會建立 `shipping` 與 `history` 資料表。

### 執行資料表資料填充

```bash
docker-compose exec shipping-service php spark db:seed ShippingSeeder
```

### 還原資料庫遷移至最舊

```bash
docker-compose exec shipping-service php spark migrate:refresh
```

### 清除快取

```bash
docker-compose exec shipping-service php spark cache:clear
```

### 執行單元測試

```bash
docker-compose exec shipping-service vendor/bin/phpunit
```

## 可用 API

路由定義於 `app/app/Config/Routes.php`。`api/v1` 路由經過 `UserFilter`，需要以 `X-User-Key` 標頭指定使用者。

### `api/v1`

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| GET | `/api/v1/shipping` | 出貨清單，可帶 `limit`、`offset`、`isDesc` |
| GET | `/api/v1/shipping/{orderKey}` | 以訂單 key 取得出貨資訊 |
| POST | `/api/v1/shipping` | 建立出貨（JSON） |
| PUT | `/api/v1/shipping` | 更新出貨（JSON） |
| DELETE | `/api/v1/shipping/{orderKey}` | 以訂單 key 刪除出貨 |

### `api/vDtm`

供分散式交易實驗使用、全部為 POST 的路由（經過 `UserDtmFilter`）：`shipping/list`、`shipping/show`、`shipping/create`、`shipping/update`、`shipping/delete`。

### Postman

`app/tests/` 內有 `Shipping_in_Anser.postman_collection.json` 與 `Shipping_in_DTM.postman_collection.json`，可匯入 Postman 使用。

## 專案結構

```
app/                       # CodeIgniter 4 專案根目錄（掛載到容器的 /app）
├── app/
│   ├── Config/Routes.php
│   ├── Controllers/v1/    # api/v1
│   ├── Controllers/Dtm/   # api/vDtm
│   ├── Filters/           # UserFilter、UserDtmFilter
│   └── Database/          # Migrations 與 Seeds
├── tests/                 # PHPUnit 測試（v1、vDtm）與 Postman 測試集合
├── .rr.yaml               # RoadRunner 設定
└── rr                     # RoadRunner 執行檔
docker-compose.yml
```

## 授權

`app/LICENSE` 為 CodeIgniter 4 app starter 附帶的 MIT License。
