
# 📘 API 文件總覽

| 區塊                   | 版本  | 說明              |
| -------------------- | --- | --------------- |
| Notification 通知      | rc2 | 通知列表、已讀、單筆查詢    |
| Account Book 移轉      | v2  | 請求／取消／接受／拒絕帳本移轉 |
| Team Invitation 團隊邀請 | v2  | 接受／拒絕邀請         |
| Invoice 憑證          | rc2  | 憑證列表、新增、更新、刪除         |

---

## 📂 rc2 - Notification API

### 🔍 取得通知列表

**GET** `/api/rc2/user/:userId/notification`

| 參數名稱   | 類型     | 是否必填 | 說明     |
| ------ | ------ | ---- | ------ |
| userId | number | ✅    | 使用者 ID |

#### #### Response

| 欄位名稱      | 類型                | 說明                 |
| --------- | ----------------- | ------------------ |
| id        | number            | 通知 ID              |
| userId    | number            | 所屬使用者 ID           |
| teamId    | number \| null    | 所屬團隊 ID（若有）        |
| type      | NotificationType  | 通知主分類（如帳本、邀請）      |
| event     | NotificationEvent | 通知事件類型（如 TRANSFER） |
| title     | string            | 通知標題               |
| message   | string            | 通知主訊息內容            |
| content   | object            | 通知內容資料（key-value）  |
| actionUrl | string \| null    | 點擊通知導向的連結 URL      |
| imageUrl  | string \| null    | 圖示 URL             |
| read      | boolean           | 是否已讀               |
| priority  | number            | 優先排序數字             |
| createdAt | number            | 建立時間（timestamp）    |
| updatedAt | number            | 更新時間（timestamp）    |
| deletedAt | number \| null    | 刪除時間（timestamp）    |

##### 範例回傳值

```json
[
  {
    "id": 1001,
    "userId": 88,
    "teamId": 1,
    "type": "ACCOUNT_BOOK",
    "event": "TRANSFER",
    "title": "帳本轉移請求",
    "message": "XXX 團隊已請求將帳本移轉給你",
    "content": {
      "fromTeam": "XXX 團隊",
      "toTeam": "你的團隊"
    },
    "actionUrl": "https://example.com/account-book-transfer",
    "imageUrl": null,
    "read": false,
    "priority": 1,
    "createdAt": 1718000000,
    "updatedAt": 1718000000,
    "deletedAt": null
  }
]
```

---

### 取得通知詳細資料

**GET** `/api/rc2/user/:userId/notification/:notificationId`

| 參數名稱           | 類型     | 是否必填 | 說明     |
| -------------- | ------ | ---- | ------ |
| userId         | number | ✅    | 使用者 ID |
| notificationId | number | ✅    | 通知 ID  |

#### Response

| 欄位名稱      | 類型                | 說明                 |
| --------- | ----------------- | ------------------ |
| id        | number            | 通知 ID              |
| userId    | number            | 所屬使用者 ID           |
| teamId    | number \| null    | 所屬團隊 ID（若有）        |
| type      | NotificationType  | 通知主分類（如帳本、邀請）      |
| event     | NotificationEvent | 通知事件類型（如 TRANSFER） |
| title     | string            | 通知標題               |
| message   | string            | 通知主訊息內容            |
| content   | object            | 通知內容資料（key-value）  |
| actionUrl | string \| null    | 點擊通知導向的連結 URL      |
| imageUrl  | string \| null    | 圖示 URL             |
| read      | boolean           | 是否已讀               |
| priority  | number            | 優先排序數字             |
| createdAt | number            | 建立時間（timestamp）    |
| updatedAt | number            | 更新時間（timestamp）    |
| deletedAt | number \| null    | 刪除時間（timestamp）    |

##### 範例回傳值

```json
{
  "id": 1002,
  "userId": 88,
  "teamId": 2,
  "type": "INVITATION",
  "event": "INVITED",
  "title": "你已被邀請加入團隊",
  "message": "XXX 團隊邀請你加入",
  "content": {
    "teamName": "XXX 團隊"
  },
  "actionUrl": "https://example.com/team-invitation",
  "imageUrl": null,
  "read": true,
  "priority": 2,
  "createdAt": 1718200000,
  "updatedAt": 1718200000,
  "deletedAt": null
}
```

---

### 標記通知為已讀

**GET** `/api/rc2/user/:userId/notification/:notificationId/read`

| 參數名稱           | 類型     | 是否必填 | 說明     |
| -------------- | ------ | ---- | ------ |
| userId         | number | ✅    | 使用者 ID |
| notificationId | number | ✅    | 通知 ID  |

#### Response

| 欄位名稱  | 類型     | 說明     |
| ----- | ------ | ------ |
| count | number | 成功更新筆數 |

##### 範例回傳值

```json
{
  "count": 1
}
```

---

## 📂 v2 - Account Book API

### 請求帳本移轉

**POST** `/api/v2/account_book/:accountBookId/transfer`

| 參數名稱          | 類型     | 是否必填 | 說明    |
| ------------- | ------ | ---- | ----- |
| accountBookId | number | ✅    | 帳本 ID |

**Body**

```json
{
  "fromTeamId": 1,
  "toTeamId": 2
}
```

#### Response

| 欄位名稱          | 類型             | 說明                |
| ------------- | -------------- | ----------------- |
| accountBookId | number         | 帳本 ID             |
| fromTeamId    | number         | 來源團隊 ID           |
| toTeamId      | number         | 目標團隊 ID           |
| status        | TransferStatus | 轉移狀態              |
| transferredAt | number \| null | 完成轉移時間（timestamp） |

##### 範例回傳值

```json
{
  "accountBookId": 10,
  "fromTeamId": 1,
  "toTeamId": 2,
  "status": "PENDING",
  "transferredAt": null
}
```

---

### 取消帳本移轉請求

**POST** `/api/v2/account_book/:accountBookId/cancel`

| 參數名稱          | 類型     | 是否必填 | 說明    |
| ------------- | ------ | ---- | ----- |
| accountBookId | number | ✅    | 帳本 ID |

Body 為 `null`

#### Response

| 欄位名稱          | 類型             | 說明                |
| ------------- | -------------- | ----------------- |
| accountBookId | number         | 帳本 ID             |
| fromTeamId    | number         | 來源團隊 ID           |
| toTeamId      | number         | 目標團隊 ID           |
| status        | TransferStatus | 轉移狀態              |
| transferredAt | number \| null | 完成轉移時間（timestamp） |

##### 範例回傳值

```json
{
  "accountBookId": 10,
  "fromTeamId": 1,
  "toTeamId": 2,
  "status": "CANCELED",
  "transferredAt": null
}
```

---

### 接受帳本移轉請求

**POST** `/api/v2/account_book/:accountBookId/accept`

| 參數名稱          | 類型     | 是否必填 | 說明    |
| ------------- | ------ | ---- | ----- |
| accountBookId | number | ✅    | 帳本 ID |

Body 為 `null`

#### Response

| 欄位名稱          | 類型             | 說明                |
| ------------- | -------------- | ----------------- |
| accountBookId | number         | 帳本 ID             |
| fromTeamId    | number         | 來源團隊 ID           |
| toTeamId      | number         | 目標團隊 ID           |
| status        | TransferStatus | 轉移狀態              |
| transferredAt | number \| null | 完成轉移時間（timestamp） |

##### 範例回傳值

```json
{
  "accountBookId": 10,
  "fromTeamId": 1,
  "toTeamId": 2,
  "status": "COMPLETED",
  "transferredAt": 1718800000
}
```

---

### 拒絕帳本移轉請求

**POST** `/api/v2/account_book/:accountBookId/decline`

| 參數名稱          | 類型     | 是否必填 | 說明    |
| ------------- | ------ | ---- | ----- |
| accountBookId | number | ✅    | 帳本 ID |

Body 為 `null`

#### Response

| 欄位名稱          | 類型             | 說明                |
| ------------- | -------------- | ----------------- |
| accountBookId | number         | 帳本 ID             |
| fromTeamId    | number         | 來源團隊 ID           |
| toTeamId      | number         | 目標團隊 ID           |
| status        | TransferStatus | 轉移狀態              |
| transferredAt | number \| null | 完成轉移時間（timestamp） |

##### 範例回傳值

```json
{
  "accountBookId": 10,
  "fromTeamId": 1,
  "toTeamId": 2,
  "status": "DECLINED",
  "transferredAt": null
}
```

---

## 📂 v2 - Team Invitation API

### ✅ 接受團隊邀請

**POST** `/api/v2/team/:teamId/invitation/accept`

Body 為 `null`

#### Response

```json
{
  "teamId": 1,
  "userId": 99,
  "role": "MEMBER",
  "status": "IN_TEAM"
}
```

---

### 🚫 拒絕團隊邀請

**POST** `/api/v2/team/:teamId/invitation/decline`

Body 為 `null`

#### Response

```json
{
  "teamId": 1,
  "userId": 99,
  "role": "MEMBER",
  "status": "NOT_IN_TEAM"
}
```

---

## 📚 Enum 對照表

### 🧾 NotificationType

| Enum 值        | 說明       |
| ------------- | -------- |
| GENERAL       | 一般通知     |
| INVITATION    | 團隊邀請通知   |
| ACCOUNT\_BOOK | 帳本相關通知   |
| INVOICE       | 發票相關通知   |
| CERTIFICATE   | 憑證相關通知   |
| PAYMENT       | 付款相關通知   |
| SUBSCRIPTION  | 訂閱通知     |
| TEAM\_MEMBER  | 團隊成員異動通知 |

### 📌 NotificationEvent

| Enum 值    | 說明   |
| --------- | ---- |
| TRANSFER  | 帳本移轉 |
| UPDATED   | 已更新  |
| EXPIRED   | 已過期  |
| REVIEWED  | 審核完畢 |
| REJECTED  | 已拒絕  |
| APPROVED  | 已核准  |
| RENEWED   | 已續訂  |
| CANCELLED | 已取消  |
| COMPLETED | 已完成  |
| DELETED   | 已刪除  |
| INVITED   | 已邀請  |

### 🧑‍🤝‍🧑 TeamRole

| Enum 值 | 說明  |
| ------ | --- |
| OWNER  | 擁有者 |
| ADMIN  | 管理者 |
| EDITOR | 可編輯 |
| VIEWER | 僅檢視 |

### 🔁 LeaveStatus

| Enum 值        | 說明    |
| ------------- | ----- |
| IN\_TEAM      | 在團隊中  |
| NOT\_IN\_TEAM | 不在團隊中 |

### 🔄 TransferStatus

| Enum 值    | 說明  |
| --------- | --- |
| PENDING   | 請求中 |
| COMPLETED | 完成  |
| CANCELED  | 已取消 |
| DECLINED  | 被拒絕 |
| FAILED    | 失敗  |

### 📦 PlanType

| Enum 值       | 說明  |
| ------------ | --- |
| TRIAL        | 試用版 |
| BEGINNER     | 初階版 |
| PROFESSIONAL | 專業版 |
| ENTERPRISE   | 企業版 |

## 📋 Invoice RC2 條件欄位對照表

---

### ✅ 共通必填欄位（Input / Output 共用）

以下欄位無論憑證方向為 `INPUT` 或 `OUTPUT`，皆為必要欄位：

| 欄位名稱           | 說明    |
| -------------- | ----- |
| `type`         | 憑證類型  |
| `issuedDate`   | 開立日期  |
| `no`           | 發票號碼  |
| `currencyCode` | 幣別    |
| `taxType`      | 稅別    |
| `netAmount`    | 未稅金額  |
| `taxAmount`    | 稅額    |
| `totalAmount`  | 含稅總金額 |

---

### 📥 Input 類型條件必填欄位

| 憑證類型 (`InvoiceType`) | 額外必填欄位                                         |
| ------------------------ | ---------------------------------------------- |
| `INPUT_21`               | `deductionType`, `salesName`                   |
| `INPUT_22`               | `deductionType`, `salesName`                   |
| `INPUT_23`               | `deductionType`, `salesName`                   |
| `INPUT_24`               | `deductionType`, `salesName`                   |
| `INPUT_25`               | `deductionType`, `salesName`, `isSharedAmount` |
| `INPUT_26`               | `deductionType`, `salesName`                   |
| `INPUT_27`               | `deductionType`, `salesName`                   |
| `INPUT_28`               | `deductionType`                                |
| `INPUT_29`               | `deductionType`                                |

> 🔸 註：`salesIdNumber` 並非 `isInvoiceRC2Complete` 的條件，但實務上可能需填。

---

### 📤 Output 類型條件必填欄位

| 憑證類型 (`InvoiceType`) | 額外必填欄位      |
| ------------------------ | ----------- |
| `OUTPUT_31`              | `buyerName` |
| `OUTPUT_32`              | `buyerName` |
| `OUTPUT_35`              | `buyerName` |
| `OUTPUT_36`              | `buyerName` |

> 🔸 註：`buyerIdNumber` 和 `isReturnOrAllowance` 雖存在於欄位結構中，但非必要。

---

## 📚 InvoiceType Enum 對照表

| Enum 值（`InvoiceType`） | 類型方向   | 中文說明          |
| ------------------------- | ------ | ------------- |
| `INPUT_21`                | Input  | 進項：統一發票（三聯式）  |
| `INPUT_22`                | Input  | 進項：統一發票（電子發票） |
| `INPUT_23`                | Input  | 進項：收據         |
| `INPUT_24`                | Input  | 進項：海關完稅憑證     |
| `INPUT_25`                | Input  | 進項：費用憑證（共享金額） |
| `INPUT_26`                | Input  | 進項：費用憑證（非共享）  |
| `INPUT_27`                | Input  | 進項：扣繳憑單       |
| `INPUT_28`                | Input  | 進項：信用卡簽單      |
| `INPUT_29`                | Input  | 進項：其他憑證       |
| `OUTPUT_31`               | Output | 銷項：統一發票（三聯式）  |
| `OUTPUT_32`               | Output | 銷項：統一發票（電子發票） |
| `OUTPUT_35`               | Output | 銷項：收據         |
| `OUTPUT_36`               | Output | 銷項：其他憑證       |

## 🔍 List Invoice RC2 (Input)

### Request

**GET** `api/rc2/account_book/:accountBookId/invoice/input`

| 參數名稱            | 類型      | 說明              | 是否必填 | 範例                                         |
| --------------- | ------- | --------------- | ---- | ------------------------------------------ |
| `page`          | number  | 分頁頁碼（從 1 開始）    | 否    | 1                                          |
| `pageSize`      | number  | 每頁筆數            | 否    | 20                                         |
| `startDate`     | number  | 起始時間（timestamp） | 否    | 1714761600                                 |
| `endDate`       | number  | 結束時間（timestamp） | 否    | 1717349999                                 |
| `searchQuery`   | string  | 關鍵字搜尋           | 否    | INV-001                                    |
| `sortOption`    | object  | 排序條件（欄位與順序）     | 否    | `{ sortBy: 'createAt', sortOrder: 'asc' }` |
| `accountBookId` | number  | 所屬帳簿 ID         | ✅    | 123                                        |
| `isDeleted`     | boolean | 是否已刪除           | 否    | false                                      |
| `tab`           | enum    | 分頁篩選（有憑證或無憑證）   | 否    | `WITH_VOUCHER`                             |
| `type`          | enum    | 憑證類型            | 否    | `INPUT_21`                                 |

### Response

```json
{
  "data": [
    {
      "id": 1001,
      "accountBookId": 123,
      "fileId": 2002,
      "uploaderId": 99,
      "direction": "INPUT",
      "type": "INPUT_21",
      "issuedDate": 1714800000,
      "no": "INV-001",
      "currencyCode": "TWD",
      "taxType": "TAXABLE",
      "netAmount": 1000,
      "taxAmount": 50,
      "totalAmount": 1050,
      "isGenerated": false,
      "createdAt": 1714800100,
      "updatedAt": 1714800150,
      "deletedAt": null,
      "deductionType": "DEDUCTIBLE_PURCHASE_AND_EXPENSE",
      "salesName": "供應商 A"
    }
  ],
  "page": 1,
  "totalPages": 3,
  "totalCount": 50,
  "pageSize": 20,
  "hasNextPage": true,
  "hasPreviousPage": false,
  "sort": [
    {
      "sortBy": "createAt",
      "sortOrder": "desc"
    }
  ]
}
```

---

## 📄 Get Invoice RC2 (Input)

### Request

**GET** `api/rc2/account_book/:accountBookId/invoice/:invoiceId/input`

| 參數名稱            | 類型     | 說明            | 是否必填 | 範例   |
| --------------- | ------ | ------------- | ---- | ---- |
| `invoiceId` | number | 憑證 ID（URL 參數） | ✅    | 1001 |
| `accountBookId` | number | 所屬帳簿 ID       | ✅    | 123  |

### Response

```json
{
  "id": 1001,
  "accountBookId": 123,
  "fileId": 2002,
  "uploaderId": 99,
  "direction": "INPUT",
  "type": "INPUT_21",
  "issuedDate": 1714800000,
  "no": "INV-001",
  "currencyCode": "TWD",
  "taxType": "TAXABLE",
  "netAmount": 1000,
  "taxAmount": 50,
  "totalAmount": 1050,
  "isGenerated": false,
  "createdAt": 1714800100,
  "updatedAt": 1714800150,
  "deletedAt": null,
  "deductionType": "DEDUCTIBLE_PURCHASE_AND_EXPENSE",
  "salesName": "供應商 A"
}
```

---

## ➕ Create Invoice RC2 (Input)

### Request

**POST** `api/rc2/account_book/:accountBookId/invoice/input`

> 💡 初次建立僅需提供下列基本欄位，其餘欄位可後續補充：
>
> * `accountBookId`（Query）
> * `fileId`
> * `direction`（固定為 "INPUT"）
> * `isGenerated`
> * `currencyCode`（若為非預設幣別時）

如需完整資料建檔，以下為完整欄位定義：

| 欄位名稱                            | 類型                         | 是否必填 | 備註                    |                 |    |                 |
| ------------------------------- | -------------------------- | ---- | --------------------- | --------------- | -- | --------------- |
| `accountBookId`                 | number                     | ✅    | 透過 query 提供，不在 body 中 |                 |    |                 |
| `fileId`                        | number                     | ✅    |                       |                 |    |                 |
| `uploaderId`                    | number                     | ✅    |                       |                 |    |                 |
| `direction`                     | 'INPUT'                    | ✅    | 固定值                   |                 |    |                 |
| `aiResultId`                    | string                     | ❌    |                       |                 |    |                 |
| `aiStatus`                      | string                     | ❌    |                       |                 |    |                 |
| `type`                          | InvoiceType enum       | ✅    |                       |                 |    |                 |
| `issuedDate`                    | number                     | ✅    | timestamp 格式          |                 |    |                 |
| `no`                            | string                     | ✅    | 發票號碼                  |                 |    |                 |
| `currencyCode`                  | CurrencyCode enum          | ✅    |                       |                 |    |                 |
| `taxType`                       | TaxType enum               | ✅    |                       |                 |    |                 |
| `taxRate`                       | number \| null             | ❌    |                       |                 |    |                 |
| `netAmount`                     | number                     | ✅    |                       |                 |    |                 |
| `taxAmount`                     | number                     | ✅    |                       |                 |    |                 |
| `totalAmount`                   | number                     | ✅    |                       |                 |    |                 |
| `isGenerated`                   | boolean                    | ✅    |                       |                 |    |                 |
| `totalOfSummarizedInvoices` | number \| null             | ❌    |                       |                 |    |                 |
| `carrierSerialNumber`           | string \| null             | ❌    |                       |                 |    |                 |
| `otherInvoiceNo`            | string \| null             | ❌    |                       |                 |    |                 |
| `deductionType`                 | DeductionType enum \| null | ⚠️   | 僅部分類型需填               |                 |    |                 |
| `salesName`                     | string \| null             | ⚠️   | 僅部分類型需填               |                 |    |                 |
| `salesIdNumber`                 | string \| null             | ❌    | 非必要但實務常填              |                 |    |                 |
| `isSharedAmount`                | boolean \| null            | ⚠️   | 僅 `INPUT_25` 需要       | boolean \| null | ⚠️ | 僅 `INPUT_25` 需要 |


### Response

與 `getInvoiceRC2Input` 回傳內容相同

---

## 🔧 Update Invoice RC2 (Input)

### Request

**PUT** `api/rc2/account_book/:accountBookId/invoice/:invoiceId/input`

Body 為部分欄位即可（`Partial<InvoiceRC2Input>`）

### Response

同上，回傳更新後完整資料。

---

## ❌ Delete Invoice RC2 (Input)

### Request

**DELETE** `api/rc2/account_book/:accountBookId/invoice/:invoiceId/input`

### Response

```json
{
  "success": true
}
```



## 🔍 List Invoice RC2 (Output)

### Request

**GET** `api/rc2/account_book/:accountBookId/invoice/output`

| 參數名稱            | 類型     | 是否必填 | 說明                    |
| --------------- | ------ | ---- | --------------------- |
| `accountBookId` | number | ✅    | 所屬帳簿 ID               |
| `page`          | number | ❌    | 分頁頁碼（從 1 開始）          |
| `pageSize`      | number | ❌    | 每頁筆數                  |
| `startDate`     | number | ❌    | 起始時間（timestamp）       |
| `endDate`       | number | ❌    | 結束時間（timestamp）       |
| `searchQuery`   | string | ❌    | 關鍵字搜尋                 |
| `sortOption`    | object | ❌    | 排序欄位與順序               |
| `tab`           | enum   | ❌    | 篩選分頁（WITH\_VOUCHER 等） |
| `type`          | enum   | ❌    | 憑證類型                  |

### Response 範例

```json
{
  "data": [
    {
      "id": 2001,
      "accountBookId": 123,
      "fileId": 2003,
      "uploaderId": 88,
      "direction": "OUTPUT",
      "type": "OUTPUT_31",
      "issuedDate": 1714800000,
      "no": "INV-999",
      "currencyCode": "TWD",
      "taxType": "TAXABLE",
      "netAmount": 2000,
      "taxAmount": 100,
      "totalAmount": 2100,
      "isGenerated": false,
      "createdAt": 1714800100,
      "updatedAt": 1714800150,
      "deletedAt": null,
      "buyerName": "客戶 B"
    }
  ],
  "page": 1,
  "totalPages": 1,
  "totalCount": 1,
  "pageSize": 20,
  "hasNextPage": false,
  "hasPreviousPage": false,
  "sort": [
    { "sortBy": "createAt", "sortOrder": "desc" }
  ]
}
```

---

## 📄 Get Invoice RC2 (Output)

### Request

**GET** `/api/rc2/account_book/:accountBookId/invoice/:invoiceId/output`

### Response

與 List Invoice RC2 (Output) 的資料結構相同。


## ➕ Create Invoice RC2 (Output)

### Request

**POST** `/api/rc2/account_book/:accountBookId/invoice/:invoiceId/output`

> 💡 初次建立僅需提供下列基本欄位，其餘欄位可後續補充：
>
> * `accountBookId`（Query）
> * `fileId`
> * `direction`（固定為 "OUTPUT"）
> * `isGenerated`
> * `currencyCode`（若為非預設幣別時）

如需完整資料建檔，以下為完整欄位定義：

| 欄位名稱                            | 類型                   | 是否必填 | 備註                    |
| ------------------------------- | -------------------- | ---- | --------------------- |
| `accountBookId`                 | number               | ✅    | 透過 query 提供，不在 body 中 |
| `fileId`                        | number               | ✅    |                       |
| `uploaderId`                    | number               | ✅    |                       |
| `direction`                     | 'OUTPUT'             | ✅    | 固定值                   |
| `aiResultId`                    | string               | ✅    |                       |
| `aiStatus`                      | string               | ✅    |                       |
| `type`                          | InvoiceType enum | ✅    |                       |
| `issuedDate`                    | number               | ✅    | timestamp 格式          |
| `no`                            | string               | ✅    | 發票號碼                  |
| `currencyCode`                  | CurrencyCode enum    | ✅    |                       |
| `taxType`                       | TaxType enum         | ✅    |                       |
| `taxRate`                       | number \| null       | ❌    |                       |
| `netAmount`                     | number               | ✅    |                       |
| `taxAmount`                     | number               | ✅    |                       |
| `totalAmount`                   | number               | ✅    |                       |
| `isGenerated`                   | boolean              | ✅    |                       |
| `totalOfSummarizedInvoices` | number \| null       | ❌    |                       |
| `carrierSerialNumber`           | string \| null       | ❌    |                       |
| `otherInvoiceNo`            | string \| null       | ❌    |                       |
| `buyerName`                     | string \| null       | ⚠️   | 僅部分類型需填               |
| `buyerIdNumber`                 | string \| null       | ❌    |                       |
| `isReturnOrAllowance`           | boolean \| null      | ❌    |                       |

### Response

與 Get 回傳內容一致。

---

### Response

與 Get Invoice RC2 (Output) 相同。

---

## 🔧 Update Invoice RC2 (Output)

### Request

**PUT** `/api/rc2/account_book/:accountBookId/invoice/:invoiceId/output`

Body 可只填入部分欄位（Partial Schema）。

### Response

與 Get Invoice RC2 (Output) 相同。

---

## ❌ Delete Invoice RC2 (Output)

### Request

**DELETE** `/api/rc2/account_book/:accountBookId/invoice/:invoiceId/output`

### Response

```json
{
  "success": true
}
```
