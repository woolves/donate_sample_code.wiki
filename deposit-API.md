用於粉絲在掃描QRcode後，系統對於遊戲商進行儲值的動作，使用OAuth API產生的key進行一系列的操作流程

## 0. Response Code

Content-Type: application/json

| Code | 說明 |
| ----- | ----- |
| 0 | 正確回傳 |
| -1 | 格式不正確 |
| -2 | key逾時 |
| -3 | 查無此品項 |

## 1. Deposit API
#### *URL*
```
[GET] /game/deposit/url
```

#### *REQUEST:*

| 參數名稱 | 資料型態 | 必填 | 說明 |
| ----- | ----- | ----- |----- |
| key | integer | YES | oauth得到的key |
| translate_id | string | YES | 請求SN |
| item_id | integer | YES | 儲值品項 |
| datetime | integer | YES | unix time，5分鐘內驗證完成有效 |

#### *RESPONSE:*

Content-Type: application/json

- body

| 參數名稱 | 資料型態 | 說明 |
| ----- | ----- | ----- |
| code | integer |  |
| expire_at | integer | oauth key逾時的時間 |
| datetime | integer | unix time |