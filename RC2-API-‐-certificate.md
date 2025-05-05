# 📄 Certificate RC2 API 文件

## 📋 Certificate RC2 條件欄位對照表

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

| 憑證類型 (`CertificateType`) | 額外必填欄位                                         |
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

> 🔸 註：`salesIdNumber` 並非 `isCertificateRC2Complete` 的條件，但實務上可能需填。

---

### 📤 Output 類型條件必填欄位

| 憑證類型 (`CertificateType`) | 額外必填欄位      |
| ------------------------ | ----------- |
| `OUTPUT_31`              | `buyerName` |
| `OUTPUT_32`              | `buyerName` |
| `OUTPUT_35`              | `buyerName` |
| `OUTPUT_36`              | `buyerName` |

> 🔸 註：`buyerIdNumber` 和 `isReturnOrAllowance` 雖存在於欄位結構中，但非必要。

---

## 🔍 List Certificate RC2 (Input)

### Request

**GET** `/api/certificate/rc2/input`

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

## 📄 Get Certificate RC2 (Input)

### Request

**GET** `/api/certificate/rc2/input/:certificateId?accountBookId=123`

| 參數名稱            | 類型     | 說明            | 是否必填 | 範例   |
| --------------- | ------ | ------------- | ---- | ---- |
| `certificateId` | number | 憑證 ID（URL 參數） | ✅    | 1001 |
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

## ➕ Create Certificate RC2 (Input)

### Request

**POST** `/api/certificate/rc2/input/:certificateId?accountBookId=123`

| 欄位              | 類型        | 說明              | 是否必填  |
| --------------- | --------- | --------------- | ----- |
| `direction`     | `"INPUT"` | 固定為 INPUT       | ✅     |
| `type`          | enum      | 憑證類型            | ✅     |
| `issuedDate`    | number    | 發票日期（timestamp） | ✅     |
| `no`            | string    | 發票號碼            | ✅     |
| `currencyCode`  | enum      | 幣別              | ✅     |
| `taxType`       | enum      | 稅別              | ✅     |
| `netAmount`     | number    | 未稅金額            | ✅     |
| `taxAmount`     | number    | 稅額              | ✅     |
| `totalAmount`   | number    | 含稅金額            | ✅     |
| `deductionType` | enum      | 扣抵類型            | 條件式必填 |
| `salesName`     | string    | 銷售方名稱           | 條件式必填 |
| `salesIdNumber` | string    | 銷售方統編           | 選填    |

### Response

與 `getCertificateRC2Input` 回傳內容相同

---

## 🔧 Update Certificate RC2 (Input)

### Request

**PUT** `/api/certificate/rc2/input/:certificateId?accountBookId=123`

Body 為部分欄位即可（`Partial<CertificateRC2Input>`）

### Response

同上，回傳更新後完整資料。

---

## ❌ Delete Certificate RC2

### Request

**DELETE** `/api/certificate/rc2/input/:certificateId?accountBookId=123`

### Response

```json
{
  "success": true
}
```


---

## 📥 Input / 📤 Output 區分說明

CertificateRC2 資料結構分為 `Input` 與 `Output` 兩種方向，各自使用不同 schema：

* `CertificateRC2InputSchema`: direction 固定為 `"INPUT"`
* `CertificateRC2OutputSchema`: direction 固定為 `"OUTPUT"`

---

## 📌 條件必填欄位對照表

### ✅ 共通必填欄位（Input / Output 共用）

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

### 📥 Input 類型條件必填欄位

| `CertificateType` | 額外必填欄位                                         |
| ----------------- | ---------------------------------------------- |
| `INPUT_21`        | `deductionType`, `salesName`                   |
| `INPUT_22`        | `deductionType`, `salesName`                   |
| `INPUT_23`        | `deductionType`, `salesName`                   |
| `INPUT_24`        | `deductionType`, `salesName`                   |
| `INPUT_25`        | `deductionType`, `salesName`, `isSharedAmount` |
| `INPUT_26`        | `deductionType`, `salesName`                   |
| `INPUT_27`        | `deductionType`, `salesName`                   |
| `INPUT_28`        | `deductionType`                                |
| `INPUT_29`        | `deductionType`                                |

> 🔸 `salesIdNumber` 雖存在但不是條件必填欄位。

### 📤 Output 類型條件必填欄位

| `CertificateType` | 額外必填欄位      |
| ----------------- | ----------- |
| `OUTPUT_31`       | `buyerName` |
| `OUTPUT_32`       | `buyerName` |
| `OUTPUT_35`       | `buyerName` |
| `OUTPUT_36`       | `buyerName` |

---

## 🔍 List Certificate RC2 (Input)

### Request

**GET** `/api/certificate/rc2/input`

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
    { "sortBy": "createAt", "sortOrder": "desc" }
  ]
}
```

---

## 📄 Get Certificate RC2 (Input)

### Request

**GET** `/api/certificate/rc2/input/:certificateId?accountBookId=123`

### Response

與上方資料結構相同。

---

## 🔍 List Certificate RC2 (Output)

### Request

**GET** `/api/certificate/rc2/output`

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

## 📄 Get Certificate RC2 (Output)

### Request

**GET** `/api/certificate/rc2/output/:certificateId?accountBookId=123`

### Response

與 List Certificate RC2 (Output) 的資料結構相同。

### Request

**GET** `/api/certificate/rc2/input/:certificateId?accountBookId=123`

### Response

與上方資料結構相同。


## ➕ Create Certificate RC2 (Output)

### Request

**POST** `/api/certificate/rc2/output/:certificateId?accountBookId=123`

Body 使用 `CertificateRC2OutputSchema.omit({ id, createdAt, updatedAt, deletedAt })`。

完整欄位如下：

| 欄位名稱                            | 類型                   | 是否必填 | 備註                    |
| ------------------------------- | -------------------- | ---- | --------------------- |
| `accountBookId`                 | number               | ✅    | 透過 query 提供，不在 body 中 |
| `fileId`                        | number               | ✅    |                       |
| `uploaderId`                    | number               | ✅    |                       |
| `direction`                     | 'OUTPUT'             | ✅    | 固定值                   |
| `aiResultId`                    | string               | ✅    |                       |
| `aiStatus`                      | string               | ✅    |                       |
| `type`                          | CertificateType enum | ✅    |                       |
| `issuedDate`                    | number               | ✅    | timestamp 格式          |
| `no`                            | string               | ✅    | 發票號碼                  |
| `currencyCode`                  | CurrencyCode enum    | ✅    |                       |
| `taxType`                       | TaxType enum         | ✅    |                       |
| `taxRate`                       | number \| null       | ❌    |                       |
| `netAmount`                     | number               | ✅    |                       |
| `taxAmount`                     | number               | ✅    |                       |
| `totalAmount`                   | number               | ✅    |                       |
| `isGenerated`                   | boolean              | ✅    |                       |
| `totalOfSummarizedCertificates` | number \| null       | ❌    |                       |
| `carrierSerialNumber`           | string \| null       | ❌    |                       |
| `otherCertificateNo`            | string \| null       | ❌    |                       |
| `buyerName`                     | string \| null       | ⚠️   | 僅部分類型需填               |
| `buyerIdNumber`                 | string \| null       | ❌    |                       |
| `isReturnOrAllowance`           | boolean \| null      | ❌    |                       |

### Response

與 Get Certificate RC2 (Output) 相同。

---

## 🔧 Update Certificate RC2 (Output)

### Request

**PUT** `/api/certificate/rc2/output/:certificateId?accountBookId=123`

Body 可只填入部分欄位（Partial Schema）。

### Response

與 Get Certificate RC2 (Output) 相同。

---

## ❌ Delete Certificate RC2

### Request

**DELETE** `/api/certificate/rc2/input/:certificateId?accountBookId=123`

### Response

```json
{
  "success": true
}
```
