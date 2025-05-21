## 📌 Notification 資料結構

| 欄位          | 類型                      | 說明                                 |
| ----------- | ----------------------- | ---------------------------------- |
| `id`        | number                  | 系統唯一識別碼                            |
| `userId`    | number                  | 接收通知的使用者 ID                        |
| `teamId`    | number \| null          | 所屬團隊 ID，若為個人通知則為 null              |
| `type`      | enum (NotificationType) | 通知類別（如 ACCOUNT\_BOOK、SUBSCRIPTION） |
| `event`     | string                  | 具體事件（如 TRANSFER、CANCEL）            |
| `title`     | string                  | 顯示於通知列表的標題                         |
| `message`   | string                  | 通知簡短內容（可預覽）                        |
| `content`   | JSON                    | 通知詳細內容，依事件自定義結構                    |
| `actionUrl` | string \| null          | 點擊通知後導向的路徑                         |
| `imageUrl`  | string \| null          | 通知圖示來源（如操作者頭像、團隊 Logo）             |
| `read`      | boolean                 | 是否已讀                               |
| `priority`  | number (default: 1)     | 優先等級（1=Normal, 2=High）             |
| `createdAt` | number                  | 建立時間（timestamp）                    |
| `updatedAt` | number                  | 更新時間（timestamp）                    |

---

## 📚 NotificationType 對照表

| Enum 值            | 說明      |
| ----------------- | ------- |
| `GENERAL`         | 一般通知    |
| `INVITATION`      | 註冊、邀請相關 |
| `ACCOUNT_BOOK`    | 帳本相關通知  |
| `INVOICE`         | 發票相關    |
| `CERTIFICATE`     | 憑證相關    |
| `PAYMENT`         | 付款通知    |
| `SUBSCRIPTION`    | 訂閱通知    |
| `TEAM_MEMBER`     | 團隊成員變動  |
| `TEAM_INVITATION` | 團隊邀請通知  |

---

## 🔍 List Notification

### Request

**GET** `/api/rc2/user/:userId/notification`

| 參數名稱 | 類型 | 是否必填 | 說明         |
| ---- | -- | ---- | ---------- |
| 無    |    |      | 取得登入者的所有通知 |

### Response

```json
[
  {
    "id": 1,
    "userId": 101,
    "teamId": 11,
    "type": "ACCOUNT_BOOK",
    "event": "TRANSFER",
    "title": "收到帳本轉移請求",
    "message": "帳本「2024 年報表」轉移請求已由 A 事務所發出，待本團隊處理",
    "content": {
      "ledgerId": 999,
      "ledgerName": "2024 年報表",
      "fromTeamName": "A 事務所",
      "toTeamName": "B 團隊"
    },
    "actionUrl": "/account_book/999",
    "imageUrl": "/team/logo.png",
    "read": false,
    "priority": 1,
    "createdAt": 1715968000,
    "updatedAt": 1715968000
  }
]
```

---

## 📄 Get Notification by ID

### Request

**GET** `/api/rc2/user/:userId/notification/:notificationId`

| 參數名稱 | 類型     | 是否必填 | 說明    |
| ---- | ------ | ---- | ----- |
| `id` | number | ✅    | 通知 ID |

### Response

與 List 中單筆格式相同

---

## ✉️ Mark Notification as Read

### Request

**PATCH** `/api/rc2/user/:userId/notification/:notificationId/read`

| 參數名稱 | 類型     | 是否必填 | 說明    |
| ---- | ------ | ---- | ----- |
| `id` | number | ✅    | 通知 ID |

### Response

```json
{
  "count": 1
}
```

---

## 🧰 補充：通知建立時使用的欄位範例（由後端觸發）

```ts
await createNotificationsBulk({
  userEmailMap: [
    { userId: 101, email: 'admin@example.com' },
    { userId: 102, email: 'owner@example.com' },
  ],
  teamId: 11,
  type: 'ACCOUNT_BOOK',
  event: 'TRANSFER',
  title: '收到帳本轉移請求',
  message: '帳本「2024 年報表」轉移請求已由 A 事務所發出，待本團隊處理',
  content: {
    ledgerId: 999,
    ledgerName: '2024 年報表',
    fromTeamName: 'A 事務所',
    toTeamName: 'B 團隊',
  },
  actionUrl: '/account_book/999',
  imageUrl: '/team/logo.png',
  pushPusher: true,
  sendEmail: true,
});
```

---

## 🛡️ 權限控制

* 僅允許登入者查詢/標記自己的通知（`userId === session.userId`）
* 管理員無法查看其他成員通知
* 僅通知接收者可存取該筆通知內容（即使是團隊 OWNER 也無法跨用戶查詢）