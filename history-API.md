用於系統查詢遊戲商的歷史訂單，在發生儲值後的3秒後(response time)方可查詢

## 0. Response Code

Content-Type: application/json

| Code | 說明 |
| ----- | ----- |
| 0 | 正確回傳 |
| -1 | 格式不正確 |
| -2 | 逾時 |
| -3 | 訂單不存在 |
| -4 | 訂單處理未完成 |

## 1. OAuth API
#### *URL*
```
[GET] /game/login/url
```

#### *REQUEST:*

| 參數名稱 | 資料型態 | 必填 | 說明 |
| ----- | ----- | ----- |----- |
| user_id | integer | YES | 直播主ID |
| request_sn | string | YES | 請求SN |
| datetime | integer | YES | unix time，5分鐘內驗證完成有效 |

#### *RESPONSE:*

Content-Type: application/json

- body

| 參數名稱 | 資料型態 | 說明 |
| ----- | ----- | ----- |
| code | int | <li>1: 成功</li><li>-1: 錯誤</li><li>-2: 群組url名稱不存在</li> |
| key | string | 授權key，用於後續API交互，生成後3小時內有效，有儲值行為會自動延長時間 |
| datetime | integer | YES | unix time，5分鐘內驗證完成有效 |