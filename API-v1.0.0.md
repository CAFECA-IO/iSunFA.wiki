## API code
API code example : `A011001 `

The initial letter 'A' indicates that the API is located in a folder whose name begins with 'A'. Following this, the first two digits '01' specify the API's position in a sequence of folders, suggesting that it is the first folder starting with 'A'. The third digit '1' denotes the API's position within a subsequence of folders inside the initial folder starting with 'A', indicating it is in the first subfolder. Lastly, the final three digits '001' represent the API's sequence number within the subfolder, meaning it is the first API listed there. 

# API list
### BaseUrl: `/api/v1`

- [A010001](#listAdmin) - `GET /company/:companyId/admin` - `ISFMK00031`, `ISFMK00040`
- [A010002](#getAdminById) - `GET /company/:companyId/admin/:AdminId` - `ISFMK00031`, `ISFMK00040`
- [A010003](#createAdmin) - `POST /company/:companyId/admin` - `ISFMK00040`
- [A010004](#updateAdminById) - `PUT /company/:companyId/admin/:AdminId` - `ISFMK00040`
- [A010005](#deleteAdminById) - `DELETE /company/:companyId/admin/:AdminId` - `ISFMK00040`
- [A020001](#getAuditReports) - `GET /audit_reports` - [iSunFA-Landing-page-Animation10](https://www.figma.com/file/4PS1QfFhlwIrJ5WwyDcWws/iSunFA-Landing-page?type=design&node-id=497%3A34413&mode=design&t=EuAwNRnYY71DBubL-1)
- [A030001](#getAnAccountingJournalDetails) - `GET /company/:companyId/accounting/:id` - `ISFMK00024`
- [A040001](#getOwnAccounts) - `GET /company/:companyId/account?type=&liquidity=` - `ISFMK00040`
- [A040002](#createNewAccountingAccount) - `POST /company/:companyId/account` - `ISFMK00040`
- [A040003](#updateOwnAccountInfoById) - `PUT /company/:companyId/account/:id` - `ISFMK00040`
- [A040004](#deleteOwnAccountById) - `DELETE /company/:companyId/account/:id` - `ISFMK00040`
- [A050001](#getPublicAccounts) - `GET /account_public` - `ISFMK00031`
- [A060001](#createassetmanagement-isfmk00052) - `POST /company/:companyId/projects/asset_management` - `ISFMK00052`
- [A060002](#getAssetManagement-isfmk00052) - `GET /company/:companyId/projects/asset_management/:id` - `ISFMK00052`
- [A060003](#updateAssetManagement-isfmk00052) - `PUT /company/:companyId/projects/asset_management/:id` - `ISFMK00052`
- [C010001](#listClient) - `GET /company/:companyId/client` - `ISFMK00032`
- [C010002](#getClientById) - `GET /company/:companyId/client/:clientId` - `ISFMK00032`
- [C010003](#createClient) - `POST /company/:companyId/client` - `ISFMK00032`
- [C010004](#updateClientById) - `PUT /company/:companyId/client/:clientId` - `ISFMK00032`
- [C010005](#deleteClientById) - `DELETE /company/:companyId/client/:clientId` - `ISFMK00032`
- [C020001](#getCertificate) - `GET /company/:companyId/certificate/:clientId`
- [C030001](#listcontracts-isfmk00003) - `GET /company/:companyId/contracts` - `ISFMK00003`
- [C031001](#getcontract-isfmk0008) - `GET /company/:companyId/contracts/:companyId`-`ISFMK0008`
- [C030002](#createcontract-isfmk00011) - `POST /company/:companyId/contracts` - `ISFMK00011`
- [C030003](#updatecontract-isfmk00011) - `PUT /company/:companyId/contracts/:contractId` - `ISFMK00011`
- [C031002](#uploadContractDocumentImage-isfmk00016) - `POST /company/:companyId/contracts/document/upload` - `ISFMK00016`
- [C031003](#getContractOcrProcessingStatus-isfmk00016) - `GET /company/:companyId/contracts/document/:resultId/process_status/` - `ISFMK00016`
- [C031004](#getContractOcrProcessedData-isfmk00016) - `GET /company/:companyId/contracts/document/:resultId/result` - `ISFMK00016`
- [E010001](#getAllEmployees) - `GET /company/:companyId/employees` - `ISFMK00041`
- [E010002](#getAnEmployee) - `GET /company/:companyId/employees/:employeeId` - `ISFMK00041`
- [E010003](#createAnEmployee) - `POST /company/:companyId/employees` - `ISFMK00041`
- [E010004](#deleteAnEmployee) - `DELETE /company/:companyId/employees/:employeeId` - `ISFMK00041`
- [E010005](#updateAnEmployee) - `PUT /company/:companyId/employees/:employeeId` - `ISFMK00041`
- [E011001](#getAllDepartments) - `GET /company/:companyId/employees/departments` - `ISFMK00041`
- [I010001](#getInvoice) - `GET /company/:companyId/invoice/:id`
- [J010001](#uploadJournalDocumentImage) - `POST /company/:companyId/journals/document/upload` - `ISFMK00015` `ISFMK00035` 
- [J010002](#getjournalProcessingStatus) - `GET /company/:companyId/journals/document/process_status/:resultId` - `ISFMK00015` `ISFMK00035` 
- [J010003](#getProcessedJournalData) - `GET /company/:companyId/journals/document/result/:resultId` - `ISFMK00015` `ISFMK00035` 
- [J020001](#createIncomeExpenseJournal) - `POST /company/:companyId/journals/add` - `ISFMK00015` `ISFMK00035` 
- [K011001](#authorityKYC) - `POST /company/:companyId/kyc/authority`
- [K012001](#entityKYC) - `POST /company/:companyId/kyc/entity`
- [L010001](#sign-up) - `POST /auth/sign-up` - `ISFMK00001`
- [L010002](#sign-in) - `POST /auth/sign-in` - `ISFMK00001`
- [L010003](#sign-out) - `GET /auth/sign-out` - `ISFMK00001`
- [L020001](#listAllLineItems) - `GET /company/:companyId/line_items`
- [L020002](#getlineitemsbylineitemid) - `GET /company/:companyId/line_items/:lineItemId`
- [O010001](#ocruploadinvoicepicture) - `POST /company/:companyId/ocr/upload`
- [O011001](#ocrcheckcurrentanalyzingprogressstatus) - `GET /company/:companyId/ocr/:resultId/process_statue`
- [O011002](#ocrgetanalyzedresult) - `GET /company/:companyId/ocr/:resultId/result`
- [P010001](#listpayment) - `GET /company/:companyId/payment` - `ISFMK00036`
- [P010002](#gepPaymentbyid) - `GET /company/:companyId/payment/:paymentId` - `ISFMK00036`
- [P010003](#createpayment) - `POST /company/:companyId/payment` - `ISFMK00036`, `ISFMK00053`
- [P010004](#deletepaymentById) - `DELETE /company/:companyId/payment/:paymentId` - `ISFMK00036`
- [P020001](#listallprojects-isfmk00017) - `GET /company/:companyId/projects` - `ISFMK00017`
- [P020002](#addnewproject) - `POST /company/:companyId/projects`
- [P021001](#getProjectFinancialValues-isfmk00033) - `GET /company/:companyId/projects/:id/values` - `ISFMK00033`
- [P021003](#getprojectprogressAndMilestone-isfmk00033) - `GET /company/:companyId/projects/:id/progress`-`ISFMK00033`
- [P021004](#getprojectmonthSalesData-isfmk00033) - `GET /company/:companyId/projects/:id/sales`-`ISFMK00033`
- [P021005](#getprojectworkerInvolvementRate-isfmk00033) - `GET /company/:companyId/projects/:id/worker_rate`-`ISFMK00033`
- [P021006](#getprojectcontracts-isfmk00048) - `GET /company/:companyId/projects/:projectId/contracts`-`ISFMK00048`
- [P021007](#getprojectvouchers-isfmk00038-isfmk00018) - `GET /company/:companyId/projects/:projectId/vouchers`-`ISFMK00048`
- [P023001](#getProjectsStatus) - `GET /company/:companyId/projects/status` - `ISFMK00006`
- [P024001](#getProjectsValue) - `GET /company/:companyId/projects/value` - `ISFMK00006`
- [P030001](#getPeriodProfit) - `GET /company/:companyId/profit` - `ISFMK00006`
- [R011001](#generateFinancialReport) - `POST /company/:companyId/report/financial` - `ISFMK00029`
- [R012001](#generateAnalysisReport) - `POST /company/:companyId/report/analysis` - `ISFMK00037 `
- [S010001](#listSubscription) - `GET /company/:companyId/subscription` - `ISFMK00036`
- [S010002](#createSubscription) - `POST /company/:companyId/subscription` - `ISFMK00053 `
- [S010003](#updateSubscriptionById) - `PUT /company/:companyId/subscription/:subscriptionId` - `ISFMK00036`
- [S010004](#deleteSubscriptionById) - `DELETE /company/:companyId/subscription/:subscriptionId` - `ISFMK00036`
- [S011001](#getSubscriptionReceiptById) - `GET /company/:companyId/subscription/:subscriptionId/receipt` - `ISFMK00020`
- [S020001](#getEmployeesNamesByDepartments) - `GET /company/:companyId/salary` - `ISFMK00023 `
- [S020002](#createAnSalaryBookkeeping) - `POST /company/:companyId/salary/:employeeId` - `ISFMK00023 `
- [U010001](#listUser) - `GET /company/:companyId/user`
- [U010002](#getUserById) - `GET /company/:companyId/user/:userId` - `ISFMK00001`
- [U010003](#createUser) - `POST /company/:companyId/user` - `ISFMK00001`
- [U010004](#updateUser) - `PUT /company/:companyId/user/:userId`
- [U010005](#deleteUser) - `DELETE /company/:companyId/user/:userId`
- [V010001](#listAllVouchers) - `GET /company/:companyId/vouchers`
- [V011001](#voucherGetById) - `GET /company/:companyId/vouchers/:id`
- [V012001](#voucherUploadInvoices) - `POST /company/:companyId/voucher/upload_invoice` - `ISFMK00034`
- [V013001](#voucherGetPreviewCreatingProcessStateByResultId) - `GET /company/:companyId/voucher/:resultId/process_statue` - `ISFMK00034`
- [V013002](#voucherGetPreviewVoucherByResultId-isfmk00034) - `GET /company/:companyId/voucher/:resultId/preview` - `ISFMK00034`
- [V014001](#voucherGenerate) - `POST /company/:companyId/voucher`

# Format

## BaseUrl = /api/v1

# API Example
- description: some description
## Request
### Request url
```typescript
GET /example
```
### Parameters
| name | type | description | required | default |
| ---- | ---- | ----------- | -------- | ------- |

### Request Example

```typescript
GET /example
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | string  | response data                |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "example",
    "payload": "example",
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "fail request",
    "payload": null
}
```

# sign-up

# sign-in
- description: for user to login into ISF system
## Request
### Request url
```typescript
POST /auth/sign-in
```
### body
| name         | type   | description       | required | default |
| ------------ | ------ | ----------------- | -------- | ------- |
| name         | string | user's name         | true     | -       |
| credentialId | string | generate by fido2 | true     | -       |

### Request Example

```typescript
POST /auth/sign-in

const body = {
        name: 'John Doe',
        credentialId: 'smaJ6Wwf0q_meZiHrFolfg',
}
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | user  | response data                |

#### user

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| name | string  | user's name             |
| credentialId    | string  | generate by fido2        |


### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code": "200",
    "payload": {
        "name": "John second Doe",
        "credentialId": "smaJ6Wwf0q_meZiHrFolfg"
    },
    "message": "Login sucessfully"
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code": "405",
    "payload": {},
    "message": "Error: Method Not Allowed"
}
```

# sign-out

# listAllLineItems
- Description: List all Line Items 

## Request
### Request url
```
GET /company/:companyId/line_items
```
### Query
| name | type | description | require | default |
| ---- | ---- | ----------- | ------- | ------- |
| page | number | which page of line items you want to get  |  false  |  1  |
| limit | number | how many line items you want to get in one page | false | 10

### Request Example
```
GET /company/1/line_items?page=1&limit=10
```
## Response
### Response Parameters

| name    | type                | description                                                              |
| ------- | ------------------- | ------------------------------------------------------------------------ |
| powerby | string              | ISunFa api 1.0.0                                                         |
| success | boolean             | true \| false                                                            |
| code    | string              | response code                                                            |
| message | string              | description of response data                                             |
| payload | AccountLineItem\[\] | Line items of voucher, each line item represent each line in irl voucher |
|         |                     |                                                                          |

AccountLineItem

| name          | type                | description                                       |
| ------------- | ------------------- | ------------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                                 |
| account       | string              | account (會計科目) that this lineItem will impact |
| description   | string              | description of lineItem                           |
| debit         | boolean             | - true: is Debit<br>- false: is Credit            |
| amount        | number              | amounts of money a line item has                  |

### Response Example
- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "List of line items return successfully",
  "payload":  [
    {
      "lineItemIndex": "1229001001",
      "account": "銀行存款",
      "description": "港幣120000 * 3.916",
      "debit": true,
      "amount": 469920,
    },
    {
      "lineItemIndex": "1229001002",
      "account": "營業收入",
      "description": "港幣120000 * 3.916",
      "debit": false,
      "amount": 469920,
    }
  ]
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```

# getLineItemsByLineItemId
- Description: Get line item by providing `[lineItemId]`

## Request
### Request url
```
GET /company/:companyId/line_items/:lineItemId
```
### Parameters
| name      | type   | description | require | default   |
| --------- | ------ | ----------- | ------- | --------- |
| lineItemId | string | id of line item  | true    | undefined |

### Request Example
```
GET /company/1/line_items/1229001001
```
## Response
### Response Parameters

| name    | type            | description                                                             |
| ------- | --------------- | ----------------------------------------------------------------------- |
| powerby | string          | ISunFa api 1.0.0                                                        |
| success | boolean         | true \| false                                                           |
| code    | string          | response code                                                           |
| message | string          | description of response data                                            |
| payload | AccountLineItem | Line item of voucher, each line item represent each line in irl voucher |
|         |                 |                                                                         |

AccountLineItem

| name          | type                | description                                       |
| ------------- | ------------------- | ------------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                                 |
| account       | string              | account (會計科目) that this lineItem will impact |
| description   | string              | description of lineItem                           |
| debit         | boolean             | - true: is Debit<br>- false: is Credit            |
| amount        | number              | amounts of money a line item has                  |

### Response Example
- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "List of line items return successfully",
  "payload": 
    {
      "lineItemIndex": "1229001001",
      "account": "銀行存款",
      "description": "港幣120000 * 3.916",
      "debit": true,
      "amount": 469920,
    }
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```

# listClient
- description: list all clients
## Request
### Request url
```typescript
GET /company/:companyId/client
```
### Parameters
| name     | type    | description             | required | default |
| -------- | ------- | ----------------------- | -------- | ------- |
| favorite | boolean | favorite client  | false    | false   |

### Request Example

```typescript
GET /company/1/client?favorite=false
```
## Response

### Response Parameters

| name    | type     | description                  |
| ------- | -------- | ---------------------------- |
| powerby | string   | ISunFa api 1.0.0             |
| success | boolean  | true or false                |
| code    | string   | response code                |
| message | string   | description of response data |
| payload | client[] | response data                |

#### client

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string | client's id |
| name | string  | client's name             |
| code    | string  | client's code       |
| favorite | boolean | favorite client |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "list all client ",
    "payload": [
       {
          "id": "1",
          "name": "cafeca",
          "code": "1234",
          "favorite": false, 
       },
       {
          "id": "2",
          "name": "isunfa",
          "code": "3333",
          "favorite": false, 
       }
     ],
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "500",
    "message": "internal server error",
    "payload": null
}
```

# getClientById

- description: get client by code

## Request
### Request url
```typescript
GET /company/:companyId/client/:id
```

### Request Example

```typescript
GET /company/1/client/1
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | client  | response data                |

#### client

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string | client's id |
| name | string  | client's name             |
| code    | string  | client's code       |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "get clients by id",
    "payload": {
          "id": "1",
          "name": "cafeca",
          "code": "1234",
          "favorite": false, 
       },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parammeter",
    "payload": null
}
```

# createClient

- description: create client

## Request
### Request url
```typescript
POST /company/:companyId/client/
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| name | string | client's name | true | - |
| code | string | client's code | true | - |
| favorite | boolean | favorite client | false | false |

### Request Example

```typescript
POST /company/1/client

const body = {
          "name": "cafeca",
          "code": "1234",
          "favorite": false, 
       }
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | client  | response data                |

#### client

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string | client's id |
| name | string  | client's name             |
| code    | string  | client's code       |
| favorite | boolean | favorite client |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create client successfully",
    "payload": {
          "id": "1",
          "name": "cafeca",
          "code": "1234",
          "favorite": false, 
       },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# updateClientById
- description: update client by id
## Request
### Request url
```typescript
PUT /company/:companyId/client/:id
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| name | string | client's name | true | - |
| code | string | client's code | true | - |
| favorite | boolean | favorite client | false | false |

### Request Example

```typescript
PUT /company/1/client/1234

const body = {
        name: 'cafeca',
        code: '5678',
}
```
## Response

### Response Parameters


| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | client  | response data                |

#### client

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string | client's id |
| name | string  | client's name             |
| code    | string  | client's code       |
| favorite | boolean | favorite client |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "update client successfully",
    "payload": {
          "id": "1"
          "name": "cafeca",
          "code": "5678",
          "favorite": false, 
       },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# deleteClientById
- description: delete client by id
## Request
### Request url
```typescript
DELETE /company/:companyId/client/:id
```
### Request Example

```typescript
DELETE /company/1/client/2
```
## Response

### Response Parameters


| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | client  | response data                |

#### client

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string | client's id |
| name | string  | client's name             |
| code    | string  | client's code       |
| favorite | boolean | favorite client |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "delete client successfully",
    "payload": {
          "id": "2"
          "name": "isunfa",
          "code": "3333",
          "favorite": false, 
       },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# getCertificate

## Description
Retrieve an image of a specific certificate （會計憑證等).

## Request
### URL
```
GET /company/:companyId/certificate/:id
```

### Parameters

| name | type   | description                           | required |
| ---- | ------ | ------------------------------------- | -------- |
| id   | string | Unique identifier for the certificate | true     |

### Request Example
```
GET /company/1/certificate/1
```

## Response
### Headers
The response will have the Content-Type header set to an image MIME type (like `image/jpeg` or `image/png`) to indicate that an image is being returned.

### Response Body
The body of the response will be the binary data of the image.

### Response Example
The response will be the image file itself, not a JSON object.

# listContracts (ISFMK00003)

- Description: Retrieve a list of contracts associated with a specific project, with pagination support.

## Request
### Request URL

```
GET /company/:companyId/contracts
```

### Query Parameters

| name   | type   | description                                                                                                                      | required | default   |
| ------ | ------ | -------------------------------------------------------------------------------------- | -------- | --------- |
| page   | number | Page number of the contract                                                            | false    | 1         |
| limit  | number | Number of contracts to return per page                                                 | false    | 10        |
| status | string | return contracts that on certain stage<br>("designing"  \|  "developing" \|  "betaTesting" \| "selling" \| "sold" \| "archived") | false    | undefined |
| sort   | string | if not provided or provided "desc", will be sort by descent, provide other words will be sort by absent                          | false    | desc      |

### Request Example

```
GET /company/1/contracts?page=2&limit=5&status=designing&sort=asc
```

## Response
### Response Parameters

| name    | type               | description                                                   |
| ------- | ------------------ | ------------------------------------------------------------- |
| powerby | string             | Version of the API powering the request                       |
| success | boolean            | Indicates if the API call was successful                      |
| code    | string             | HTTP response code                                            |
| message | string             | Description of the response                                   |
| payload | contractGetAllType | Object containing the list of contracts and meta of page info |


contractGetAllType

| name      | type         | description               |
| --------- | ------------ | ------------------------- |
| contracts | Contract\[\] | Array of contract objects |
| pageMeta  | PageMeta     | Pagination metadata       |

Contract

| name          | type    | description                                 |
|---------------|---------|---------------------------------------------|
| contractId    | string  | the id of  contract|
| contractName  | string  | Name of the contract                        |
| projectName   | string  | Name of the associated project              |
| signatory     | string  | Name of the signatory of the contract       |
| status        | string  | Current status of the contract (e.g., 'valid \| inWarrenty \|inProgress \| expired') |
| paymentReceivable   | number  | Payment of total Receivable           |
| paymentReceived   | number  | Payment of actually received           |
| startDate     | string  | Start date of the contract (yyyy-mm-dd)     |
| endDate       | string  | End date of the contract (yyyy-mm-dd)       |
| progress      | number  | Progress percentage of the contract 0~100   |

PageMeta

| name          | type    | description                                 |
|---------------|---------|---------------------------------------------|
| currentPage   | number  | The current page number                     |
| totalPages    | number  | The total number of pages available         |
| totalItems    | number  | The total number of items available         |

### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Contracts retrieved successfully",
  "payload": {
    "contracts": [
      {
        "contractId": "123456",
        "contractName": "Contract Name",
        "projectName": "BAIFA",
        "signatory": "Predovic - Beahan",
        "status": "valid",
        "paymentReceivable": 5600,
        "paymentReceived": 10000,
        "startDate": "2024-03-27",
        "endDate": "2025-03-26",
        "progress": 25
      },
      // ... additional contracts
    ]
    "pageMeta": {
	  "currentPage": 2,
      "totalPages": 20,
      "totalItems": 85
    }
  },
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Project not found or you do not have permission to view the contracts",
}
```




# getContract (ISFMK0008)

## Description

Retrieve detailed information extracted from a contract document after OCR processing has completed. This data is useful for contract creation and verification.

## Request

### Request URL

```
GET /company/:companyId/contracts/:contractId
```

### Parameters

| name       | type   | description                                         | required |
| ---------- | ------ | --------------------------------------------------- | -------- |
| contractId | string | The id of the contract | true     |

### Request Example

```bash
GET /company/1/contracts/123456
```

## Response

### Response Parameters

| name    | type     | description                                     |
| ------- | -------- | ----------------------------------------------- |
| powerby | string   | The version of the API                          |
| success | boolean  | Whether the data retrieval was successful       |
| code    | string   | The response code                               |
| message | string   | A message detailing the result of the request   |
| payload | Contract | The structured data extracted from the document |

Contract

| name          | type                | description                                                          |
| ------------- | ------------------- | -------------------------------------------------------------------- |
| contractId    | string              | Id of contract                                                       |
| contractName  | string              | Name of contract                                                     |
| projectName   | string              | Name of project this contract belongs to                             |
| serviceType   | ServiceType         | Type of service (buyout \| usage \| subscription\| technicalSupport) |
| period        | ContractPeriodType  | time interval of contract                                            |
| payment       | ContractPaymentType | Detail of payment                                                    |
| signatory     | string              | Who issued this contract                                             |
| signingDate   | string              | Signing date of contract YYYY-MM-DD                                  |
| estimatedCost | number              | The estimate cost of this contract                                   |

ContractPeriodType

| name             | type                | description                   |
| ---------------- | ------------------- | ----------------------------- |
| contractDuration | StartAndEndDateType | start and end day of contract |
| deadLine         | string              | YYYY-MM-DD                    |
| warrantyDuration | StartAndEndDateType | start and end day of contract |

StartAndEndDateType

| name  | type   | description           |
| ----- | ------ | --------------------- |
| start | string | Start day  YYYY-MM-DD |
| end   | string | End day  YYYY-MM-DD   |

ContractPaymentType

| name              | type        | description                                  |
| ----------------- | ----------- | -------------------------------------------- |
| paymentMethod     | string      | Detail of payment                            |
| installment       | number(int) | 分期付款的次數                                      |
| totalPrice        | number      | Price of total price                         |
| paymentReceivable | number      | Payment of total Receivable                  |
| paymentReceived   | number      | Payment of actually received                 |
| taxPercentage     | number      | Percentage of tax 0~100                      |
| fee               | PriceData   | Price of total fee                           |
| progress          | number      | Percentage of <br>progress of contract 0~100 |

### Response Example
- Success Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Contract data retrieved successfully.",
  "payload": {
    "contractId": "1234566"
    "contractName": "Contract Name",
    "projectName": "BAIFA",
    "serviceType": "subscription",
    "period": {
       "contractDuration": {
	     "start": "2024-01-01",
	     "end": "2024-02-01"
       },
       "deadline": "2025-03-28",
       "warrantyDuration": {
         "start": "2025-03-28",
         "end": "2026-03-28"
       },
    },
    "payment": {
	    "paymentMethod": "Payment Detail",
	    "installment": "3",
	    "totalPrice": 50000,
	    "paymentReceivable": 50000,
	    "paymentReceived": 18000,
	    "taxPercentage": 5,
	    "fee": 1000,
	    "progress": 36
    }
    "signatory": "華碩雲端股份有限公司"
    "signingDate": "2024-03-28",
	"estimatedCost": "amout": 785000,
  }
}
```

- Failure Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Contract OCR result data not found for the provided resultId.",
}
```



# createContract (ISFMK00011)

## Description

This API endpoint is for creating a new contract in the system using data that may be provided manually or derived from an OCR-processed document.

## Request

### Request URL

```
POST /company/:companyId/contracts
```

### Headers

| Name          | Type   | Description          | Required |
|---------------|--------|----------------------|----------|
| Content-Type  | string | application/json     | true     |

### Body

| name          | type             | description                                                          |
| ------------- | ---------------- | -------------------------------------------------------------------- |
| contractName  | string           | Name of the contract                                                 |
| signatory     | string           | Name of the signatory of the contract                                |
| serviceType   | ServiceType      | Type of service (buyout \| usage \| subscription\| technicalSupport) |
| projectId     | string           | Id of the associated project                                         |
| signingDate   | string           | YYYY-MM-DD                                                           |
| payment       | CompletePayment  | Payment Data of contract                                             |
| time          | ContractDuration | Time data of contract                                                |
| estimatedCost | number           | estimated total cost                                                 |

CompletePayment

| name              | type              | description                                                 |
| ----------------- | ----------------- | ----------------------------------------------------------- |
| price             | number            | payment price of the contract                               |
| hasTax            | boolean           | Is this payment has tax?                                    |
| taxPercentage     | number            | percentage of tax 0 ~ 100                                   |
| hasFee            | boolean           | Is this payment has fee?                                    |
| fee               | number            | price of fee(手續費) that this payment will paid            |
| paymentMethod     | string            | what method this payment will use to pay project `Transfer` |
| paymentPeriod     | PaymentPeriodType | "adOnce" \| "installment"                                   |
| installmentPeriod | number            | 分期付款的次數                                              | 
| paymentStatus     | PaymentStatusType | 'paid' \| 'unpaid' \| 'partial'                             |
| alreadyPaidAmount | number            | how many money already paid                                 |

time

| name                | type                | description                   |
| ------------------- | ------------------- | ----------------------------- |
| hasContractDuration | boolean             | use contractDuration          |
| contractDuration    | StartAndEndDateType | start and end day of contract |
| hasDeadline         | boolean             | use deadline                  |
| deadline            | string              | YYYY-MM-DD                    |
| hasWarranty         | boolean             | use warranty                  | 
| warrantyDuration    | StartAndEndDateType | start and end day of contract |

StartAndEndDateType

| name  | type   | description           |
| ----- | ------ | --------------------- |
| start | string | Start day  YYYY-MM-DD |
| end   | string | End day  YYYY-MM-DD   |

### Request Example

```bash
POST /company/1/contracts
```

### Body Example

```json
{
  "contractName": "Contract Name",
  "serviceType": "Subscription-based model",
  "signatory": "華碩雲端股份有限公司",
  "projectId": "string",
  "payment": {
	  "price":50000,
	  "hasTax": true,
	  "taxPercentage": 5,
	  "hasFee": true,
	  "fee": 1000,
	  "paymentMethod": "transfer",
	  "paymentPeriod": "installment",
	  "installmentPeriod": 3,
	  "paymentStatus": "partial",
	  "alreadyPaidAmount": 300
  },
  "signingDate": "2024-01-01",
   "time": {
       "contractDuration": {
	     "start": "2024-01-01",
	     "end": "2024-02-01"
       },
       "deadline": "2025-03-28",
       "warrantyDuration": {
         "start": "2025-03-28",
         "end": "2026-03-28"
       },
    },
}
```

## Response

### Response Parameters

| Name    | Type    | Description                                   |
| ------- | ------- | --------------------------------------------- |
| powerby | string  | The version of the API                        |
| success | boolean | Whether the data retrieval was successful     |
| code    | string  | The response code                             |
| message | string  | A message detailing the result of the request |

- 成功的回傳

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "201",
  "message": "Contract created successfully."
}
```

- 失敗的回傳
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "201",
  "message": "Contract created failed"
}
```

# updateContract (ISFMK00011)

# updateContract

## Description

Update existing contract details in the system using the unique identifier for a contract.

## Request

### Request URL

```
PUT /company/:companyId/contracts/:contractId
```

### URL Parameters

| Name        | Type   | Description                | Required |
|-------------|--------|----------------------------|----------|
| contractId  | string | The unique contract ID     | true     |

### Headers

| Name          | Type   | Description          | Required |
|---------------|--------|----------------------|----------|
| Content-Type  | string | application/json     | true     |

### Body

| name          | type             | description                                                          |
| ------------- | ---------------- | -------------------------------------------------------------------- |
| contractName  | string           | Name of the contract                                                 |
| signatory     | string           | Name of the signatory of the contract                                |
| serviceType   | ServiceType      | Type of service (buyout \| usage \| subscription\| technicalSupport) |
| projectId     | string           | Id of the associated project                                         |
| signingDate   | string           | YYYY-MM-DD                                                           |
| payment       | CompletePayment  | Payment Data of contract                                             |
| time          | ContractDuration | Time data of contract                                                |
| estimatedCost | number           | estimated total cost                                                 |

CompletePayment

| name              | type              | description                                                 |
| ----------------- | ----------------- | ----------------------------------------------------------- |
| price             | number            | payment price of the contract                               |
| hasTax            | boolean           | Is this payment has tax?                                    |
| taxPercentage     | number            | percentage of tax 0 ~ 100                                   |
| hasFee            | boolean           | Is this payment has fee?                                    |
| fee               | number            | price of fee(手續費) that this payment will paid            |
| paymentMethod     | string            | what method this payment will use to pay project `Transfer` |
| paymentPeriod     | PaymentPeriodType | "adOnce" \| "installment"                                   |
| installmentPeriod | number            | 分期付款的次數                                              | 
| paymentStatus     | PaymentStatusType | 'paid' \| 'unpaid' \| 'partial'                             |
| alreadyPaidAmount | number            | how many money already paid                                 |

time

| name                | type                | description                   |
| ------------------- | ------------------- | ----------------------------- |
| hasContractDuration | boolean             | use contractDuration          |
| contractDuration    | StartAndEndDateType | start and end day of contract |
| hasDeadline         | boolean             | use deadline                  |
| deadline            | string              | YYYY-MM-DD                    |
| hasWarranty         | boolean             | use warranty                  | 
| warrantyDuration    | StartAndEndDateType | start and end day of contract |

StartAndEndDateType

| name  | type   | description           |
| ----- | ------ | --------------------- |
| start | string | Start day  YYYY-MM-DD |
| end   | string | End day  YYYY-MM-DD   |                               |

### Request Example

```bash
PUT /company/1/contracts/:contractId
```

### Body Example

```json
{
  "contractName": "Contract Name",
  "serviceType": "Subscription-based model",
  "signatory": "華碩雲端股份有限公司",
  "projectId": "string",
  "payment": {
	  "price": 50000,
	  "hasTax": true,
	  "taxPercentage": 5,
	  "hasFee": true,
	  "fee": 1000,
	  "paymentMethod": "transfer",
	  "paymentPeriod": "installment",
	  "installmentPeriod": 3,
	  "paymentStatus": "partial",
	  "alreadyPaidAmount": 300
  },
  "signingDate": "2024-01-01",
   "time": {
       "contractDuration": {
	     "start": "2024-01-01",
	     "end": "2024-02-01"
       },
       "deadline": "2025-03-28",
       "warrantyDuration": {
         "start": "2025-03-28",
         "end": "2026-03-28"
       },
    },
}
```



## Response

### Response Parameters

Same as the POST create contract endpoint.

- 成功的回傳

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Contract updated successfully."
}
```

- 失敗的回傳
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "201",
  "message": "Contract created failed"
}
```


# uploadContractDocumentImage (ISFMK00016)

## Description
Upload a contract document or image for OCR processing. This process will extract necessary information for contract management. The response will include a `resultId` that can be used to check the status of the processing and later retrieve the processed data.

## Request
### URL
```
POST /company/:companyId/contracts/document/upload
```

### Headers
| name         | type   | description                          | required |
|--------------|--------|--------------------------------------|----------|
| Content-Type | string | Must be set to `multipart/form-data` | true     |

### Body
| name     | type | description                                | required |
|----------|------|--------------------------------------------|----------|
| document | file | The contract document or image file        | true     |

### Request Example
```
POST /company/1/contracts/document/upload
```

## Response
### Response Parameters
| name    | type            | description                                      |
|---------|-----------------|--------------------------------------------------|
| powerby | string          | The version of the API                           |
| success | boolean         | Indicates if the upload was successful           |
| code    | string          | The HTTP status code                             |
| message | string          | Descriptive message of the operation             |
| payload | OCRResultStatus | Contains the `resultId` and the `status`         |

OCRResultStatus

| name     | type   | description                                      |
|----------|--------|--------------------------------------------------|
| resultId | string | Unique identifier for the OCR processing task    |
| status   | string | "success", "error", "inProgress" or "notFound"    |

### Response Example
- Success Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Contract document uploaded successfully, OCR processing started.",
  "payload": {
    "resultId": "1234567890abcdef",
    "status": "inProgress"
  }
}
```

- Failure Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "400",
  "message": "Failed to upload contract document.",
  "payload": {}
}
```

# getContractOcrProcessingStatus (ISFMK00016)

## Description
Retrieve the current processing status of a contract document's OCR analysis using the provided `resultId`.

## Request
### URL
```
GET /company/:companyId/contracts/document/:resultId/process_status/
```

### URL Parameters
| name     | type   | description                                       | required |
|----------|--------|---------------------------------------------------|----------|
| resultId | string | Unique identifier for the OCR processing task     | true     |

### Request Example
```curl
GET /company/1/contracts/document/process_status/1234567890abcdef
```

## Response
### Response Parameters

| name    | type                  | description                         |
| ------- | --------------------- | ----------------------------------- |
| powerby | string                | ISunFa api 1.0.0                    |
| success | boolean               | true \| false                       |
| code    | string                | response code                       |
| message | string                | description of response data        |
| payload | AccountProgressStatus | "success" \| "inProgress"\| "error" |


### Response Example

- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "Contract preview creating process of id:${resultId} return successfully",
  "payload": "inProgress"
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```


# getContractOcrProcessedData (ISFMK00016)

## Description
Retrieve detailed information extracted from a contract document after OCR processing has completed. This data is useful for contract creation and verification.

## Request
### URL
```
GET /company/:companyId/contracts/document/:resultId/result
```

### URL Parameters
| name     | type   | description                                        | required |
|----------|--------|----------------------------------------------------|----------|
| resultId | string | The unique identifier for the OCR processing result | true     |

### Request Example
```bash
GET /company/1/contracts/document/result/1234567890abcdef
```

## Response
### Response Parameters
| name    | type     | description                                     |
| ------- | -------- | ----------------------------------------------- |
| powerby | string   | The version of the API                          |
| success | boolean  | Whether the data retrieval was successful       |
| code    | string   | The response code                               |
| message | string   | A message detailing the result of the request   |
| payload | Contract | The structured data extracted from the document |

Contract

| name          | type             | description                                                          |
| ------------- | ---------------- | -------------------------------------------------------------------- |
| contractName  | string           | Name of the contract                                                 |
| signatory     | string           | Name of the signatory of the contract                                |
| serviceType   | ServiceType      | Type of service (buyout \| usage \| subscription\| technicalSupport) |
| projectId     | string           | Id of the associated project                                         |
| signingDate   | string           | YYYY-MM-DD                                                           |
| payment       | CompletePayment  | Payment Data of contract                                             |
| time          | ContractDuration | Time data of contract                                                |
| estimatedCost | number           | estimated total cost                                                 |

CompletePayment

| name              | type              | description                                                 |
| ----------------- | ----------------- | ----------------------------------------------------------- |
| price             | number            | payment price of the contract                               |
| hasTax            | boolean           | Is this payment has tax?                                    |
| taxPercentage     | number            | percentage of tax 0 ~ 100                                   |
| hasFee            | boolean           | Is this payment has fee?                                    |
| fee               | number            | price of fee(手續費) that this payment will paid            |
| paymentMethod     | string            | what method this payment will use to pay project `Transfer` |
| paymentPeriod     | PaymentPeriodType | "adOnce" \| "installment"                                   |
| installmentPeriod | number            | 分期付款的次數                                              | 
| paymentStatus     | PaymentStatusType | 'paid' \| 'unpaid' \| 'partial'                             |
| alreadyPaidAmount | number            | how many money already paid                                 |

time

| name                | type                | description                   |
| ------------------- | ------------------- | ----------------------------- |
| hasContractDuration | boolean             | use contractDuration          |
| contractDuration    | StartAndEndDateType | start and end day of contract |
| hasDeadline         | boolean             | use deadline                  |
| deadline            | string              | YYYY-MM-DD                    |
| hasWarranty         | boolean             | use warranty                  | 
| warrantyDuration    | StartAndEndDateType | start and end day of contract |

StartAndEndDateType

| name  | type   | description           |
| ----- | ------ | --------------------- |
| start | string | Start day  YYYY-MM-DD |
| end   | string | End day  YYYY-MM-DD   |

### Response Example
- Success Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Contract data retrieved successfully.",
  "payload": {
  "contractName": "Contract Name",
  "serviceType": "Subscription-based model",
  "signatory": "華碩雲端股份有限公司",
  "projectId": "string",
  "payment": {
     {
	  "price": 50000,
	  "hasTax": true,
	  "taxPercentage": 5,
	  "hasFee": true,
	  "fee": 1000,
	  "paymentMethod": "transfer",
	  "paymentPeriod": "installment",
	  "installmentPeriod": 3,
	  "paymentStatus": "partial",
	  "alreadyPaidAmount": 300
 . },
  "signingDate": "2024-01-01",
   "time": {
       "contractDuration": {
	     "start": "2024-01-01",
	     "end": "2024-02-01"
       },
       "deadline": "2025-03-28",
       "warrantyDuration": {
         "start": "2025-03-28",
         "end": "2026-03-28"
       },
    },
  }
}
```

- Failure Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Contract OCR result data not found for the provided resultId.",
}
```


# getAnAccountingJournalDetails (ISFMK00024)

- Description: Retrieve detailed information about a single accounting event by its unique identifier.

## Request
### Request URL

```
GET /company/:companyId/accounting/:id
```

### URL Parameters

| name | type   | description                              | required |
|------|--------|------------------------------------------|----------|
| id   | string | Unique identifier for the accounting event | true     |

### Request Example

```
GET /company/1/accounting/20231229001
```

## Response
### Response Parameters

| name    | type    | description                                |
| ------- | ------- | ------------------------------------------ |
| powerby | string  | Version of the API powering the request    |
| success | boolean | Indicates if the API call was successful   |
| code    | string  | HTTP response code                         |
| message | string  | Description of the response                |
| payload | AccountingEvent  | Object containing the details of the Accounting event |

AccountingEvent

| name              | type    | description                                         |
|-------------------|---------|-----------------------------------------------------|
| tokenContract     | string  | Token contract identifier                           |
| tokenID           | string  | Token ID for the event                              |
| type              | string  | Type of the expense (e.g., 'Expense')               |
| reason            | string  | Reason for the expense                              |
| vendorSupplier    | string  | Vendor or supplier name                             |
| description       | string  | Description of the event                            |
| totalPrice        | number  | Total price including tax and fee                   |
| paymentMethod     | string  | Payment method used                                 |
| paymentPeriod     | string  | Payment period                                      |
| paymentStatus     | string  | Current status of the payment                       |
| project           | string  | Associated project name                             |
| contract          | string  | Associated contract identifier (if applicable)      |
| accountingVoucher | Voucher | Details of the accounting voucher                   |

AccountVoucher

| name       | type                | description                                                                             |
| ---------- | ------------------- |---------------------------------------------------------------------------------------- |                                                                
| vouchIndex | string              | index of vouch                                                                          |
| metaDatas |AccountVoucherMetaData[]
| lineItem   | AccountLineItem\[\] | Line items of voucher, each line item represent each line in irl voucher   

AccountVoucherMetaData

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| date          | string (yyyy-mm-dd) | date of invoice occur                         |
| voucherType   | VoucherType         | 'income' | 'payment' | 'transfer'             |
| venderOrSupplyer | string | vender or supplyer of the voucher |
|description| string | description of the voucher |
|totalPrice | number | total price of one side(credit or debit, because it is the same)|
|taxPercentage| number | percentage to be tax, from 0 ~ 100 (float) |
|fee| number | total fee(手續費) of the voucher|
|paymentMethod | string | How the voucher will be paid|
|paymentPeriod | PaymentPeriodType | 'atOnce' \| 'installment'|
|installmentPeriod| number | 分期付款的期數|
|paymentStatus| PaymentStatusType | 'paid' \| 'unpaid' \| 'partial' |
|alreadyPaidAmount | number | amount of number that already paid |

AccountLineItem

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                             |
| account       | string              | account (會計科目) that this lineItem will impact |
| particular   | string              | description of lineItem                       |
| debit         | boolean             | - true: is Debit<br>- false: is Credit        |
| amount        | number              | amounts of money a line item has              |


### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Accounting event details retrieved successfully",
  "payload": {
    "tokenContract": "0x00000000219b540356cB8839Cbe05303d7705Fa",
    "tokenID": "37002036",
    "type": "Expense",
    "reason": "Equipment",
    "vendorSupplier": "優質辦公設備有限公司",
    "description": "Buy a new printer",
    "totalPrice": 30000,
    "paymentMethod": "Transfer- 004 2888810000824888",
    "paymentPeriod": "Pay at once",
    "paymentStatus": "Paid",
    "project": "BAIFA",
    "contract": "-",
    "accountVoucher": {
        "voucherIndex": "20240402299",
        "metadatas": [
            {
                "date": 1713139200000,
                "voucherType": "expense",
                "venderOrSupplyer": "文中資訊股份有限公司",
                "description": "WSTP會計師工作輔助幫手: 88725, 文中網路版主機授權費用: 8400, 文中工作站授權費用: 6300",
                "totalPrice": 109725,
                "taxPercentage": 5,
                "fee": 0,
                "paymentMethod": "transfer",
                "paymentPeriod": "atOnce",
                "installmentPeriod": 0,
                "paymentStatus": "unpaid",
                "alreadyPaidAmount": 0
            }
        ],
        "lineItems": [
            {
                "lineItemIndex": "20240402001",
                "accounting": "購買軟體",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": true,
                "amount": 10450
            },
            {
                "lineItemIndex": "20240402002",
                "accounting": "銀行存款",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": false,
                "amount": 10450
            }
        ]
    }
  }
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Accounting event not found or you do not have permission to view it",
  "payload": {}
}
```


# listAdmin
- description: list all admin
## Request
### Request url
```typescript
GET /company/:companyId/admin
```
### Request Example

```typescript
GET /company/1/admin
```
## Response

### Response Parameters


| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | admin[]| response data                |

#### admin

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | admin's id            |
| name | string  | admin's name            |
| email    | string  | admin's code        |
| startDate | string  | admin's start date        |
| auditing | string  | auditing permission        |
| accounting | string  | accounting permission        |
| internalControl | string  | internal control permission        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "list all admins",
    "payload": [
        {
          "id":"1",
          "name": "bob",
          "email":"bob@mermer.cc",
          "startDate":"2021-01-01",
          "auditing":"viewer",
          "accounting":"editor",
          "internalControl":"editor",  
        },
        {
          "id":"2",
          "name": "alice",
          "email":"alice@mermer.cc",
          "startDate":"2021-01-01",
          "auditing":"viewer",
          "accounting":"editor",
          "internalControl":"editor",  
        }
    ],
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "500",
    "message": "internal server error",
    "payload": null
}
```

# getAdminById

- description: get admin by id

## Request
### Request url
```typescript
GET /company/:companyId/admin/:id
```

### Request Example

```typescript
GET /company/1/admin/1
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | admin  | response data                |

#### admin

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | admin's id            |
| name | string  | admin's name            |
| email    | string  | admin's code        |
| startDate | string  | admin's start date        |
| auditing | string  | auditing permission        |
| accounting | string  | accounting permission        |
| internalControl | string  | internal control permission        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "get admin by id",
    "payload": {
          "id":"1",
          "name": "bob",
          "email":"bob@mermer.cc",
          "startDate":"2021-01-01",
          "auditing":"editor",
          "accounting":"editor",
          "internalControl":"editor", 
           },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# createAdmin

- description: create admin in ISF

## Request
### Request url
```typescript
POST /company/:companyId/admin/
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| name | string | admmin's name | true | - |
| email | string | admin's email | true | - |


### Request Example

```typescript
POST /company/1/admin/

const body = {
        name: 'bob',
        email: 'bob@mermer.cc',
        }
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | admin  | response data                |

#### admin

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | admin's id            |
| name | string  | admin's name            |
| email    | string  | admin's code        |
| startDate | string  | admin's start date        |
| auditing | string  | auditing permission        |
| accounting | string  | accounting permission        |
| internalControl | string  | internal control permission        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create admin successfully",
    "payload": {
          "id":"1",
          "name": "bob",
          "email":"bob@mermer.cc",
          "startDate":"2021-01-01",
          "auditing":"editor",
          "accounting":"editor",
          "internalControl":"editor", 
           },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# updateAdminById

- description: update admin by id

## Request
### Request url
```typescript
PUT /company/:companyId/admin/:id
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| name | string | admmin's name | true | - |
| email | string | admin's email | true | - |
| startDate | string | admin's start date | true | - |
| auditing | string | auditing permission | true | - |
| accounting | string | accounting permission | true | - |
| internalControl | string | internal control permission | true | - |

### Request Example

```typescript
PUT /company/1/admin/1

const body = {
        id:"1",
        name: "bob",
        email:"bob@mermer.cc",
        startDate:"2021-01-01",
        auditing:"viewer",
        accounting:"editor",
        internalControl:"editor", 
}
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | admin  | response data                |

#### admin

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | admin's id            |
| name | string  | admin's name            |
| email    | string  | admin's code        |
| startDate | string  | admin's start date        |
| auditing | string  | auditing permission        |
| accounting | string  | accounting permission        |
| internalControl | string  | internal control permission        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "update admin {name} sucessfully",
    "payload": {
          "id":"1",
          "name": "bob",
          "email":"bob@mermer.cc",
          "startDate":"2021-01-01",
          "auditing":"viewer",
          "accounting":"editor",
          "internalControl":"editor", 
           },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# deleteAdminById

- description: delete admin by id

## Request
### Request url

```typescript
DELETE /company/:companyId/admin/:id
```

### Request Example

```typescript
DELETE /company/1/admin/1
```

## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | admin  | response data                |

#### admin

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | admin's id            |
| name | string  | admin's name            |
| email    | string  | admin's code        |
| startDate | string  | admin's start date        |
| auditing | string  | auditing permission        |
| accounting | string  | accounting permission        |
| internalControl | string  | internal control permission        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "delete admin {name} sucessfully",
    "payload": {
          "id":"1",
          "name": "bob",
          "email":"bob@mermer.cc",
          "startDate":"2021-01-01",
          "auditing":"viewer",
          "accounting":"editor",
          "internalControl":"editor", 
           },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# uploadJournalDocumentImage (ISFMK00015) (ISFMK00035)

## Description
Upload a document or image for an event, which will be processed to extract necessary information. The API will return a `resultId` and `status` to track the OCR processing.

## Request
### URL
```
POST /company/:companyId/journals/document/upload
```

### Headers
| name         | type   | description                          | required | default |
| ------------ | ------ | ------------------------------------ | -------- | ------- |
| Content-Type | string | Should be set to multipart/form-data | true     | -       |

### Body

| name     | type | description                                | required | default |
| -------- | ---- | ------------------------------------------ | -------- | ------- |
| document | file | The document or image file to be processed | true     | -       |

## Response
### Response Parameters
| name    | type                | description                                    |
| ------- | ------------------- | ---------------------------------------------- |
| powerby | string              | The version of the API                         |
| success | boolean             | Whether the upload was successful              |
| code    | string              | The response code                              |
| message | string              | A message about the result of the upload       |
| payload | AccountResultStatus | Contains `resultId` and `status` of the upload |

AccountResultStatus

| name     | type                  | description                         |
| -------- | --------------------- | ----------------------------------- |
| resultId | string                | resultId for analyzing event        |
| status   | AccountProgressStatus | "success" \| "error" \| "inProcess" |

### Response Example
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Document uploaded successfully, OCR processing started.",
  "payload": {
    "resultId": "1234567890abcdef",
    "status": "inProgress"
  }
}
```

# getJournalProcessingStatus (ISFMK00015) (ISFMK00035)

## Description
Check the current status of the OCR processing for a given `resultId`.

## Request
### URL
```
GET /company/:companyId/journals/document/process_status/:resultId
```

### Parameters
| name     | type   | description                                       | required | default |
| -------- | ------ | ------------------------------------------------- | -------- | ------- |
| resultId | string | The unique identifier for the OCR processing task | true     | -       |

## Response
### Response Parameters
| name    | type                  | description                                 |
| ------- | --------------------- | ------------------------------------------- |
| powerby | string                | The version of the API                      |
| success | boolean               | Whether the status retrieval was successful |
| code    | string                | The response code                           |
| message | string                | A message about the processing status       |
| payload | AccountProgressStatus | "success" \| "error" \| "inProcess"         |

### Response Example
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "OCR processing status retrieved successfully.",
  "payload": "inProgress"
}
```

# getProcessedJournalData (ISFMK00015) (ISFMK00035)

## Description
Retrieve the data processed from the document/image upload, which can be used to create a new income or expense event.

## Request
### URL
```
GET /company/:companyId/journals/document/result/:resultId
```

### Parameters
| name     | type   | description                                         | required | default |
| -------- | ------ | --------------------------------------------------- | -------- | ------- |
| resultId | string | The unique identifier for the OCR processing result | true     | -       |

## Response
### Response Parameters

| name    | type            | description                                      |
|---------|-----------------|--------------------------------------------------|
| powerby | string          | The version of the API                           |
| success | boolean         | Whether the data retrieval was successful        |
| code    | string          | The response code                                |
| message | string          | A message about the result data                  |
| payload | EventData       | The data processed from the document             |

EventData

| name            | type                | description                                                 |
|-----------------|---------------------|-------------------------------------------------------------|
| eventType       | string              | The type of event, e.g., "income" or "expense"              |
| date            | string (yyyy-mm-dd) | The date the event occurred                                 |
| reason          | string              | The reason for the event                                    |
| vendorSupplier  | string              | The vendor or supplier involved                             |
| description     | string              | Description of the event                                    |
| totalPrice      | number              | Total price including tax and fees                          |
| paymentMethod   | string              | Payment method used                                         |
| paymentPeriod   | string              | Payment period (e.g., "Pay at once")                        |
| paymentStatus   | string              | Payment status (e.g., "Paid")                               |
| project         | string              | The associated project name                                 |
| contract        | string              | Associated contract name or identifier                      |
| accountVoucher  | AccountVoucher      | Detailed voucher information                                |

AccountVoucher

| name       | type                | description                                                                             |
| ---------- | ------------------- |---------------------------------------------------------------------------------------- |                                                                
| vouchIndex | string              | index of vouch                                                                          |
| metaDatas |AccountVoucherMetaData[]
| lineItem   | AccountLineItem\[\] | Line items of voucher, each line item represent each line in irl voucher   

AccountVoucherMetaData

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| date          | string (yyyy-mm-dd) | date of invoice occur                         |
| voucherType   | VoucherType         | 'income' | 'payment' | 'transfer'             |
| venderOrSupplyer | string | vender or supplyer of the voucher |
|description| string | description of the voucher |
|totalPrice | number | total price of one side(credit or debit, because it is the same)|
|taxPercentage| number | percentage to be tax, from 0 ~ 100 (float) |
|fee| number | total fee(手續費) of the voucher|
|paymentMethod | string | How the voucher will be paid|
|paymentPeriod | PaymentPeriodType | 'atOnce' \| 'installment'|
|installmentPeriod| number | 分期付款的期數|
|paymentStatus| PaymentStatusType | 'paid' \| 'unpaid' \| 'partial' |
|alreadyPaidAmount | number | amount of number that already paid |

AccountLineItem

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                             |
| account       | string              | account (會計科目) that this lineItem will impact |
| particular   | string              | description of lineItem                       |
| debit         | boolean             | - true: is Debit<br>- false: is Credit        |
| amount        | number              | amounts of money a line item has              |


### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "OCR result data retrieved successfully.",
  "payload": {
    "eventType": "expense",
    "date": "2024-03-27",
    "reason": "Equipment",
    "vendorSupplier": "優質辦公設備有限公司",
    "description": "Buy a new printer",
    "totalPrice": 30000,
    "paymentMethod": "Transfer",
    "paymentPeriod": "At Once",
    "paymentStatus": "Paid",
    "project": "BAIFA",
    "contract": "Contract123",
    "accountVoucher":{
        "voucherIndex": "20240402299",
        "metadatas": [
            {
                "date": 1713139200000,
                "voucherType": "expense",
                "venderOrSupplyer": "文中資訊股份有限公司",
                "description": "WSTP會計師工作輔助幫手: 88725, 文中網路版主機授權費用: 8400, 文中工作站授權費用: 6300",
                "totalPrice": 109725,
                "taxPercentage": 5,
                "fee": 0,
                "paymentMethod": "transfer",
                "paymentPeriod": "atOnce",
                "installmentPeriod": 0,
                "paymentStatus": "unpaid",
                "alreadyPaidAmount": 0
            }
        ],
        "lineItems": [
            {
                "lineItemIndex": "20240402001",
                "accounting": "購買軟體",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": true,
                "amount": 10450
            },
            {
                "lineItemIndex": "20240402002",
                "accounting": "銀行存款",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": false,
                "amount": 10450
            }
        ]
    }
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "400",
  "message": "Unable to retrieve OCR result data."
}
```



# createIncomeExpenseJournal  (ISFMK00015) (ISFMK00035)

## Description
Create a new Income or Expense event based on the user-adjusted data from the OCR-processed document.

## Request
### URL
```
POST /company/:companyId/journals/add
```

### Headers
| name         | type   | description           | required |
|--------------|--------|-----------------------|----------|
| Content-Type | string | Must be set to application/json | true     |

### Body

| name           | type           | description                          | required | default |
| -------------- | -------------- | ------------------------------------ | -------- | ------- |
| eventType      | string         | Type of event: "income" or "expense" | true     | -       |
| date           | string         | Date of the event (yyyy-mm-dd)       | true     | -       |
| reason         | string         | Reason for the event                 | true     | -       |
| vendorSupplier | string         | Vendor or supplier involved          | true     | -       |
| description    | string         | Description of the event             | true     | -       |
| total          | number         | Total price, tax, and fees           | true     | -       |
| paymentMethod  | string         | Payment method used                  | true     | -       |
| paymentPeriod  | string         | Payment period                       | true     | -       |
| paymentStatus  | string         | Payment status                       | true     | -       |
| project        | string         | Associated project name              | true     | -       |
| contract       | string         | Associated contract identifier       | false    | -       |
| accountVoucher | AccountVoucher | Voucher details                      | true     | -       |

AccountVoucher

| name       | type                | description                                                                             |
| ---------- | ------------------- |---------------------------------------------------------------------------------------- |                                                                
| vouchIndex | string              | index of vouch                                                                          |
| metaDatas |AccountVoucherMetaData[]
| lineItem   | AccountLineItem\[\] | Line items of voucher, each line item represent each line in irl voucher   

AccountVoucherMetaData

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| date          | string (yyyy-mm-dd) | date of invoice occur                         |
| voucherType   | VoucherType         | 'income' | 'payment' | 'transfer'             |
| venderOrSupplyer | string | vender or supplyer of the voucher |
|description| string | description of the voucher |
|totalPrice | number | total price of one side(credit or debit, because it is the same)|
|taxPercentage| number | percentage to be tax, from 0 ~ 100 (float) |
|fee| number | total fee(手續費) of the voucher|
|paymentMethod | string | How the voucher will be paid|
|paymentPeriod | PaymentPeriodType | 'atOnce' \| 'installment'|
|installmentPeriod| number | 分期付款的期數|
|paymentStatus| PaymentStatusType | 'paid' \| 'unpaid' \| 'partial' |
|alreadyPaidAmount | number | amount of number that already paid |

AccountLineItem

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                             |
| account       | string              | account (會計科目) that this lineItem will impact |
| particular   | string              | description of lineItem                       |
| debit         | boolean             | - true: is Debit<br>- false: is Credit        |
| amount        | number              | amounts of money a line item has              |

## Response
### Response Parameters
| name    | type    | description                                      |
|---------|---------|--------------------------------------------------|
| powerby | string  | The version of the API                           |
| success | boolean | Whether the event creation was successful        |
| code    | string  | The response code                                |
| message | string  | A message about the event creation               |
| payload | string  | success | error                 |

### Response Example
- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "201",
  "message": "Event created successfully.",
  "payload": "success"
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "400",
  "message": "Failed to create event. Invalid data provided.",
}
```

# getInvoice

## Description
Retrieve an image of a specific invoice.

## Request
### URL
```
GET /company/:companyId/invoice/:id
```

### Parameters

| name | type   | description                            | required |
|------|--------|----------------------------------------|----------|
| id   | string | Unique identifier for the invoice | true     |
### Request Example
```
GET /company/1/invoice/1
```

## Response
### Headers
The response will have the Content-Type header set to an image MIME type (like `image/jpeg` or `image/png`) to indicate that an image is being returned.

### Response Body
The body of the response will be the binary data of the image.

### Response Example
The response will be the image file itself, not a JSON object.

# ocrUploadInvoicePicture

- description: 
	- Get Invoice Images array, will return a list of OCR `resultId` and `status` of OCR analyzed. 
	- Since OCR analyzing process will require lots of time. This api only return `resultId` and `status`. If `status` is incomplete, Front end user need to renew result from `/ocr/process_statue/:resultId` .
	- If return result `status` is complete,  Front end user need to get result json from `/ocr/result/:resultId`

## Request

### Request url
```
POST /company/:companyId/ocr/upload
```
### Body

| name     | type     | description                                                                | require | default |
| -------- | -------- | -------------------------------------------------------------------------- | ------- | ------- |
| formData | FormData | Need to use `new FormData` to post invoice images (see example down below) | true    | -       |

formData內包含

| name     | type     | description                              | require | default |
| -------- | -------- | ---------------------------------------- | ------- | ------- |
| invoices | File\[\] | An array of Invoice To be analyze by ocr | true    | -       |
### Request Example
這邊需要使用像是 `FormData` Post `File`格式的檔案。但是後端的接收image的功能還沒有實作，也沒有先檢測是否有上傳圖片，所以可以先不用上傳圖片就可以用 (20240418 Murky)
```ts
  const formData = new FormData()
  formData.append('invoices', [image]) // 這邊放要上傳的array的image

  // send the file to your server and return
  // the URL of the uploaded image in the response
  const response = await fetch('/api/v1/app/ocr/upload', {
    method: 'POST',
    body: formData
  })
```

## Response
### Response Parameters

| name    | type             | description                                                                                               |
| ------- | ---------------- | --------------------------------------------------------------------------------------------------------- |
| powerby | string           | ISunFa api 1.0.0                                                                                          |
| success | boolean          | true \| false                                                                                             |
| code    | string           | response code                                                                                             |
| message | string           | description of response data                                                                              |
| payload | ResultStatus\[\] | Every image upload will return an set of ocrResultData, which contain:<br>1. resultId<br>2. result status |

ResultStatus`

| name    | type                                | description                                                        |
| ------- | ----------------------------------- | ------------------------------------------------------------------ |
| reultId | string                              | result Id for getting result from `/ocr/process_statue/:resultId` |
| status  | "success" \| "inProgress"\| "error" | status of current OCR ResultId                                     |

### Response Example

- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "upload {numberOfImage} images sucessfully",
  "payload": [
    {
      "resultId": "20240416-001-001",
      "status": "success"
    },
    {
      "resultId": "20240416-001-002",
      "status": "inProgress"
    }
  ]
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "upload images fail",
  "payload": []
}
```

# ocrCheckCurrentAnalyzingProgressStatus

> (This api need to and will be  migrate to microservice)
-  Description: Get current analyzing status of current result by giving `resultId` .

## Request
### Request url

```
GET /company/:companyId/ocr/:resultId/process_statue
```

### Param

| name     | type   | description | require | default   |
| -------- | ------ | ----------- | ------- | --------- |
| resultId | string | resultId    | true    | undefined |

### Request Example
```
GET /company/1/ocr/20240101-001-001/process_statue
```

## Response
### Response Parameters

| name    | type                  | description                         |
| ------- | --------------------- | ----------------------------------- |
| powerby | string                | ISunFa api 1.0.0                    |
| success | boolean               | true \| false                       |
| code    | string                | response code                       |
| message | string                | description of response data        |
| payload | AccountProgressStatus | "success" \| "inProgress"\| "error" |

### Response Example

- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "OCR analyzing progress status of id:${resultId} return successfully",
  "payload": "inProgress"
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```


# ocrGetAnalyzedResult

>  (This api need to migrate to microservice)
- Description Get Result of Invoice data processed by OCR recognition.

## Request
### Request url
```
GET /company/:companyId/ocr/:resultId/result
```

### Param

| name     | type   | description | require | default   |
| -------- | ------ | ----------- | ------- | --------- |
| resultId | string | resultId    | true    | undedined |
### Request Example
```
GET /company/1/ocr/20240101-001-001/result
```

## Response
### Response Parameters

| name    | type                   | description                  |
| ------- | ---------------------- | ---------------------------- |
| powerby | string                 | ISunFa api 1.0.0             |
| success | boolean                | true \| false                |
| code    | string                 | response code                |
| message | string                 | description of response data |
| payload | AccountInvoiceData\[\] | result of ocr analyzing      |

 AccountInvoiceData

| name              | type                  | description                                                                                             |
| ----------------- | --------------------- | ------------------------------------------------------------------------------------------------------- |
| date              | string (yyyy-mm-dd)   | date of invoice occur                                                                                   |
| eventType         | "income" \| "expense" | invoice causing imcome or expense                                                                       |
| incomeReason      | string                | which account（會計科目） should this invoice belongs to                                                      |
| client            | string                | the company that pay money                                                                              |
| description       | string                | text to describe why invoice is existed                                                                 |
| price             | string                | amount of money produce by account                                                                      |
| tax               | "require" \| "free"   | type of tax this invoice used. It will be either "應稅", “免稅”                                             |
| taxtaxPercentange | string (0~100)        | percentage of tax this invoice will pay. “零稅率” will be provided "0", but `tax`need to provide `require` |
| fee               | string                | amount of charge this invoice produce                                                                   |

### Response Example

- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "OCR analyzing result of id:${resultId} return successfully",
  "payload": [
    {
	  "date": "2024-12-29",
	  "eventType": "income",
	  "incomeReason": "勞務收入",
	  "client": "Isuncloud Limited"
	  "description": "技術開發軟件與服務, 港幣 120000 * 3.916",
	  "price": "469920",
	  "tax": "free",
	  "taxPercentange": "null",
	  "fee": "0",
	}
  ]
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "400",
  "message": "Reason why api request failed",
}
```


# listPayment
- description: list all payment
## Request
### Request url
```typescript
GET /company/:companyId/payment
```
### Request Example

```typescript
GET /company/1/payment
```
## Response

### Response Parameters


| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | payment[]| response data                |

#### payment

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | payment's id           |
| type | string  | payment's type           |
| no | string  | payment's number            |
| expireYear    | string  | expire year        |
| expireMonth | string  | expire month        |
| cvc | string  | payment's cvc       |
| name | string  | payment name        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "list all payments",
    "payload": [
        {
          "id":"1",
          "type": "VISA",
          "no": "1234-1234-1234-1234",
          "expireYear": "29",
          "expireMonth":"01",
          "cvc":"330",
          "name":"Taiwan Bank",
        },
        {
          "id":"2",
          "type": "VISA",
          "no": "5678-5678-5678-5678",
          "expireYear": "29",
          "expireMonth":"01",
          "cvc":"355",
          "name":"Taishin International Bank",
        },
    ],
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "500",
    "message": "internal server error",
    "payload": null
}
```

# getPaymentById

- description: get payment by id

## Request
### Request url
```typescript
GET /company/:companyId/payment/:id
```

### Request Example

```typescript
GET /company/1/payment/1
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | payment  | response data                |

#### payment

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | payment's id           |
| type | string  | payment's type           |
| no | string  | payment's number            |
| expireYear    | string  | expire year        |
| expireMonth | string  | expire month        |
| cvc | string  | payment's cvc       |
| name | string  | payment name        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "get payment by id",
    "payload": {
          "id":"1",
          "type": "VISA",
          "no": "1234-1234-1234-1234",
          "expireYear": "29",
          "expireMonth":"01",
          "cvc":"330",
          "name":"Taiwan Bank",
        },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# createPayment

- description: create payment in ISF

## Request
### Request url
```typescript
POST /company/:companyId/payment
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| type | string | payment's type | true | - |
| no | string | payment's number | true | - |
| expireYear | string | expire year | true | - |
| expireMonth | string | expire month | true | - |
| cvc | string | payment's cvc | true | - |
| name | string | payment name | true | - |

### Request Example

```typescript
POST /company/1/payment

const body = {
        type: 'VISA',
        no: '1234-1234-1234-1234',
        expireYear: '29',
        expireMonth: '01',
        cvc: '330',
        name: 'Taiwan Bank',
        }
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | payment  | response data                |

#### payment

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | payment's id           |
| type | string  | payment's type           |
| no | string  | payment's number            |
| expireYear    | string  | expire year        |
| expireMonth | string  | expire month        |
| cvc | string  | payment's cvc       |
| name | string  | payment name        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create payment successfully",
    "payload": {
          "id":"1",
          "type": "VISA",
          "no": "1234-1234-1234-1234",
          "expireYear": "29",
          "expireMonth":"01",
          "cvc":"330",
          "name":"Taiwan Bank",
        },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# deletePaymentById

- description: delete payment by id

## Request
### Request url

```typescript
DELETE /company/:companyId/payment/:id
```

### Request Example

```typescript
DELETE /company/1/payment/1
```

## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | payment  | response data                |

#### payment

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | payment's id           |
| type | string  | payment's type           |
| no | string  | payment's number            |
| expireYear    | string  | expire year        |
| expireMonth | string  | expire month        |
| cvc | string  | payment's cvc       |
| name | string  | payment name        |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "delete payment {id} sucessfully",
    "payload": {
          "id":"1",
          "type": "VISA",
          "no": "1234-1234-1234-5678",
          "expireYear": "29",
          "expireMonth":"01",
          "cvc":"330",
          "name":"Taiwan Bank",
        },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# listAllProjects (ISFMK00017)

- Description: Retrieve a list of all projects with details about income, expenses, and profit for each.

## Request
### Request URL

```
GET /company/:id/projects
```

### Query

| name  | type   | description                           | required | default |
|-------|--------|---------------------------------------|----------|---------|
| page  | number | Page number of the projects list      | false    | 1       |
| limit | number | Number of projects to retrieve per page | false    | 10      |
| search | string | Optional search term to filter projects by name | false | - |

### Request Example

```
GET /company/1/projects?page=1&limit=10&search=BaiFa
```

## Response
### Response Parameters

| name     | type     | description                                  |
|----------|----------|----------------------------------------------|
| powerby  | string   | Version of the API powering the request      |
| success  | boolean  | Indicates if the API call was successful     |
| code     | string   | HTTP response code                           |
| message  | string   | Description of the response                  |
| payload  | Project[] | An array of project objects                |

Project

| name       | type     | description                                        |
|------------|----------|----------------------------------------------------|
| id         | string   | Unique identifier for the project                  |
| name       | string   | Name of the project                                |
| contractAmount | string.  | Mockup Name 旁邊的黃色圈圈， how many contract this project have|
| status | string | return contracts that on certain stage<br>("designing"  \|  "developing" \|  "betaTesting" \| "selling" \| "sold" \| "archived") | true     |
| employees | Employee[] (partial) | employee that participate in this project |
| income     | number   | Total income related to the project                |
| expense    | number   | Total expense related to the project               |
| netProfit. | number   | income - netProfit                                 |

Employee (partial)
| name                | type     | description                                          |
| ------------------- | -------- | ---------------------------------------------------- |
| id                  | number   | the employee's id                                    |
| name                | string   | the employee's name                                  |
| avatar              | string.  | url of avatar                                        |

### Response Example

- Success Response

```json
{
  "powerby": "ISunFa api v1.0.0",
  "success": true,
  "code": "200",
  "message": "Projects retrieved successfully",
  "payload": [
    {
      "id": "project-1",
      "name": "BAIFA",
      "income": 0,
      "expense": 100,
      "profit": -100
    },
    {
      "id": "project-2",
      "name": "Project Name",
      "income": 0,
      "expense": 100,
      "profit": -100
    }
    // ... other projects
  ]
}
```

- Failure Response

```json
{
  "powerby": "ISunFa api v1.0.0",
  "success": false,
  "code": "400",
  "message": "Error retrieving projects",
}
```

# addNewProject

- Description: Create a new project with the specified details including the project name, stage, and team members.

## Request
### Request URL

```
POST /company/:id/projects
```

### Headers

| name         | type   | description             | required |
|--------------|--------|-------------------------|----------|
| Content-Type | string | Must be application/json | true     |

### Body

| name          | type     | description                                        | required |
| ------------- | -------- | -------------------------------------------------- | -------- |
| name          | string   | Name of the new project                            | true     |
| status | string | return contracts that on certain stage<br>("designing"  \|  "developing" \|  "betaTesting" \| "selling" \| "sold" \| "archived") | true     |
| teamMemberIds | string[] | List of team member Id associated with the project | false    |

### Request Example

```json
POST /company/1/projects
Content-Type: application/json
(If "Straw Ho" is S0001 , "Jodie Wu" is J0001)

{
  "name": "example",
  "status": "designing",
  "teamMemberIds": ["S0001", "J0001"]
}
```

## Response
### Response Parameters

| name     | type     | description                                  |
|----------|----------|----------------------------------------------|
| powerby  | string   | Version of the API powering the request      |
| success  | boolean  | Indicates if the API call was successful     |
| code     | string   | HTTP response code                           |
| message  | string   | Description of the response                  |
| payload  | Project  | The newly created project object            |

Project

| name            | type            | description                       |
| --------------- | --------------- | --------------------------------- |
| id              | string          | Unique identifier for the project |
| name            | string          | Name of the project               |
| stage           | string          | Current stage of the project      |
| teamMembers<br> | TeamMembers\[\] | List of array of teammembers      |

| name         | type   | description                                  |
| ------------ | ------ | -------------------------------------------- |
| teamMemberId | string | team member id associated with the project   |
| teamMember   | string | team member name associated with the project |

### Response Example

- Success Response

```json
{
  "powerby": "ISunFa api v1.0.0",
  "success": true,
  "code": "201",
  "message": "New project created successfully",
  "payload": {
    "id": "new-project-id",
    "name": "example",
    "status": "designing",
    "teamMembers": [
	  {
	    "teamMemberId": "S0001"
	    "teamMember":"Straw Ho"
	  },
	  {
	  	"teamMemberId": "J0001"
	    "teamMember":"Jodie Wu"
	  }    
    ]
  }
}
```

- Failure Response

```json
{
  "powerby": "ISunFa api v1.0.0",
  "success": false,
  "code": "400",
  "message": "Error creating new project",
}
```


# getProjectFinancialValues (ISFMK00033)

> This api is for Project main page

- Description: Retrieve financial values including project value, total revenue, net profit, and total expenses for a specific project.

## Request
### Request URL

```
GET /company/:id/projects/:id/values
```

### Parameters

| name | type   | description                    | required |
|------|--------|--------------------------------|----------|
| id   | string | Unique identifier for the project | true     |

### Request Example

```
GET /company/1/projects/baifa/values
```

## Response
### Response Parameters

| name    | type         | description                                |
| ------- | ------------ | ------------------------------------------ |
| powerby | string       | Version of the API powering the request    |
| success | boolean      | Indicates if the API call was successful   |
| code    | string       | HTTP response code                         |
| message | string       | Description of the response                |
| payload | valueForDashboard | Object containing all the financial values |

valueForDashboard

| name           | type    | description                                |
|----------------|---------|--------------------------------------------|
| totalRevenue   | number  | The total value of the project             |
| totalRevenueGrouthIn30d| number  | Total revenue groth last in 30 days, this number will be multiplied by 100 to reprecent percentage |
| totalExpense   | number  | Total expenses incurred by the project     |
| totalExpenseGrouthIn30d| number  | Total expense groth last in 30 days, this number will be multiplied by 100 to reprecent percentage |
| netProfit      | number  | Net profit calculated for the project      |
| netProfitGrouthIn30d | number  | Net profit groth last in 30 days, this number will be multiplied by 100 to reprecent percentage |
| netProfitGrouthInYear | number  | Net profit groth last in last year, this number will be multiplied by 100 to reprecent percentage |


### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Project financial values retrieved successfully",
  "payload": {
    "totalRevenue": 187000,
    "totalRevenueGrouthIn30d: 1.5,
    "totalExpense": 56000,
    "totalRevenueGrouthIn30d": 1.5,
    "netProfit": 131000,
    "netProfitGrouthIn30d": 131000,
    "netProfitGrouthInYear": 3
  }
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Project not found or you do not have permission to view it",
}
```


# getProjectProgressAndMilestone (ISFMK00033)

> This api is for Project main page, Progress block and Milestone block

- Description: Retrieve the progress information for a specified project, including completion percentage and status of remaining work.

## Request
### Request URL

```
GET /company/:id/projects/:id/progress
```

### URL Parameters

| name | type   | description                    | required |
|------|--------|--------------------------------|----------|
| id   | string | Unique identifier for the project | true     |

### Request Example

```
GET /company/1/projects/baifa/progress
```

## Response
### Response Parameters

| name    | type                | description                              |
| ------- | ------------------- | ---------------------------------------- |
| powerby | string              | Version of the API powering the request  |
| success | boolean             | Indicates if the API call was successful |
| code    | string              | HTTP response code                       |
| message | string              | Description of the response              |
| payload | projectAndMilestone | Object containing the progress details   |

projectAndMilestone

| name                | type        | description                                       |
| ------------------- | ----------- | ------------------------------------------------- |
| completionPercent   | number      | Percentage of the project that has been completed |
| milestones          | Milestone[] | Array of milestone objects detailing progress     |

Milestone

| name        | type    | description                             |
|-------------|---------|-----------------------------------------|
| startDate   | string  | Start date of the milestone (yyyy-mm-dd)|
| endDate     | string  | End date of the milestone (yyyy-mm-dd)  |
| status      | string  | Current status of the milestone("designing"  \|  "developing" \|  "betaTesting" \| "selling" \| "sold" \| "archived")|

### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Project progress retrieved successfully",
  "payload": {
    "completionPercent": 67,
    "milestones": [
      {
        "startDate": "2021-10-01",
        "endDate": "2021-10-16",
        "status": "designing"
      },
      // ... additional milestones
    ]
  }
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Project not found or you do not have permission to view the progress",
}
```

For the `projects/:id/sales` API endpoint, which retrieves the sales information for a specific project including the ability to filter by day, month, or year, here's the suggested documentation:

# getProjectMonthSalesData (ISFMK00033)

> This api is for Project main page, Monthly sales block
- Description: Retrieve the sales data for a specified project, with optional filters for daily, monthly, or yearly granularity.

## Request
### Request URL

```
GET /company/:id/projects/:id/sales
```

### URL Parameters

| name | type   | description                    | required |
|------|--------|--------------------------------|----------|
| id   | string | Unique identifier for the project | true     |

### Request Examples

For monthly sales data (default):
```
GET /company/1/projects/baifa/sales
```

## Response
### Response Parameters

| name    | type          | description                              |
| ------- | ------------- | ---------------------------------------- |
| powerby | string        | Version of the API powering the request  |
| success | boolean       | Indicates if the API call was successful |
| code    | string        | HTTP response code                       |
| message | string        | Description of the response              |
| payload | SalesData\[\] | Array of sales data objects(length is 12)|

SalesData

| name       | type   | description                                                                                              |
| ---------- | ------ | -------------------------------------------------------------------------------------------------------- |
| totalMonthlySalesThisYear | number | Total sales amount for this month, current year                              |
| totalMonthlySalesLastYear | number | Total sales amount for this month, last yeard                                    |

### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Project sales data retrieved successfully",
  "payload": {
    "salesData": [
      {
        "date": "2024-1-1",
        "totalSales": 5000,
        "comparison": 10
      },
      // ... additional periods
    ]
  }
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Project not found or you do not have permission to view the sales data",
}
```

# getProjectWorkerInvolvementRate  (ISFMK00033)

> This api is for Project main page, Worker Involvement Rate Block

- Description: Retrieve detailed information about worker involvement rates for a specific project, including the amount of time each worker has contributed.

## Request
### Request URL

```
GET /company/:id/projects/:projectId/worker_rate
```

### URL Parameters

| name | type   | description                       | required |
|------|--------|-----------------------------------|----------|
| id   | string | Unique identifier for the project | true     |

### Request Example

```
GET /company/1/projects/baifa/worker_rate
```

## Response
### Response Parameters

| name    | type           | description                              |
| ------- | -------------- | ---------------------------------------- |
| powerby | string         | Version of the API powering the request  |
| success | boolean        | Indicates if the API call was successful |
| code    | string         | HTTP response code                       |
| message | string         | Description of the response              |
| payload | WorkerRate\[\] | Array of worker rate objects             |

WorkerRate

| name            | type   | description                                           |
| --------------- | ------ | ----------------------------------------------------- |
| id              | string | id of imployee                                        |
| name            | string | Name of the worker                                    |
| avatar.         | string | URL of avatar                                         |
| involvementRate | number | The rate of involvement by the worker for the project |
| hours           | number | The total number of hours contributed by the worker   |

### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Project worker rates retrieved successfully",
  "payload": [
      {
        "id" "123456",
        "name": "Jodie Wu",
        "avatar": "http://jodie.jpg",
        "involvementRate": 27.5,
        "hours": 23
      },
      {
        "id": "123457",
        "name": "Straw Ho",
        "avatar": "http://straw.jpg",
        "involvementRate": 11.2,
        "hours": 20
      }
      // ... additional workers
  ]
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Project not found or you do not have permission to view the worker rates",
}
```


# getProjectContracts (ISFMK00048)

- Description: Retrieve a list of contracts associated with a specific project, with pagination support.

## Request
### Request URL

```
GET /companyId/projects/:projectId/contracts
```

### URL Parameters

| name | type   | description                       | required | default |
| ---- | ------ | --------------------------------- | -------- | ------- |
| id   | string | Unique identifier for the project | true     | -       |

### Query Parameters

| name   | type   | description                                                                                                                      | required | default   |
| ------ | ------ | ----------------------------------------------------------------------------------------- | -------- | --------- |
| page   | number | Page number of the contracts list                                                         | false    | 1         |
| limit  | number | Number of contracts to return per page                                                    | false    | 10        |
| status | string | return contracts that on certain stage<br>("designing"  \|  "developing" \|  "betaTesting" \| "selling" \| "sold" \| "archived") | false    | undefined |
| sort   | string | if not provided or provided "desc", will be sort by descent, provide other words will be sort by absent| false    | desc      |
|startDate| timestamp |  false    | today      |
|endDate| timestamp |  false    | today      |

### Request Example

```
GET /company/1/projects/batfa/contracts?page=2&limit=5&status=designing&sort=asc
```

## Response
### Response Parameters

| name    | type               | description                                                   |
| ------- | ------------------ | ------------------------------------------------------------- |
| powerby | string             | Version of the API powering the request                       |
| success | boolean            | Indicates if the API call was successful                      |
| code    | string             | HTTP response code                                            |
| message | string             | Description of the response                                   |
| payload | contractGetAllType | Object containing the list of contracts and meta of page info |


contractGetAllType

| name       | type         | description               |
| ---------  | ------------ | ------------------------- |
| projectId  | string       | id of project             |
| projectName| string.      | name of project.          |
| contracts  | Contract\[\] | Array of contract objects |
| pageMeta   | PageMeta     | Pagination metadata       |

Contract

| name          | type    | description                                 |
|---------------|---------|---------------------------------------------|
| contractId.   | string  |id    of the contract                        |
| contractName  | string  | Name of the contract                        |
| signatory     | string  | Name of the signatory of the contract       |
| status        | string  | Current status of the contract (e.g., 'valid \| inWarrenty \|inProgress \| expired') |
| paymentReceivable   | number  | Payment of total Receivable           |
| paymentReceived   | number  | Payment of actually received           |
| startDate     | string  | Start date of the contract (yyyy-mm-dd)     |
| endDate       | string  | End date of the contract (yyyy-mm-dd)       |
| progress      | string  | Progress percentage of the contract         |

PageMeta

| name          | type    | description                                 |
|---------------|---------|---------------------------------------------|
| currentPage   | number  | The current page number                     |
| totalPages    | number  | The total number of pages available         |
| totalItems    | number  | The total number of items available         |

### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Contracts retrieved successfully",
  "payload": {
    "projectId": "123456",
    "projectName": "BAIFA"
    "contracts": [
      {
       "contractId": "123456",
        "contractName": "Contract Name",
        "signatory": "Predovic - Beahan",
        "status": "Valid",
        "paymentReceivable": 5600,
        "paymentReceived" : 10000,
        "startDate": "2024-03-27",
        "endDate": "2025-03-26",
        "progress": "25%"
      },
      // ... additional contracts
    ]
    "pageMeta": {
	  "currentPage": 2,
      "totalPages": 20,
      "totalItems": 85
    }
  },
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Project not found or you do not have permission to view the contracts",
}
```

# getProjectVouchers (ISFMK00038) (ISFMK00018)

- Description: Retrieve a paginated list of vouchers associated with a specific project, with various filtering and search capabilities. **This api only provide information for Uploaded/ Upcoming Events, not all voucher information will be provided**

## Request
### Request URL

```
GET /company/:companyId/projects/:projectId/vouchers
```

### Parameters

| name | type   | description                       | required |
|------|--------|-----------------------------------|----------|
| projectId   | string | Unique identifier for the project | true  |

### Query

| name       | type   | description                                                                   | required | default |
| ---------- | ------ | ----------------------------------------------------------------------------- | -------- | ------- |
| page       | number | Page number of the accounting events list                                     | false    | 1       |
| limit      | number | Number of accounting events to return per page                                | false    | 10      |
| type       | string | Type of the accounting events to filter by                                    | false    | -       |
| contract   | string | Filter events by contract name or identifier                                  | false    | -       |
| start_date | string | For searching period for the events, start_date included. Format:(YYYY-MM-DD) | false    | -       |
| end_date   | string | For searching period for the events, end_date included. Format:(YYYY-MM-DD)   | false    | -       |
| search     | string | Search term for the events                                                    | false    | -       |

### Request Example

```
GET /company/1/projects/baifa/accounting?page=2&limit=5&type=payment&contract=Contract1&start_date=2024-01-01&end_date2024-12-31&search=apple
```

## Response
### Response Parameters

| name    | type               | description                                                           |
| ------- | ------------------ | --------------------------------------------------------------------- |
| powerby | string             | Version of the API powering the request                               |
| success | boolean            | Indicates if the API call was successful                              |
| code    | string             | HTTP response code                                                    |
| message | string             | Description of the response                                           |
| payload | contractGetAllType | Object containing the list of accounting events and meta data of page |


Payload

| name             | type              | description                       |
| ---------------- | ----------------- | --------------------------------- |
| accountingEvents | AccountingEvent[] | Array of accounting event objects |
| pageMeta         | PageMeta          | Pagination metadata               |

AccountingEvent

| name          | type    | description                                       |
|---------------|---------|---------------------------------------------------|
| date          | string  | Date of the accounting event (yyyy-mm-dd)         |
| type          | string  | Type of the accounting event                      |
| particulars   | string  | Details about the accounting event                |
| fromTo        | string  | The corresponding party or account                |
| amount        | number  | Amount involved in the event                      |
| contract      | string  | Associated contract name or identifier            |
| operation     | string  | Operation performed (e.g., 'transmitting')        |

PageMeta

| name          | type    | description                                 |
|---------------|---------|---------------------------------------------|
| currentPage   | number  | The current page number                     |
| totalPages    | number  | The total number of pages available         |
| totalItems    | number  | The total number of items available         |

### Response Example

- Success Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Accounting events retrieved successfully",
  "payload": {
    "accountingEvents": [
      {
        "date": "2024-02-20",
        "type": "Payment",
        "particulars": "Buy an apple",
        "fromTo": "PX Mart",
        "amount": 100,
        "contract": "Contract1",
        "operation": "transmitting"
      },
      // ... additional events
    ]

    "pageMeta": {
	  "currentPage": 2,
	  "totalPages": 17,
	  "totalItems": 85
    }
  },
}
```

- Failure Response

```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Project not found or you do not have permission to view the accounting events",
}
```

# createAssetManagement (ISFMK00052)

## Description
Create a new property asset (in asset management Model) that will automatically depreciate over time and generate the appropriate accounting vouchers.

## Request
### URL
```
POST /company/:id/projects/asset_management
```

### Headers
| name         | type   | description                     | required |
| ------------ | ------ | ------------------------------- | -------- |
| Content-Type | string | Must be set to application/json | true     |

### Body

| name                | type   | description                                       | required | default |
| ------------------- | ------ | ------------------------------------------------- | -------- | ------- |
| assetName        | string | The name of the property                          | true     | -       |
| description         | string | A description of the property                     | true     | -       |
| purchaseStartDate    | string | The start date the property was purchased, (YYYY-MM-DD) | true     | -       |
| purchaseEndingDate    | string | The end date the property was purchased, (YYYY-MM-DD) | true     | -       |
| purchasePrice       | number | The purchase price of the property                | true     | -       |
| purchaseAmount      | number | How many same id will be purchased               | true     | -       |
| totalPrice          | number | the accural price that spend on all asset being purchase | true     | -       |
| depreciationMethod  | string | The method of depreciation                        | true     | -       |
| estimatedUsefulLife | number | The estimated useful life in months               | true     | -       |

### Request Example
```json
{
    "assetName": "Mac"
    "description":"Mac for develop",
    "purchaseStartDate": "2024-01-01",
    "purchaseEndDate": "2024-01-01",
    "purchasePrice": "20",
    "purchaseAmount": "2",
    "totalPrice": "40"
    "depreciationMethod": "straight",
    "estimatedUsefulLife": 36
  }
```
## Response
### Response Parameters
| name    | type          | description                               |
| ------- | ------------- | ----------------------------------------- |
| powerby | string        | The version of the API                    |
| success | boolean       | Whether the asset creation was successful |
| code    | string        | The response code                         |
| message | string        | A message about the asset creation        |
| payload | PropertyAsset | The details of the created property asset |

PropertyAsset

| name                | type   | description                                      |
| ------------------- | ------ | ------------------------------------------------ |
| id                  | string | property id                                      |
| assetName        | string | The name of the property                          | true     | -       |
| description         | string | A description of the property                     | true     | -       |
| purchaseStartDate    | string | The start date the property was purchased, (YYYY-MM-DD) | true     | -       |
| purchaseEndingDate    | string | The end date the property was purchased, (YYYY-MM-DD) | true     | -       |
| purchasePrice       | number | The purchase price of the property                | true     | -       |
| purchaseAmount      | number | How many same id will be purchased               | true     | -       |
| totalPrice          | number | the accural price that spend on all asset being purchase | true     | -       |
| depreciationMethod  | string | The method of depreciation                        | true     | -       |
| totalDepreciatedValue| number | The amount of depreciated value that ha
| estimatedUsefulLife | number | The estimated useful life in months               | true     | -       |


### Response Example
- Success Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "201",
  "message": "Property asset created successfully.",
  "payload": {
    "id": "123456",
    "assetName": "mac",
    "description":"property discription",
    "purchaseStartDate": "2024-01-01",
    "purchaseEndDate": "2024-01-01",
    "purchasePrice": 20,
    "purchaseAmount": 2,
    "totalPrice": 40,
    "totalDepreciatedValue": 0,
    "depreciationMethod": "stright",
    "estimatedUsefulLife": 36
  }
}
```

- Failure Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "400",
  "message": "Failed to create property asset. Invalid data provided.",
}
```

Here's the API documentation for updating (PUT) and retrieving (GET) a property asset within your property management system:

# getAssetManagement (ISFMK00052)

## Description
Retrieve the details of a specific property asset for review or editing.

## Request
### URL
```
GET /company/:id/projects/asset_management/:assetId
```

### URL Parameters

| name | type   | description                              | required |
|------|--------|------------------------------------------|----------|
| id   | string | Unique identifier for the property asset | true     |

## Response
### Response Parameters

| name    | type          | description                              |
|---------|---------------|------------------------------------------|
| powerby | string        | The version of the API                   |
| success | boolean       | Whether the retrieval was successful     |
| code    | string        | The response code                        |
| message | string        | A message about the retrieval            |
| payload | PropertyAsset | The details of the requested property asset |

PropertyAsset (as defined in POST)

## Response Example
- Success Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Property asset details retrieved successfully.",
  "payload": {
    "id": "123456",
    "assetName": "mac",
    "description":"property discription",
    "purchaseStartDate": "2024-01-01",
    "purchaseEndDate": "2024-01-01",
    "purchasePrice": 20,
    "purchaseAmount": 2,
    "totalPrice": 40,
    "totalDepreciatedValue": 0,
    "depreciationMethod": "stright",
    "estimatedUsefulLife": 36
  }
}
```

- Failure Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "404",
  "message": "Property asset not found.",
}
```

# updateAssetManagement  (ISFMK00052)

## Description
Update the details of an existing property asset.

## Request
### URL
```
PUT /company/:id/projects/asset_management/:id
```

### URL Parameters

| name | type   | description                              | required |
|------|--------|------------------------------------------|----------|
| id   | string | Unique identifier for the property asset | true     |

### Body Parameters

| name                | type   | description                                       | required | default |
|---------------------|--------|---------------------------------------------------|----------|---------|
| assetName        | string | The name of the property                          | true     | -       |
| description         | string | A description of the property                     | true     | -       |
| purchaseStartDate    | string | The start date the property was purchased, (YYYY-MM-DD) | true     | -       |
| purchaseEndingDate    | string | The end date the property was purchased, (YYYY-MM-DD) | true     | -       |
| purchasePrice       | number | The purchase price of the property                | true     | -       |
| purchaseAmount      | number | How many same id will be purchased               | true     | -       |
| totalPrice          | number | the accural price that spend on all asset being purchase | true     | -       |
| depreciationMethod  | string | The method of depreciation                        | true     | -       |
| totalDepreciatedValue| number | The amount of depreciated value that ha
| estimatedUsefulLife | number | The estimated useful life in months               | true     | -       |

### Request Example
```json
{
    "assetName": "mac",
    "description":"property discription",
    "purchaseStartDate": "2024-01-01",
    "purchaseEndDate": "2024-01-01",
    "purchasePrice": 20,
    "purchaseAmount": 2,
    "totalPrice": 40,
    "totalDepreciatedValue": 0,
    "depreciationMethod": "stright",
    "estimatedUsefulLife": 36
}
```

## Response
### Response Parameters

Same as the POST response parameters.

### Response Example
- Success Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": true,
  "code": "200",
  "message": "Property asset updated successfully.",
  "payload": {
    "id": "123456",
    "assetName": "mac",
    "description":"property discription",
    "purchaseStartDate": "2024-01-01",
    "purchaseEndDate": "2024-01-01",
    "purchasePrice": 20,
    "purchaseAmount": 2,
    "totalPrice": 40,
    "totalDepreciatedValue": 0,
    "depreciationMethod": "stright",
    "estimatedUsefulLife": 36
  }
}
```

- Failure Response
```json
{
  "powerby": "ISunFa API v1.0.0",
  "success": false,
  "code": "400",
  "message": "Failed to update property asset. Invalid data provided.",
}
```



# listSubscription
- description: list subscription
## Request
### Request url
```typescript
GET /company/:id/subscription
```
### Request Example

```typescript
GET /company/1/subscribe
```
## Response

### Response Parameters


| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | subscription[]| response data                |

#### subscription

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | subscription's id           |
| entity | string  | entity's name           |
| plan | string  | subscription's plan           |
| paymentId | string  | paymentId  for subscription   |
| price | string  | subscription's price          |
| autoRenew    | boolean  | autoRenew subscription    |
| expireDate | string  | subscription's expire date        |
| status | boolean  | subscription's status      |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "list subscription",
    "payload": [
        {
          "id":"1",
          "entity": "mermer",
          "plan": "pro",
          "paymentId":"1",
          "price": "USD 10",
          "autoRenew": true,
          "expireDate": "2024-01-01",
          "status": "paid",
        },
    ],
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "500",
    "message": "internal server error",
    "payload": null
}
```

# createSubscription

- description: create subscription in ISF

## Request
### Request url
```typescript
POST /company/:id/subscription
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| plan | string | subscription's plan | true | - |
| paymentId | string | payment's id | true | - |
| autoRenewal | boolean | auto renew subscription | false | true |

### Request Example

```typescript
POST /company/1/subscription

const body = {
        plan: 'pro',
        paymentId: '1',
        autoRenewal: true,
        }
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | subscription  | response data                |

#### subscription

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | subscription's id           |
| entity | string  | entity's name           |
| plan | string  | subscription's plan           |
| paymentId | string  | paymentId  for subscription   |
| price | string  | subscription's price          |
| autoRenew    | boolean  | autoRenew subscription    |
| expireDate | string  | subscription's expire date        |
| status | boolean  | subscription's status      |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create subscription",
    "payload": {
          "id":"1",
          "entity": "mermer",
          "plan": "pro",
          "paymentId":"1",
          "price": "USD 10",
          "autoRenew": true,
          "expireDate": "2024-01-01",
          "status": "paid",
        },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# updateSubscriptionById

- description: update subscription by id

## Request
### Request url
```typescript
PUT /company/:id/subscription/:id
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| plan | string | subscription's plan | true | - |
| paymentId | string | payment's id | true | - |
| autoRenewal | boolean | auto renew subscription | false | true |

### Request Example

```typescript
POST /company/1/subscription/1

const body = {
        plan: 'team',
        paymentId: '1',
        autoRenewal: true,
        }
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | subscription  | response data                |

#### subscription

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | subscription's id           |
| entity | string  | entity's name           |
| plan | string  | subscription's plan           |
| paymentId | string  | paymentId  for subscription   |
| price | string  | subscription's price          |
| autoRenew    | boolean  | autoRenew subscription    |
| expireDate | string  | subscription's expire date        |
| status | boolean  | subscription's status      |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "update subscription",
    "payload": {
          "id":"1",
          "entity": "mermer",
          "plan": "team",
          "paymentId":"1",
          "price": "USD 10",
          "autoRenew": true,
          "expireDate": "2024-01-01",
          "status": "paid",
        },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# deleteSubscriptionById

- description: delete subscription by id

## Request
### Request url

```typescript
DELETE /company/:id/subscription/:id
```

### Request Example

```typescript
DELETE /company/1/subscription/1
```

## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | subscription  | response data                |

#### subscription

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| id | string  | subscription's id           |
| entity | string  | entity's name           |
| plan | string  | subscription's plan           |
| paymentId | string  | paymentId  for subscription   |
| price | string  | subscription's price          |
| autoRenew    | boolean  | autoRenew subscription    |
| expireDate | string  | subscription's expire date        |
| status | boolean  | subscription's status      |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "delete subscription",
    "payload": {
          "id":"1",
          "entity": "mermer",
          "plan": "team",
          "paymentId":"1",
          "price": "USD 10",
          "autoRenew": true,
          "expireDate": "2024-01-01",
          "status": "paid",
        },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "422",
    "message": "invalid input parameter",
    "payload": null
}
```

# getSubscriptionReceiptById

- description: get subscription receipt by id

## Request
### Request url

```typescript
GET /company/:id/subscription/:id/receipt
```

### Request Example

```typescript
GET /company/1/subscription/1/receipt
```

## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | receipt  | response data                |

#### receipt

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| receipt | file  | subscription's receipt         |


### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "return subscription's receipt",
    "payload": {
          "receipt":file,
        },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "500",
    "message": "intenal server error",
    "payload": null
}
```

# authorityKYC

- description: KYC for authority

## Request
### Request url
```typescript
POST /company/:id/kyc/authority
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| formData | FormData | FormData of kyc info | true | - |

### formData
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| country | string | id issued country | true | - |
| idType | string | id type | true | - |
| idImage | file | id image | true | - |
| occupation | string | occupation | true | - |
| certificateFrontImage | file | certificate front image | true | - |
| certificateBackImage | file | certificate back image | true | - |
| selfieImage | file | selfie with id image | true | - |
| facialIdentifyFile | file | facial identify file | true | - |



### Request Example

```typescript
POST /company/1/kyc/authority

const formData = new FormData();
formData.append('country', 'Taiwan');
formData.append('idType', 'passport');
formData.append('idImage', file);
formData.append('occupation', 'engineer');
formData.append('certificateFrontImage', file);
formData.append('certificateBackImage', file);
formData.append('selfieImage', file);
formData.append('facialIdentifyFile', file);

const body = formData
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | status  | response data                |

### status
| name    | type    | description                  |
| status | string | status of authority KYC |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create Authority KYC",
    "payload": {
        "status": "Authority KYC is under review"
    },
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "500",
    "message": "internal server error",
    "payload": null
}
```

# entityKYC

- description: KYC for entity

## Request
### Request url
```typescript
POST /company/:id/kyc/entity
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| formData | FormData | FormData of kyc info | true | - |

### formData
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| entityName | string | entity's name | true | - |
| address | string | entity's address | true | - |
| representativeName | string | representative's name | true | - |
| country | string | country | true | - |
| legalForm | string | legal form | true | - |
| registrationNumber | string | registration number | true | - |
| registrationDate | string | registration date | true | - |
| registrationIndustry | string | registration industry | true | - |
| contactPerson | string | contact person name | true | - |
| contactPhone | string | contact phone | true | - |
| contactEmail | string | contact email | true | - |
| website | string | website | false | - |
| registrationCertificate | file | registration certificate | true | - |
| taxCertificate | file | tax certificate | true | - |
| representativeIdType | string | representative id type | true | - |
| representativeId | file | representative id  | true | - |

### Request Example

```typescript
POST /company/1/kyc/entity

const formData = new FormData();
formData.append('entityName', 'mermer');
formData.append('address', '106-Taipei-xinyi road');
formData.append('representativeName', 'bob');
formData.append('country', 'Taiwan');
formData.append('legalForm', 'limited');
formData.append('registrationNumber', '123456');
formData.append('registrationDate', '2021-01-01');
formData.append('registrationIndustry', 'IT');
formData.append('contactPerson', 'bob');
formData.append('contactPhone', '0912345678');
formData.append('contactEmail', 'bob@mermer.cc');
formData.append('website', 'www.mermer.cc');
formData.append('registrationCertificate', file);
formData.append('taxCertificate', file);
formData.append('representativeIdType', 'passport');
formData.append('representativeId', file);

const body = formData
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |

### status
| name    | type    | description                  |
| status | string | status of entity KYC |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create entity KYC",
    "payload": {
        "status": "Entity KYC is under review"
    }
}
```
- 失敗的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": false,
    "code":  "500",
    "message": "internal server error",
    "payload": null
}
```

# getAuditReports
- description: This API provides the functionality to query financial reports information of various companies.
## Request
### Request url
```typescript
GET /audit_reports
```
### Query
| name   | type   | description                                         | required | default |
| ------ | ------ | --------------------------------------------------- | -------- | ------- |
| region | string | only return results for a specific region           | no       | -       |
| page   | int    | specify the page number of results to return        | no       | 1       |
| limit  | int    | the maximum number of results to return per page    | no       | 10      |
| begin  | string | only return results after this date                 | no       | -       |
| end    | string | only return results before this date                | no       | -       |
| search | string | only return results that include a specific keyword | no       | -       |

### Request Example
- example 1
```typescript
GET `/audit_reports`
```
- example 2
```typescript
GET `/audit_reports?region=TW&page=2&limit=5&begin=2024-01-01&end=2024-12-31&search=TSMC`
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | response data[] \| null    | array of response data |

### Response data
| name                | type   | description                    |
| ------------------- | ------ | ------------------------------ |
| code                | string | stock code                     |
| regional            | string | region of the company                       |
| company             | string | company name                   |
| informationYear     | string | financial report year          |
| detailedInformation | string | detailed financial report name |
| creditRating        | string | credit rating                  |
| dateOfUpload        | string | date of upload                 |
| link                | string | URL link                       |

### Response Example
- example 1
    - 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
            {
                "code": "2330",
                "regional": "TW",
                "company": "SM",
                "informationYear": "2024 Q1",
                "detailedInformation": "IFRSs Consolidated Financial Report",
                "creditRating": "AAA",
                "dateOfUpload": "2024-04-08",
                "link": "http://www.google.com.br"
            },
            {
                "code": "2234",
                "regional": "TW",
                "company": "iSunFa",
                "informationYear": "2024 Q2",
                "detailedInformation": "IFRSs Consolidated Financial Report",
                "creditRating": "AA",
                "dateOfUpload": "2024-04-08",
                "link": "http://www.google.com.br"
            }
        ]
    }
    ```
    - 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

- example 2
    - 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
            {
                "code": "2330",
                "regional": "TW",
                "company": "TSMC",
                "informationYear": "2024 Q1",
                "detailedInformation": "IFRSs Consolidated Financial Report",
                "creditRating": "AAA",
                "dateOfUpload": "2024-04-08",
                "link": "http://www.google.com.br"
            },
            {
                "code": "2330",
                "regional": "TW",
                "company": "TSMC",
                "informationYear": "2024 Q2",
                "detailedInformation": "IFRSs Consolidated Financial Report",
                "creditRating": "AAA",
                "dateOfUpload": "2024-07-08",
                "link": "http://www.google.com.br"
            }
        ]
    }
    ```
    - 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# getProjectsStatus
- description: This API provides the functionality to get the status of various projects.
## Request
### Request url
```typescript
GET `/company/:id/projects/status`
```

### Request Example
```typescript
GET `/company/1/projects/status`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | response data[] \| null    | array of response data |

### Response data
| name   | type   | description            |
| ------ | ------ | ---------------------- |
| status | string | stauts of the projects ("designing"  \|  "developing" \|  "betaTesting" \| "selling" \| "sold" \| "archived")|
| names  | string[] | names of the projects  |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
            {
                "status": "designing",
                "names": ["Project 1", "Project 2", "Project 3"]
            },
            {
                "status": "betaTesting",
                "names": ["Project 4", "Project 5"]
            },
            {
                "status": "developing",
                "names": ["Project 6", "Project 7", "Project 8"]
            },
            {
                "status": "sold",
                "names": ["Project 9"]
            },
            {
                "status": "selling",
                "names": ["Project 10", "Project 11"]
            },
            {
                "status": "archived",
                "names": ["Project 12", "Project 13", "Project 14"]
            }
        ]
    }
    ```
- 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# getProjectsValue
- Description: This API provides the functionality to retrieve financial details of various projects.
## Request
### Request URL
```typescript
GET `/company/:id/projects/value`
```

### Request Example
```typescript
GET `/company/1/projects/value`
```

## Response

### Response Parameters

| Name     | Type      | Description               |
| -------- | --------- | ------------------------- |
| powerby | string    | iSunFA v0.1.2+50          |
| success  | boolean   | true or false             |
| code     | string    | response code             |
| message  | string    | description of response data |
| payload  | response data[] \| null | array of response data  |

### Response Data
| Name    | Type   | Description              |
| ------- | ------ | ------------------------ |
| name    | string | name of the project      |
| income  | number | income of the project    |
| expenses| number | expenses of the project  |

### Response Example
- 成功的回傳
```json
{
    "powerby": "iSunFA v0.1.2+50",
    "success": true,
    "code":  "200",
    "message": "request successful",
    "payload": [
        {
            "name": "Project 1",
            "income": 70000,
            "expenses": 50000
        },
        {
            "name": "Project 2",
            "income": 200000,
            "expenses": 130000
        },
        {
            "name": "Project 3",
            "income": 350000,
            "expenses": 15000
        },
        {
            "name": "Project 4",
            "income": 40000,
            "expenses": 25000
        },
        {
            "name": "Project 5",
            "income": 5000000,
            "expenses": 1000000
        }
    ]
}   
```
- 失敗的回傳
```json
{
    "powerby": "iSunFA v0.1.2+50",
    "success": false,
    "code":  "400",
    "message": "bad request",
    "payload": null
}
```

# getPeriodProfit
- description: This API provides the functionality to query total income and expenses within the designed period.
## Request
### Request url
```typescript
GET `/company/:id/profit`
```
### Query
| name   | type   | description          | required | default |
| ------ | ------ | -------------------- | -------- | ------- |
| period | string | the period displayed | no       | day     |


### Request Example
- example
```typescript
GET `/company/1/profit`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | response data[] \| null    | array of response data |

### Response data
| name     | type   | description                  |
| -------- | ------ | ---------------------------- |
| period   | string | displayed period             |
| income   | number | the income within the period   |
| expenses | number | the expenses within the period |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
            {
                "period": "2024-03-01",
                "income": 70000,
                "expenses": 50000
            },
            {
                "period": "2024-03-02",
                "income": 200000,
                "expenses": 130000
            },
            {
                "period": "2024-03-03",
                "income": 30000,
                "expenses": 20000
            },
            {
                "period": "2024-03-04",
                "income": 10000,
                "expenses": 5000
            },
            {
                "period": "2024-03-05",
                "income": 5000,
                "expenses": 3000
            },
            {
                "period": "2024-03-06",
                "income": 10000,
                "expenses": 8000
            },
            {
                "period": "2024-03-07",
                "income": 20000,
                "expenses": 15000
            },
            {
                "period": "2024-03-08",
                "income": 30000,
                "expenses": 20000
            },
            {
                "period": "2024-03-09",
                "income": 40000,
                "expenses": 30000
            },
            {
                "period": "2024-03-10",
                "income": 50000,
                "expenses": 40000
            },
            {
                "period": "2024-03-11",
                "income": 60000,
                "expenses": 50000
            },
            {
                "period": "2024-03-12",
                "income": 70000,
                "expenses": 60000
            },
            {
                "period": "2024-03-13",
                "income": 80000,
                "expenses": 70000
            },
            {
                "period": "2024-03-14",
                "income": 90000,
                "expenses": 80000
            },
            {
                "period": "2024-03-15",
                "income": 100000,
                "expenses": 90000
            },
            {
                "period": "2024-03-16",
                "income": 110000,
                "expenses": 100000
            },
            {
                "period": "2024-03-17",
                "income": 120000,
                "expenses": 110000
            },
            {
                "period": "2024-03-18",
                "income": 130000,
                "expenses": 120000
            },
            {
                "period": "2024-03-19",
                "income": 140000,
                "expenses": 130000
            },
            {
                "period": "2024-03-20",
                "income": 150000,
                "expenses": 140000
            },
            {
                "period": "2024-03-21",
                "income": 160000,
                "expenses": 150000
            },
            {
                "period": "2024-03-22",
                "income": 170000,
                "expenses": 160000
            },
            {
                "period": "2024-03-23",
                "income": 180000,
                "expenses": 170000
            },
            {
                "period": "2024-03-24",
                "income": 190000,
                "expenses": 180000
            },
            {
                "period": "2024-03-25",
                "income": 200000,
                "expenses": 190000
            },
            {
                "period": "2024-03-26",
                "income": 210000,
                "expenses": 200000
            },
            {
                "period": "2024-03-27",
                "income": 220000,
                "expenses": 210000
            },
            {
                "period": "2024-03-28",
                "income": 230000,
                "expenses": 220000
            },
            {
                "period": "2024-03-29",
                "income": 240000,
                "expenses": 230000
            },
            {
                "period": "2024-03-30",
                "income": 250000,
                "expenses": 240000
            },
            {
                "period": "2024-03-31",
                "income": 260000,
                "expenses": 250000
            }
        ]
    }
    ```
- 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# listAllVouchers
- Description: List all vouchers that have been created

## Request
### Request url
```
GET /company/:companyid/vouchers`
```
### Query
| name | type | description | require | default |
| ---- | ---- | ----------- | ------- | ------- |
| page | number | which page of voucher you want to get  |  false  |  1  |
| limit | number | how many voucher you want to get in one page | false | 10

### Request Example
```
GET /company/1/app/vouchers?page=1&limit=10
```
## Response
### Response Parameters

| name    | type                | description                                           |
| ------- | ------------------- | ----------------------------------------------------- |
| powerby | string              | ISunFa api 1.0.0                                      |
| success | boolean             | true \| false                                         |
| code    | string              | response code                                         |
| message | string              | description of response data                          |
| payload | AccountVoucher[] | voucher review               |

AccountVoucher

| name       | type                | description                                                                             |
| ---------- | ------------------- |---------------------------------------------------------------------------------------- |                                                                
| vouchIndex | string              | index of vouch                                                                          |
| metaDatas |AccountVoucherMetaData[]
| lineItem   | AccountLineItem\[\] | Line items of voucher, each line item represent each line in irl voucher 


AccountVoucherMetaData

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| date          | string (yyyy-mm-dd) | date of invoice occur                         |
| voucherType   | VoucherType         | 'income' | 'payment' | 'transfer'             |
| venderOrSupplyer | string | vender or supplyer of the voucher |
|description| string | description of the voucher |
|totalPrice | number | total price of one side(credit or debit, because it is the same)|
|taxPercentage| number | percentage to be tax, from 0 ~ 100 (float) |
|fee| number | total fee(手續費) of the voucher|
|paymentMethod | string | How the voucher will be paid|
|paymentPeriod | PaymentPeriodType | 'atOnce' \| 'installment'|
|installmentPeriod| number | 分期付款的期數|
|paymentStatus| PaymentStatusType | 'paid' \| 'unpaid' \| 'partial' |
|alreadyPaidAmount | number | amount of number that already paid |

AccountLineItem

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                             |
| account       | string              | account (會計科目) that this lineItem will impact |
| particular   | string              | description of lineItem                       |
| debit         | boolean             | - true: is Debit<br>- false: is Credit        |
| amount        | number              | amounts of money a line item has              |



### Response Example
- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "List of vouchers return successfully",
  "payload": [
{
        "voucherIndex": "20240402299",
        "metadatas": [
            {
                "date": 1713139200000,
                "voucherType": "expense",
                "venderOrSupplyer": "文中資訊股份有限公司",
                "description": "WSTP會計師工作輔助幫手: 88725, 文中網路版主機授權費用: 8400, 文中工作站授權費用: 6300",
                "totalPrice": 109725,
                "taxPercentage": 5,
                "fee": 0,
                "paymentMethod": "transfer",
                "paymentPeriod": "atOnce",
                "installmentPeriod": 0,
                "paymentStatus": "unpaid",
                "alreadyPaidAmount": 0
            }
        ],
        "lineItems": [
            {
                "lineItemIndex": "20240402001",
                "accounting": "購買軟體",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": true,
                "amount": 10450
            },
            {
                "lineItemIndex": "20240402002",
                "accounting": "銀行存款",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": false,
                "amount": 10450
            }
        ]
    }
  ]
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```


# voucherGetById
- Description: Get voucher by providing `[id]`

## Request
### Request url
```
GET /company/:companyid/voucher/:id
```

### Parameters

| name | type   | description | require | default   |
| ---- | ------ | ----------- | ------- | --------- |
| id   | string | voucher id  | true    | undefined |

### Request Example
```
GET /company/1/app/voucher/1229001
```

## Response
### Response Parameters

| name    | type                | description                                           |
| ------- | ------------------- | ----------------------------------------------------- |
| powerby | string              | ISunFa api 1.0.0                                      |
| success | boolean             | true \| false                                         |
| code    | string              | response code                                         |
| message | string              | description of response data                          |
| payload | AccountVoucher | voucher review               |


AccountVoucher

| name       | type                | description                                                                             |
| ---------- | ------------------- |---------------------------------------------------------------------------------------- |                                                                
| vouchIndex | string              | index of vouch                                                                          |
| metaDatas |AccountVoucherMetaData[]
| lineItem   | AccountLineItem\[\] | Line items of voucher, each line item represent each line in irl voucher 


AccountVoucherMetaData

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| date          | string (yyyy-mm-dd) | date of invoice occur                         |
| voucherType   | VoucherType         | 'income' | 'payment' | 'transfer'             |
| venderOrSupplyer | string | vender or supplyer of the voucher |
|description| string | description of the voucher |
|totalPrice | number | total price of one side(credit or debit, because it is the same)|
|taxPercentage| number | percentage to be tax, from 0 ~ 100 (float) |
|fee| number | total fee(手續費) of the voucher|
|paymentMethod | string | How the voucher will be paid|
|paymentPeriod | PaymentPeriodType | 'atOnce' \| 'installment'|
|installmentPeriod| number | 分期付款的期數|
|paymentStatus| PaymentStatusType | 'paid' \| 'unpaid' \| 'partial' |
|alreadyPaidAmount | number | amount of number that already paid |

AccountLineItem

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                             |
| account       | string              | account (會計科目) that this lineItem will impact |
| particular   | string              | description of lineItem                       |
| debit         | boolean             | - true: is Debit<br>- false: is Credit        |
| amount        | number              | amounts of money a line item has              |



### Response Example
- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "List of vouchers return successfully",
  "payload": {
        "voucherIndex": "20240402299",
        "metadatas": [
            {
                "date": 1713139200000,
                "voucherType": "expense",
                "venderOrSupplyer": "文中資訊股份有限公司",
                "description": "WSTP會計師工作輔助幫手: 88725, 文中網路版主機授權費用: 8400, 文中工作站授權費用: 6300",
                "totalPrice": 109725,
                "taxPercentage": 5,
                "fee": 0,
                "paymentMethod": "transfer",
                "paymentPeriod": "atOnce",
                "installmentPeriod": 0,
                "paymentStatus": "unpaid",
                "alreadyPaidAmount": 0
            }
        ],
        "lineItems": [
            {
                "lineItemIndex": "20240402001",
                "accounting": "購買軟體",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": true,
                "amount": 10450
            },
            {
                "lineItemIndex": "20240402002",
                "accounting": "銀行存款",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": false,
                "amount": 10450
            }
        ]
    }
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```

# voucherUploadInvoices (ISFMK00034)

-  Description: Upload Array of invoices data from `GET /ocr/:resultId/result`, need to be  `AccountInvoiceData` Type, return an array of analyzing `status` with `resultId` .

## Request
### Request url

```
POST /company/:companyId/voucher/upload_invoice
```

### Body
| name     | type                   | description             |
| -------- | ---------------------- | ----------------------- |
| invoices | AccountInvoiceData\[\] | result of ocr analyzing |

AccountingInvoiceData

| name              | type                  | description                                                                                             |
| ----------------- | --------------------- | -------------------------------------------------------------------------------------- |
| date              | StartAndEndDateType   | start and end date of invoice occur                                                   |
| eventType         | EventType "income" \| "expense" | invoice causing imcome or expense                                   |
|paymentReason|string| 會計科目|
| description       | string                | text to describe why invoice is existed                                                |
| incomeReason      | string                | which account（會計科目） should this invoice belongs to                                 |
|venderOrSupplyer | string| Who did money come from or pay to |
|payment|CompletePayment|payment detail of voucher|

StartAndEndDateType

| name  | type   | description           |
| ----- | ------ | --------------------- |
| start | string | Start day  YYYY-MM-DD |
| end   | string | End day  YYYY-MM-DD   |

CompletePayment

| name              | type              | description                                                 |
| ----------------- | ----------------- | ----------------------------------------------------------- |
| price             | number            | payment price of the contract                               |
| hasTax            | boolean           | Is this payment has tax?                                    |
| taxPercentage     | number            | percentage of tax 0 ~ 100                                   |
| hasFee            | boolean           | Is this payment has fee?                                    |
| fee               | number            | price of fee(手續費) that this payment will paid            |
| paymentMethod     | string            | what method this payment will use to pay project `Transfer` |
| paymentPeriod     | PaymentPeriodType | "adOnce" \| "installment"                                   |
| installmentPeriod | number            | 分期付款的次數                                              | 
| paymentStatus     | PaymentStatusType | 'paid' \| 'unpaid' \| 'partial'                             |
| alreadyPaidAmount | number            | how many money already paid                                 |

### Request Example
```
POST /company/1/voucher/upload_invoice
```

Body: JSON type
```json
[
{  
  "date": {
    "start_date": "use YYYY-MM-DD format",
    "end_date": "use YYYY-MM-DD format",
  },
  "eventType": ""income" | "payment" | "transfer"",
  "paymentReason": "string",
  "description": "string",
  "venderOrSupplyer": "string",
  "payment": {
    "price": "number",
    "hasTax": "boolean",
    "taxPercentage": "number",
    "hasFee": "boolean",
    "fee": "number",
    "paymentMethod": "transfer",
    "paymentPeriod": "installment",
    "installmentPeriod": 3,
    "paymentStatus": "partial",
    "alreadyPaidAmount": 300

  }
}
]
```
## Response
### Response Parameters

| name    | type                      | description                                      |
| ------- | ------------------------- | ------------------------------------------------ |
| powerby | string                    | ISunFa api 1.0.0                                 |
| success | boolean                   | true \| false                                    |
| code    | string                    | response code                                    |
| message | string                    | description of response data                     |
| payload | AccountProgressStatus\[\] | An array of: "success" \| "inProgress"\| "error" |

### Response Example

- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "Invoices Data uploaded successfully",
  "payload": [
    {
      "resultId": "1229001",
      "status": "success",
    }
  ]
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```
# voucherGetPreviewCreatingProcessStateByResultId  (ISFMK00034)

> (This api need to and will be migrate to microservice)

- Description: Get voucher preview creating process state by `[resultId]`

```json
{
  "message": "success",
  "status": "inProgress"
}
```

## Request
### Request url

```
GET /company/:companyId/voucher/:resultId/process_statue
```

### Param

| name     | type   | description | require | default   |
| -------- | ------ | ----------- | ------- | --------- |
| resultId | string | resultId    | true    | undedined |

### Request Example
```
GET /company/1/voucher/1229001/process_statue
```

## Response
### Response Parameters

| name    | type                  | description                         |
| ------- | --------------------- | ----------------------------------- |
| powerby | string                | ISunFa api 1.0.0                    |
| success | boolean               | true \| false                       |
| code    | string                | response code                       |
| message | string                | description of response data        |
| payload | AccountProgressStatus | "success" \| "inProgress"\| "error" |

### Response Example

- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "Voucher preview creating process of id:${resultId} return successfully",
  "payload": "inProgress"
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```

# voucherGetPreviewVoucherByResultId  (ISFMK00034)

> (This api need to and will be migrate to microservice)
- Description Get Preview Voucher by providing `[resultId]`, this preview data need to be checked by user then POST to `/voucher` and create real voucher

## Request
### Request url
```
GET /company/:companyid/voucher/:resultId/preview
```

### Param

| name     | type   | description | require | default   |
| -------- | ------ | ----------- | ------- | --------- |
| resultId | string | resultId    | true    | undefined |
### Request Example
```
GET /company/1/ocr/1229001/result
```

## Response
### Response Parameters

| name    | type           | description                  |
| ------- | -------------- | ---------------------------- |
| powerby | string         | ISunFa api 1.0.0             |
| success | boolean        | true \| false                |
| code    | string         | response code                |
| message | string         | description of response data |
| payload | AccountVoucher | voucher review               |


AccountVoucher

| name       | type                | description                                                                             |
| ---------- | ------------------- |---------------------------------------------------------------------------------------- |                                                                
| vouchIndex | string              | index of vouch                                                                          |
| metaDatas |AccountVoucherMetaData[]
| lineItem   | AccountLineItem\[\] | Line items of voucher, each line item represent each line in irl voucher 


AccountVoucherMetaData

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| date          | string (yyyy-mm-dd) | date of invoice occur                         |
| voucherType   | VoucherType         | 'income' | 'payment' | 'transfer'             |
| venderOrSupplyer | string | vender or supplyer of the voucher |
|description| string | description of the voucher |
|totalPrice | number | total price of one side(credit or debit, because it is the same)|
|taxPercentage| number | percentage to be tax, from 0 ~ 100 (float) |
|fee| number | total fee(手續費) of the voucher|
|paymentMethod | string | How the voucher will be paid|
|paymentPeriod | PaymentPeriodType | 'atOnce' \| 'installment'|
|installmentPeriod| number | 分期付款的期數|
|paymentStatus| PaymentStatusType | 'paid' \| 'unpaid' \| 'partial' |
|alreadyPaidAmount | number | amount of number that already paid |

AccountLineItem

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                             |
| account       | string              | account (會計科目) that this lineItem will impact |
| particular   | string              | description of lineItem                       |
| debit         | boolean             | - true: is Debit<br>- false: is Credit        |
| amount        | number              | amounts of money a line item has              |

### Response Example

- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "OCR analyzing result of id:${resultId} return successfully",
  "payload": [
	{
        "voucherIndex": "20240402299",
        "metadatas": [
            {
                "date": 1713139200000,
                "voucherType": "expense",
                "venderOrSupplyer": "文中資訊股份有限公司",
                "description": "WSTP會計師工作輔助幫手: 88725, 文中網路版主機授權費用: 8400, 文中工作站授權費用: 6300",
                "totalPrice": 109725,
                "taxPercentage": 5,
                "fee": 0,
                "paymentMethod": "transfer",
                "paymentPeriod": "atOnce",
                "installmentPeriod": 0,
                "paymentStatus": "unpaid",
                "alreadyPaidAmount": 0
            }
        ],
        "lineItems": [
            {
                "lineItemIndex": "20240402001",
                "accounting": "購買軟體",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": true,
                "amount": 10450
            },
            {
                "lineItemIndex": "20240402002",
                "accounting": "銀行存款",
                "particular": "WSTP會計師工作輔助幫手: 88,725, 文中網路版主機授權費用: 8,400, 文中工作站授權費用: 6,300",
                "debit": false,
                "amount": 10450
            }
        ]
    }
  ]
  }
}
```

- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "400",
  "message": "Reason why api request failed",
}
```


# voucherGenerate

- Description: Generate real voucher by providing `AccountingVoucher`

## Request
### Request url
```
POST /company/:id/voucher
```
### Body
| name    | type              | description                                  | require | default |
| ------- | ----------------- | -------------------------------------------- | ------- | ------- |
| voucher | AccountingVoucher | voucher data that will generate real voucher | true    | -       |


AccountVoucher

| name       | type                | description                                                                             |
| ---------- | ------------------- |---------------------------------------------------------------------------------------- |                                                                
| vouchIndex | string              | index of vouch                                                                          |
| metaDatas |AccountVoucherMetaData[]
| lineItem   | AccountLineItem\[\] | Line items of voucher, each line item represent each line in irl voucher   

AccountVoucherMetaData

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| date          | string (yyyy-mm-dd) | date of invoice occur                         |
| voucherType   | VoucherType         | 'income' | 'payment' | 'transfer'             |
| venderOrSupplyer | string | vender or supplyer of the voucher |
|description| string | description of the voucher |
|totalPrice | number | total price of one side(credit or debit, because it is the same)|
|taxPercentage| number | percentage to be tax, from 0 ~ 100 (float) |
|fee| number | total fee(手續費) of the voucher|
|paymentMethod | string | How the voucher will be paid|
|paymentPeriod | PaymentPeriodType | 'atOnce' \| 'installment'|
|installmentPeriod| number | 分期付款的期數|
|paymentStatus| PaymentStatusType | 'paid' \| 'unpaid' \| 'partial' |
|alreadyPaidAmount | number | amount of number that already paid |

AccountLineItem

| name          | type                | description                                   |
| ------------- | ------------------- | --------------------------------------------- |
| lineItemIndex | string (yyyy-mm-dd) | index of lineItem                             |
| account       | string              | account (會計科目) that this lineItem will impact |
| particular   | string              | description of lineItem                       |
| debit         | boolean             | - true: is Debit<br>- false: is Credit        |
| amount        | number              | amounts of money a line item has              |
### Request Example

```
POST /company/1/voucher
```

Body: JSON
```json
{
  "date": "2024-12-29",
  "vouchIndex": "1229001",
  "type": "Receiving",
  "from_or_to": "Isuncloud Limited",
  "description": "技術開發軟件與服務",
  "lineItem": [
  {
    "lineItemIndex": "1229001001",
    "account": "銀行存款",
    "description": "港幣120000 * 3.916",
    "debit": true,
    "amount": 469920,
  },
  {
    "lineItemIndex": "1229001002",
    "account": "營業收入",
    "description": "港幣120000 * 3.916",
    "debit": false,
    "amount": 469920,
  }
  ]
}
```

## Response
### Response Parameters

| name    | type                | description                                           |
| ------- | ------------------- | ----------------------------------------------------- |
| powerby | string              | ISunFa api 1.0.0                                      |
| success | boolean             | true \| false                                         |
| code    | string              | response code                                         |
| message | string              | description of response data                          |
| payload | AccountResultStatus | the status that voucher is successfully create or not |
|         |                     |                                                       |

### Response Example
- 成功的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": true,
  "code":  "200",
  "message": "Voucher is successfully generated",
  "payload": {
    "resultId": "1229001",
    "status": "success",
  }
}
```
- 失敗的回傳

```json
{
  "powerby": "ISunFa api 1.0.0",
  "success": false,
  "code":  "400",
  "message": "Reason why request has failed",
}
```

# generateFinancialReport
- description: This API provides the functionality to create a financial report (Balance Sheet, Income Statement, or Cash Flow Statement).
## Request
### Request url
```typescript
POST `/company/:id/report/financial`
```
### Body
| name       | type   | description                                                                     |required|default|
| ---------- | ------ | ------------------------------------------------------------------------------- |-|-|
| type       | string | type of financial report (Balance Sheet/ Income Statement/ Cash Flow Statement) |yes|-|
| language   | string | applied language of the report                                                  |yes|-|
| start_date | date   | the start date of the report                                                    |yes|-|
| end_date   | date   | the end date of the report                                                      |yes|-|


### Request Example
```typescript
POST `/company/1/report/financial`

// start date and end date are the same for balance sheet
const body = {
  type: "Balance Sheet",
  language: "English",
  start_date: "2024-03-31",
  end_date: "2024-03-31"
}
```

## Response

### Response Parameters

| name    | type    | description                        |
| ------- | ------- | ---------------------------------- |
| powerby | string  | iSunFA v0.1.2+50                   |
| success | boolean | true or false                      |
| code    | string  | response code                      |
| message | string  | description the status of the post |
| payload | string  | url link of the report             |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": "http://www.google.com.br"
    }
    ```
- 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# generateAnalysisReport
- description: This API provides the functionality to create an analysis report (Financial Performance / Cost Analysis / HR Utilization / Forecast Report).
## Request
### Request url
```typescript
POST `/company/:companyid/report/analysis`
```
### Body
| name       | type   | description                                                                                        |required|default|
| ---------- | ------ | -------------------------------------------------------------------------------------------------- |-|-|
| type       | string | type of analysis report - Financial Performance / Cost Analysis / HR Utilization / Forecast Report |yes|-|
| language   | string | applied language of the report                                                                     |yes|-|
| start_date | date   | the start date of the report                                                                       |yes|-|
| end_date   | date   | the end date of the report                                                                         |yes|-|


### Request Example
```typescript
POST `/company/1/report/analysis`

const body = {
  type: "Financial Performance",
  language: "English",
  start_date: "2024-02-01",
  end_date: "2024-03-31"
}
```

## Response

### Response Parameters

| name    | type    | description                        |
| ------- | ------- | ---------------------------------- |
| powerby | string  | iSunFA v0.1.2+50                   |
| success | boolean | true or false                      |
| code    | string  | response code                      |
| message | string  | description the status of the post |
| payload | string  | url link of the report             |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": "http://www.google.com.br"
    }
    ```
- 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# getPublicAccounts
- description: This API provides the functionality to get all public accounting accounts.
## Request
### Request url
```typescript
GET `/account_public`
```
### Query
| name    | type   | description                                     | required | default |
| ------- | ------ | ----------------------------------------------- | -------- | ------- |
| code    | number | the unique number of the accounting account     | no       | -       |
| account | string | the accounting account name                     | no       | -       |
| page    | number | which page of line items you want to get        | no       | 1       |
| limit   | number | how many line items you want to get in one page | no       | 10      |

### Request Example
- example 1 
```typescript
GET `/account_public`
```
- example 2 
```typescript
GET `/account_public?code=1103&account="銀行存款"`
```

## Response

### Response Parameters

| name    | type            | description                           |
| ------- | --------------- | ------------------------------------- |
| powerby | string          | iSunFA v0.1.2+50                      |
| success | boolean         | true or false                         |
| code    | string          | response code                         |
| message | string          | description the status of the request |
| payload | response data[] | array of response data                |

### Response Data
| name    | type   | description                        |
| ------- | ------ | ---------------------------------- |
| code    | number | the number code of the account     |
| account | string | the name of the accounting account |


### Response Example
- example 1
  - 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
          {
            "code": 1103,
            "account": "銀行存款"
          },
          {
            "code": 1104,
            "account": "現金"
          },
          {
            "code": 1105,
            "account": "應收帳款"
          },
          {
            "code": 1106,
            "account": "預付款項"
          },
          {
            "code": 1107,
            "account": "存貨"
          },
        ]
    }
    ```
  - 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```
- example 2
  - 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
          {
            "code": 1103,
            "account": "銀行存款"
          },
        ]
    }
    ```
  - 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# getOwnAccounts
- description: This API provides the functionality to get all already owned accounting accounts in designated type and liquidity.
## Request
### Request url
```typescript
GET `/company/:id/account?type=&liquidity=`
```
### Query
| name   | type   | description                | required | default |
| ------ | ------ | -------------------------- | -------- | ------- |
| type   | string | asset / liability / equity | yes      | -       |
| liquidity | string | current / non-current / na     | yes      | -       |

- only asset / liability has to choose liquidity as current or non-current

### Request Example
```typescript
GET `/company/1/account?type="asset"&liquidity="current"`
```

## Response

### Response Parameters

| name    | type            | description                           |
| ------- | --------------- | ------------------------------------- |
| powerby | string          | iSunFA v0.1.2+50                      |
| success | boolean         | true or false                         |
| code    | string          | response code                         |
| message | string          | description the status of the request |
| payload | response data[] | array of response data                |

### Response Data
| name    | type   | description                          |
| ------- | ------ | ------------------------------------ |
|id	|number|	the auto generated id of the created account|
| code    | number | the number code of the account       |
| account | string | the name of the accounting account   |
| amount  | number | the amount of the accounting account |


### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
          {
            "id": 1,
            "code": 1100,
            "account": "現金及約當現金",
            "amount": 30000,
          },
          {
            "id": 2,
            "code": 1310,
            "account": "存貨",
            "amount": 2200000,
          }, 
          {
            "id": 3,
            "code": 1180,
            "account": "應收款項",
            "amount": 530000,
          },
        ]
    }
    ```
- 失敗的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# createNewAccountingAccount
- description: This API provides the functionality to create a new accounting account.
## Request
### Request url
```typescript
POST `/company/:id/account`
```
### Body
| name      | type   | description                               | required | default |
| --------- | ------ | ----------------------------------------- | -------- | ------- |
| type      | string | asset / liability / equity                | yes      | -       |
| liquidity | string | current / non-current / na                | yes      | -       |
| account   | string | the name of the accounting account        | yes      | -       |
| code      | string | the code number of the accounting account | yes      | -       |
| name      | string | teh note of the accounting account        | yes      | -       |

### Request Example
```typescript
POST `/company/1/account`

const body = {
  "type": "asset",
  "liquidity": "current",
  "account": "cash",
  "code": "1103-1",
  "name": "Taiwan Bank"
}
```

## Response

### Response Parameters

| name    | type            | description                           |
| ------- | --------------- | ------------------------------------- |
| powerby | string          | iSunFA v0.1.2+50                      |
| success | boolean         | true or false                         |
| code    | string          | response code                         |
| message | string          | description the status of the post |
| payload | response data[] | array of response data                |

### Response Data
| name      | type   | description                                  |
| --------- | ------ | -------------------------------------------- |
| id        | number | the auto generated id of the created account |
| type      | string | asset / liability / equity                   |
| liquidity | string | current / non-current / na                   |
| account   | string | the name of the accounting account           |
| code      | string | the code number of the accounting account    |
| name      | string | the note of the accounting account           |


### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "create successful",
        "payload": [
          { 
            "id": 1,
            "type": "asset",
            "liquidity": "current",
            "account": "cash",
            "code": "1103-1",
            "name": "Taiwan Bank"
          },
        ]
    }
    ```
- 失敗的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "create failed",
        "payload": null
    }
    ```

# updateOwnAccountInfoById
- description: This API provides the functionality to update the information of owned account.
## Request
### Request url
```typescript
PUT `/company/:id/account/:id`
```

### Param
| name | type   | description                                  | required | default |
| ---- | ------ | -------------------------------------------- | -------- | ------- |
| id   | number | the auto generated id of the created account | yes      | -       |

### Body
| name      | type   | description                               | required | default |
| --------- | ------ | ----------------------------------------- | -------- | ------- |
| type      | string | asset / liability / equity                | yes      | -       |
| liquidity | string | current / non-current / na                | yes      | -       |
| account   | string | the name of the accounting account        | yes      | -       |
| code      | string | the code number of the accounting account | yes      | -       |
| name      | string | teh note of the accounting account        | yes      | -       |

### Request Example
```typescript
PUT `/company/1/account/1`

const body = {
  "type": "asset",
  "liquidity": "non-current",
  "account": "cash",
  "code": "1103-2",
  "name": "Sun Bank"
}
```

## Response

### Response Parameters

| name    | type            | description                           |
| ------- | --------------- | ------------------------------------- |
| powerby | string          | iSunFA v0.1.2+50                      |
| success | boolean         | true or false                         |
| code    | string          | response code                         |
| message | string          | description the status of the put |
| payload | response data[] | array of response data                |

### Response Data
| name      | type   | description                                  |
| --------- | ------ | -------------------------------------------- |
| id        | number | the auto generated id of the created account |
| type      | string | asset / liability / equity                   |
| liquidity | string | current / non-current / na                   |
| account   | string | the name of the accounting account           |
| code      | string | the code number of the accounting account    |
| name      | string | teh note of the accounting account           |


### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "update successful",
        "payload": [
          { 
            "id": 1,
            "type": "asset",
            "liquidity": "non-current",
            "account": "cash",
            "code": "1103-2",
            "name": "Sun Bank"
          },
        ]
    }
    ```
- 失敗的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "update failed",
        "payload": null
    }
    ```

# deleteOwnAccountById
- description: This API provides the functionality to delete an owned account.
## Request
### Request url
```typescript
DELETE `/company/:id/account/:id`
```
### Param
| name | type   | description                                  | required | default |
| ---- | ------ | -------------------------------------------- | -------- | ------- |
| id   | number | the auto generated id of the created account | yes      | -       |

### Request Example
```typescript
DELETE `/company/1/account/1`
```

## Response

### Response Parameters

| name    | type            | description                           |
| ------- | --------------- | ------------------------------------- |
| powerby | string          | iSunFA v0.1.2+50                      |
| success | boolean         | true or false                         |
| code    | string          | response code                         |
| message | string          | description the status of the delete |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "delete successful",
    }
    ```
- 失敗的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "delete failed",
    }
    ```

# getAllEmployees
- description: This API provides the functionality to get all employees information.
## Request
### Request url
```typescript
GET `/company/:id/employees`
```

### Query
| name   | type   | description                                         | required | default |
| ------ | ------ | --------------------------------------------------- | -------- | ------- |
| page   | int    | specify the page number of results to return        | no       | 1       |
| limit  | int    | the maximum number of results to return per page    | no       | 10      |

### Request Example
```typescript
GET `/company/1/employees?page=2&limit=5`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | response data[] \| null    | array of response data |

### Response data
| name                | type     | description                                          |
| ------------------- | -------- | ---------------------------------------------------- |
| id                  | number   | the employee's id                                    |
| name                | string   | the employee's name                                  |
| salary              | number   | the employee's base salary                           |
| department          | string   | the department the employee belongs to               |

### Response Example
  - 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
          { 
            "id": 1,
            "name": "John Doe",
            "salary": 45000,
            "department": "Tech Dev",
          },
          {
            "id": 2,
            "name": "Jane Smith",
            "salary": 55000,
            "department": "Product Design",
          },
          { 
            "id": 3,
            "name": "Bob Brown",
            "salary": 60000,
            "department": "Marketing",
          }
        ]
    }
    ```
  - 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# getAnEmployee
- description: This API provides the functionality to query specific employee information.
## Request
### Request url
```typescript
GET `/company/:companyId/employees/:employeeId`
```
### Query
| name | type   | description              | required | default |
| ---- | ------ | ------------------------ | -------- | ------- |
| employeeId   | number | specific employee number | yes       | -       |


### Request Example
```typescript
GET `/company/1/employees/3`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | response data[] \| null    | array of response data |

### Response data
| name                | type     | description                                          |
| ------------------- | -------- | ---------------------------------------------------- |
| id                  | number   | the employee's id                                    |
| name                | string   | the employee's name                                  |
| salary              | number   | the employee's base salary                           |
| department          | string   | the department the employee belongs to               |
| email              | string   | the employee's email address                         |
| start_date          | date     | the date the employee started working                |
| bonus       | number   | bonus received by the employee  |
| salary_payment_mode | string   | method of salary payment                             |
| pay_frequency       | string   | frequency of salary payment                          |
| projects            | string[] | list of projects the employee is involved in         |
| insurance_payments     | number   | total insurance paid by the employer (eg, labor and health)             |
| additional_of_total    | number   |  salary + bonus - insurance_payments             |

### Response Example
 - 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
          { 
            "id": 3,
            "name": "Bob Brown",
            "salary": 60000,
            "department": "Marketing",
            "email": "bobbrown@example.org",
            "start_date": "2021-08-10",
            "bonus": 7500,
            "salary_payment_mode": "Bank Transfer",
            "pay_frequency": "Hourly",
            "projects": ["Project A", "Project B", "Project C"],
            "insurance_payments": 5500,
            "additional_of_total": 62000
          }
        ]
    }
    ```
  - 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# getAllDepartments
- description: This API provides the functionality to get all departments information.
## Request
### Request url
```typescript
GET `/company/:id/employees/departments`
```

### Request Example
```typescript
GET `/company/1/employees/departments`
```

## Response

### Response Parameters

| name    | type             | description                  |
| ------- | ---------------- | ---------------------------- |
| powerby | string           | iSunFA v0.1.2+50             |
| success | boolean          | true or false                |
| code    | string           | response code                |
| message | string           | description of response data |
| payload | string[] \| null | array of departments         |

### Response Example
  - 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": ["Marketing", "Accounting", "Human Resource", "UI/UX", "PM", "Develop"]
    }
    ```
  - 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# CreateAnEmployee
- description: This API provides the functionality to create a new employee information.
## Request
### Request url
```typescript
POST `/company/:id/employees`
```
### Body
| name                | type   | description                            |
| ------------------- | ------ | -------------------------------------- |
| name                | string | the employee's name                    |
| salary              | number | the employee's base salary             |
| department          | string | the department the employee belongs to |
| start_date          | date   | the date the employee started working  |
| bonus               | number | bonus received by the employee         |
| salary_payment_mode | string | method of salary payment               |
| pay_frequency       | string | frequency of salary payment            |


### Request Example
```typescript
POST `/company/1/employees`

const body = {
  name: "Michael Chen",
  salary: 70000,
  department: "Engineering",
  start_date: "2024-04-18", //(當下日期)
  bonus: 5000,
  salary_payment_mode: "Cash",
  pay_frequency: "Monthly"
}

```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description the status of the post |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "create employee successful",
    }
    ```
- 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "create employee failed",
    }
    ```

# DeleteAnEmployee
- description: This API provides the functionality to delete an employee information.
## Request
### Request url
```typescript
DELETE `/company/:companyId/employees/:employeeId`
```
### Query
| name | type   | description            | required | default |
| ---- | ------ | ---------------------- | - | - |
| employeeId   | number | the id of the employee | yes | - |


### Request Example
```typescript
DELETE `/company/1/employees/3`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description the status of the delete |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "delete employee successful",
    }
    ```
- 失敗的回傳

    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "delete employee failed",
    }
    ```

# UpdateAnEmployee
- description: This API provides the functionality to update specific employee information.
## Request
### Request url
```typescript
PUT `/company/:companyId/employees/:employeeId`
```
### Query
| name | type   | description              | required | default |
| ---- | ------ | ------------------------ | -------- | ------- |
| employeeId   | number | specific employee number | yes       | -       |

### Body
| name                | type   | description                            |
| ------------------- | ------ | -------------------------------------- |
| name                | string | the employee's name                    |
| salary              | number | the employee's base salary             |
| department          | string | the department the employee belongs to |
| start_date          | date   | the date the employee started working  |
| bonus               | number | bonus received by the employee         |
| salary_payment_mode | string | method of salary payment               |
| pay_frequency       | string | frequency of salary payment            |


### Request Example
```typescript
PUT `/company/1/employees/3`

const body = {
  name: "Tiger",
  salary: 75000,
  department: "Engineering",
  start_date: "2021-08-10",
  bonus: 5100,
  salary_payment_mode: "Cash",
  pay_frequency: "Monthly"
}

```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description the update status |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "update employee information successful",
    }
    ```
- 失敗的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "update employee information failed",
    }
    ```

# getEmployeesNamesByDepartments
- description: This API provides the functionality to get all employees' names by departments.
## Request
### Request url
```typescript
GET `/company/:id/salary`
```

### Request Example
```typescript
GET `/company/1/salary`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | response data[] \| null    | array of response data |

### Response data
| name       | type     | description                             |
| ---------- | -------- | --------------------------------------- |
| department | string   | the department the employees belongs to |
| names_ids      | employ data[] | the employees' names  and ids      |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
          { 
            "department": "Tech Dev",
            "names_ids": [
              { "name": "John Doe", "id": 1 },
              { "name": "Andy", "id": 2 },
              { "name": "Eva", "id": 3 }
            ],
          },
          {
            "department": "Product Design",
            "names_ids": [
              { "name": "Jane Smith", "id": 4 },
              { "name": "Paul", "id": 5 }
            ],
          },
          { 
            "department": "Marketing",
            "names_ids":[
              { "name": "Bob Brown", "id": 6 },
              { "name": "Johnny", "id": 7 },
              { "name": "Queen", "id": 8 },
              { "name": "Lion", "id": 9 }
            ]
          }
        ]
    }
    ```
- 失敗的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# CreateAnSalaryBookkeeping
- description: This API provides the functionality to create an employee salary bookkeeping.
## Request
### Request url
```typescript
POST `/company/:companyId/salary/:employeeId`
```
### Query
| name | type   | description              | required | default |
| ---- | ------ | ------------------------ | -------- | ------- |
| employeeId   | number | specific employee number | yes      | -       |

### Body
| name        | type   | description                     |
| ----------- | ------ | ------------------------------- |
| start_date  | date   | start date of the salary period |
| end_Date    | date   | end date of the salary period   |
| description | string | salary description              |


### Request Example
```typescript
POST `/company/1/salary/3`

const body = {
  start_date: "2023-03-01",
  end_date: "2023-03-31",
  description: "March salary"
}
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description the status of create salary bookkeeping |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "create salary bookkeeping successful",
    }
    ```
- 失敗的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": false,
        "code":  "400",
        "message": "create salary bookkeeping failed",
    }
    ```

# getAllUsers
- description: This API provides the functionality to get all users.
## Request
### Request url
```typescript
GET `/user`
```

### Request Example
```typescript
GET `/user`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFA v0.1.2+50 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | response data[] \| null    | array of response data |

### Response data
| name         | type   | description                         |
| ------------ | ------ | ----------------------------------- |
| id           | string | the unique identifier for the user  |
| name         | string | the user's name                     |
| fullName     | string | the user's full name (optional)     |
| email        | string | the user's email address (optional) |
| phone        | string | the user's phone number (optional)  |
| kycStatus    | string | the user's KYC status (optional)    |
| credentialId | string | the credential ID                   |
| publicKey    | string | the public key                      |
| algorithm    | string | the encryption algorithm used       |

### Response Example
  - 成功的回傳
    ```json
    {
        "powerby": "iSunFA v0.1.2+50",
        "success": true,
        "code":  "200",
        "message": "List Users successfully",
        "payload": [
          {
            "id": "1",
            "name": "John",
            "fullName": "John Doe",
            "email": "john@mermer.cc",
            "phone": "12345678",
            "kycStatus": "verified",
            "credentialId": "1",
            "publicKey": "public-key",
            "algorithm": "ES256"
          },
          {
            "id": "2",
            "name": "Jane",
            "credentialId": "2",
            "publicKey": "public-key",
            "algorithm": "ES256"
          }
        ]
    }
    ```
