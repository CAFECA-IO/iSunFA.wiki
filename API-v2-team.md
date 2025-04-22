## *API code example : A011001*

The initial letter 'A' indicates that the API is located in a folder whose name begins with 'A'. Following this, the first two digits '01' specify the API's position in a sequence of folders, suggesting that it is the first folder starting with 'A'. The third digit '1' denotes the API's position within a subsequence of folders inside the initial folder starting with 'A', indicating it is in the first subfolder. Lastly, the final three digits '001' represent the API's sequence number within the subfolder, meaning it is the first API listed there.

# API list

### BaseUrl: `/api/v2`

- [S030001](#listsubscription) - `GET /api/v2/subscription` - `List all teams' subscription information`
- [S030002](#updateteamsubscription) - `PUT /api/v2/subscription/:teamId/subscription` - `Update team subscription information`
- [S030003](#getsubscriptionbyteamid) - `GET /api/v2/subscription/:teamId` - `Get team's subscription details by ID`
- [S030004](#listsubscriptioninvoice) - `GET /api/v2/subscription/:teamId/invoice` - `List teams' subscription invoices`
- [S030005](#getsubscriptioninvoicebyteamid) - `GET /api/v2/subscription/:teamId/invoice/:invoiceId` - `Get team invoice details by ID`
- [T020001](#listteam) - `GET /api/v2/team` - `List all teams with subscription information`
- [T020002](#updateteamsubscription) - `PUT /api/v2/team/:teamId/subscription` - `Update team subscription information`
- [T020003](#getteambyid) - `GET /api/v2/team/:teamId` - `Get team details by ID`
- [T020004](#listteaminvoice) - `GET /api/v2/team/:teamId/invoice` - `List team invoices`
- [T020005](#getteaminvoicebyid) - `GET /api/v2/team/:teamId/invoice/:invoiceId` - `Get team invoice details by ID`
- [T020006](#listteampaymentmethod) - `GET /api/v2/team/:teamId/payment_method` - `List team payment methods`
- [T030005](#listteammember) - `GET /api/v2/team/:teamId/member` - `List team members` [4913-276544](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-276544) [1150-247080](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=1150-247080) [1150-255773](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=1150-255773)
- [T030006](#addmembertoteam) - `PUT /api/v2/team/:teamId/member` - `Add members to team` [4913-279873](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-279873) [4288-273123](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4288-273123) [4962-276359](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4962-276359)
- [T030007](#memberleaveteam) - `GET /api/v2/team/:teamId/leave` - `member leave team` [4913-274684](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-274684&t=1yxOlAi8e94Ek8K3-0)
- [T03011](#updateMemberByMemberId) - `PUT /team/:teamId/member/:memberId` - `updateMemberByMemberId` [4962-289779](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4962-289779&m=dev) [4962-289931](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4962-289931&m=dev)
- [T03012](#deleteMemberByMemberId) - `DELETE /team/:teamId/member/:memberId` - `deleteMemberByMemberId` [4962-289779](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4962-289779&m=dev) [4962-289931](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4962-289931&m=dev)
- [P010001](#getpaymentbyorderid) - `GET /company/:companyId/payment?orderId=`
- [P010002](#createpayment) - `POST /company/:companyId/payment`
- [P040001](#listpaymentplan) - `GET /payment_plan` - `List all available subscription plans`  - [4913-280277](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-280277)
- [U020003](#makepayment) - `POST /api/v2/user/:userId/card/payment` - `make payment`

# listTeam

- Description: List all teams with their subscription information

## Request

### Request URL

```typescript
GET /api/v2/team
```

### Parameters

No path parameters required.

### Query Parameters

| Name      | Type   | Description                           | Required | Default |
| --------- | ------ | ------------------------------------- | -------- | ------- |
| page      | number | Page number                           | No       | 1       |
| pageSize  | number | Items per page                        | No       | 10      |

### Request Example

```typescript
GET /api/v2/team?page=1&pageSize=10
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Team data         |

### Payload

| Name         | Type                           | Description                |
| ------------ | ------------------------------ | -------------------------- |
| data         | IUserOwnedTeam[]              | List of teams             |
| page         | number                         | Current page number       |
| totalPages   | number                         | Total number of pages     |
| totalCount   | number                         | Total number of teams     |
| pageSize     | number                         | Items per page            |
| hasNextPage  | boolean                        | Whether there is a next page |
| hasPreviousPage | boolean                     | Whether there is a previous page |
| sort         | {sortBy: string, sortOrder: string}[] | Sort method       |

### IUserOwnedTeam

| Name                 | Type     | Description                        |
| ------------------- | -------- | ---------------------------------- |
| id                  | number   | Team ID                            |
| name                | string   | Team name                          |
| plan                | string   | Subscription plan type             |
| enableAutoRenewal   | boolean  | Auto-renewal status               |
| nextRenewalTimestamp| number   | Next renewal date timestamp       |
| expiredTimestamp    | number   | Expiration date timestamp         |
| paymentStatus       | string   | Payment status                    |

### Response Example

- Successful response

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0000",
  "message": "Success",
  "payload": {
    "data": [
      {
        "id": 1,
        "name": "Personal",
        "plan": "beginner",
        "enableAutoRenewal": false,
        "nextRenewalTimestamp": 0,
        "expiredTimestamp": 0,
        "paymentStatus": "free"
      },
      {
        "id": 2,
        "name": "Team A",
        "plan": "professional",
        "enableAutoRenewal": true,
        "nextRenewalTimestamp": 1736501802970,
        "expiredTimestamp": 0,
        "paymentStatus": "unpaid"
      }
    ],
    "page": 1,
    "totalPages": 1,
    "totalCount": 2,
    "pageSize": 10,
    "hasNextPage": false,
    "hasPreviousPage": false,
    "sort": []
  }
}
```

# updateTeamSubscription

- Description: Update team subscription information

## Request

### Request URL

```typescript
PUT /api/v2/team/:teamId/subscription
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |

### Request Body

| Name      | Type    | Description                           | Required | Default |
| --------- | ------- | ------------------------------------- | -------- | ------- |
| plan      | string  | Subscription plan type                | No       | --      |
| autoRenew | boolean | Auto-renewal status                   | No       | --      |

### Request Example

```typescript
PUT /api/v2/team/1/subscription
Content-Type: application/json

{
  "plan": "enterprise",
  "autoRenew": true
}
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Updated team data |

### IUserOwnedTeam

| Name                 | Type     | Description                        |
| ------------------- | -------- | ---------------------------------- |
| id                  | number   | Team ID                            |
| name                | string   | Team name                          |
| plan                | string   | Subscription plan type             |
| enableAutoRenewal   | boolean  | Auto-renewal status               |
| nextRenewalTimestamp| number   | Next renewal date timestamp       |
| expiredTimestamp    | number   | Expiration date timestamp         |
| paymentStatus       | string   | Payment status                    |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0003",
  "message": "Success",
  "payload": {
    "id": 1,
    "name": "Personal",
    "plan": "enterprise",
    "enableAutoRenewal": true,
    "nextRenewalTimestamp": 1705142400,
    "expiredTimestamp": 0,
    "paymentStatus": "paid"
  }
}
```

# getTeamById

- Description: Get team details by ID

## Request

### Request URL

```typescript
GET /api/v2/team/:teamId
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |

### Request Example

```typescript
GET /api/v2/team/1
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Team data         |

### IUserOwnedTeam

| Name                 | Type     | Description                        |
| ------------------- | -------- | ---------------------------------- |
| id                  | number   | Team ID                            |
| name                | string   | Team name                          |
| plan                | string   | Subscription plan type             |
| enableAutoRenewal   | boolean  | Auto-renewal status               |
| nextRenewalTimestamp| number   | Next renewal date timestamp       |
| expiredTimestamp    | number   | Expiration date timestamp         |
| paymentStatus       | string   | Payment status                    |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0000",
  "message": "Success",
  "payload": {
    "id": 1,
    "name": "Personal",
    "plan": "pro",
    "enableAutoRenewal": true,
    "nextRenewalTimestamp": 1705142400,
    "expiredTimestamp": 0,
    "paymentStatus": "paid"
  }
}
```

# listTeamInvoice

- Description: List team invoices with pagination and filtering options

## Request

### Request URL

```typescript
GET /api/v2/team/:teamId/invoice
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |

### Query Parameters

| Name         | Type    | Description                           | Required | Default |
| ------------ | ------- | ------------------------------------- | -------- | ------- |
| page         | number  | Page number                           | No       | 1       |
| pageSize     | number  | Items per page                        | No       | 10      |
| plan         | string  | Filter by subscription plan           | No       | --      |
| status       | boolean | Filter by payment status              | No       | --      |
| startDate    | number  | Start date timestamp                  | No       | --      |
| endDate      | number  | End date timestamp                    | No       | --      |
| searchQuery  | string  | Search keyword                        | No       | --      |

### Request Example

```typescript
GET /api/v2/team/1/invoice?page=1&pageSize=10&plan=professional&status=true&startDate=1672531200&endDate=1704067200&searchQuery=John
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Invoice data      |

### Payload

| Name         | Type                           | Description                |
| ------------ | ------------------------------ | -------------------------- |
| data         | ITeamInvoice[]                | List of invoices          |
| page         | number                         | Current page number       |
| totalPages   | number                         | Total number of pages     |
| totalItems   | number                         | Total number of invoices  |
| pageSize     | number                         | Items per page            |

### ITeamInvoice

| Name               | Type     | Description                        |
| ----------------- | -------- | ---------------------------------- |
| id                | number   | Invoice ID                         |
| teamId            | number   | Team ID                            |
| status            | boolean  | Payment status                     |
| issuedTimestamp   | number   | Issue date timestamp              |
| dueTimestamp      | number   | Due date timestamp                |
| planId            | string   | Subscription plan ID              |
| planStartTimestamp| number   | Plan start date timestamp         |
| planEndTimestamp  | number   | Plan end date timestamp           |
| planQuantity      | number   | Plan quantity                     |
| planUnitPrice     | number   | Plan unit price                   |
| planAmount        | number   | Plan total amount                 |
| payer             | object   | Payer information                 |
| payee             | object   | Payee information                 |
| subtotal          | number   | Subtotal amount                   |
| tax               | number   | Tax amount                        |
| total             | number   | Total amount                      |
| amountDue         | number   | Amount due                        |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0004",
  "message": "Success",
  "payload": {
    "page": 1,
    "pageSize": 10,
    "totalPages": 5,
    "totalItems": 50,
    "data": [
      {
        "id": 100000,
        "teamId": 1,
        "status": false,
        "issuedTimestamp": 1630406400000,
        "dueTimestamp": 1630406400000,
        "planId": "professional",
        "planStartTimestamp": 1630406400000,
        "planEndTimestamp": 1633008000000,
        "planQuantity": 1,
        "planUnitPrice": 1000,
        "planAmount": 1000,
        "payer": {
          "name": "John Doe",
          "address": "1234 Main St",
          "phone": "123-456-7890",
          "taxId": "123456789"
        },
        "payee": {
          "name": "Jane Doe",
          "address": "5678 Elm St",
          "phone": "098-765-4321",
          "taxId": "987654321"
        },
        "subtotal": 900,
        "tax": 100,
        "total": 1000,
        "amountDue": 1000
      }
    ]
  }
}
```

# getTeamInvoiceById

- Description: Get team invoice details by ID

## Request

### Request URL

```typescript
GET /api/v2/team/:teamId/invoice/:invoiceId
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |
| invoiceId | string | Invoice ID  | Yes      | --      |

### Request Example

```typescript
GET /api/v2/team/1/invoice/100000
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Invoice data      |

### ITeamInvoice

| Name               | Type     | Description                        |
| ----------------- | -------- | ---------------------------------- |
| id                | number   | Invoice ID                         |
| teamId            | number   | Team ID                            |
| status            | boolean  | Payment status                     |
| issuedTimestamp   | number   | Issue date timestamp              |
| dueTimestamp      | number   | Due date timestamp                |
| planId            | string   | Subscription plan ID              |
| planStartTimestamp| number   | Plan start date timestamp         |
| planEndTimestamp  | number   | Plan end date timestamp           |
| planQuantity      | number   | Plan quantity                     |
| planUnitPrice     | number   | Plan unit price                   |
| planAmount        | number   | Plan total amount                 |
| payer             | object   | Payer information                 |
| payee             | object   | Payee information                 |
| subtotal          | number   | Subtotal amount                   |
| tax               | number   | Tax amount                        |
| total             | number   | Total amount                      |
| amountDue         | number   | Amount due                        |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0005",
  "message": "Success",
  "payload": {
    "id": 100000,
    "teamId": 1,
    "status": false,
    "issuedTimestamp": 1630406400000,
    "dueTimestamp": 1630406400000,
    "planId": "professional",
    "planStartTimestamp": 1630406400000,
    "planEndTimestamp": 1633008000000,
    "planQuantity": 1,
    "planUnitPrice": 1000,
    "planAmount": 1000,
    "payer": {
      "name": "John Doe",
      "address": "1234 Main St",
      "phone": "123-456-7890",
      "taxId": "123456789"
    },
    "payee": {
      "name": "Jane Doe",
      "address": "5678 Elm St",
      "phone": "098-765-4321",
      "taxId": "987654321"
    },
    "subtotal": 900,
    "tax": 100,
    "total": 1000,
    "amountDue": 1000
  }
}
```

# listTeamPaymentMethod

- Description: List team payment methods

## Request

### Request URL

```typescript
GET /api/v2/team/:teamId/payment_method
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |

### Request Example

```typescript
GET /api/v2/team/1/payment_method
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Payment method data |

### IPaymentMethod

| Name           | Type    | Description                        |
| ------------- | ------- | ---------------------------------- |
| id            | number  | Payment method ID                  |
| type          | string  | Card type (e.g., VISA)            |
| number        | string  | Masked card number                 |
| expirationDate| string  | Card expiration date              |
| cvv           | string  | Card CVV                          |
| default       | boolean | Whether this is the default method |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+312",
  "success": true,
  "code": "200ISF0000",
  "message": "Success",
  "payload": [
    {
      "id": 10000001,
      "type": "VISA",
      "number": "**** **** **** 1234",
      "expirationDate": "12/25",
      "cvv": "123",
      "default": true
    }
  ]
}
```


# listteammember

- Description: 此 API 用於根據 teamId 查詢團隊成員資訊，並支援 分頁。

## Request

### Request URL

```typescript
GET /api/v2/team/:teamId/member
```

### Parameters
| 參數名稱   | 類型   | 必填 | 描述 |
|-----------|------|------|------------|
| `teamId` | `string` | ✅ | 團隊 id |

### **📍 Query Parameters**
| 參數名稱   | 類型   | 必填 | 預設值 | 描述 |
|------------|--------|------|--------|------|
| `page`     | number | ❌    | `1`    | 當前頁數 |
| `pageSize` | number | ❌    | `10`   | 每頁顯示的項目數 |
| `startDate`| number | ❌    | `0`    | 起始日期（UNIX 時間戳，單位：秒） |
| `endDate`  | number | ❌    | `當前日期` | 結束日期（UNIX 時間戳，單位：秒） |
| `sortOption` | string | ❌  | `''`   | **排序選項**，格式為 `"field:order"`，多個排序條件使用 `-` 連接。例如：`name:asc-createdAt:desc`。 |
| `searchQuery` | string | ❌ | `''`   | 搜尋關鍵字 |

### Request Example

```typescript
GET /api/v2/team/:teamId/member?page={page}&pageSize={pageSize}
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | IPaginatedData<ITeamMember[]> | Paginated list of account books |

### IPaginatedData

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| data            | ITeamMember[]  | List of account books |
| page            | number   | Current page number                   |
| totalPages      | number   | Total number of pages                 |
| totalCount      | number   | Total number of items                 |
| pageSize        | number   | Items per page                        |
| hasNextPage     | boolean  | Whether there is a next page          |
| hasPreviousPage | boolean  | Whether there is a previous page      |

### **📌 `ITeamMember` 物件格式**
| 參數名稱       | 類型           | 描述 |
|----------|--------|--------------------|
| `id`     | string | 成員唯一識別 ID    |
| `name`   | string | 成員名稱           |
| `imageId`| string | 成員頭像 ID        |
| `email`  | string | 成員電子郵件       |
| `role`   | string | 成員在團隊內的角色（`OWNER`、`ADMIN`、`EDITOR`、`VIEWER`） |
| `editable` | boolean | 是否可編輯該成員資訊 |---

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+20",
  "success": true,
  "code": "200ISF0000",
  "message": "Success",
  "payload": {
    "data": [
      {
        "id": "MemberUID00001",
        "name": "User A",
        "imageId": "/images/fake_avatar.png",
        "email": "MemberUID00001@gmail.com",
        "role": "OWNER",
        "editable": false
      },
      {
        "id": "MemberUID00002",
        "name": "User B",
        "imageId": "/images/fake_avatar.png",
        "email": "MemberUID00002@gmail.com",
        "role": "ADMIN",
        "editable": true
      }
      // 其他成員資料...
    ],
    "page": 1,
    "totalPages": 1,
    "totalCount": 2,
    "pageSize": 10,
    "hasNextPage": false,
    "hasPreviousPage": false,
    "sort": []
  }
}
```

- Failed response

```json
{
    "powerby": "iSunFA v0.9.1+19",
    "success": false,
    "code": "405ISF0000",
    "message": "Method not allowed",
    "payload": null
}
```

# addMemberToTeam

- Description: - 輸入多個 Email，邀請成員加入指定團隊。

## Request

### Request URL

```typescript
PUT /api/v2/team/:teamId/member
```

### Parameters
| 參數名稱   | 類型   | 必填 | 描述 |
|-----------|------|------|------------|
| `teamId` | `string` | ✅ | 團隊 id |

### Request Body
| 參數名稱   | 類型  | 必填 | 描述 |
|-----------|------|------|------|
| `emails` | `string[]` | ✅ | 要邀請的email清單 |


#### Request Body 範例
```json
["joycewu@gmail.com", "example@gmail.com"]
```

### Request Example

```typescript
GET /api/v2/team/:teamId/member?page={page}&pageSize={pageSize}
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | IInviteMemberResponse | 邀請結果  |

### IInviteMemberResponse
| 參數名稱   | 類型    | 描述 |
|-----------|--------|------------|
| `invitedCount`  | `number` | 成功邀請的用戶數 |
| `failedEmails`  | `string[]` | 失敗的 Email 陣列（若有） |

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+20",
  "success": true,
  "code": "200ISF0000",
  "message": "Invites sent successfully",
  "payload": {
    "invitedCount": 2,
    "failedEmails": []
  }
}
```

- Failed response

```json
{
    "powerby": "iSunFA v0.9.1+19",
    "success": false,
    "code": "405ISF0000",
    "message": "Method not allowed",
    "payload": null
}
```

# memberLeaveTeam

- Description: 
    - **只有 `ADMIN` 以上 (`OWNER` & `ADMIN`) 不能直接離開團隊**。
    - **`EDITOR` & `VIEWER` 可直接離開團隊**。

## Request

### Request URL

```typescript
GET /api/v2/team/:teamId/leave
```

### Parameters
| 參數名稱   | 類型   | 必填 | 描述 |
|-----------|------|------|------------|
| `teamId` | `string` | ✅ | 團隊 id |

### Request Example

```typescript
GET /api/v2/team/:teamId/leave
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | ILeaveTeam| 離開團隊的狀態 |

###
| 參數名稱    | 類型       | 描述        |
|-----------|------------|------------|
| `teamId`  | `string`   | 目標團隊 ID  |
| `userId`  | `string`   | 退出的使用者 ID |
| `role`    | `TeamRole` | 用戶在團隊中的角色 (`OWNER`, `ADMIN`, `EDITOR`, `VIEWER`) |
| `status`  | `LeaveTeamStatus` | 是否成功離開團隊 (`LEFT`, `FAILED`) |
| `leavedAt` | `number` | 起始日期（UNIX 時間戳，單位：秒）|

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+20",
  "success": true,
  "code": "200ISF0000",
  "message": "User has left the team",
  "payload": {
    "teamId": "TeamUID00001",
    "userId": 123,
    "role": "VIEWER",
    "status": "LEFT",
    "leavedAt": "1672617600",
  }
}
```

- Failed response

```json
{
    "powerby": "iSunFA v0.9.1+19",
    "success": false,
    "code": "405ISF0000",
    "message": "Method not allowed",
    "payload": null
}
```

# updateMemberByMemberId

- description: Update a team member's role by member ID

## Request

### Request url

```typescript
PUT /team/:teamId/member/:memberId
```

### Parameters

| name     | type   | description        | required | default |
| -------- | ------ | ------------------ | -------- | ------- |
| teamId   | number | ID of the team     | true     | --      |
| memberId | number | ID of the member   | true     | --      |

### body

| name     | type   | description                  | required | default |
| -------- | ------ | ---------------------------- | -------- | ------- |
| role     | string | New role for the member (owner, admin, editor, viewer) | true | -- |


### Request Example

```typescript
PUT /team/1/member/123

const body = {
    "role": "editor"
}
```

## Response

### Response Parameters

| name    | type    | description                                   |
| ------- | ------- | --------------------------------------------- |
| powerby | string  | the version of the API                        |
| success | boolean | true or false                                 |
| code    | string  | response code                                 |
| message | string  | a message detailing the result of the request |
| payload | IMember | response data                                 |

#### IMember

| name       | type    | description                            |
|------------|---------|----------------------------------------|
| id         | number  | ID of the member                       |
| userId     | number  | ID of the user                         |
| teamId     | number  | ID of the team                         |
| role       | string  | Role of the member                     |
| email      | string  | Email of the user                      |
| name       | string  | Name of the user                       |
| createdAt  | number  | Timestamp when created                 |
| updatedAt  | number  | Timestamp when updated                 |

### Response Example

- success

```json
{
    "powerby": "iSunFA v0.9.1+30",
    "success": true,
    "code": "200ISF0003",
    "message": "Update successfully",
    "payload": {
        "id": 123,
        "userId": 456,
        "teamId": 1,
        "role": "editor",
        "email": "joycewu@isuncloud.com",
        "name": "Joyce Wu",
        "createdAt": 1633036800,
        "updatedAt": 1633036800
    }
}
```

- failed

```json
{
    "powerby": "iSunFA v0.9.1+30",
    "success": false,
    "code": "404ISF0000",
    "message": "Resource not found",
    "payload": null
}
```

# deleteMemberByMemberId

- description: Remove a member from a team by member ID

## Request

### Request url

```typescript
DELETE /team/:teamId/member/:memberId
```

### Parameters

| name     | type   | description        | required | default |
| -------- | ------ | ------------------ | -------- | ------- |
| teamId   | number | ID of the team     | true     | --      |
| memberId | number | ID of the member   | true     | --      |

### Request Example

```typescript
DELETE /team/1/member/123
```

## Response

### Response Parameters

| name    | type    | description                                   |
| ------- | ------- | --------------------------------------------- |
| powerby | string  | the version of the API                        |
| success | boolean | true or false                                 |
| code    | string  | response code                                 |
| message | string  | a message detailing the result of the request |
| payload | object  | response data                                 |

### Response Example

- success

```json
{
    "powerby": "iSunFA v0.9.1+30",
    "success": true,
    "code": "200ISF0004",
    "message": "Delete successfully",
    "payload": {
        "memberId": 123
    }
}
```

- failed

```json
{
    "powerby": "iSunFA v0.9.1+30",
    "success": false,
    "code": "404ISF0000",
    "message": "Resource not found",
    "payload": null
}
```


# listSubscription

- Description: List all teams with their subscription information

## Request

### Request URL

```typescript
GET /api/v2/subscription
```

### Parameters

No path parameters required.

### Query Parameters

| Name      | Type   | Description                           | Required | Default |
| --------- | ------ | ------------------------------------- | -------- | ------- |
| page      | number | Page number                           | No       | 1       |
| pageSize  | number | Items per page                        | No       | 10      |

### Request Example

```typescript
GET /api/v2/subscription?page=1&pageSize=10
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Team data         |

### Payload

| Name         | Type                           | Description                |
| ------------ | ------------------------------ | -------------------------- |
| data         | IUserOwnedTeam[]              | List of teams             |
| page         | number                         | Current page number       |
| totalPages   | number                         | Total number of pages     |
| totalCount   | number                         | Total number of teams     |
| pageSize     | number                         | Items per page            |
| hasNextPage  | boolean                        | Whether there is a next page |
| hasPreviousPage | boolean                     | Whether there is a previous page |
| sort         | {sortBy: string, sortOrder: string}[] | Sort method       |

### IUserOwnedTeam

| Name                 | Type     | Description                        |
| ------------------- | -------- | ---------------------------------- |
| id                  | number   | Team ID                            |
| name                | string   | Team name                          |
| plan                | string   | Subscription plan type             |
| enableAutoRenewal   | boolean  | Auto-renewal status               |
| nextRenewalTimestamp| number   | Next renewal date timestamp       |
| expiredTimestamp    | number   | Expiration date timestamp         |
| paymentStatus       | string   | Payment status                    |

### Response Example

- Successful response

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0000",
  "message": "Success",
  "payload": {
    "data": [
      {
        "id": 1,
        "name": "Personal",
        "plan": "beginner",
        "enableAutoRenewal": false,
        "nextRenewalTimestamp": 0,
        "expiredTimestamp": 0,
        "paymentStatus": "free"
      },
      {
        "id": 2,
        "name": "Team A",
        "plan": "professional",
        "enableAutoRenewal": true,
        "nextRenewalTimestamp": 1736501802970,
        "expiredTimestamp": 0,
        "paymentStatus": "unpaid"
      }
    ],
    "page": 1,
    "totalPages": 1,
    "totalCount": 2,
    "pageSize": 10,
    "hasNextPage": false,
    "hasPreviousPage": false,
    "sort": []
  }
}
```

# updateTeamSubscription

- Description: Update team subscription information

## Request

### Request URL

```typescript
PUT /api/v2/subscription/:teamId/subscription
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |

### Request Body

| Name      | Type    | Description                           | Required | Default |
| --------- | ------- | ------------------------------------- | -------- | ------- |
| plan      | string  | Subscription plan type                | No       | --      |
| autoRenew | boolean | Auto-renewal status                   | No       | --      |

### Request Example

```typescript
PUT /api/v2/subscription/1/subscription
Content-Type: application/json

{
  "plan": "enterprise",
  "autoRenew": true
}
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Updated team data |

### IUserOwnedTeam

| Name                 | Type     | Description                        |
| ------------------- | -------- | ---------------------------------- |
| id                  | number   | Team ID                            |
| name                | string   | Team name                          |
| plan                | string   | Subscription plan type             |
| enableAutoRenewal   | boolean  | Auto-renewal status               |
| nextRenewalTimestamp| number   | Next renewal date timestamp       |
| expiredTimestamp    | number   | Expiration date timestamp         |
| paymentStatus       | string   | Payment status                    |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0003",
  "message": "Success",
  "payload": {
    "id": 1,
    "name": "Personal",
    "plan": "enterprise",
    "enableAutoRenewal": true,
    "nextRenewalTimestamp": 1705142400,
    "expiredTimestamp": 0,
    "paymentStatus": "paid"
  }
}
```

# getSubscriptionByTeamId

- Description: Get team's subscription details by ID

## Request

### Request URL

```typescript
GET /api/v2/subscription/:teamId
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |

### Request Example

```typescript
GET /api/v2/subscription/1
```

## Response
### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | IPaginatedData<IUserOwnedTeam[]> | response data                                 |

### IPaginatedData

| name            | type               | description                           |
| --------------- | ------------------ | ------------------------------------- |
| data            | IUserOwnedTeam[]   | The team with supscription data                      |
| page            | number             | The page number                       |
| totalPages      | number             | The total number of pages             |
| totalCount      | number             | The total number of items             |
| pageSize        | number             | The number of items per page          |
| hasNextPage     | boolean            | Indicates if there is a next page     |
| hasPreviousPage | boolean            | Indicates if there is a previous page |
| sort       | {sortBy: string, sortOrder: string}[]       | The order and field to sort by                  |

### IUserOwnedTeam

| Name                 | Type     | Description                        |
| ------------------- | -------- | ---------------------------------- |
| id                  | number   | Team ID                            |
| name                | string   | Team name                          |
| plan                | string   | Subscription plan type             |
| enableAutoRenewal   | boolean  | Auto-renewal status               |
| nextRenewalTimestamp| number   | Next renewal date timestamp       |
| expiredTimestamp    | number   | Expiration date timestamp         |
| paymentStatus       | string   | Payment status                    |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0000",
  "message": "Success",
  "payload": {
    "id": 1,
    "name": "Personal",
    "plan": "pro",
    "enableAutoRenewal": true,
    "nextRenewalTimestamp": 1705142400,
    "expiredTimestamp": 0,
    "paymentStatus": "paid"
  }
}
```

# listSubscriptionInvoice

- Description: List teams' subscription invoices with pagination and filtering options

## Request

### Request URL

```typescript
GET /api/v2/subscription/:teamId/invoice
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |

### Query Parameters

| Name         | Type    | Description                           | Required | Default |
| ------------ | ------- | ------------------------------------- | -------- | ------- |
| page         | number  | Page number                           | No       | 1       |
| pageSize     | number  | Items per page                        | No       | 10      |
| plan         | string  | Filter by subscription plan           | No       | --      |
| status       | boolean | Filter by payment status              | No       | --      |
| startDate    | number  | Start date timestamp                  | No       | --      |
| endDate      | number  | End date timestamp                    | No       | --      |
| searchQuery  | string  | Search keyword                        | No       | --      |

### Request Example

```typescript
GET /api/v2/subscription/1/invoice?page=1&pageSize=10&plan=professional&status=true&startDate=1672531200&endDate=1704067200&searchQuery=John
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | IPaginatedData<ITeamInvoice[]> | response data                                 |

### IPaginatedData

| name            | type               | description                           |
| --------------- | ------------------ | ------------------------------------- |
| data            | ITeamInvoice[]     | The team invoice data                      |
| page            | number             | The page number                       |
| totalPages      | number             | The total number of pages             |
| totalCount      | number             | The total number of items             |
| pageSize        | number             | The number of items per page          |
| hasNextPage     | boolean            | Indicates if there is a next page     |
| hasPreviousPage | boolean            | Indicates if there is a previous page |
| sort       | {sortBy: string, sortOrder: string}[]       | The order and field to sort by                  |

### ITeamInvoice

| Name               | Type     | Description                        |
| ----------------- | -------- | ---------------------------------- |
| id                | number   | Invoice ID                         |
| teamId            | number   | Team ID                            |
| status            | boolean  | Payment status                     |
| issuedTimestamp   | number   | Issue date timestamp              |
| dueTimestamp      | number   | Due date timestamp                |
| planId            | string   | Subscription plan ID              |
| planStartTimestamp| number   | Plan start date timestamp         |
| planEndTimestamp  | number   | Plan end date timestamp           |
| planQuantity      | number   | Plan quantity                     |
| planUnitPrice     | number   | Plan unit price                   |
| planAmount        | number   | Plan total amount                 |
| payer             | object   | Payer information                 |
| payee             | object   | Payee information                 |
| subtotal          | number   | Subtotal amount                   |
| tax               | number   | Tax amount                        |
| total             | number   | Total amount                      |
| amountDue         | number   | Amount due                        |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0004",
  "message": "Success",
  "payload": {
    "page": 1,
    "pageSize": 10,
    "totalPages": 5,
    "totalItems": 50,
    "data": [
      {
        "id": 100000,
        "teamId": 1,
        "status": false,
        "issuedTimestamp": 1630406400000,
        "dueTimestamp": 1630406400000,
        "planId": "professional",
        "planStartTimestamp": 1630406400000,
        "planEndTimestamp": 1633008000000,
        "planQuantity": 1,
        "planUnitPrice": 1000,
        "planAmount": 1000,
        "payer": {
          "name": "John Doe",
          "address": "1234 Main St",
          "phone": "123-456-7890",
          "taxId": "123456789"
        },
        "payee": {
          "name": "Jane Doe",
          "address": "5678 Elm St",
          "phone": "098-765-4321",
          "taxId": "987654321"
        },
        "subtotal": 900,
        "tax": 100,
        "total": 1000,
        "amountDue": 1000
      }
    ]
  }
}
```

# getSubscriptionInvoiceByTeamId

- Description: Get team's subscription invoice details by ID

## Request

### Request URL

```typescript
GET /api/v2/subscription/:teamId/invoice/:invoiceId
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| teamId    | string | Team ID     | Yes      | --      |
| invoiceId | string | Invoice ID  | Yes      | --      |

### Request Example

```typescript
GET /api/v2/subscription/1/invoice/100000
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Invoice data      |

### ITeamInvoice

| Name               | Type     | Description                        |
| ----------------- | -------- | ---------------------------------- |
| id                | number   | Invoice ID                         |
| teamId            | number   | Team ID                            |
| status            | boolean  | Payment status                     |
| issuedTimestamp   | number   | Issue date timestamp              |
| dueTimestamp      | number   | Due date timestamp                |
| planId            | string   | Subscription plan ID              |
| planStartTimestamp| number   | Plan start date timestamp         |
| planEndTimestamp  | number   | Plan end date timestamp           |
| planQuantity      | number   | Plan quantity                     |
| planUnitPrice     | number   | Plan unit price                   |
| planAmount        | number   | Plan total amount                 |
| payer             | object   | Payer information                 |
| payee             | object   | Payee information                 |
| subtotal          | number   | Subtotal amount                   |
| tax               | number   | Tax amount                        |
| total             | number   | Total amount                      |
| amountDue         | number   | Amount due                        |

### Response Example

```json
{
  "powerby": "iSunFA v0.8.5+299",
  "success": true,
  "code": "200ISF0005",
  "message": "Success",
  "payload": {
    "id": 100000,
    "teamId": 1,
    "status": false,
    "issuedTimestamp": 1630406400000,
    "dueTimestamp": 1630406400000,
    "planId": "professional",
    "planStartTimestamp": 1630406400000,
    "planEndTimestamp": 1633008000000,
    "planQuantity": 1,
    "planUnitPrice": 1000,
    "planAmount": 1000,
    "payer": {
      "name": "John Doe",
      "address": "1234 Main St",
      "phone": "123-456-7890",
      "taxId": "123456789"
    },
    "payee": {
      "name": "Jane Doe",
      "address": "5678 Elm St",
      "phone": "098-765-4321",
      "taxId": "987654321"
    },
    "subtotal": 900,
    "tax": 100,
    "total": 1000,
    "amountDue": 1000
  }
}
```


# getPaymentByOrderId

- description:
  - get payment by order id

## Request

### Request url

```
GET /company/:companyId/payment?orderId=
```

#### Param

| name      | type   | description                         | required | default  |
| --------- | ------ | ----------------------------------- | -------- | -------- |
| companyId | string | specific id of the company          | yes      | -        |

#### Query

| name      | type   | description                         | required | default  |
| --------- | ------ | ----------------------------------- | -------- | -------- |
| orderId | string | specific id of the order          | yes      | -        |

### Request Example

```
GET /company/1/payment?orderId=ORDER00001
```

## Response

### Response Parameters

| name    | type                      | description                           |
| ------- | ------------------------- | ------------------------------------- |
| powerby | string                    | iSunFA v0.1.2+50                      |
| success | boolean                   | true or false                         |
| code    | string                    | response code                         |
| message | string                    | description the status of the request |
| payload | string | redirectUrl                           |

### Response example

- 成功的回傳

```json
{
    "powerby": "iSunFA v0.1.4+55",
    "success": true,
    "code": "200ISF0002",
    "message": "Get successfully",
    "payload":  "https://${merchantId}.testing.oen.tw/checkout/subscription/create/${id}"
}
```

- 失敗的回傳

```json
{
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": ""
}
```

# createPayment

- description:
  - create payment

## Request

### Request url

```
POST /company/:companyId/payment
```

#### Param

| name      | type   | description                         | required | default  |
| --------- | ------ | ----------------------------------- | -------- | -------- |
| companyId | string | specific id of the company          | yes      | -        |

#### Body

| name      | type   | description                         | required | default  |
| --------- | ------ | ----------------------------------- | -------- | -------- |
| token | string | specific id of the token          | yes      | -        |
| customId | string | json stringify, with orderIdNum, subPlan, subPeriod         | yes      | -        |

### Request Example

```
POST /company/1/payment
{
    "token": "2etM3aQSCMWv7OGYQ6gDWtcOJaR",
    "customId": "{"orderId":1,"subPlan":"Trail","subPeriod":30}"
}
```

## Response

### Response Parameters

| name    | type                      | description                           |
| ------- | ------------------------- | ------------------------------------- |
| powerby | string                    | iSunFA v0.1.2+50                      |
| success | boolean                   | true or false                         |
| code    | string                    | response code                         |
| message | string                    | description the status of the request |
| payload | string | payment record status                           |

### Response example

- 成功的回傳

```json
{
    "powerby": "iSunFA v0.1.4+55",
    "success": true,
    "code": "200ISF0002",
    "message": "Create successfully",
    "payload":  "success"
}
```

- 失敗的回傳

```json
{
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": ""
}
```

# makepayment

- description: make a payment using a bound card

## Request

### Request url

```typescript
POST /api/v2/user/:userId/card/payment
```

### Parameters

| name   | type   | description           | required | default |
|--------|--------|-----------------------|----------|---------|
| userId | string | specific user number  | true     | --      |

### Request Body

| name   | type   | description           | required | default |
|--------|--------|-----------------------|----------|---------|
| amount | number | payment amount       | true     | --      |
| currency | string | payment currency   | true     | --      |

### Response

### Response Parameters

| name    | type    | description                                  |
|---------|--------|----------------------------------------------|
| powerby | string  | the version of the API                     |
| success | boolean | true or false                              |
| code    | string  | response code                              |
| message | string  | a message detailing the result of the request |
| payload | IPaymentReceipt | response data                         |

### IPaymentReceipt

| name        | type    | description             |
|------------|--------|-------------------------|
| id         | number | transaction ID          |
| amount     | number | transaction amount      |
| currency   | string | currency used           |
| timestamp  | number | transaction timestamp   |

### Response Example

```json
{
  "powerby": "iSunFA v0.1.2+50",
  "success": true,
  "code": "200",
  "message": "Payment successful",
  "payload": {
    "id": 100000,
    "amount": 899,
    "currency": "USD",
    "timestamp": 1630406400000
  }
}
```

# chargePaymentMethod

- Description: 根據 teamId 修改訂閱方案，並回傳 Invoice 和 Subscription 詳細

## **Request**

### **Request URL**

```typescript
POST /api/v2/user/:userId/payment_method/:paymentMethodId/charge
```

### Parameters

| Name            | Type   | Description       | Required | Default |
| --------------- | ------ | ----------------- | -------- | ------- |
| userId          | string | User ID           | Yes      | --      |
| paymentMethodId | string | Payment Method Id | Yes      | --      |

### Request Example

```typescript
POST /api/v2/user/10000002/payment_method/10000012/charge
```

### **Request Body**

| Name         | Type      | Description                                         | Required |
| ------------ | --------- | --------------------------------------------------- | -------- |
| teamPlanType | TPlanType | Plan Type: `BEGINNER`, `PROFESSIONAL`, `ENTERPRISE` | Yes      |
| teamId       | string    | Team Id                                             | Yes      |

```json
{
  "teamPlanType": "ENTERPRISE",
  "teamId": "10000008"
}
```

## Response

### Response Parameters

| Name    | Type    | Description         |
| ------- | ------- | ------------------- |
| powerby | string  | API version         |
| success | boolean | Success status      |
| code    | string  | Response code       |
| message | string  | Response message    |
| payload | object  | Payment method data |

### ITeamInvoice

| Name                     | Type   | Description            |
| ------------------------ | ------ | ---------------------- |
| id                       | number | Team Invoice ID        |
| teamOrderId              | number | Order Id               |
| teamPaymentTransactionId | number | Payment Transaction Id |
| invoiceCode              | string | Invoice Code           |
| price                    | number | Price Amount           |
| tax                      | number | Tax Amount             |
| total                    | number | Total Amount           |
| currency                 | string | Currency Unit          |
| payerId                  | string | Payer ID               |
| payerName                | string | Payer Name             |
| payerEmail               | string | Payer Email            |
| payerAddress             | string | Payer Address          |
| payerPhone               | string | Payer Phone            |
| status                   | string | Invoice Status         |
| issuedAt                 | number | Issued Date            |
| createdAt                | number | Created Date           |
| updatedAt                | number | Updated Date           |

### ITeamSubscription

| Name        | Type      | Description                                         |
| ----------- | --------- | --------------------------------------------------- |
| id          | number    | Team Subscription ID                                |
| teamId      | number    | Team Id                                             |
| planType    | TPlanType | Plan Type: `BEGINNER`, `PROFESSIONAL`, `ENTERPRISE` |
| startDate   | number    | Subscription Start Date                             |
| expiredDate | number    | Subscription Expiration Date                        |
| createdAt   | number    | Subscription Creation Date                          |
| updatedAt   | number    | Subscription Update Date                            |

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+122",
  "success": true,
  "code": "200ISF0000",
  "message": "Success",
  "payload": {
    "teamInvoice": {
      "id": 1,
      "teamOrderId": 1001,
      "teamPaymentTransactionId": 1001,
      "invoiceCode": "INV-20250328-001",
      "price": 1000,
      "tax": 50,
      "total": 1050,
      "currency": "TWD",
      "payerId": "PAYER-001",
      "payerName": "John Doe",
      "payerEmail": "JohnDoe@gmail.com",
      "payerAddress": "123 Main St, Taipei",
      "payerPhone": "+0 (000) 123-4567",
      "status": "PAID",
      "issuedAt": 1742345466,
      "createdAt": 1742345466,
      "updatedAt": 1742345466
    },
    "teamSubscription": {
      "id": 1,
      "teamId": 1001,
      "planType": "PROFESSIONAL",
      "startDate": 1742345466,
      "endDate": 1742345466,
      "status": "ACTIVE",
      "createdAt": 1742345466,
      "updatedAt": 1742345466
    }
  }
}
```

# listPaymentPlan

- Description: List all available subscription plans (including all supported language versions)

## Request

### Request URL

```typescript
GET /payment_plan
```

### Parameters

No parameters required.

### Request Example

```typescript
GET /payment_plan
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | PaymentPlan[] | List of plans|


### Feature

| Name        | Type    | Description                |
| ----------- | ------- | -------------------------- |
| id          | string  | Feature identifier         |
| name        | string  | Feature name of locale key |
| value       | string or string[] | Feature value of locale key |


### PaymentPlan

| Name            | Type    | Description                |
| --------------- | ------- | -------------------------- |
| id              | string  | Plan identifier            |
| planName        | string  | Plan display name          |
| price           | number  | Plan price (NTD/month)     |
| extraMemberPrice| number  | Additional member price (NTD/month/person) |
| features        | Feature[] | List of plan features     |
| isActive        | boolean | Whether the plan is active |
| createdAt       | number  | Creation timestamp (seconds) |
| updatedAt       | number  | Update timestamp (seconds)  |
| deletedAt       | number  | Deletion timestamp (seconds) |


### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+50",
  "success": true,
  "code": "200ISF0002",
  "message": "Get successfully",
  "payload": [
    {
      "id": "BEGINNER",
      "planName": "Beginner",
      "price": 0,
      "extraMemberPrice": 0,
      "features": [
        {
          "id": "cloud_storage",
          "name": "CLOUD_STORAGE",
          "value": "10GB"
        },
        {
          "id": "ai_assistant",
          "name": "AI_ASSISTANT",
          "value": "LIMITED_CAPACITY"
        },
        {
          "id": "report_generation",
          "name": "REPORT_GENERATION",
          "value": "UNLIMITED"
        },
        {
          "id": "financial_statements",
          "name": "FINANCIAL_STATEMENTS",
          "value": "MANUAL_DOWNLOAD"
        },
        {
          "id": "matchmaking_platform",
          "name": "MATCHMAKING_PLATFORM",
          "value": "TASK_ACCEPTANCE_ONLY"
        },
        {
          "id": "team_members",
          "name": "TEAM_MEMBERS",
          "value": "LIMITED_TO_1_PERSON"
        },
        {
          "id": "customer_support",
          "name": "CUSTOMER_SUPPORT",
          "value": "LIVE_CHAT_SUPPORT"
        }
      ],
      "isActive": true,
      "createdAt": 1725372460,
      "updatedAt": 1725372460,
      "deletedAt": 0
    },
    {
      "id": "PROFESSIONAL",
      "planName": "Professional",
      "price": 899,
      "extraMemberPrice": 0,
      "features": [
        {
          "id": "cloud_storage",
          "name": "CLOUD_STORAGE",
          "value": "1TB"
        },
        {
          "id": "ai_assistant",
          "name": "AI_ASSISTANT",
          "value": "UNLIMITED_CAPACITY"
        },
        {
          "id": "matchmaking_platform",
          "name": "MATCHMAKING_PLATFORM",
          "value": "POST_TASK_REQUIREMENTS"
        },
        {
          "id": "team_members",
          "name": "TEAM_MEMBERS",
          "value": "UP_TO_10_PEOPLE"
        },
        {
          "id": "financial_statements",
          "name": "FINANCIAL_STATEMENTS",
          "value": "AUTO_UPDATED"
        },
        {
          "id": "technical_support",
          "name": "TECHNICAL_SUPPORT",
          "value": "UP_TO_24_HOURS_IN_TOTAL_4_HOURS_PER_SESSION"
        },
        {
          "id": "additional_perks",
          "name": "ADDITIONAL_PERKS",
          "value": "10_ASSET_TAGGING_STICKERS"
        }
      ],
      "isActive": false,
      "createdAt": 1725372460,
      "updatedAt": 1725372460,
      "deletedAt": 0
    },
    {
      "id": "ENTERPRISE",
      "planName": "Enterprise",
      "price": 8990,
      "extraMemberPrice": 89,
      "features": [
        {
          "id": "cloud_storage",
          "name": "CLOUD_STORAGE",
          "value": "UNLIMITED"
        },
        {
          "id": "report_generation",
          "name": "REPORT_GENERATION",
          "value": "CUSTOMIZABLE_REPORTS"
        },
        {
          "id": "matchmaking_platform",
          "name": "MATCHMAKING_PLATFORM",
          "value": "PRIORITY_VISIBILITY"
        },
        {
          "id": "team_members",
          "name": "TEAM_MEMBERS",
          "value": "UNLIMITED"
        },
        {
          "id": "financial_statements",
          "name": "FINANCIAL_STATEMENTS",
          "value": "AUTO_UPDATED"
        },
        {
          "id": "api_integration",
          "name": "API_INTEGRATION",
          "value": "SYSTEM_SUPPORT"
        },
        {
          "id": "technical_support",
          "name": "TECHNICAL_SUPPORT",
          "value": "UP_TO_48_HOURS_IN_TOTAL_4_HOURS_PER_SESSION"
        },
        {
          "id": "additional_perks",
          "name": "ADDITIONAL_PERKS",
          "value": [
          "100_ASSET_TAGGING_STICKERS",
          "ONLINE_AND_OFFLINE_INTEGRATION",
          "HARDWARE_SUPPORT"
        ]
        }
      ],
      "isActive": false,
      "createdAt": 1725372460,
      "updatedAt": 1725372460,
      "deletedAt": 0
    }
  ]
}
```

- Failed response

```json
{
    "powerby": "iSunFA v0.9.1+19",
    "success": false,
    "code": "405ISF0000",
    "message": "Method not allowed",
    "payload": null
}
```
