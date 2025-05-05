## *API code example : A011001*

The initial letter 'A' indicates that the API is located in a folder whose name begins with 'A'. Following this, the first two digits '01' specify the API's position in a sequence of folders, suggesting that it is the first folder starting with 'A'. The third digit '1' denotes the API's position within a subsequence of folders inside the initial folder starting with 'A', indicating it is in the first subfolder. Lastly, the final three digits '001' represent the API's sequence number within the subfolder, meaning it is the first API listed there.

# API list

### BaseUrl: `/api/v2`

- [A050001](#listaccountbookbyuserid) - `GET /user/:userId/account_book` - `List all account books and their team information` - [1068-242687](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=1068-242687) [1124-194901](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=1124-194901) [4913-277971](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-277971) [4913-278543](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-278543) [4913-277390](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-277390) [4962-289006](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4962-289006) [4962-290059](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4962-290059)
- [A05002](#connectAccountBookByBookId) - `GET /account_book/:accountBookId/connect` - `connectAccountBookByBookId` [4913-277971](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-277971&m=dev) [4913-278543](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-278543&m=dev)
- [A05003](#getAccountBookInfoByBookId) - `GET /account_book/:accountBookId/info` - `getAccountBookInfoByBookId` [532-257386](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=532-257386&m=dev)
- [A05004](#updateAccountBook) - `PUT /account_book/:accountBookId` - `updateAccountBook` [5020-283607](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=5020-283607&m=dev)
- [A05005](#updateAccountBookInfo) - `PUT /account_book/:accountBookId/info` - `updateAccountBookInfo` [532-257386](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=532-257386&m=dev)
- [A05006](#deleteaccountbook) - `DELETE /account_book/:accountBookId` - `Delete an account book by ID`
- [A05007](#disconnectAccountBook) - `GET /account_book/:accountBookId/disconnect` - `disconnectAccountBook`
- [A05008](#listAccountBookInfoByUserID) - `GET /user/:userId/account_book/info` - `listAccountBookInfoByUserID` [478-228551](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup--Beta-?node-id=478-228551&m=dev)
- [A05009](#updateAccountBookIcon) - `PUT /account_book/:accountBookId/icon` - `Update account book icon`
- [T030004](#listteamaccountbook) - `GET /api/v2/team/:teamId/account_book` - `List team account books` [1124-194901](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=1124-194901) [4913-277971](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-277971) [4913-278543](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-278543)
- [T030008](#requesttransferaccountbook) - `POST /api/v2/account_book/:accountBookId/transfer` - `request transfer account book` [4913-274684](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=4913-274684&t=1yxOlAi8e94Ek8K3-0)
- [T030009](#canceltransferaaccountbook) - `GET /api/v2/account_book/:accountBookId/cancel` - `cancel transfer account book` [1-21092](https://www.figma.com/design/qSOAuNX7hxVQaKD51ghONu/iSunFA-Mockup-(Beta)?node-id=1-21092&t=f7pAVXsdVY0qz4Bf-1)
- [T030010](#accepttransferaaccountbook) - `GET /api/v2/account_book/:accountBookId/accept` - `accept transfer account book`
- [T030011](#declinetransferaccountbook) - `GET /api/v2/account_book/:accountBookId/decline` - `decline transfer account book`
- [T04015](#createAccountBook) - `POST /user/:userId/account_book` - `create account book`

# listAccountBookByUserId

- Description: List all account books and their team information based on user ID

## Request

### Request URL

```typescript
GET /user/:userId/account_book
```

### Parameters

| Name   | Type   | Description | Required | Default |
| ------ | ------ | ----------- | -------- | ------- |
| userId | string | User ID     | Yes      | --      |

### Query Parameters

| Name     | Type   | Description | Required | Default |
| -------- | ------ | ----------- | -------- | ------- |
| page     | number | Page number | No       | 1       |
| pageSize | number | Items per page | No    | 10      |
| searchQuery | string | Search query | No | -- |
| sortOption | string | Sort options `sortBy:sortOrder` multiple conditions separated by `-` | no | `CreatedAt:desc` |


### Sort Fields

Available fields for sorting:

- `CreatedAt` - Created at
- `UpdatedAt` - Updated at

### Sort Order

- `asc` - ascending
- `desc` - descending

### Request Example

```typescript
GET /user/10000003/account_book?page=1&pageSize=10&searchQuery=burger&sortOption=CreatedAt:desc
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | IPaginatedData<IAccountBookForUserWithTeam[]> | Paginated list of account books |

### IPaginatedData

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| data            | IAccountBookForUserWithTeam[]  | List of account books with team information |
| page            | number   | Current page number                   |
| totalPages      | number   | Total number of pages                 |
| totalCount      | number   | Total number of items                 |
| pageSize        | number   | Number of items per page              |
| hasNextPage     | boolean  | Whether there is a next page          |
| hasPreviousPage | boolean  | Whether there is a previous page      |
| sort            | any[]    | Sort configuration                    |

### IAccountBookForUserWithTeam

| Name           | Type        | Description                |
| -------------- | ----------- | -------------------------- |
| company        | IAccountBook | Account book information   |
| team           | ITeam       | Team information           |
| tag            | string      | Work tag                   |
| order          | number      | Sort order                 |
| role           | IRole       | User role and permissions  |
| isTransferring | boolean     | Whether transfer is in progress |

### IAccountBook

| Name        | Type    | Description                |
| ----------- | ------- | -------------------------- |
| id          | number  | Account book ID            |
| imageId     | string  | Account book image URL     |
| name        | string  | Account book name          |
| taxId       | string  | Tax ID number              |
| startDate   | number  | Start date (timestamp)     |
| createdAt   | number  | Creation time (timestamp)  |
| updatedAt   | number  | Update time (timestamp)    |
| isPrivate   | boolean | Whether it's private       |

### ITeam

| Name             | Type    | Description                |
| ---------------- | ------- | -------------------------- |
| id               | string  | Team ID                    |
| imageId          | string  | Team image URL             |
| role             | string  | Role in team               |
| name             | IEditable<string> | Team name        |
| about            | IEditable<string> | Team description |
| profile          | IEditable<string> | Team profile URL |
| planType         | IEditable<string> | Subscription plan type |
| totalMembers     | number  | Total number of members    |
| totalAccountBooks| number  | Total number of account books |
| bankAccount      | IEditable<string> | Bank account information |

### IRole

| Name        | Type      | Description                |
| ----------- | --------- | -------------------------- |
| id          | number    | Role ID                    |
| name        | string    | Role name                  |
| permissions | string[]  | List of permissions        |
| createdAt   | number    | Creation time (timestamp)  |
| updatedAt   | number    | Update time (timestamp)    |

### IEditable<T>

| Name     | Type    | Description                |
| -------- | ------- | -------------------------- |
| value    | T       | Field value                |
| editable | boolean | Whether field is editable   |

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+29",
  "success": true,
  "code": "200ISF0001",
  "message": "List successfully",
  "payload": {
    "data": [
      {
        "company": {
          "id": 10000001,
          "imageId": "https://example.com/images/burger-king.png",
          "name": "BURGER KING",
          "taxId": "12345678",
          "startDate": 1725372460,
          "createdAt": 1725372460,
          "updatedAt": 1725372460,
          "isPrivate": false
        },
        "tag": "financial",
        "order": 1,
        "role": {
          "id": 1,
          "name": "ADMIN",
          "permissions": [
            "READ",
            "WRITE",
            "DELETE"
          ],
          "createdAt": 1725372460,
          "updatedAt": 1725372460
        },
        "team": {
          "id": "10000001",
          "imageId": "https://example.com/images/team-a.png",
          "role": "owner",
          "name": {
            "value": "Joyce's Team A",
            "editable": true
          },
          "about": {
            "value": "Team A for BURGER KING",
            "editable": true
          },
          "profile": {
            "value": "https://isunfa.com",
            "editable": true
          },
          "planType": {
            "value": "enterprise",
            "editable": true
          },
          "totalMembers": 6,
          "totalAccountBooks": 3,
          "bankAccount": {
            "value": "12345678",
            "editable": true
          }
        },
        "isTransferring": true
      },
      {
        "company": {
          "id": 10000002,
          "imageId": "https://example.com/images/burger-queen.png",
          "name": "BURGER QUEEN",
          "taxId": "87654321",
          "startDate": 1725372460,
          "createdAt": 1725372460,
          "updatedAt": 1725372460,
          "isPrivate": false
        },
        "tag": "tax",
        "order": 2,
        "role": {
          "id": 2,
          "name": "MEMBER",
          "permissions": [
            "READ",
            "WRITE"
          ],
          "createdAt": 1725372460,
          "updatedAt": 1725372460
        },
        "team": {
          "id": "10000001",
          "imageId": "https://example.com/images/team-a.png",
          "role": "owner",
          "name": {
            "value": "Joyce's Team A",
            "editable": true
          },
          "about": {
            "value": "Team A for BURGER QUEEN",
            "editable": true
          },
          "profile": {
            "value": "https://isunfa.com",
            "editable": true
          },
          "planType": {
            "value": "enterprise",
            "editable": true
          },
          "totalMembers": 6,
          "totalAccountBooks": 3,
          "bankAccount": {
            "value": "12345678",
            "editable": true
          }
        },
        "isTransferring": false
      },
      {
        "company": {
          "id": 10000003,
          "imageId": "https://example.com/images/burger-knight.png",
          "name": "BURGER KNIGHT",
          "taxId": "13579246",
          "startDate": 1725372460,
          "createdAt": 1725372460,
          "updatedAt": 1725372460,
          "isPrivate": true
        },
        "tag": "all",
        "order": 3,
        "role": {
          "id": 1,
          "name": "ADMIN",
          "permissions": [
            "READ",
            "WRITE",
            "DELETE"
          ],
          "createdAt": 1725372460,
          "updatedAt": 1725372460
        },
        "team": {
          "id": "10000002",
          "imageId": "https://example.com/images/team-b.png",
          "role": "admin",
          "name": {
            "value": "Joyce's Team B",
            "editable": true
          },
          "about": {
            "value": "Team B for BURGER KNIGHT",
            "editable": true
          },
          "profile": {
            "value": "https://isunfa.com",
            "editable": true
          },
          "planType": {
            "value": "professional",
            "editable": true
          },
          "totalMembers": 2,
          "totalAccountBooks": 2,
          "bankAccount": {
            "value": "87654321",
            "editable": true
          }
        },
        "isTransferring": false
      }
    ],
    "page": 1,
    "totalPages": 1,
    "totalCount": 3,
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

# listteamaccountbook

- Description: 此 API 用於根據 `teamId` 查詢團隊所屬的帳本資訊，並支援 **分頁**。

## Request

### Request URL

```typescript
GET /api/v2/team/:teamId/account_book
```

### Parameters
| 參數名稱   | 類型   | 必填 | 描述 |
|-----------|------|------|------------|
| `teamId` | `string` | ✅ | 團隊 id |

### Query Parameters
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
GET /api/v2/team/:teamId/account_book?page={page}&pageSize={pageSize}
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | IPaginatedData<IAccountBookForUser[]> | Paginated list of account books |

### IPaginatedData

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| data            | IAccountBookForUser[]  | List of account books |
| page            | number   | Current page number                   |
| totalPages      | number   | Total number of pages                 |
| totalCount      | number   | Total number of items                 |
| pageSize        | number   | Items per page                        |
| hasNextPage     | boolean  | Whether there is a next page          |
| hasPreviousPage | boolean  | Whether there is a previous page      |

### **📌 `IAccountBookForUser` 物件格式**
| 參數名稱       | 類型           | 描述 |
|--------------|--------------|------------|
| `company`    | `ICompany`   | 公司資訊 |
| `tag`        | `string`     | 帳本類型標籤 (`accounting`, `auditing`, `consulting` 等) |
| `order`      | `number`     | 帳本排序 |
| `role`       | `IRole`      | 使用者在該帳本的角色 |

---

### **📌 `ICompany` 物件格式**
| 參數名稱   | 類型   | 描述 |
|-----------|------|------------|
| `id`  | `number` | 公司 ID |
| `imageId`  | `string` | 公司圖片 ID |
| `name`  | `string` | 公司名稱 |
| `taxId`  | `string` | 統一編號 |
| `startDate`  | `number` | 開始日期 (UNIX timestamp) |
| `createdAt`  | `number` | 創建時間 (UNIX timestamp) |
| `updatedAt`  | `number` | 更新時間 (UNIX timestamp) |
| `isPrivate`  | `boolean` | 是否為私有公司 (選填) |

---

### **📌 `IRole` 物件格式**
| 參數名稱   | 類型   | 描述 |
|-----------|------|------------|
| `id`  | `number` | 角色 ID |
| `name`  | `string` | 角色名稱 |
| `permissions`  | `string[]` | 該角色的權限 (如 `["view_reports", "edit_transactions"]`) |
| `createdAt`  | `number` | 角色創建時間 (UNIX timestamp) |
| `updatedAt`  | `number` | 角色更新時間 (UNIX timestamp) |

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
        "company": {
          "id": 1,
          "imageId": "/images/company_1.svg",
          "name": "Company A",
          "taxId": "12345678",
          "startDate": 1672531200,
          "createdAt": 1672531200,
          "updatedAt": 1672617600,
          "isPrivate": false
        },
        "tag": "accounting",
        "order": 1,
        "role": {
          "id": 1,
          "name": "Accountant",
          "permissions": ["view_reports", "edit_transactions"],
          "createdAt": 1672531200,
          "updatedAt": 1672617600
        }
      }
    ],
    "page": 1,
    "totalPages": 1,
    "totalCount": 1,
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

# requestTransferAccountBook

- Description: 
   - **申請將帳本轉移到另一個團隊**，所有相關數據（包含公司資料、財務紀錄）將會一起轉移。
   - **需要提供目標團隊 `fromTeamId`、`toTeamId`**，確保該團隊 **有權限且能夠管理** 該帳本。

## Request

### Request URL

```typescript
POST /api/v2/account_book/:accountBookId/transfer
```

### **Path Parameters**
| 參數名稱   | 類型   | 必填 | 描述 |
|-----------|------|------|------------|
| `accountBookId` | `number` | ✅ | 帳本 id |

### Request Example

```typescript
POST /api/v2/account_book/10001/transfer
```

### **Request Body**
```json
{
  "fromTeamId": 100001,
  "toTeamId": 100002,
}
```

| 參數名稱 | 類型   | 必填 | 描述 |
|-----------|------|------|------------------|
| `fromTeamId` | `number` | ✅ | 轉移帳本的原團隊 ID |
| `toTeamId` | `number` | ✅ | 接收帳本的目標團隊 ID |

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | ITransferLedger| 帳本轉移狀態 |

###
| 參數名稱         | 類型    | 描述 |
|-----------------|--------|------------|
| `accountBookId` | `number` | 帳本  ID |
| `fromTeamId` | `number` | 原始團隊 ID |
| `toTeamId`  | `number` | 目標團隊 ID |
| `status`        | `"TransferStatus" | 轉移結果 (`PENDING`, `COMPLETED`, `CANCELED`, `DECLINED`, `FAILED`) |
| `transferedAt` | `number` | 起始日期（UNIX 時間戳，單位：秒）|

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+20",
  "success": true,
  "code": "200ISF0000",
  "message": "User has left the team",
  "payload": {
    "fromTeamId": 100001,
    "toTeamId": 100002,
    "status": "PENDING"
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

# cancelTransferAccountBook

- Description: 
   - **取消申請將帳本轉移到另一個團隊**。

## Request

### Request URL

```typescript
GET /api/v2/account_book/:accountBookId/cancel
```

### **Path Parameters**
| 參數名稱   | 類型   | 必填 | 描述 |
|-----------|------|------|------------|
| `accountBookId` | `number` | ✅ | 帳本 id |

### Request Example

```typescript
GET /api/v2/account_book/10001/cancel
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | ITransferLedger| 帳本轉移狀態 |

###
| 參數名稱         | 類型    | 描述 |
|-----------------|--------|------------|
| `accountBookId` | `number` | 帳本  ID |
| `fromTeamId` | `number` | 原始團隊 ID |
| `toTeamId`  | `number` | 目標團隊 ID |
| `status`        | `"TransferStatus" | 轉移結果 (`PENDING`, `COMPLETED`, `CANCELED`, `DECLINED`, `FAILED`) |
| `transferedAt` | `number` | 起始日期（UNIX 時間戳，單位：秒）|

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+20",
  "success": true,
  "code": "200ISF0000",
  "message": "User has left the team",
  "payload": {
    "fromTeamId": 100001,
    "toTeamId": 100002,
    "status": "CANCELED"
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

# acceptTransferAccountBook

- Description: 
   - **接受其他團隊轉移過來的帳本**。

## Request

### Request URL

```typescript
GET /api/v2/account_book/:accountBookId/accept
```

### **Path Parameters**
| 參數名稱   | 類型   | 必填 | 描述 |
|-----------|------|------|------------|
| `accountBookId` | `number` | ✅ | 帳本 id |

### Request Example

```typescript
GET /api/v2/account_book/10001/accept
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | ITransferLedger| 帳本轉移狀態 |

###
| 參數名稱         | 類型    | 描述 |
|-----------------|--------|------------|
| `accountBookId` | `number` | 帳本  ID |
| `fromTeamId` | `number` | 原始團隊 ID |
| `toTeamId`  | `number` | 目標團隊 ID |
| `status`        | `"TransferStatus" | 轉移結果 (`PENDING`, `COMPLETED`, `CANCELED`, `DECLINED`, `FAILED`) |
| `transferedAt` | `number` | 起始日期（UNIX 時間戳，單位：秒）|

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+20",
  "success": true,
  "code": "200ISF0000",
  "message": "User has left the team",
  "payload": {
    "fromTeamId": 100001,
    "toTeamId": 100002,
    "status": "COMPLETED"
    "transferedAt": 1672617600,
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

# declineTransferAccountBook


- Description: 
   - **拒絕其他團隊轉移過來的帳本**。

## Request

### Request URL

```typescript
GET /api/v2/account_book/:accountBookId/decline
```

### **Path Parameters**
| 參數名稱   | 類型   | 必填 | 描述 |
|-----------|------|------|------------|
| `accountBookId` | `number` | ✅ | 帳本 id |

### Request Example

```typescript
GET /api/v2/account_book/10001/decline
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | ITransferLedger| 帳本轉移狀態 |

###
| 參數名稱         | 類型    | 描述 |
|-----------------|--------|------------|
| `accountBookId` | `number` | 帳本  ID |
| `fromTeamId` | `number` | 原始團隊 ID |
| `toTeamId`  | `number` | 目標團隊 ID |
| `status`        | `"TransferStatus" | 轉移結果 (`PENDING`, `COMPLETED`, `CANCELED`, `DECLINED`, `FAILED`) |
| `transferedAt` | `number` | 起始日期（UNIX 時間戳，單位：秒）|

### Response Example

```json
{
  "powerby": "iSunFA v0.9.1+20",
  "success": true,
  "code": "200ISF0000",
  "message": "User has left the team",
  "payload": {
    "fromTeamId": 100001,
    "toTeamId": 100002,
    "status": "DECLINED"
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

# connectAccountBookByBookId

- description: Connect to a specific account book by its ID

## Request

### Request url

```typescript
GET /account_book/:accountBookId/connect
```

### Parameters

| name          | type   | description                    | required | default |
| ------------- | ------ | ------------------------------ | -------- | ------- |
| accountBookId | number | ID of the account book         | true     | --      |

### Request Example

```typescript
GET /account_book/1/connect
```

## Response

### Response Parameters

| name    | type    | description                                      |
| ------- | ------- | ------------------------------------------------ |
| powerby | string  | Version of the API                               |
| success | boolean | Indicates whether the request was successful     |
| code    | string  | Response code                                    |
| message | string  | Detailed message of the request result           |
| payload | object  | IAccountBook object                              |

### IAccountBook Interface

The payload adheres to the IAccountBook interface which contains the following fields:

| name      | type    | description                                        |
| --------- | ------- | -------------------------------------------------- |
| id        | number  | Unique identifier of the account book              |
| imageId   | string  | URL of the account book image                      |
| name      | string  | Name of the account book                           |
| taxId     | string  | Tax identification number                          |
| startDate | number  | Start date as a Unix timestamp                     |
| createdAt | number  | Creation timestamp                                 |
| updatedAt | number  | Update timestamp                                   |
| isPrivate | boolean | Indicates if the account book is private           |

### Response Example

- **Success**

```json
{
    "powerby": "iSunFA v0.9.1+71",
    "success": true,
    "code": "200ISF0002",
    "message": "Get successfully",
    "payload": {
        "id": 10000004,
        "imageId": "https://storage.googleapis.com/mermer-offical-km/ISunFa/c3af5a74-ac6e-4fae-85fc-bacc632b3022.svg",
        "name": "second company",
        "taxId": "4864648",
        "startDate": 1725372616,
        "createdAt": 1725372616,
        "updatedAt": 1725372616,
        "isPrivate": true
    }
}
```

- **Failed**

```json
{
    "powerby": "iSunFA v0.9.1+71",
    "success": false,
    "code": "404ISF0000",
    "message": "Resource not found",
    "payload": null
}
```

# getAccountBookInfoByBookId

- description: Get account book info by book ID

## Request

### Request url

```ts
GET /account_book/:accountBookId/info
```

### Parameters

| Parameter | Type | Description | Required | Default |
|-----------|------|-------------|----------|---------|
| accountBookId | string | The ID of the account book | Yes | -- |

### Request Example

```typescript
GET /account_book/123/info
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | IAccountBookDetails | Account book detailed data |

### IAccountBookDetails

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| id              | string   | Account book ID                       |
| name            | string   | Account book name                     |
| taxId           | string   | Account book tax ID                   |
| taxSerialNumber | string   | Account book tax serial number       |
| representativeName | string   | Account book representative name     |
| country         | ICountry   | Account book country                 |
| phoneNumber     | string   | Account book phone number            |
| address         | string   | Account book address                 |
| startDate       | number   | Account book start date, timestamp in seconds     |
| createdAt       | number   | Creation timestamp, seconds           |
| updatedAt       | number   | Last update timestamp, seconds        |

### ICountry

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| id              | string   | Country ID                       |
| code            | string   | Country code                     |
| name            | string   | Country name                     |
| localeKey       | string   | Country locale key                 |
| currencyCode    | string   | Country currency code             |
| phoneCode       | string   | Country phone code                 |
| phoneExample    | string   | Country phone example             |


### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v0.9.1+34",
    "success": true,
    "code": "200ISF0002",
    "message": "Get successfully",
    "payload": {
        "id": "1238",
        "name": "Account Book Name",
        "taxId": "1234567890",
        "taxSerialNumber": "1234567890",
        "representativeName": "Representative Name",
        "country": {
            "id": "123456",
            "code": "tw",
            "name": "Taiwan",
            "localeKey": "tw",
            "currencyCode": "TWD",
            "phoneCode": "+886",
            "phoneExample": "0912345678"
        },
        "phoneNumber": "0912345678",
        "address": "No. 1, Section 5, Xinyi Road, Xinyi District, Taipei City 110, Taiwan",
        "startDate": 1609459200,
        "createdAt": 1609459200,
        "updatedAt": 1609459200
    }
}
```

- Failed response

```json
{
  "powerby": "iSunFA v0.9.1+34",
  "success": false,
  "code": "404ISF0000",
  "message": "Resource not found",
  "payload": null
}
```

# updateAccountBook

- description: Update account book by book ID

## Request

### Request url

```typescript
PUT /account_book/:accountBookId
```

### Parameters

| Parameter | Type | Description | Required | Default |
|-----------|------|-------------|----------|---------|
| accountBookId | string | The ID of the account book | Yes | -- |

### Body

| Name | Type | Description | Required | Default |
|------|------|-------------|----------|---------|
| action | string | enum: `ACCOUNT_BOOK_UPDATE_ACTION` | Yes | -- |
| isPrivate | boolean | Account book visibility (false for public, true for private) | No | -- |
| tag | string | Work tag | No | -- |

### Request Example

```typescript
PUT /account_book/10001285

const body = {
    "action": "updateVisibility",
    "isPrivate": false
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
| payload | IResponse | Updated account book data |

### IResponse

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| teamId          | number   | Team ID                               |
| company         | IAccountBook | Company (account book) information    |
| tag             | string   | Work tag                              |
| order           | number   | Order of the account book             |
| role            | IRole    | User role information                 |

### IAccountBook

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| id              | number   | Account book ID                       |
| name            | string   | Account book name                     |
| taxId           | string   | Account book tax ID                   |
| isPrivate       | boolean  | Account book visibility status        |
| startDate       | number   | Start date timestamp, seconds         |
| createdAt       | number   | Creation timestamp, seconds           |
| updatedAt       | number   | Last update timestamp, seconds        |
| imageId         | string   | Image URL of the account book         |

### IRole

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| id              | number   | Role ID                               |
| type            | string   | Role type                             |
| name            | string   | Role name                             |
| permissions     | array    | Role permissions                      |
| createdAt       | number   | Creation timestamp, seconds           |
| updatedAt       | number   | Last update timestamp, seconds        |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v0.9.1+60",
    "success": true,
    "code": "200ISF0003",
    "message": "Update successfully",
    "payload": {
        "teamId": 6,
        "company": {
            "id": 10001285,
            "name": "asdf",
            "taxId": "6545968113165",
            "isPrivate": false,
            "startDate": 1741667417,
            "createdAt": 1741667417,
            "updatedAt": 1741669535,
            "imageId": "https://storage.googleapis.com/mermer-offical-km/ISunFa/ab664d51-b7a9-44f3-920f-43133561bfc9.svg"
        },
        "tag": "financial",
        "order": 1,
        "role": {
            "id": 1003,
            "type": "Company",
            "name": "Owner",
            "permissions": [],
            "createdAt": 1,
            "updatedAt": 1
        }
    }
}
```

- Failed response

```json
{
  "powerby": "iSunFA v0.9.1+60",
  "success": false,
  "code": "404ISF0000",
  "message": "Resource not found",
  "payload": null
}
```

# createAccountBook

- description: create a account book

## Request

### Request url

```typescript
POST /user/:userId/account_book
```

### body

| name  | type   | description           |
| ----- | ------ | --------------------- |
| name  | string | name of the company   |
| taxId | string | tax Id of the company |
| tag   | string | tag of the company    |
| teamId | number | team id of the company |

### Request Example

```typescript
POST /user/10003/account_book

const body = {
  "teamId": 5,    
  "name": "四月第一間公司",
  "taxId": "8985432435164855",
  "tag": "ALL"
}
```

## Response

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | ICompanyAndRole       | response data                                 |

### ICompanyAndRole

| name              | type                    | description                                   |
|-------------------|-------------------------|-----------------------------------------------|
| company           | ICompany                | Company information                           |
| role              | IRole                   | Role information                              |
| tag               | string                  | Tag or label associated with the company      |

#### ICompany

| name       | type    | description                            |
|------------|---------|----------------------------------------|
| id         | number  | Primary Key                            |
| imageId    | string  | ID of the associated image             |
| name       | string  | Name of the company                    |
| taxId      | string  | Tax identification number              |
| startDate  | number  | Start date of the company (timestamp)  |
| createdAt  | number  | Timestamp when created                 |
| updatedAt  | number  | Timestamp when updated                 |

#### IRole

| name       | type    | description                            |
|------------|---------|----------------------------------------|
| id         | number  | Primary Key                            |
| name       | string  | Name of the role                       |
| permission | string  | Permission of the role                 |
| createdAt  | number  | Timestamp when created                 |
| updatedAt  | number  | Timestamp when updated                 |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v0.9.2+33",
    "success": true,
    "code": "200ISF0000",
    "message": "Success",
    "payload": {
        "id": 10001296,
        "teamId": 5,
        "userId": 10000003,
        "imageId": "https://storage.googleapis.com/mermer-offical-km/ISunFa/4aef9eb0-1cda-430c-9cb6-32df201be2e0.svg",
        "name": "四月第一間公司",
        "taxId": "8985432435164855",
        "tag": "ALL",
        "startDate": 1745304494,
        "createdAt": 1745304494,
        "updatedAt": 1745304494,
        "isPrivate": false
    }
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v0.9.2+33",
    "success": false,
    "code": "405ISF0000",
    "message": "Method not allowed",
    "payload": null
}
```

# updateAccountBookInfo

- description: Update account book information by book ID

## Request

### Request url

```ts
PUT /account_book/:accountBookId/info
```

### Parameters

| Parameter | Type | Description | Required | Default |
|-----------|------|-------------|----------|---------|
| accountBookId | string | The ID of the account book | Yes | -- |

### Request Body

| Name            | Type     | Description                           | Required |
| --------------- | -------- | ------------------------------------- | -------- |
| name            | string   | Account book name                     | No       |
| taxId           | string   | Account book tax ID                   | No       |
| taxSerialNumber | string   | Account book tax serial number        | No       |
| representativeName | string | Account book representative name     | No       |
| country         | string   | Country code                          | No       |
| phoneNumber     | string   | Account book phone number             | No       |
| address         | string   | Account book address                  | No       |
| startDate       | number   | Account book start date, timestamp in seconds | No |

### Request Example

```typescript
PUT /account_book/123/info
Content-Type: application/json

{
  "name": "Updated Account Book Name",
  "taxId": "9876543210",
  "taxSerialNumber": "9876543210",
  "representativeName": "New Representative Name",
  "country": "en",
  "phoneNumber": "123456987654321",
  "address": "No. 2, Section 5, Xinyi Road, Xinyi District, Taipei City 110, Taiwan",
  "startDate": 1620000000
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
| payload | IAccountBookDetails | Updated account book detailed data |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v0.9.1+131",
    "success": true,
    "code": "200ISF0003",
    "message": "Update successfully",
    "payload": {
        "id": "10000003",
        "name": "Updated Account Book Name",
        "taxId": "9876543210",
        "taxSerialNumber": "9876543210",
        "representativeName": "New Representative Name",
        "country": {
            "id": "10000001",
            "code": "cn",
            "name": "China",
            "localeKey": "cn",
            "currencyCode": "CNY",
            "phoneCode": "+86",
            "phoneExample": "13912345678"
        },
        "phoneNumber": "123456987654321",
        "address": "No. 2, Section 5, Xinyi Road, Xinyi District, Taipei City 110, Taiwan",
        "startDate": 1620000000,
        "createdAt": 1725372497,
        "updatedAt": 1744279829
    }
}
```

- Failed response

```json
{
  "powerby": "iSunFA v0.9.1+131",
  "success": false,
  "code": "404ISF0000",
  "message": "Resource not found",
  "payload": null
}
```

```json
{
  "powerby": "iSunFA v0.9.1+131",
  "success": false,
  "code": "400ISF0001",
  "message": "Invalid request parameters",
  "payload": null
}
```

# deleteAccountBook

- Description: Delete an account book by ID

## Request

### Request URL

```typescript
DELETE /account_book/:accountBookId
```

### Parameters

| name           | type   | description                  | required | default |
| -------------- | ------ | ---------------------------- | -------- | ------- |
| accountBookId  | number | ID of the account book       | true     | --      |

### Request Example

```typescript
DELETE /account_book/10000003
```

## Response

### Response Parameters

| name    | type             | description                                   |
| ------- | ---------------- | --------------------------------------------- |
| powerby | string           | the version of the API                        |
| success | boolean          | true or false                                 |
| code    | string           | response code                                 |
| message | string           | a message detailing the result of the request |
| payload | IAccountBook     | deleted account book information              |

### IAccountBook

| name       | type    | description                                |
|------------|---------|------------------------------------------- |
| id         | number  | Account book ID                            |
| teamId     | number  | Team ID                                    |
| userId     | number  | User ID                                    |
| imageId    | string  | URL of the account book image              |
| name       | string  | Name of the account book                   |
| taxId      | string  | Tax identification number                  |
| tag        | string  | Tag or label associated with account book  |
| startDate  | number  | Start date of the account book (timestamp) |
| createdAt  | number  | Timestamp when created                     |
| updatedAt  | number  | Timestamp when updated                     |
| isPrivate  | boolean | Whether the account book is private        |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v0.9.2+14",
    "success": true,
    "code": "200ISF0000",
    "message": "Success",
    "payload": {
        "id": 10000003,
        "teamId": 6,
        "userId": 10000003,
        "imageId": "https://storage.googleapis.com/mermer-offical-km/ISunFa/e721a0db-1bf9-4f8d-9ddc-c5b.svg",
        "name": "first company",
        "taxId": "468546",
        "tag": "ALL",
        "startDate": 1725372497,
        "createdAt": 1725372497,
        "updatedAt": 1744879466,
        "isPrivate": false
    }
}
```

- Failed response

```json
{
    "powerby": "iSunFA v0.9.2+14",
    "success": false,
    "code": "404ISF0000",
    "message": "Resource not found",
    "payload": null
}
```

# disconnectAccountBook

- description: Disconnect from a specific account book

## Request

### Request url

```typescript
GET /account_book/:accountBookId/disconnect
```

### Parameters

| name          | type   | description                    | required | default |
| ------------- | ------ | ------------------------------ | -------- | ------- |
| accountBookId | number | ID of the account book         | true     | --      |

### Request Example

```typescript
GET /account_book/1/disconnect
```

## Response

### Response Parameters

| name    | type    | description                                      |
| ------- | ------- | ------------------------------------------------ |
| powerby | string  | Version of the API                               |
| success | boolean | Indicates whether the request was successful     |
| code    | string  | Response code                                    |
| message | string  | Detailed message of the request result           |
| payload | object  | Response data                                    |

### Response Example

- **Success**

```json
{
    "powerby": "iSunFA v0.9.2+18",
    "success": true,
    "code": "200ISF0000",
    "message": "Success",
    "payload": {
        "success": true
    }
}
```

- **Failed**

```json
{
    "powerby": "iSunFA v0.9.2+18",
    "success": false,
    "code": "500ISF0000",
    "message": "Internal service error",
    "payload": null
}
```

# listAccountBookInfoByUserID

- description: Get a list of account books with detailed information for the current user

## Request

### Request url

```typescript
GET /user/:userId/account_book/info
```

### Query Parameters

| name      | type   | description                               | required | default |
| --------- | ------ | ----------------------------------------- | -------- | ------- |
| page      | number | Page number for pagination                | false    | 1       |
| pageSize  | number | Number of items per page                  | false    | 10      |
| sortOption| string | Sort option in format "field:direction" (e.g. CreatedAt:desc) | false | CreatedAt:desc |
| searchQuery| string | Search query for filtering account books | false | -- |

### Parameters

| name   | type   | description          | required | default |
| ------ | ------ | -------------------- | -------- | ------- |
| userId | string | ID of the user       | true     | --      |

### Request Example

```typescript
GET /user/10000003/account_book/info?page=1&pageSize=5&sortOption=CreatedAt:desc&searchQuery=
```

## Response

### Response Parameters

| name    | type                   | description                                      |
| ------- | ---------------------- | ------------------------------------------------ |
| powerby | string                 | Version of the API                               |
| success | boolean                | Indicates whether the request was successful     |
| code    | string                 | Response code                                    |
| message | string                 | Detailed message of the request result           |
| payload | IPaginatedData<IAccountBookInfoWithTeam[]> | Response data containing account books list     |

### IPaginatedData<IAccountBookInfoWithTeam[]> Interface

| name           | type                 | description                                    |
| -------------- | -------------------- | ---------------------------------------------- |
| data           | IAccountBookInfoWithTeam[] | Array of account book details                  |
| page           | number               | Current page number                            |
| pageSize       | number               | Number of items per page                       |
| totalCount     | number               | Total number of account books                  |
| totalPages     | number               | Total number of pages                          |
| hasNextPage    | boolean              | Whether there is a next page                   |
| hasPreviousPage| boolean              | Whether there is a previous page                |
| sort           | ISortOption[]        | Array of sort options applied                  |

### IAccountBookInfoWithTeam Interface

| Name             | Type      | Description                           |
| ---------------- | --------- | ------------------------------------- |
| id               | string    | Account book ID                       |
| teamId           | number    | Team ID                               |
| userId           | number    | User ID                               |
| imageId          | string    | Account book image ID                 |
| name             | string    | Account book name                     |
| taxId            | string    | Account book tax ID                   |
| tag              | string    | Account book tag                      |
| startDate        | number    | Account book start date (timestamp)   |
| createdAt        | number    | Creation timestamp                    |
| updatedAt        | number    | Last update timestamp                 |
| team             | ITeam     | Team information                      |
| isTransferring   | boolean   | Whether transfer is in progress       |
| taxSerialNumber  | string    | Account book tax serial number        |
| representativeName | string  | Account book representative name      |
| country          | ICountry  | Account book country                  |
| phoneNumber      | string    | Account book phone number             |
| address          | string    | Account book address                  |

### ITeam Interface

| Name             | Type            | Description                |
| ---------------- | --------------- | -------------------------- |
| id               | number          | Team ID                    |
| imageId          | string          | Team image ID              |
| role             | string          | User's role in team        |
| name             | IEditable<string> | Team name                |
| about            | IEditable<string> | Team description         |
| profile          | IEditable<string> | Team profile URL         |
| planType         | IEditable<string> | Subscription plan type   |
| totalMembers     | number          | Total number of members    |
| totalAccountBooks| number          | Total number of account books |
| bankAccount      | IEditable<string> | Bank account information |
| expiredAt        | number          | Subscription expiry timestamp |
| inGracePeriod    | boolean         | Whether in grace period    |
| gracePeriodEndAt | number          | Grace period end timestamp |

### IEditable<T> Interface

| Name     | Type    | Description                |
| -------- | ------- | -------------------------- |
| value    | T       | Field value                |
| editable | boolean | Whether field is editable  |

### ICountry Interface

| Name            | Type     | Description                |
| --------------- | -------- | -------------------------- |
| id              | string   | Country ID                 |
| code            | string   | Country code               |
| name            | string   | Country name               |
| localeKey       | string   | Country locale key         |
| currencyCode    | string   | Country currency code      |
| phoneCode       | string   | Country phone code         |
| phoneExample    | string   | Country phone example      |

### ISortOption Interface

| Name            | Type     | Description                |
| --------------- | -------- | -------------------------- |
| sortBy          | string   | Field to sort by           |
| sortOrder       | string   | Sort direction (asc or desc) |

### Response Example

- **Success**

```json
{
    "powerby": "iSunFA v0.10.0+16",
    "success": true,
    "code": "200ISF0000",
    "message": "Success",
    "payload": {
        "data": [
            {
                "id": "10001301",
                "teamId": 83,
                "userId": 10000003,
                "imageId": "10008192",
                "name": "１546546pdated Account Book Name",
                "taxId": "9876543210",
                "tag": "ALL",
                "startDate": 1620000000,
                "createdAt": 1746434549,
                "updatedAt": 1746434549,
                "team": {
                    "id": 83,
                    "imageId": "",
                    "role": "VIEWER",
                    "name": {
                        "value": "Shirley second owner team",
                        "editable": false
                    },
                    "about": {
                        "value": "",
                        "editable": false
                    },
                    "profile": {
                        "value": "",
                        "editable": false
                    },
                    "planType": {
                        "value": "BEGINNER",
                        "editable": false
                    },
                    "totalMembers": 0,
                    "totalAccountBooks": 0,
                    "bankAccount": {
                        "value": "",
                        "editable": false
                    },
                    "expiredAt": 0,
                    "inGracePeriod": false,
                    "gracePeriodEndAt": 0
                },
                "isTransferring": false,
                "taxSerialNumber": "9876543210",
                "representativeName": "New Representative Name",
                "country": {
                    "id": "10000001",
                    "code": "cn",
                    "name": "China",
                    "localeKey": "cn",
                    "currencyCode": "CNY",
                    "phoneCode": "+86",
                    "phoneExample": "13912345678"
                },
                "phoneNumber": "123456987654321",
                "address": "No. 2, Section 5, Xinyi Road, Xinyi District, Taipei City 110, Taiwan"
            },
            {
                "id": "10000484",
                "teamId": 5,
                "userId": 10000002,
                "imageId": "10002885",
                "name": "侯侯做代誌",
                "taxId": "0987654321",
                "tag": "ALL",
                "startDate": 1729675781,
                "createdAt": 1729675781,
                "updatedAt": 1729675781,
                "team": {
                    "id": 5,
                    "imageId": "",
                    "role": "VIEWER",
                    "name": {
                        "value": "MerMer",
                        "editable": false
                    },
                    "about": {
                        "value": "",
                        "editable": false
                    },
                    "profile": {
                        "value": "",
                        "editable": false
                    },
                    "planType": {
                        "value": "BEGINNER",
                        "editable": false
                    },
                    "totalMembers": 0,
                    "totalAccountBooks": 0,
                    "bankAccount": {
                        "value": "",
                        "editable": false
                    },
                    "expiredAt": 0,
                    "inGracePeriod": false,
                    "gracePeriodEndAt": 0
                },
                "isTransferring": false,
                "taxSerialNumber": "",
                "representativeName": "",
                "country": {
                    "id": "10000000",
                    "code": "tw",
                    "name": "Taiwan",
                    "localeKey": "tw",
                    "currencyCode": "TWD",
                    "phoneCode": "+886",
                    "phoneExample": "0912345678"
                },
                "phoneNumber": "",
                "address": ""
            }
        ],
        "page": 1,
        "totalPages": 1,
        "totalCount": 2,
        "pageSize": 2,
        "hasNextPage": false,
        "hasPreviousPage": false,
        "sort": [
            {
                "sortBy": "CreatedAt",
                "sortOrder": "desc"
            }
        ]
    }
}
```

- **Failed**

```json
{
    "powerby": "iSunFA v0.9.2+25",
    "success": false,
    "code": "401ISF0000",
    "message": "Unauthorized",
    "payload": null
}
```

# updateAccountBookIcon

- description: Update the icon of an account book

## Request

### Request url

```typescript
PUT /account_book/:accountBookId/icon
```

### Parameters

| name          | type   | description                    | required | default |
| ------------- | ------ | ------------------------------ | -------- | ------- |
| accountBookId | number | ID of the account book         | true     | --      |

### Body

| name    | type   | description                                |
| ------- | ------ | ------------------------------------------ |
| fileId  | number | ID of the file to set as the account book icon |

### Request Example

```typescript
PUT /account_book/10000003/icon

const body = {
    "fileId": 10008175
}
```

## Response

### Response Parameters

| name    | type           | description                                      |
| ------- | -------------- | ------------------------------------------------ |
| powerby | string         | Version of the API                               |
| success | boolean        | Indicates whether the request was successful     |
| code    | string         | Response code                                    |
| message | string         | Detailed message of the request result           |
| payload | IAccountBook   | Updated account book data                        |

### IAccountBook Interface

| name      | type    | description                                    |
| --------- | ------- | ---------------------------------------------- |
| id        | number  | Unique identifier of the account book          |
| teamId    | number  | ID of the team that owns the account book      |
| userId    | number  | ID of the user that owns the account book      |
| imageId   | string  | ID of the account book icon                    |
| name      | string  | Name of the account book                       |
| taxId     | string  | Tax identification number                      |
| tag       | string  | Tag category of the account book               |
| startDate | number  | Start date as a Unix timestamp                 |
| createdAt | number  | Creation timestamp                             |
| updatedAt | number  | Update timestamp                               |
| isPrivate | boolean | Indicates if the account book is private         |


### Response Example

- **Success**

```json
{
    "powerby": "iSunFA v0.10.0",
    "success": true,
    "code": "200ISF0003",
    "message": "Update successfully",
    "payload": {
        "id": 10000003,
        "teamId": 6,
        "userId": 10000003,
        "imageId": "10008175",
        "name": "first company",
        "taxId": "468546",
        "tag": "FINANCIAL",
        "startDate": 1725372497,
        "createdAt": 1725372497,
        "updatedAt": 1745992963,
        "isPrivate": false
    }
}
```

- **Failed**

```json
{
    "powerby": "iSunFA v0.10.0",
    "success": false,
    "code": "404ISF0000",
    "message": "Resource not found",
    "payload": null
}
```
