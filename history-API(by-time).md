用於系統查詢遊戲商的歷史訂單，在發生儲值後的3秒後(response time)方可查詢，查詢時間區段不可大於24小時

## 0. Response Code

Content-Type: application/json

| Code | 說明 |
| ----- | ----- |
| 0 | 訂單完成 |
| -1 | 格式不正確 |
| -2 | 逾時 |
| -3 | 訂單處理中 |
| -4 | 時間不正確 |

## 1. OAuth API
#### *URL*
```
[GET] /deposit/history/url
```

#### *REQUEST:*

| 參數名稱 | 資料型態 | 必填 | 說明 |
| ----- | ----- | ----- |----- |
| start_at | integer | YES | 開時查詢的時間 |
| end_at | integer | YES | 結束查詢的時間 |
| time | integer | YES | unix time |

#### *RESPONSE:*

Content-Type: application/json

- body array

| 參數名稱 | 資料型態 | 說明 |
| ----- | ----- | ----- |
| code | integer |  |
| translate_id | string | 儲值ID |
| currency | string | twd: 台幣; usd: 美金 |
| credit | decimal(10,2) | 儲值金額 |
| deposit_time | string | unix time，儲值時間 |
| time | integer | YES | unix time，5分鐘內驗證完成有效 |