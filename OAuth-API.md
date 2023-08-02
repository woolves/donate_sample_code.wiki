用於直播主在進行直播前，需至遊戲方進行認證，在進行認證後由回傳的key進行後續的儲值與查詢

## 0. Response Code

Content-Type: application/json

| Code | 說明 |
| ----- | ----- |
| 0 | 正確回傳 |
| -1 | 格式不正確 |
| -2 | 逾時 |
| -3 | 帳號或密碼不正確 |

## 0. OAuth API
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