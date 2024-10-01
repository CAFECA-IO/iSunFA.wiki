## *API code example : A011001*

The initial letter 'A' indicates that the API is located in a folder whose name begins with 'A'. Following this, the first two digits '01' specify the API's position in a sequence of folders, suggesting that it is the first folder starting with 'A'. The third digit '1' denotes the API's position within a subsequence of folders inside the initial folder starting with 'A', indicating it is in the first subfolder. Lastly, the final three digits '001' represent the API's sequence number within the subfolder, meaning it is the first API listed there.

# API list

### BaseUrl: `/api/v2`

- [A010001](#askai) - `POST /ask_ai` - `ask AI for help`
- [A010002](#askAi-with-resultId) - `GET /ask_ai/[resultId]` - `get ai result from faith`
- [A020001](#getaccountingsetting) - `GET /company/:companyId/accounting_setting` - `accounting setting`
- [A020002](#updateaccountingsetting) - `PUT /company/:companyId/accounting_setting` - `accounting setting`
- [A021001](#getaccountingaccounts) - `GET /company/:companyId/accounting_setting/account` - `accounting setting`
- [A021002](#createsubaccountingaccount) - `POST /company/:companyId/accounting_setting/account` - `accounting setting`
- [A022001](#getopeningbalance) - `GET /company/:companyId/accounting_setting/opening_balance` - `accounting setting`
- [A022002](#updateopeningbalance) - `PUT /company/:companyId/accounting_setting/opening_balance` - `accounting setting`

- [A030001](#createanapplication) - `POST /job/:jobId/application` - `Create an application for a job`

- [A040001](#listallassets) - `GET /company/:companyId/assets` - `List all assets`
- [A040002](#getassetbyid) - `GET /company/:companyId/assets/:assetId` - `Get asset by ID`
- [A040003](#createasset) - `POST /company/:companyId/assets` - `Create asset`
- [A040004](#updateasset) - `PUT /company/:companyId/assets/:assetId` - `Update asset`
- [A040005](#deleteasset) - `DELETE /company/:companyId/assets/:assetId` - `Delete asset`

- [C010001](#listcustomervendor) - `GET /company/:companyId/customer_vendor` - `customer/vendor setting`
- [C010002](#createcustomervendor) - `POST /company/:companyId/customer_vendor` - `customer/vendor setting`
- [C011001](#getcustomervendorbyid) - `GET /company/:companyId/customer_vendor_setting/:customerVendorId` - `customer/vendor setting`
- [C011002](#updatecustomervendorbyid) - `PUT /company/:companyId/customer_vendor_setting/:customerVendorId` - `customer/vendor setting`
- [C011003](#deletecustomervendorbyid) - `DELETE /company/:companyId/customer_vendor_setting/:customerVendorId` - `customer/vendor setting`
- [C030001](#get-all-certificate) - `GET /company/certificate` - `get all certificate`
- [C030002](#get-one-certificate) - `GET /company/certificate/[certificateId] -`get one certificate`
- [C030003](#post-certificate) - `POST /company/certificate`  - `post certificate`
- [C030004](#delete-certificate-by-id) - `DELETE /certificate/[certificateId]` - `Delete Certificate By id`
- [C040001](#listcompany) - `GET /company?userId=` - `user normal setting`, `dashboard`
- [C040002](#createcompany) - `POST /company` - `user normal setting`, `dashboard`
- [C041001](#getcompany) - `GET /company/:companyId` - `user normal setting`, `dashboard`
- [C041002](#updatecompany) - `PUT /company/:companyId` - `user normal setting`, `dashboard`

- [J010001](#listalljobs) - `GET /job` - `List all jobs`
- [J010002](#getajobbyid) - `GET /job/:jobId` - `Get details of a specific job`

- [L010001](#listledger) - `GET /company/:companyId/ledger` - `List ledger details for a specific accounting account range`
- [N020001](#listnews) - `GET /news` - `list news`
- [R010001](#createrole) - `POST user/:userId/role` - `select role`
- [R010002](#listRole) - `GET user/:userId/role` - `list role`
- [T010001](#listalltrialbalance) - `GET /company/:companyId/trial_balance` - `List all trial balance items`
- [U011001](#getUser) - `GET /user/:userId` - `user normal setting`
- [U011002](#updateUser) - `PUT /user/:userId` - `user normal setting`
- [U011003](#deleteUser) - `DELETE /user/:userId` - `user normal setting`
- [U011004](#getusersetting) - `GET /user/:userId/user_setting` - `user normal setting`
- [U011005](#updateusersetting) - `PUT /user/:userId/user_setting` - `user normal setting`
- [U011006](#deleteuseraccount) - `DELETE /user/:userId/user_setting` - `user normal setting`
- [U011007](#getUserActionLog) - `GET /user/:userId/user_action_log` - `user normal setting`
- [U011008](#getUserAgreement) - `GET /user/:userId/user_agreement` - `login page`
- [V010001](#GET-ALL-Voucher) - `GET /company/voucher` - `Get all voucher`
- [V010002](#GET-One-Voucher) - `GET /company/voucher/[voucherId]` - `GET One Voucher`
- [V010003](#POST-check-already-Read-voucher) - `POST /company/voucher/readed` - `POST check already Read voucher`
- [V010004](#Post-Voucher) - `POST /company/voucher` - `Post Voucher`
- [V010005](#Put-Voucher) - `PUT /company/voucher/[voucherId]` - `Put Voucher`
- [V010006](#Delete-Voucher) - `DELETE /company/voucher/[voucherId]` - `Delete Voucher`

-------------------- 以下是待確認 api v1 --------------------

- ❌ [A010001](#getauditreports) - `GET /audit_report` - [iSunFA-Landing-page-Animation10](https://www.figma.com/file/4PS1QfFhlwIrJ5WwyDcWws/iSunFA-Landing-page?type=design&node-id=497%3A34413&mode=design&t=EuAwNRnYY71DBubL-1) [不需驗證登入]
- ❌ [A020001](#getallaccounts) - `GET /company/:companyId/account` - `ISFMK00040`, `ISFMK00031` >> 改用 company/:companyId/accounting_setting/account
- ❌ [A020002](#getaccountbyid) - `GET /company/:companyId/account/:accountId`
- ❌ [A020003](#createnewsubaccountingaccount) - `POST /company/:companyId/account` - `ISFMK00040左邊` >> 改用 company/:companyId/accounting_setting/account
- ❌ [A020004](#updateownaccountinfobyid) - `PUT /company/:companyId/account/:accountId` - `ISFMK00031下面`
- ❌ [A021005](#deleteownaccountbyid) - `DELETE /company/:companyId/account/:accountId` - `ISFMK00040左邊`
- ❌ [A040001](#createasset) - `POST /company/:companyId/asset` - `ISFMK00052`
- ❌ [A040002](#listasset) - `GET /company/:companyId/asset` - `ISFMK00052`
- ❌ [A041001](#getasset) - `GET /company/:companyId/asset/:assetId` - `ISFMK00052`
- ❌ [A041002](#updateasset) - `PUT /company/:companyId/asset/:assetId` - `ISFMK00052`
- ❌ [A050001](#getAskAiResultStatusById) - `GET /company/:companyId/ask_ai/:resultId/status?aiApi=`  - `ISFMK00052`
- ❌ [A050002](#getAskAiResultById) - `GET /company/:companyId/ask_ai/:resultId?aiApi=`  - `ISFMK00052`
- ❌ [A060001](#listadmin) - `GET /company/:companyId/admin` - `ISFMK00005`
- ❌ [A060002](#getadminbyid) - `GET /company/:companyId/admin/:adminId` - `ISFMK00005`, `ISFMK00063`
- ❌ [A060003](#updateadminbyid) - `PUT /company/:companyId/admin/:adminId` - `ISFMK00063`
- ❌ [A060004](#deleteadminbyid) - `DELETE /company/:companyId/admin/:adminId` - `ISFMK00063`
- ❌ [A060005](#transferowner) - `PUT /company/:companyId/transfer_owner` - `ISFMK0069`
- ❌ [C010001](#listclient) - `GET /company/:companyId/client` - `ISFMK00032` >> 改成 customer_vendor_setting
- ❌ [C010002](#createclient) - `POST /company/:companyId/client` - `ISFMK00032` >> 改成 customer_vendor_setting
- ❌ [C011001](#getclientbyid) - `GET /company/:companyId/client/:clientId` - `ISFMK00032` >> 改成 customer_vendor_setting
- ❌ [C011002](#updateclientbyid) - `PUT /company/:companyId/client/:clientId` - `ISFMK00032` >> 改成 customer_vendor_setting
- ❌ [C011003](#deleteclientbyid) - `DELETE /company/:companyId/client/:clientId` - `ISFMK00032` >> 改成 customer_vendor_setting
- ❌ [C030001](#listcontract) - `GET /company/:companyId/contract` - `ISFMK00003`
- ❌ [C030002](#createacontract) - `POST /company/:companyId/contract` - `ISFMK00011`
- ❌ [C031001](#getacontract) - `GET /company/:companyId/contract/:contractId`-`ISFMK0008`
- ❌ [C031002](#updateacontract) - `PUT /company/:companyId/contract/:contractId` - `ISFMK00011`
- 🟢 [C041003](#deletecompany) - `DELETE /company/:companyId` - `ISFMK00069`
- 🟢 [C042001](#selectcompany) - `PUT /company/:companyId/select` - `ISFMK00004`
- [ ] [C070001](#getchallenge) - `GET /challenge` - `ISFMK00001` [不需驗證登入]
- ❌ [D010001](#getalldepartments) - `GET /company/:companyId/department` - `ISFMK00041`
- ❌ [E010001](#getallemployees) - `GET /company/:companyId/employee` - `ISFMK00041`
- ❌ [E010002](#createanemployee) - `POST /company/:companyId/employee` - `ISFMK00041`
- ❌ [E011001](#getanemployee) - `GET /company/:companyId/employee/:employeeId` - `ISFMK00041, ISFMK00064`
- ❌ [E011002](#deleteanemployee) - `DELETE /company/:companyId/employee/:employeeId` - `ISFMK00041, ISFMK00064`
- ❌ [E011003](#updateanemployee) - `PUT /company/:companyId/employee/:employeeId` - `ISFMK00064`
- 🟢  [F010001](#createfile) - `POST /company/:companyId/file` - `ISFMK00004`, `ISFMK00058`, `ISFMK00061右邊`
- 🟢 [F011001](#getFileById) - `GET /company/:companyId/file/:fileId` - `ISFMK00058`
- 🟢 [F011002](#deleteFileById) - `DELETE /company/:companyId/file/:fileId` - `ISFMK00058`
- ❌ [I010001](#createinvoice) - `POST /company/:companyId/invoice` - `ISFMK00034` >> 變成 certificate
- ❌ [I011001](#getaninvoice) - `GET /company/:companyId/invoice/:invoiceId` - `這支沒用到 備用(ISFMK00050)` >> 變成 certificate
- ❌ [I011002](#updateaninvoice) - `PUT /company/:companyId/invoice/:invoiceId` >> 變成 certificate
- ❌ [I011003](#getanimage) - `GET /company/:companyId/image/[imageId]` - `ISFMK00015, ISFMK00024` >> 變成一種 file
- ❌ [I020001](#getincomeexpensetrendchart) - `GET /company/:companyId/income_expense_trend` - `ISFMK00006 右上角`
- [ ] [I030001](#createinvitation) - `POST /company/:companyId/invitation` - `ISFMK00005`
- [ ] [J010001](#listjournal) - `GET /company/:companyId/journal` - `ISFMK00038`
- [ ] [J011001](#getprocessedjournaldata) - `GET /company/:companyId/journal/:journalId` - `ISFMK00015` `ISFMK00024`
- [ ] [J011002](#deleteajournalbyid) - `DELETE /company/:companyId/journal/:journalId` - `ISFMK00025`
- [ ] [K010001](#createkyc) - `POST /company/:companyId/kyc`
- ❌ [L020001](#getlaborcostchart) - `GET /company/:companyId/labor_cost_chart` - `ISFMK00006 左中`
- [ ] [O011001](#createocranalyzingprocess) - `POST /company/:companyId/ocr`
- [ ] [O011003](#getunprocessedocr) - `GET /company/:companyId/ocr`
- [ ] [O011004](#deleteocrbyresultid) - `DELETE /company/:companyId/ocr/:resultId`
- [ ] [O020001](#getOrderList) - `GET /company/:companyId/order`
- [ ] [O020002](#createAnOrder) - `POST /company/:companyId/order`
- ❌ [P020001](#listproject) - `GET /company/:companyId/project` - `ISFMK00017`
- ❌ [P020002](#createnewproject) - `POST /company/:companyId/project`
- ❌ [P021001](#getaproject) - `GET /company/:companyId/project/:projectId` - `ISFMK00033, ISFMK00006`
- ❌ [P021002](#updateaproject) - `PUT /company/:companyId/project/:projectId` - `ISFMK00061`
- ❌ [P024001](#getmilestone) - `GET /company/:companyId/project/:projectId/milestone` - `ISFMK00033`
- ❌ [P024002](#updatemilestone) - `PUT /company/:companyId/project/:projectId/milestone` - `ISFMK00033`, `ISFMK00061`
- ❌ [P025001](#getprogress) - `GET /company/:companyId/project/:projectId/progress` - `ISFMK00033`
- ❌ [P026001](#getsale) - `GET /company/:companyId/project/:projectId/sale` - `ISFMK00033`
- ❌ [P027001](#getvalue) - `GET /company/:companyId/project/:projectId/value` - `ISFMK00033`
- ❌ [P028001](#getworkrate) - `GET /company/:companyId/project/:projectId/work_rate` - `ISFMK00033`
- ❌ [P040001](#getprofitcomparison) - `GET /company/:companyId/profit_comparison` - `ISFMK00006 右下角`
- ❌ [P050001](#getprojectprogress) - `GET /company/:companyId/project_progress` - `ISFMK00006 右上角`
- ❌ [P070001](#getprofitinsight) - `GET /company/:companyId/profit_insight` - `ISFMK00006 左上角橘框`
- [ ] [P080001](#getPaymentByOrderId) - `GET /company/:companyId/payment?orderId=`
- [ ] [P080002](#createPayment) - `POST /company/:companyId/payment`
- [ ] [R010001](#createreport) - `POST /company/:companyId/report`
- [ ] [R010002](#listreport) - `GET /company/:companyId/report` - `ISFMK00066`
- [ ] [R011001](#getreportbyid) - `GET /company/:companyId/report/:reportId` - `ISFMK00066`
- [ ] [R040001](#listroles) - `GET /company/:companyId/role` - `ISFMK00031`, `ISFMK00040`
- [ ] [R040002](#createrole) - `POST /company/:companyId/role` - `ISFMK00040`
- [ ] [R041001](#getrolebyid) - `GET /company/:companyId/role/:roleId` - `ISFMK00031`, `ISFMK00040`
- [ ] [R041002](#updaterolebyid) - `PUT /company/:companyId/role/:roleId` - `ISFMK00040`
- [ ] [R041003](#deleterolebyid) - `DELETE /company/:companyId/role/:roleId` - `ISFMK00040`
- ❌ [S020001](#getallsalaryrecords) - `GET /company/:companyId/salary` - `ISFMK00067`
- ❌ [S020002](#createsalaryrecords) - `POST /company/:companyId/salary` - `ISFMK00067`
- ❌ [S020003](#updatesalaryrecords) - `PUT /company/:companyId/salary` - `ISFMK00067`
- ❌ [S020004](#getasalaryrecord) - `GET /company/:companyId/salary/:salaryId` - `ISFMK00039, ISFMK00023`
- ❌ [S020005](#updateasalaryrecord) - `PUT /company/:companyId/salary/:salaryId` - `ISFMK00039, ISFMK00023`
- ❌ [S021001](#createasalaryvoucher) - `POST /company/:companyId/salary/voucher` - `ISFMK00075右邊`
- ❌ [S022001](#getallsalaryvoucherfolders) - `GET /company/:companyId/salary/folder` - `ISFMK00078`
- ❌ [S022002](#getasalaryvoucherfolder) - `GET /company/:companyId/salary/folder/:folderId` - `ISFMK00076`
- ❌ [S022003](#updateasalaryvoucherfolder) - `PUT /company/:companyId/salary/folder/:folderId` - `ISFMK00076`
- [ ] [S040001](#signup) - `POST /sign-up` - `ISFMK00001` [不需驗證登入]
- [ ] [S050001](#signout) - `POST /sign-out` [不需驗證登入]
- [ ] [S060001](#getsession) - `GET /session` - `ISFMK00001` [不需驗證登入]
- [ ] [U010001](#getallusers) - `GET /user`
- [ ] [U011001](#getanuser) - `GET /user/:userId` - `ISFMK00001`, `ISFMK00062`
- [ ] [U011002](#updateanuser) - `PUT /user/:userId` - `ISFMK00004`, `ISFMK00062`
- [ ] [U012001](#createuseragreement) - `POST /user/:userId/agreement`
- [ ] [U030001](#updateinvitation) - `PUT /user/:userId/invitation`
- [ ] [V010001](#createavoucher) - `POST /company/:companyId/voucher` - `ISFMK00050`
- [ ] [V011002](#updateavoucherbyid) - `PUT /company/:companyId/voucher/:voucherId` - `ISFMK00050右邊`

------------------ 以上是待確認 api v1 -----------------------------------

# askAi

- description: ask AI for help

## Request

### Request url

```typescript
POST /askAi
```

### query

| name   | type                                      | description                                                                                                                                            | required | default |
| ------ | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ------- |
| reason | string ('help', 'certificate', 'voucher') | the reason for asking AI, help is for stream chat, certificate is for analysis certificate ad return invoice json, voucher is will return voucher json | true     | --      |

### body
#### 1. Help

| name    | type   | description               |
| ------- | ------ | ------------------------- |
| content | string | the content for asking AI |

```typescript
POST /askAi?reason=help

const body = {
  "content": "what is the meaning of life?"
}
```

#### 2. Certificate

| name   | type   | description                                                                                 |
| ------ | ------ | ------------------------------------------------------------------------------------------- |
| fileId | number | the "fileId" of that certificate (because certificate has not been saved into database yet) |
```typescript
POST /askAi?reason=certificate

const body = {
  "fileId": 1001
}
```
#### 3. Voucher


| name          | type   | description                                                                                               |
| ------------- | ------ | --------------------------------------------------------------------------------------------------------- |
| certificateId | number | the "certificateId" of certificate, when user click "Please select certificate...", than will be activate |
```typescript
POST /askAi?reason=voucher

const body = {
  "certificateId": 1001
}
```

## Response

### Response Parameters

| name    | type        | description                                                        |
| ------- | ----------- | ------------------------------------------------------------------ |
| powerby | string      | the version of the API                                             |
| success | boolean     | true or false                                                      |
| code    | string      | response code                                                      |
| message | string      | a message detailing the result of the request                      |
| payload | AI / result | response data(AI if use "helper", result if  "invoice", "voucher") |

#### AI

| name    | type   | description               |
| ------- | ------ | ------------------------- |
| reason  | string | the reason for asking AI  |
| content | string | the content for asking AI |
| answer  | string | the answer for asking AI  |
```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": {
	    "reason": "helper",
	    "content": "what is the meaning of life?",
	    "answer": "It os 42"
    }
}
```

#### Result
| name     | type   | description              |
| -------- | ------ | ------------------------ |
| reason   | string | the reason for asking AI |
| resultId | string | resultId for pusher sub  |

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": {
	    "reason": "helper",
	    "resultId": "a1b2c3d4f5g6h7i8j9k0"
    }
}
```

# askAi with resultId
- Description: Use this api if ai result is missing

## Request

### Request url

```typescript
GET /askAi/:resultId
```

### Session
Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Param
| name     | type   | description                              | required | default |
| -------- | ------ | ---------------------------------------- | -------- | ------- |
| resultId | string | the resultId of 'certificate', 'voucher' | true     | --      |

### query

| name   | type                                      | description                                                                                                                                            | required | default |
| ------ | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ------- |
| reason | string ('help', 'certificate', 'voucher') | the reason for asking AI, help is for stream chat, certificate is for analysis certificate ad return invoice json, voucher is will return voucher json | true     | --      |
### Request Example

```
GET /ask_ai/:resultId?reason=certificate
```

## Response

### Response Parameters

| name    | type                   | description                                   |
| ------- | ---------------------- | --------------------------------------------- |
| powerby | string                 | the version of the API                        |
| success | boolean                | true or false                                 |
| code    | string                 | response code                                 |
| message | string                 | a message detailing the result of the request |
| payload | certificate \| voucher | base on helper type                           |

#### certificate
- this may not return all arguments in payload
```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": {
		"inputOrOutput": "input",
		"certificateDate": 10000001, // second
		"certificateNo": "AB-12345678", // to store special number to represent certificate, ex for invoice is invoiceNo
		"currencyAlias": "TWD",
		"priceBeforeTax": 4000,
		"taxRatio": 5, // 5%, -1 for tax free
		"taxPrice": 200, // how many price to pay taxes
		"totalPrice": 4200,
		"counterPartyId": 1, // use fuzzy search
		"invoiceType": "triplicate_uniform_invoice",
		"deductible": true,
	}
}
```

#### voucher

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": {
	    "voucherDate": 1000000,
		"type": "payment", // or transfer or receiving
		"note": "This is a note",
		"counterPartyId": 1001,
		"lineItemsInfo": {
			"sum": {
				"debit": true,
		        "amount": 1000
		    },
		    "lineItems": [
			    {
			        "id": 1001,
			        "amount": 1000,
			        "description": "This is a description",
			        "debit": true,
			        "accountId": 1001,
			    },
		        {
			        "id": 1002,
			        "amount": 1001,
			        "description": "This is a description",
			        "debit": false,
			        "accountId": 1002,
			    }
		    ]
		}
	}
}
```

# listCustomerVendor

- description: list all customers and vendors

## Request

### Request url

```typescript
GET /company/:companyId/customer_vendor_setting
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| companyId        | string | id of the company associated with the customer or vendor | true     | --      |

### Request Example

```typescript
GET /company/1000/customer_vendor_setting
```

## Response

### Response Parameters

| name    | type             | description                                   |
| ------- | ---------------- | --------------------------------------------- |
| powerby | string           | the version of the API                        |
| success | boolean          | true or false                                 |
| code    | string           | response code                                 |
| message | string           | a message detailing the result of the request |
| payload | IPaginatedData<CustomerVendor[]> | response data                                 |

### IPaginatedData

| name            | type               | description                           |
| --------------- | ------------------ | ------------------------------------- |
| data            | CustomerVendor[] | The journal data                      |
| page            | number             | The page number                       |
| totalPages      | number             | The total number of pages             |
| totalCount      | number             | The total number of items             |
| pageSize        | number             | The number of items per page          |
| hasNextPage     | boolean            | Indicates if there is a next page     |
| hasPreviousPage | boolean            | Indicates if there is a previous page |
| sort       | {sortBy: string, sortOrder: string}[]       | The order and field to sort by                  |

#### CustomerVendor

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| id        | number | customer's or vendor's id                                |
| companyId | number | id of the company associated with the customer or vendor |
| name      | string | customer's or vendor's name                              |
| country   | string | which country the tax id belongs to                      |
| taxId     | string | customer's or vendor's tax id                            |
| type      | string | type of the customer or vendor                          |
| note      | string | note of the customer or vendor                           |
| createdAt | number | create time                                              |
| updatedAt | number | update time                                              |
| deletedAt | number | delete time                                              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "List all customers and vendors successfully",
    "payload": {
        "data": [
            {
                "id": 1,
                "companyId": 1,
                "name": "Test Customer",
                "taxId": "123456",
                "type": "Customer",
                "note": "Test Note",
                "createdAt": 123456,
                "updatedAt": 123456
            },
            {
                "id": 2,
                "companyId": 1,
                "name": "Test Vendor",
                "taxId": "123456",
                "type": "Vendor",
                "note": "Test Note",
                "createdAt": 123456,
                "updatedAt": 123456
            }
        ],
        "page": 1,
        "totalPages": 5,
        "totalCount": 23,
        "pageSize": 5,
        "hasNextPage": true,
        "hasPreviousPage": false,
        "sort": [
            {
                "sortBy": "createdAt",
                "sortOrder": "desc"
            }
        ]
    }
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# createCustomerVendor

- description: create a customer or vendor

## Request

### Request url

```typescript
POST /company/:companyId/customer_vendor_setting
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| companyId        | string | id of the company associated with the customer or vendor | true     | --      |

### body

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| name      | string | customer's or vendor's name                              |
| companyId | number | id of the company associated with the customer or vendor |
| country   | string | which country the tax id belongs to                      |
| taxId     | string | customer's or vendor's tax id                            |
| type      | string | type of the customer or vendor                          |
| note      | string | note of the customer or vendor                           |

### Request Example

```typescript
POST /company/1000/customer_vendor_setting

const body = {
          "name": "cafecaWW",
          "companyId": 1000,
          "country": "Taiwan",
          "taxId": "3464",
          "type": "both",
          "note": "careful"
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
| payload | CustomerVendor | response data                                 |

#### CustomerVendor

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| id        | number | customer's or vendor's id                                |
| companyId | number | id of the company associated with the customer or vendor |
| name      | string | customer's or vendor's name                              |
| country   | string | which country the tax id belongs to                      |
| taxId     | string | customer's or vendor's tax id                            |
| type      | string | type of the customer or vendor                          |
| note      | string | note of the customer or vendor                           |
| createdAt | number | create time                                              |
| updatedAt | number | update time                                              |
| deletedAt | number | delete time                                              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Create a customer or vendor successfully",
    "payload": 
       {
          "id": 3,
          "companyId": 1000,
          "name": "cafecaWW",
          "country": "Taiwan",
          "taxId": "3464",
          "type": "both",
          "note": "careful",
          "createdAt": 1630000000,
          "updatedAt": 1630000000,
          "deletedAt": null,
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# getCustomerVendorById

- description: get a customer or vendor by id

## Request

### Request url

```typescript
GET /company/:companyId/customer_vendor_setting/:customerVendorId
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| companyId        | string | id of the company associated with the customer or vendor | true     | --      |
| customerVendorId | string | id of the customer or vendor                             | true     | --      |

### Request Example

```typescript
GET /company/1000/customer_vendor_setting/1
```

## Response

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | CustomerVendor | response data                                 |

#### CustomerVendor

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| id        | number | customer's or vendor's id                                |
| companyId | number | id of the company associated with the customer or vendor |
| name      | string | customer's or vendor's name                              |
| country   | string | which country the tax id belongs to                      |
| taxId     | string | customer's or vendor's tax id                            |
| type      | string | type of the customer or vendor                          |
| note      | string | note of the customer or vendor                           |
| createdAt | number | create time                                              |
| updatedAt | number | update time                                              |
| deletedAt | number | delete time                                              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get a customer or vendor successfully",
    "payload": 
       {
          "id": 1,
          "companyId": 1000,
          "name": "cafeca",
          "country": "Taiwan",
          "taxId": "1234",
          "type": "customer",
          "note": "bad one",
          "createdAt": 1630000000,
          "updatedAt": 1630000000,
          "deletedAt": null,
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# updateCustomerVendorById

- description: update a customer or vendor by id

## Request

### Request url

```typescript
PUT /company/:companyId/customer_vendor_setting/:customerVendorId
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| companyId        | string | id of the company associated with the customer or vendor | true     | --      |
| customerVendorId | string | id of the customer or vendor                             | true     | --      |

### body

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| name      | string | customer's or vendor's name                              |
| country   | string | which country the tax id belongs to                      |
| taxId     | string | customer's or vendor's tax id                            |
| type      | string | type of the customer or vendor                          |
| note      | string | note of the customer or vendor                           |

### Request Example

```typescript
PUT /company/1000/customer_vendor_setting/1

const body = {
          "name": "MOon",
          "country": "Taiwan",
          "taxId": "3464",
          "type": "both",
          "note": "careful very"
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
| payload | CustomerVendor | response data                                 |

#### CustomerVendor

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| id        | number | customer's or vendor's id                                |
| companyId | number | id of the company associated with the customer or vendor |
| name      | string | customer's or vendor's name                              |
| country   | string | which country the tax id belongs to                      |
| taxId     | string | customer's or vendor's tax id                            |
| type      | string | type of the customer or vendor                          |
| note      | string | note of the customer or vendor                           |
| createdAt | number | create time                                              |
| updatedAt | number | update time                                              |
| deletedAt | number | delete time                                              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Update a customer or vendor successfully",
    "payload": 
       {
          "id": 1,
          "companyId": 1000,
          "name": "MOon",
          "country": "Taiwan",
          "taxId": "3464",
          "type": "both",
          "note": "careful very",
          "createdAt": 1630000001,
          "updatedAt": 1630000001,
          "deletedAt": null,
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# deleteCustomerVendorById

- description: soft delete a customer or vendor by id through update the delete time

## Request

### Request url

```typescript
DELETE /company/:companyId/customer_vendor_setting/:customerVendorId
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| companyId        | string | id of the company associated with the customer or vendor | true     | --      |
| customerVendorId | string | id of the customer or vendor                             | true     | --      |

### Request Example

```typescript
DELETE /company/1000/customer_vendor_setting/1
```

## Response

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | CustomerVendor | response data                                 |

#### CustomerVendor

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| id        | number | customer's or vendor's id                                |
| companyId | number | id of the company associated with the customer or vendor |
| name      | string | customer's or vendor's name                              |
| country   | string | which country the tax id belongs to                      |
| taxId     | string | customer's or vendor's tax id                            |
| type      | string | type of the customer or vendor                          |
| note      | string | note of the customer or vendor                           |
| createdAt | number | create time                                              |
| updatedAt | number | update time                                              |
| deletedAt | number | delete time                                              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Delete a customer or vendor successfully",
    "payload": 
       {
          "id": 1,
          "companyId": 1000,
          "name": "MOon",
          "country": "Taiwan",
          "taxId": "3464",
          "type": "both",
          "note": "careful very",
          "createdAt": 1630000001,
          "updatedAt": 1630000001,
          "deletedAt": 1630560002,
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# GET All Certificate

- Description: Get all certificate in "Uploaded Certificate"

## Request

### Request usrl

```
GET /company/certificate
```

### Session

Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Query

| name        | type                         | description                                                                                                              | required |
| ----------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------- |
| page        | number                       | The page number, default is 1                                                                                            | no       |
| pageSize    | number                       | how many items in one page, default is 10                                                                                | no       |
| hasBeenUsed | boolean(true/false)          | return certificate connect to something if true, return certificate connect to nothing if false, return all if undefined | no       |
| sortBy      | string                       | which column to sort by (ex: "createAt")                                                                                 | no       |
| sortOrder   | string ("asc"/"desc")        | The order to sort by                                                                                                     | no       |
| startDate   | integer(timestamp in second) | item include and after `startDate`, default is 0                                                                         | no       |
| endDate     | integer(timestamp in second) | item include and before `startDate`, default is infinity                                                                 | no       |
| searchQuery | string                       | this field is to search name                                                                                             | no       |

## Resonse

### Response Parameter

To be continue

### Response Example

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Method not allowed",
    "payload": {
     "data": [
      {
       "id": 1
       "inputOrOutput": "input",
       "certificateDate": 10000001, // second
       "certificateNo": "AB-12345678", // to store special number to represent certificate, ex for invoice is invoiceNo
       "currencyAlias": "TWD",
       "priceBeforeTax": 4000,
       "taxRatio": 5, // 5%, -1 for tax free
       "taxPrice": 200, // how many price to pay taxes
       "totalPrice": 4200,
       "counterPartyId": 1,
       "invoiceType": "triplicate_uniform_invoice",
       "deductible": true,
       "connectToId": null // this can be interger or null, if null it has not been used on anything, if it has number, it will be 
       "name": "invoice001.jpg",
       "url": "/api/v2/certificate/1", // decrypedted
       "type": "invoice", // what kind f certificate is this
       "connectTotype": "voucher",
       "mimeTYpe": "image/jpeg",
       "size": "3.0 MB",
       "uploadProgress": 50, // 50 percent
       "aiResultId": "douhvjax_-1", // or null?
       "aiStatus": "success",
       "createAt": 10000000, // second
       "updateAt": 10000000, // second
      }
     ],
     "page": 1, // current page
     "totalPages": 3,
     "totalCount": 30,
     "pageSize": 10,
     "hasNextPage": true,
     "hasPreviousPage": true,
     "sort": [
      {
       "sortBy": "createAt",
       "sortOrder": "desc"
      }
     ]
    }
}
```

# GET One Certificate

- Description: GET one certificate

## Request

### Request usrl

```
GET /company/certificate/[certificateId]
```

### Session

Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Parameter

| name          | type   | description                   | required |
| ------------- | ------ | ----------------------------- | -------- |
| certificateId | number | The id of certain certificate | Yes      |

## Resonse

### Response Parameter

To be continue

### Response Example

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Method not allowed",
    "payload": {
  "id": 1,
  "inputOrOutput": "input",
  "certificateDate": 10000001, // second
  "certificateNo": "AB-12345678", // to store special number to represent certificate, ex for invoice is invoiceNo
  "currencyAlias": "TWD",
  "priceBeforeTax": 4000,
  "taxRatio": 5, // 5%, -1 for tax free
  "taxPrice": 200, // how many price to pay taxes
  "totalPrice": 4200,
  "counterPartyId": 1,
  "invoiceType": "triplicate_uniform_invoice",
  "deductible": true,
  "connectToId": null, // this can be interger or null, if null it has not been used on anything, if it has number, it will be 
  "name": "invoice001.jpg",
  "url": "/api/v2/certificate/1", // decrypedted
  "type": "invoice", // what kind f certificate is this
  "connectTotype": "voucher",
  "mimeType": "image/jpeg",
  "size": "3.0 MB",
  "uploadProgress": 50, // 50 percent
  "aiResultId": "douhvjax_-1", // or null?
  "aiStatus": "success",
  "createAt": 10000000, // second
  "updateAt": 10000000, // begin
 }
}
```

# POST Certificate

- Description : You should Post to File first, then get the file id. then post to here and get aichResultId, so that you can go to `ask_ai` to get ai data

## Request

### Request url

```
POST /company/certificate
```

### Session

Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Body

| name            | type    | description                                                                   |
| --------------- | ------- | ----------------------------------------------------------------------------- |
| inputOrOutput   | string  | input                                                                         |
| certificateDate | int     | certificate happened day in second                                            |
| certificateNo   | string  | to store special number to represent certificate, ex for invoice is invoiceNo |
| currencyAlias   | string  | currency short name (alias) ex: "TWD"                                         |
| priceBeforeTax  | number  | price before tax                                                              |
| taxRatio        | number  | if 5% please write 5, tax free be -1                                          |
| taxPrice        | number  | Need to make sure it is `priceBeforeTax` * `taxRatio`                         |
| totalPrice      | number  | need to be priceBeforeTax + taxPrice                                          |
| counterPartyId  | number  | id f counter body                                                             |
| invoiceType     | string  | triplicate_uniform_invoice                                                    |
| deductible      | boolean | can this invoice be deductible?                                               |
| fileId          | number  | which file id                                                                 |

```json
{
 "inputOrOutput": "input",
 "certificateDate": 10000001, // second
 "certificateNo": "AB-12345678", // to store special number to represent certificate, ex for invoice is invoiceNo
 "currencyAlias": "TWD",
 "priceBeforeTax": 4000,
 "taxRatio": 5, // 5%, -1 for tax free
 "taxPrice": 200, // how many price to pay taxes
 "totalPrice": 4200,
 "counterPartyId": 1,
 "invoiceType": "triplicate_uniform_invoice",
 "deductible": true,
 "fileId": 1
}
```

## Response

### Response Parameter

To be continue

### Response Example

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Method not allowed",
    "payload": {
     "aiResultId": "douhvjax_-1"
    }
}
```

# Delete Certificate By id

- Description : Delete certificate by id

## Request

```
DELETE /certificate/[certificateId]
```

### Session

Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Parameter

| name          | type   | description              |
| ------------- | ------ | ------------------------ |
| certificateId | number | certificate id to delete |

## Response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Method not allowed",
    "payload": {
  "id": 1,
  "inputOrOutput": "input",
  "certificateDate": 10000001, // second
  "certificateNo": "AB-12345678", // to store special number to represent certificate, ex for invoice is invoiceNo
  "currencyAlias": "TWD",
  "priceBeforeTax": 4000,
  "taxRatio": 5, // 5%, -1 for tax free
  "taxPrice": 200, // how many price to pay taxes
  "totalPrice": 4200,
  "counterPartyId": 1,
  "invoiceType": "triplicate_uniform_invoice",
  "deductible": true,
  "connectToId": null, // this can be interger or null, if null it has not been used on anything, if it has number, it will be 
  "name": "invoice001.jpg",
  "url": "/api/v2/certificate/1", // decrypedted
  "type": "invoice", // what kind f certificate is this
  "connectTotype": "voucher",
  "mimeType": "image/jpeg",
  "size": "3.0 MB",
  "uploadProgress": 50, // 50 percent
  "aiResultId": "douhvjax_-1", // or null?
  "aiStatus": "success",
  "createAt": 10000000, // second
  "updateAt": 10000000, // begin
 }
}
```

# getUserSetting

- description: get the normal setting of the user

## Request

### Request url

```typescript
GET /user/:userId/normal_setting
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |

### Request Example

```typescript
GET /user/1/normal_setting
```

## Response

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | IUserSetting  | response data                                 |

### IUserSetting

| name                   | type                 | description                                       |
|------------------------|----------------------|---------------------------------------------------|
| id                     | number               | Primary Key                                       |
| userId                 | number               | User ID                                           |
| personalInfo           | IUserPersonalInfo    | Personal information of the user                  |
| notificationSetting    | INotificationSetting | Notification settings for the user                |
| createdAt              | number               | Timestamp when created                            |
| updatedAt              | number               | Timestamp when updated                            |
| deletedAt              | number               | Timestamp when deleted                            |

### INotificationSetting

| name                           | type    | description                                     |
|---------------------------------|---------|-------------------------------------------------|
| systemNotification             | boolean | Indicates if system notifications are enabled   |
| updateAndSubscriptionNotification | boolean | Indicates if update and subscription notifications are enabled |
| emailNotification              | boolean | Indicates if email notifications are enabled    |

### IUserPersonalInfo

| name      | type   | description                   |
|-----------|--------|-------------------------------|
| firstName | string | First name of the user        |
| lastName  | string | Last name of the user         |
| country   | string | Country of the user           |
| language  | string | Preferred language of the user|
| phone     | string | Phone number of the user      |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get an user normal setting successfully",
    "payload": 
       {
        "id": 1,
        "userId": 1,
        "personalInfo": {
            "firstName": "王",
            "lastName": "大明",
            "country": "Taiwan",
            "language": "english",
            "phone": "+886912345666"
        },
        "notificationSetting": {
            "systemNotification": false,
            "updateAndSubscriptionNotification": false,
            "emailNotification": true
        },
        "createdAt": 1633036800,
        "updatedAt": 1636854800,
        "deletedAt": null,
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# updateUserSetting

- description: update the normal setting of the user

## Request

### Request url

```typescript
PUT /user/:userId/normal_setting
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |

### body

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| name                              | string  | name of the user                                                         |
| email                             | string  | email of the user                                                        |
| phone                             | string  | phone number of the user                                                 |
| country                           | string  | country of the user belongs to                                           |
| lauguage                          | string  | using language of the user                                               |
| device                            | string  | using device name of the user                                            |
| IpAddress                         | string  | IP address of the user                                                   |
| systemNotification                | boolean | whether receiving the notification about system                          |
| updateAndSubscriptionNotification | boolean | whether receiving the notification about the update and the subscription |
| emailNotification                 | boolean | whether sending the notification to email                                |

### Request Example

```typescript
PUT /user/1/normal_setting

const body = {
        "name": "王大明",
        "phone": "+886912345666",
        "systemNotification": false,
        "updateAndSubscriptionNotification": false,
        "emailNotification": true,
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
| payload | IUserSetting  | response data                                 |

### IUserSetting

| name                   | type                 | description                                       |
|------------------------|----------------------|---------------------------------------------------|
| id                     | number               | Primary Key                                       |
| userId                 | number               | User ID                                           |
| personalInfo           | IUserPersonalInfo    | Personal information of the user                  |
| notificationSetting    | INotificationSetting | Notification settings for the user                |
| createdAt              | number               | Timestamp when created                            |
| updatedAt              | number               | Timestamp when updated                            |
| deletedAt              | number               | Timestamp when deleted                            |

### INotificationSetting

| name                           | type    | description                                     |
|---------------------------------|---------|-------------------------------------------------|
| systemNotification             | boolean | Indicates if system notifications are enabled   |
| updateAndSubscriptionNotification | boolean | Indicates if update and subscription notifications are enabled |
| emailNotification              | boolean | Indicates if email notifications are enabled    |

### IUserPersonalInfo

| name      | type   | description                   |
|-----------|--------|-------------------------------|
| firstName | string | First name of the user        |
| lastName  | string | Last name of the user         |
| country   | string | Country of the user           |
| language  | string | Preferred language of the user|
| phone     | string | Phone number of the user      |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get an user normal setting successfully",
    "payload": 
       {
        "id": 1,
        "userId": 1,
        "personalInfo": {
            "firstName": "王",
            "lastName": "大明",
            "country": "Taiwan",
            "language": "english",
            "phone": "+886912345666"
        },
        "notificationSetting": {
            "systemNotification": false,
            "updateAndSubscriptionNotification": false,
            "emailNotification": true
        },
        "createdAt": 1633036800,
        "updatedAt": 1636854800,
        "deletedAt": null,
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# getUserActionLog

- description: get the action log of the user

## Request

### Request url

```typescript
GET /user/:userId/action_log
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |

### Request Example

```typescript
GET /user/1/action_log
```

## Response

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | IPaginatedData<IUserActionLog[]>    | response data                                 |

### IPaginatedData

| name            | type               | description                           |
| --------------- | ------------------ | ------------------------------------- |
| data            | IUserActionLog[] | The journal data                      |
| page            | number             | The page number                       |
| totalPages      | number             | The total number of pages             |
| totalCount      | number             | The total number of items             |
| pageSize        | number             | The number of items per page          |
| hasNextPage     | boolean            | Indicates if there is a next page     |
| hasPreviousPage | boolean            | Indicates if there is a previous page |
| sort       | {sortBy: string, sortOrder: string}[]       | The order and field to sort by                  |

### IUserActionLog

| name              | type                    | description                                   |
|-------------------|-------------------------|-----------------------------------------------|
| id                | number                  | Primary Key                                   |
| sessionId         | string                  | Session ID of the user                        |
| userId            | number                  | User ID                                       |
| actionType        | string                  | Type of action performed                      |
| actionDescription | string                  | Description of the action                     |
| actionTime        | number                  | Timestamp when the action occurred            |
| ipAddress         | string                  | IP address from which the action was performed|
| userAgent         | string                  | User agent information                        |
| apiEndpoint       | string                  | API endpoint accessed                         |
| httpMethod        | string                  | HTTP method used (e.g., GET, POST)            |
| requestPayload    | Record<string, string>  | Payload sent with the request                 |
| httpStatusCode    | number                  | HTTP status code returned                     |
| statusMessage     | string                  | Status message returned by the server         |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get an user action log successfully",
    "payload": 
       {
    "data": [
      {
        "id": 1,
        "sessionId": "abc123",
        "userId": 1,
        "actionType": "LOGIN",
        "actionDescription": "User logged in",
        "actionTime": Date.now(),
        "ipAddress": "192.168.1.1",
        "userAgent": "Mozilla/5.0",
        "apiEndpoint": "/api/login",
        "httpMethod": "POST",
        "requestPayload": { "username": "user1" },
        "httpStatusCode": 200,
        "statusMessage": "Success"
      }
    ],
    "page": 1,
    "totalPages": 5,
    "totalCount": 23,
    "pageSize": 5,
    "hasNextPage": true,
    "hasPreviousPage": false,
    "sort": [
      {
        "sortBy": "actionTime",
        "sortOrder": "desc"
      }
    ]
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": []
}
```

# createCompany

- description: create a new company

## Request

### Request url

```typescript
POST /company
```

### body

| name  | type   | description           |
| ----- | ------ | --------------------- |
| name  | string | name of the company   |
| taxId | string | tax Id of the company |

### Request Example

```typescript
POST /company

const body = {
        "name": "iSunFA",
        "taxId": "1234"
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
| payload | { name, taxId }  | response data                                 |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Create a new company successfully",
    "payload": 
       {
        "name": "iSunFA",
        "taxId": "1234"
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# listCompany

- description: get all companies of the user

## Request

### Request url

```typescript
GET /company?userId=
```

### Query

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |

### Request Example

```typescript
GET /company?userId=1
```

## Response

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | IPaginatedData<ICompanyBeta[]>  | response data                                 |

### IPaginatedData

| name            | type               | description                           |
| --------------- | ------------------ | ------------------------------------- |
| data            | ICompanyBeta[] | The journal data                      |
| page            | number             | The page number                       |
| totalPages      | number             | The total number of pages             |
| totalCount      | number             | The total number of items             |
| pageSize        | number             | The number of items per page          |
| hasNextPage     | boolean            | Indicates if there is a next page     |
| hasPreviousPage | boolean            | Indicates if there is a previous page |
| sort       | {sortBy: string, sortOrder: string}[]       | The order and field to sort by                  |

### ICompanyBeta

| name       | type    | description                            |
|------------|---------|----------------------------------------|
| id         | number  | Primary Key                            |
| imageId    | string  | ID of the associated image             |
| name       | string  | Name of the company                    |
| taxId      | string  | Tax identification number              |
| tag        | string  | Tag or label associated with the company |
| startDate  | number  | Start date of the company (timestamp)  |
| createdAt  | number  | Timestamp when created                 |
| updatedAt  | number  | Timestamp when updated                 |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get all companies of the user successfully",
    "payload": 
       {
    "data": [
      {
        "id": 1,
        "imageId": "abc123",
        "name": "iSunFA",
        "taxId": "1234",
        "tag": "accounting",
        "startDate": 1633036800,
        "createdAt": 1633036800,
        "updatedAt": 1633036800
      }
    ],
    "page": 1,
    "totalPages": 5,
    "totalCount": 23,
    "pageSize": 5,
    "hasNextPage": true,
    "hasPreviousPage": false,
    "sort": [
      {
        "sortBy": "startDate",
        "sortOrder": "desc"
      }
    ]
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": []
}
```

# getCompany

- description: get a company by id of the user

## Request

### Request url

```typescript
GET /company/:companyId
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| companyId        | string | id of the company                                        | true     | --      |

### Request Example

```typescript
GET /company/1
```

## Response

### Response Parameters

| name    | type        | description                                   |
| ------- | ----------- | --------------------------------------------- |
| powerby | string      | the version of the API                        |
| success | boolean     | true or false                                 |
| code    | string      | response code                                 |
| message | string      | a message detailing the result of the request |
| payload | companyInfo | response data                                 |

#### companyInfo

| name              | type   | description                       |
| ----------------- | ------ | --------------------------------- |
| id                | number | id of the company                 |
| name              | string | name of the company               |
| taxId             | string | tax Id of the company             |
| responsiblePerson | string | responsible person of the company |
| address           | string | address of the company            |
| phone             | string | phone number of the company       |
| website           | string | website of the company            |
| email             | string | email of the company              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get a company info of the user successfully",
    "payload": 
    {
        "id": 1,
        "name": "iSunFA",
        "taxId": "12345678",
        "responsiblePerson": "王大明",
        "address": "台北市信義區225巷",
        "phone": "02-29123466",
        "website": "https://www.isunfa.com",
        "email": "isunfa@example.com"
    },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# updateCompany

- description: update a company by id of the user

## Request

### Request url

```typescript
PUT /company/:companyId
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| companyId        | string | id of the company                                        | true     | --      |

### body

| name             | type   | description                                              |
| ---------------- | ------ | -------------------------------------------------------- |
| name             | string | name of the company                                      |
| taxId            | string | tax Id of the company                                    |
| responsiblePerson| string | responsible person of the company                        |
| address          | string | address of the company                                   |
| phone            | string | phone number of the company                              |
| website          | string | website of the company                                   |
| email            | string | email of the company                                     |

### Request Example

```typescript
PUT /company/1

const body = {
    "name": "iSunFAAAA",
    "responsiblePerson": "王中明",
    "address": "台北市信義區665巷23樓",
    "phone": "02-29156667",
}
```

## Response

### Response Parameters

| name    | type        | description                                   |
| ------- | ----------- | --------------------------------------------- |
| powerby | string      | the version of the API                        |
| success | boolean     | true or false                                 |
| code    | string      | response code                                 |
| message | string      | a message detailing the result of the request |
| payload | companyInfo | response data                                 |

#### companyInfo

| name              | type   | description                       |
| ----------------- | ------ | --------------------------------- |
| id                | number | id of the company                 |
| name              | string | name of the company               |
| taxId             | string | tax Id of the company             |
| responsiblePerson | string | responsible person of the company |
| address           | string | address of the company            |
| phone             | string | phone number of the company       |
| website           | string | website of the company            |
| email             | string | email of the company              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Update a company info of the user successfully",
    "payload": 
    {
        "id": 1,
        "name": "iSunFAAAA",
        "taxId": "12345678",
        "responsiblePerson": "王中明",
        "address": "台北市信義區665巷23樓",
        "phone": "02-29156667",
        "website": "https://www.isunfa.com",
        "email": "isunfa@example.com"
    },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# createKYC

- description: create a kyc

## Request

### Request url

```typescript
POST user/:userId/kyc
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |
| type             | string | type of the kyc                                           | true     | --      |

### body

#### bookkeeper

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| name      | string | bookkeeper's name                                               |
| birthDate | string | bookkeeper's birthday                                           |
| email     | string | bookkeeper's email                                              |
| phone     | string | bookkeeper's phone number                                       |
| qualification | boolean | bookkeeper's qualification                                       |
| certificationNumber | string | bookkeeper's certification number                               |
| personalIdType | string | bookkeeper's personal id type                                    |
| personalIdFileId | string | bookkeeper's personal id                                         |
| certificationFileId | string | bookkeeper's certification file                                  |

### Request Example

```typescript
POST user/1/kyc

const body = {
          "type": "bookkeeper",
          "name": "isunfa",
          "birthDate": "1990-01-01",
          "email": "isunfa@isunfa.com",
            "phone": "0912345678",
            "qualification": true,
            "certificationNumber": "1234",
            "personalIdType": "id",
            "personalIdFileId": 1234,
            "certificationFileId": 1234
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
| payload | KYC | response data                                 |

#### KYC

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| id        | number | kyc's id                                                 |
| userId    | number | id of the user associated with the kyc                  |
| type      | string | type of the kyc                                          |
| content   | string | content of the kyc                                       |
| status    | string | status of the kyc                                        |
| reviewer | number | name of the reviewer                                       |
| note     | string | note of the kyc                                           |
| createdAt | number | create time                                              |
| updatedAt | number | update time                                              |
| reviewedAt | number | review time                                              |
| deletedAt | number | delete time                                              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Create a kyc successfully",
    "payload": 
       {
          "id": 1,
          "userId": 1,
          "type": "bookkeeper",
          "content": "isunfa",
          "status": "pending",
          "reviewer": null,
          "note": null,
          "createdAt": 1630000001,
          "updatedAt": 1630000001,
          "reviewedAt": null,
          "deletedAt": null,
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# createRole

- description: create a role for user

## Request

### Request url

```typescript
POST user/:userId/role
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |

### body

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| roleName      | string | role's name                                              |

### Request Example

```typescript
POST user/1/role

const body = {
          "roleName": "bookkeeper"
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
| payload | userRole | response data                                 |

#### userRole

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| id        | number | userRole's id                                                 |
| userId    | number | id of the user associated with the role                  |
| roleId  | string | role's id                                               |
| createdAt | number | create time                                              |
| updatedAt | number | update time                                              |
| deletedAt | number | delete time                                              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Create a role successfully",
    "payload": 
       {
          "id": 1,
          "userId": 1,
          "roleId": 1,
          "createdAt": 1630000001,
          "updatedAt": 1630000001,
          "deletedAt": null,
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# getAccountingSetting

description: get the accounting setting of the company

## Request

### Request url

```typescript
GET /company/:companyId/accounting_setting
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| companyId        | string | id of the company                                        | true     | --      |

### Request Example

```typescript
GET /company/1/accounting_setting
```

## Response

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | IAccountingSetting | response data                                 |

### IAccountingSetting

| name                  | type        | description                                   |
|-----------------------|-------------|-----------------------------------------------|
| id                    | number      | Primary Key                                   |
| companyId             | number      | Company ID                                    |
| companyName           | string      | Name of the company                           |
| taxSettings           | ITaxSetting | Tax settings for the company                  |
| currency              | string      | Currency code (e.g., USD, EUR)                |
| lastDayOfFiscalYear   | number      | Last day of the fiscal year                   |
| shortcutList          | IShortcut[] | List of shortcuts defined for the company     |

### ITaxSetting

| name             | type      | description                                  |
|------------------|-----------|----------------------------------------------|
| salesTax         | ITaxRate  | Sales tax settings                           |
| purchaseTax      | ITaxRate  | Purchase tax settings                        |
| returnPeriodicity| string    | Frequency of tax return (e.g., monthly)      |

### ITaxRate

| name     | type    | description                     |
|----------|---------|---------------------------------|
| taxable  | boolean | Indicates if the item is taxable|
| rate     | number  | Tax rate percentage             |

### IShortcut

| name    | type      | description                                 |
|---------|-----------|---------------------------------------------|
| action  | IAction   | The action that this shortcut performs      |
| keyList | string[]  | List of keys associated with the shortcut   |

### IAction

| name         | type      | description                                   |
|--------------|-----------|-----------------------------------------------|
| name         | string    | Name of the action                            |
| description  | string    | Description of the action                     |
| fieldList    | IField[]  | List of fields associated with the action     |

### IField

| name  | type   | description                       |
|-------|--------|-----------------------------------|
| name  | string | Name of the field                 |
| value | string | Value of the field                |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get a company accounting setting successfully",
    "payload": 
    {
        "id": 1,
        "companyId": 1,
        "companyName": "iSunFA",
        "taxSettings": {
            "salesTax": {
                "taxable": true,
                "rate": 7
            },
            "purchaseTax": {
                "taxable": true,
                "rate": 7
            },
            "returnPeriodicity": "Month"
        },
        "currency": "USD",
        "lastDayOfFiscalYear": 30,
        "shortcutList": [
            {
                "action": {
                    "name": "Create Invoice",
                    "description": "Create a new invoice",
                    "fieldList": [
                        {
                            "name": "Customer",
                            "value": "Customer Name"
                        },
                        {
                            "name": "Amount",
                            "value": "1000"
                        }
                    ]
                },
                "keyList": ["Ctrl", "I"]
            }
        ]
    },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# updateAccountingSetting

- description: update the accounting setting of the company

## Request

### Request url

```typescript
PUT /company/:companyId/accounting_setting
```

### Parameters

| name      | type   | description       | required | default |
| --------- | ------ | ----------------- | -------- | ------- |
| companyId | string | id of the company | true     | --      |

### body

| name                                                             | type   | description                             |
| ---------------------------------------------------------------- | ------ | --------------------------------------- |
| taxSettings                                                      | ITaxSetting | Tax settings for the company        |
| currency                                                         | string | Currency code (e.g., USD, EUR)        |
| lastDayOfFiscalYear                                              | number | Last day of the fiscal year           |
| shortcutList                                                     | IShortcut[] | List of shortcuts defined for the company |

### ITaxSetting

| name             | type      | description                                  |
|------------------|-----------|----------------------------------------------|
| salesTax         | ITaxRate  | Sales tax settings                           |
| purchaseTax      | ITaxRate  | Purchase tax settings                        |
| returnPeriodicity| string    | Frequency of tax return (e.g., monthly)      |

### ITaxRate

| name     | type    | description                     |
|----------|---------|---------------------------------|
| taxable  | boolean | Indicates if the item is taxable|
| rate     | number  | Tax rate percentage             |

### IShortcut

| name    | type      | description                                 |
|---------|-----------|---------------------------------------------|
| action  | IAction   | The action that this shortcut performs      |
| keyList | string[]  | List of keys associated with the shortcut   |

### IAction

| name         | type      | description                                   |
|--------------|-----------|-----------------------------------------------|
| name         | string    | Name of the action                            |
| description  | string    | Description of the action                     |
| fieldList    | IField[]  | List of fields associated with the action     |

### IField

| name  | type   | description                       |
|-------|--------|-----------------------------------|
| name  | string | Name of the field                 |
| value | string | Value of the field                |

### Request Example

```typescript
PUT /company/1/accounting_setting

const body = {
    "taxSettings": {
        "salesTax": {
            "taxable": true,
            "rate": 7
        },
        "purchaseTax": {
            "taxable": true,
            "rate": 7
        },
        "returnPeriodicity": "Month"
    },
    "currency": "USD",
    "lastDayOfFiscalYear": 30,
    "shortcutList": [
        {
            "action": {
                "name": "Create Invoice",
                "description": "Create a new invoice",
                "fieldList": [
                    {
                        "name": "Customer",
                        "value": "Customer Name"
                    },
                    {
                        "name": "Amount",
                        "value": "1000"
                    }
                ]
            },
            "keyList": ["Ctrl", "I"]
        }
    ]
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
| payload | IAccountingSetting | response data                                 |

### IAccountingSetting

| name                  | type        | description                                   |
|-----------------------|-------------|-----------------------------------------------|
| id                    | number      | Primary Key                                   |
| companyId             | number      | Company ID                                    |
| companyName           | string      | Name of the company                           |
| taxSettings           | ITaxSetting | Tax settings for the company                  |
| currency              | string      | Currency code (e.g., USD, EUR)                |
| lastDayOfFiscalYear   | number      | Last day of the fiscal year                   |
| shortcutList          | IShortcut[] | List of shortcuts defined for the company     |

### ITaxSetting

| name             | type      | description                                  |
|------------------|-----------|----------------------------------------------|
| salesTax         | ITaxRate  | Sales tax settings                           |
| purchaseTax      | ITaxRate  | Purchase tax settings                        |
| returnPeriodicity| string    | Frequency of tax return (e.g., monthly)      |

### ITaxRate

| name     | type    | description                     |
|----------|---------|---------------------------------|
| taxable  | boolean | Indicates if the item is taxable|
| rate     | number  | Tax rate percentage             |

### IShortcut

| name    | type      | description                                 |
|---------|-----------|---------------------------------------------|
| action  | IAction   | The action that this shortcut performs      |
| keyList | string[]  | List of keys associated with the shortcut   |

### IAction

| name         | type      | description                                   |
|--------------|-----------|-----------------------------------------------|
| name         | string    | Name of the action                            |
| description  | string    | Description of the action                     |
| fieldList    | IField[]  | List of fields associated with the action     |

### IField

| name  | type   | description                       |
|-------|--------|-----------------------------------|
| name  | string | Name of the field                 |
| value | string | Value of the field                |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get a company accounting setting successfully",
    "payload": 
    {
        "id": 1,
        "companyId": 1,
        "companyName": "iSunFA",
        "taxSettings": {
            "salesTax": {
                "taxable": true,
                "rate": 7
            },
            "purchaseTax": {
                "taxable": true,
                "rate": 7
            },
            "returnPeriodicity": "Month"
        },
        "currency": "USD",
        "lastDayOfFiscalYear": 30,
        "shortcutList": [
            {
                "action": {
                    "name": "Create Invoice",
                    "description": "Create a new invoice",
                    "fieldList": [
                        {
                            "name": "Customer",
                            "value": "Customer Name"
                        },
                        {
                            "name": "Amount",
                            "value": "1000"
                        }
                    ]
                },
                "keyList": ["Ctrl", "I"]
            }
        ]
    },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# getAccountingAccounts

- description: get the accounting accounts of the company

## Request

### Request url

```typescript
GET /company/:companyId/accounting_setting/account
```

### Parameters

| name      | type   | description       | required | default |
| --------- | ------ | ----------------- | -------- | ------- |
| companyId | string | id of the company | true     | --      |

### Request Example

```typescript
GET /company/1/accounting_setting/account
```

## Response

### Response Parameters

| name    | type                          | description                                   |
| ------- | ----------------------------- | --------------------------------------------- |
| powerby | string                        | the version of the API                        |
| success | boolean                       | true or false                                 |
| code    | string                        | response code                                 |
| message | string                        | a message detailing the result of the request |
| payload | { code: string, name: string }[] | response data                                 |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get accounting accounts of the company successfully",
    "payload": [
        {
            "code": "1755",
            "name": "Royalty assets"
        },
        {
            "code": "1780",
            "name": "Intangible assets"
        },
        {
            "code": "1920",
            "name": "Deposit of Margin"
        },
        {
            "code": "1990",
            "name": "Other non-current assets"
        }
    ]
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# createSubAccountingAccount

- description: create a sub accounting account of the company

## Request

### Request url

```typescript
POST /company/:companyId/accounting_setting/account
```

### Parameters

| name      | type   | description       | required | default |
| --------- | ------ | ----------------- | -------- | ------- |
| companyId | string | id of the company | true     | --      |

### body

| name | type   | description       |
| ---- | ------ | ----------------- |
| code | string | code of the account |
| name | string | name of the account |

### Request Example

```typescript
POST /company/1/accounting_setting/account

const body = {
    "code": "1755",
    "name": "Sub royalty assets"
}
```

## Response

### Response Parameters

| name    | type       | description                                   |
| ------- | ---------- | --------------------------------------------- |
| powerby | string     | the version of the API                        |
| success | boolean    | true or false                                 |
| code    | string     | response code                                 |
| message | string     | a message detailing the result of the request |
| payload | subAccount | response data                                 |

#### subAccount

| name             | type   | description                                                  |
| ---------------- | ------ | ------------------------------------------------------------ |
| accountingType   | string | type of account, (e.g., Assets)                              |
| assetType        | string | category type, (e.g., Non-Current Assets)                    |
| currentAssetType | string | type of current Asset, (e.g., Consolidated financial assets) |
| code             | string | sub account Code                                             |
| name             | string | sub account name                                             |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Create a sub accounting account of the company successfully",
    "payload": 
    {
        "accountingType": "Assets",
        "assetType": "Non-Current Assets",
        "currentAssetType": "Consolidated financial assets",
        "code": "1755-01",
        "name": "Sub royalty assets"
    }
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# getOpeningBalance

- description: get the opening balance of the company

## Request

### Request url

```typescript
GET /company/:companyId/accounting_setting/opening_balance
```

### Parameters

| name      | type   | description       | required | default |
| --------- | ------ | ----------------- | -------- | ------- |
| companyId | string | id of the company | true     | --      |

### Request Example

```typescript
GET /company/1/accounting_setting/opening_balance
```

## Response

### Response Parameters

| name    | type             | description                                   |
| ------- | ---------------- | --------------------------------------------- |
| powerby | string           | the version of the API                        |
| success | boolean          | true or false                                 |
| code    | string           | response code                                 |
| message | string           | a message detailing the result of the request |
| payload | openingBalance[] | response data                                 |

#### openingBalance

| name           | type   | description                                 |
| -------------- | ------ | ------------------------------------------- |
| code           | string | code of the account                         |
| name           | string | name of the account                         |
| type           | string | type of the account, (e.g., Current assets) |
| beginningDebit | int    | beginning debit of the account              |
| openingCredit  | int    | beginning credit of the account             |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Get opening balance of the company successfully",
    "payload": [
        {
            "code": "151711",
            "name": "Consolidated financial assets",
            "type": "Current assets",
            "beginningDebit": 100,
            "openingCredit": 100
        },
        {
            "code": "175511",
            "name": "Royalty assets",
            "type": "Current assets",
            "beginningDebit": 100,
            "openingCredit": 100
        },
        {
            "code": "178911",
            "name": "Intangible assets",
            "type": "Current assets",
            "beginningDebit": 100,
            "openingCredit": 100
        },
        {
            "code": "192011",
            "name": "Deposit of Margin",
            "type": "Current assets",
            "beginningDebit": 100,
            "openingCredit": 100
        }
    ]
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# updateOpeningBalance

- description: update the opening balance of the company

## Request

### Request url

```typescript
PUT /company/:companyId/accounting_setting/opening_balance
```

### Parameters

| name      | type   | description       | required | default |
| --------- | ------ | ----------------- | -------- | ------- |
| companyId | string | id of the company | true     | --      |

### body

| name           | type   | description                                 |
| -------------- | ------ | ------------------------------------------- |
| code           | string | code of the account                         |
| type           | string | type of the account, (e.g., Current assets) |
| beginningDebit | int    | beginning debit of the account              |
| openingCredit  | int    | beginning credit of the account             |

### Request Example

```typescript
PUT /company/1/accounting_setting/opening_balance

const body = [
    {
        "code": "151711",
        "type": "Current assets",
        "beginningDebit": 200,
        "openingCredit": 200
    },
    {
        "code": "175511",
        "type": "Non-current assets",
        "beginningDebit": 200,
        "openingCredit": 200
    }
]
```

## Response

### Response Parameters

| name    | type             | description                                   |
| ------- | ---------------- | --------------------------------------------- |
| powerby | string           | the version of the API                        |
| success | boolean          | true or false                                 |
| code    | string           | response code                                 |
| message | string           | a message detailing the result of the request |
| payload | openingBalance[] | response data                                 |

#### openingBalance

| name           | type   | description                                 |
| -------------- | ------ | ------------------------------------------- |
| code           | string | code of the account                         |
| name           | string | name of the account                         |
| type           | string | type of the account, (e.g., Current assets) |
| beginningDebit | int    | beginning debit of the account              |
| openingCredit  | int    | beginning credit of the account             |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Update opening balance of the company successfully",
    "payload": [
        {
            "code": "151711",
            "name": "Consolidated financial assets",
            "type": "Current assets",
            "beginningDebit": 200,
            "openingCredit": 200
        },
        {
            "code": "175511",
            "name": "Royalty assets",
            "type": "Non-current",
            "beginningDebit": 200,
            "openingCredit": 200
        },
        {
            "code": "178911",
            "name": "Intangible assets",
            "type": "Current assets",
            "beginningDebit": 100,
            "openingCredit": 100
        },
        {
            "code": "192011",
            "name": "Deposit of Margin",
            "type": "Current assets",
            "beginningDebit": 100,
            "openingCredit": 100
        }
    ]
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# **listAllJobs**

- description: List all jobs

## **Request**

### **Request url**

```tsx
GET /job
```

### Request Query

| name        | type    | description                          | required |
| ----------- | ------- | ------------------------------------ | -------- |
| page        | number  | The page number                      | no       |
| pageSize    | number  | The number of items per page         | no       |
| sortBy      | string  | The field to sort by                 | no       |
| sortOrder   | string  | The order to sort by                 | no       |
| startDate   | number  | The start date                       | no       |
| endDate     | number  | The end date                         | no       |
| searchQuery | string  | The search query                     | no       |
| isMatched   | boolean | Whether the job is matched           | no       |

### Request Example

```typescript
GET /job?page=1&pageSize=10&sortBy=createdAt&sortOrder=desc&startDate=1630000001&endDate=1630000001&searchQuery=accounting
```

## **Response**

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | IPaginatedData<IJob[]> | response data                                 |

### IPaginatedData

| name            | type               | description                           |
| --------------- | ------------------ | ------------------------------------- |
| data            | IJob[] | The job data                      |
| page            | number             | The page number                       |
| totalPages      | number             | The total number of pages             |
| totalCount      | number             | The total number of items             |
| pageSize        | number             | The number of items per page          |
| hasNextPage     | boolean            | Indicates if there is a next page     |
| hasPreviousPage | boolean            | Indicates if there is a previous page |
| sort       | {sortBy: string, sortOrder: string}[]       | The order and field to sort by                  |

### IJob

| name | type | description |
| -------------------- | ------- | ------------------------------- |
| id | number | job ID |
| companyName | string | company name |
| companyLogo | string | company logo URL |
| issueType | string | type of job |
| publicationDate | number | publication date (timestamp) |
| estimatedWorkingHours| object | estimated working hours range |
| deadline | number | deadline (timestamp) |
| hourlyWage | number | hourly wage |
| caseDescription | string | case description |
| targetCandidates | string | target candidates description |
| remarks | string | remarks |
| applicationsCount | number | number of applications |
| isMatched | boolean | whether the job is matched |
| createdAt | number | creation time (timestamp) |
| updatedAt | number | last update time (timestamp) |

### **Response Example**

- Successful response

```tsx
{
    "powerby": "iSunFA v2.0.0+4",
    "success": true,
    "code": "200ISF0000",
    "message": "Success",
    "payload": {
        "data": [
            {
                "id": 2,
                "companyName": "B 公司",
                "companyLogo": "https://example.com/company-b-logo.png",
                "issueType": "稅務",
                "publicationDate": 1692499600,
                "estimatedWorkingHours": {
                    "start": 1693526400,
                    "end": 1698768000
                },
                "deadline": 1699920000,
                "hourlyWage": 600,
                "caseDescription": "協助處理年度稅務申報",
                "targetCandidates": "有稅務申報經驗的會計師或記帳士",
                "remarks": "需要了解最新的稅務法規",
                "applicationsCount": 3,
                "isMatched": true,
                "createdAt": 1692489600,
                "updatedAt": 1692489600
            },
            {
                "id": 1,
                "companyName": "A 公司",
                "companyLogo": "https://example.com/company-a-logo.png",
                "issueType": "記帳",
                "publicationDate": 1692489600,
                "estimatedWorkingHours": {
                    "start": 1693008000,
                    "end": 1695600000
                },
                "deadline": 1696032000,
                "hourlyWage": 500,
                "caseDescription": "上傳相關憑證，徵求記帳士開立傳票",
                "targetCandidates": "具有3年以上記帳經驗的記帳士",
                "remarks": "需要熟悉國際會計準則",
                "applicationsCount": 5,
                "isMatched": false,
                "createdAt": 1692489600,
                "updatedAt": 1692489600
            }
        ],
        "page": 1,
        "totalPages": 1,
        "totalCount": 2,
        "pageSize": 10,
        "hasNextPage": false,
        "hasPreviousPage": false,
        "sort": [
            {
                "sortBy": "publicationDate",
                "sortOrder": "desc"
            }
        ]
    }
}
```

- Failed response

```tsx
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# **getAJobById**

- description: Get details of a specific job

## **Request**

### **Request url**

```tsx
GET /job/:jobId
```

### **Parameters**

| name | type | description | required | default |
| --- | --- | --- | --- | --- |
| jobId | string | ID of the job | true | -- |

### **Request Example**

```tsx
GET /job/1
```

## **Response**

### **Response Parameters**

| name | type | description |
| --- | --- | --- |
| powerby | string | the version of the API |
| success | boolean | true or false |
| code | string | response code |
| message | string | a message detailing the result of the request |
| payload | Job | response data |

### **Job**

| name | type | description |
| -------------------- | ------- | ------------------------------- |
| id | number | job ID |
| companyName | string | company name |
| companyLogo | string | company logo URL |
| issueType | string | type of job |
| publicationDate | number | publication date (timestamp) |
| estimatedWorkingHours| object | estimated working hours range |
| deadline | number | deadline (timestamp) |
| hourlyWage | number | hourly wage |
| caseDescription | string | case description |
| targetCandidates | string | target candidates description |
| remarks | string | remarks |
| applicationsCount | number | number of applications |
| isMatched | boolean | whether the job is matched |
| createdAt | number | creation time (timestamp) |
| updatedAt | number | last update time (timestamp) |

**Response Example**

- Successful response

```tsx
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code": "200",
    "message": "Successfully retrieved job details",
    "payload": {
        "id": 1,
        "companyName": "iSunCloud",
        "companyLogo": "https://example.com/isuncloud-logo.png",
        "issueType": "Accounting",
        "publicationDate": 1706227200000,
        "estimatedWorkingHours": {
            "start": 1711584000000,
            "end": 1743120000000
        },
        "deadline": 1743120000000,
        "hourlyWage": 2500,
        "caseDescription": "This is a description of an accounting case.",
        "targetCandidates": "A bookkeeper with tax experience.",
        "remarks": "None",
        "applicationsCount": 10,
        "isMatched": false,
        "createdAt": 1706227200000,
        "updatedAt": 1706227200000
    }
}
```

- Failed response

```tsx
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# **createAnApplication**

- description: Create an application for a job

## **Request**

### **Request url**

```tsx
POST /job/:jobId/application
```

### **Parameters**

| name | type | description | required | default |
| --- | --- | --- | --- | --- |
| jobId | string | ID of the job | true | -- |

### **body**

| name | type | description |
| --- | --- | --- |
| content | string | application content |

### **Request Example**

```tsx
POST /job/1/application

const body = {
  "content": "application content",
}
```

## **Response**

### **Response Parameters**

| name | type | description |
| --- | --- | --- |
| powerby | string | the version of the API |
| success | boolean | true or false |
| code | string | response code |
| message | string | a message detailing the result of the request |
| payload | Application | response data |

### **Application**

| name | type | description |
| --- | --- | --- |
| id | number | application ID |
| bookkeeperId | number | bookkeeper's ID |
| jobId | number | job ID |
| content | string | application content |
| createdAt | number | creation time |
| updatedAt | number | last update time |

### **Response Example**

- Successful response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Application created successfully",
    "payload": 
       {
          "id": 1,
          "bookkeeperId": 1000,
          "jobId": 1,
          "content": "application content",
          "createdAt": 1630000000,
          "updatedAt": 1630000000
       }
}
```

- Failed response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# listNews

- description: list news

## Request

### Request url

```typescript
GET news
```

| name        | type    | description                          | required |
| ----------- | ------- | ------------------------------------ | -------- |
| page        | number  | The page number                      | no       |
| pageSize    | number  | The number of items per page         | no       |
| type   | string  | The type of news                    | no       |
| sortBy      | string  | The field to sort by                 | no       |
| sortOrder   | string  | The order to sort by                 | no       |
| startDate   | number  | The start date                       | no       |
| endDate     | number  | The end date                         | no       |
| searchQuery | string  | The search query                     | no       |

### Request Example

```typescript
GET news?page=1&pageSize=10&type=company&sortBy=createdAt&sortOrder=desc&startDate=1630000001&endDate=1630000001&searchQuery=apple
```

## Response

### Response Parameters

| name    | type           | description                                   |
| ------- | -------------- | --------------------------------------------- |
| powerby | string         | the version of the API                        |
| success | boolean        | true or false                                 |
| code    | string         | response code                                 |
| message | string         | a message detailing the result of the request |
| payload | IPaginatedData<INews[]> | response data                                 |

### IPaginatedData

| name            | type               | description                           |
| --------------- | ------------------ | ------------------------------------- |
| data            | INews[] | The journal data                      |
| page            | number             | The page number                       |
| totalPages      | number             | The total number of pages             |
| totalCount      | number             | The total number of items             |
| pageSize        | number             | The number of items per page          |
| hasNextPage     | boolean            | Indicates if there is a next page     |
| hasPreviousPage | boolean            | Indicates if there is a previous page |
| sort       | {sortBy: string, sortOrder: string}[]       | The order and field to sort by                  |

### INews

| name      | type   | description                                              |
| --------- | ------ | -------------------------------------------------------- |
| id        | number | news's id                                                |
| title     | string | news's title                                             |
| content   | string | news's content                                           |
| type      | string | news's type                                              |
| createdAt | number | create time                                              |
| updatedAt | number | update time                                              |
| deletedAt | number | delete time                                              |

### Response Example

- 成功的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "List news successfully",
    "payload": 
       {
          "data": [
            {
              "id": 1,
              "title": "apple",
              "content": "apple",
              "type": "company",
              "createdAt": 1630000001,
              "updatedAt": 1630000001,
              "deletedAt": null,
            }
          ],
          "page": 1,
          "totalPages": 1,
          "totalCount": 1,
          "pageSize": 10,
          "hasNextPage": false,
          "hasPreviousPage": false,
          "sort": [
            {
              "sortBy": "createdAt",
              "sortOrder": "desc"
            }
          ]
       },
}
```

- 失敗的回傳

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# listAllTrialBalance

- Description: List all trial balance items

## Request

### Request URL

```typescript
GET /company/:companyId/trial_balance
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| companyId | string | Company ID  | Yes      | --      |

### Query Parameters

| Name                | Type    | Description                           | Required | Default |
| ------------------- | ------- | ------------------------------------- | -------- | ------- |
| startDate           | number  | Start date (timestamp, seconds)       | Yes      | --      |
| endDate             | number  | End date (timestamp, seconds)         | Yes      | --      |
| page                | number  | Page number                           | No       | 1       |
| pageSize            | number  | Items per page                        | No       | infinity|

### Request Example

```typescript
GET /company/1/trial_balance?startDate=1704067200&endDate=1706745599&page=1&pageSize=10
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Trial balance data |

### Payload

| Name         | Type              | Description                |
| ------------ | ----------------- | -------------------------- |
| currencyAlias     | string            | Currency of the trial balance |
| items        | IPaginatedData<TrialBalanceItem[]> | Paginated list of trial balance items |
| total        | Total             | Total credit amount          |

### IPaginatedData

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| data            | TrialBalanceItem[]  | Trial balance item list                            |
| page            | number   | Current page number                   |
| totalPages      | number   | Total number of pages                 |
| totalCount      | number   | Total number of trial balance items                |
| pageSize        | number   | Items per page                        |
| hasNextPage     | boolean  | Whether there is a next page          |
| hasPreviousPage | boolean  | Whether there is a previous page      |
| sort            | {sortBy: string, sortOrder: string}[] | Sort method |

### TrialBalanceItem

| Name            | Type   | Description                        |
| --------------- | ------ | ---------------------------------- |
| id              | number | Account ID                         |
| no              | string | Account number                     |
| accountingTitle | string | Accounting title                   |
| beginningCreditAmount | number | Beginning credit balance           |
| beginningDebitAmount  | number | Beginning debit balance            |
| midtermCreditAmount   | number | Current period credit transactions |
| midtermDebitAmount    | number | Current period debit transactions  |
| endingCreditAmount    | number | Ending credit balance              |
| endingDebitAmount     | number | Ending debit balance               |
| createAt        | number | Creation timestamp, seconds        |
| updateAt        | number | Last update timestamp, seconds     |
| subAccounts     | TrialBalanceItem[] | List of sub-accounts   |

### Total

| Name            | Type   | Description                        |
| --------------- | ------ | ---------------------------------- |
| beginningCreditAmount | number | Beginning credit balance           |
| beginningDebitAmount  | number | Beginning debit balance            |
| midtermCreditAmount   | number | Current period credit transactions |
| midtermDebitAmount    | number | Current period debit transactions  |
| endingCreditAmount    | number | Ending credit balance              |
| endingDebitAmount     | number | Ending debit balance               |
| createAt        | number | Creation timestamp, seconds        |
| updateAt        | number | Last update timestamp, seconds     |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code": "200ISF0000",
    "message": "Success",
    "payload": {
        "currencyAlias": "TWD",
        "items": {
            "data": [
                {
                    "id": 1,
                    "no": "1141",
                    "accountingTitle": "應收帳款",
                    "beginningCreditAmount": 0,
                    "beginningDebitAmount": 1785000,
                    "midtermCreditAmount": 0,
                    "midtermDebitAmount": 1785000,
                    "endingCreditAmount": 0,
                    "endingDebitAmount": 1785000,
                    "createAt": 1704067200,
                    "updateAt": 1704067200,
                    "subAccounts": [
                        {
                            "id": 2,
                            "no": "114101",
                            "accountingTitle": "應收帳款-A公司",
                            "beginningCreditAmount": 0,
                            "beginningDebitAmount": 1785000,
                            "midtermCreditAmount": 0,
                            "midtermDebitAmount": 1785000,
                            "endingCreditAmount": 0,
                            "endingDebitAmount": 1785000,
                            "createAt": 1704067200,
                            "updateAt": 1704067200,
                            "subAccounts": []
                        }
                    ]
                },
                {
                    "id": 3,
                    "no": "1151",
                    "accountingTitle": "其他應收款",
                    "beginningCreditAmount": 0,
                    "beginningDebitAmount": 500000,
                    "midtermCreditAmount": 0,
                    "midtermDebitAmount": 500000,
                    "endingCreditAmount": 0,
                    "endingDebitAmount": 500000,
                    "createAt": 1704067200,
                    "updateAt": 1704067200,
                    "subAccounts": []
                }
            ],
            "page": 1,
            "totalPages": 1,
            "totalCount": 2,
            "pageSize": 10,
            "hasNextPage": false,
            "hasPreviousPage": false,
            "sort": [
                {
                    "sortBy": "no",
                    "sortOrder": "asc"
                }
            ]
        },
        "total": {
            "beginningCreditAmount": 0,
            "beginningDebitAmount": 2285000,
            "midtermCreditAmount": 0,
            "midtermDebitAmount": 2285000,
            "endingCreditAmount": 0,
            "endingDebitAmount": 2285000,
            "createAt": 1704067200,
            "updateAt": 1704067200
        }
    }
}
```

- Failed response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code": "405ISF0000",
    "message": "Method not allowed",
    "payload": {}
}
```

# listLedger

- Description: List ledger details for a specific accounting account range

## Request

### Request URL

```typescript
GET /company/:companyId/ledger
```

### Parameters

| Name      | Type   | Description | Required | Default |
| --------- | ------ | ----------- | -------- | ------- |
| companyId | string | Company ID  | Yes      | --      |

### Query Parameters

| Name           | Type    | Description                                              | Required | Default |
| -------------- | ------- | -------------------------------------------------------- | -------- | ------- |
| startDate      | number  | Start date (timestamp, seconds)                          | Yes      | --      |
| endDate        | number  | End date (timestamp, seconds)                            | Yes      | --      |
| startAccountNo | string  | Starting account number                                  | No       | --      |
| endAccountNo   | string  | Ending account number                                    | No       | --      |
| labelType      | string  | Label type (general/detailed/all)                        | No       | general |
| page           | number  | Page number                                              | No       | 1       |
| pageSize       | number  | Items per page                                           | No       | infinity|

### Request Example

```typescript
GET /company/1/ledger?startDate=1706745600&endDate=1707350399&startAccountNo=1141&endAccountNo=1142&labelType=general&page=1&pageSize=10
```

## Response

### Response Parameters

| Name    | Type    | Description       |
| ------- | ------- | ----------------- |
| powerby | string  | API version       |
| success | boolean | Success status    |
| code    | string  | Response code     |
| message | string  | Response message  |
| payload | object  | Ledger data       |

### Payload

| Name        | Type          | Description           |
| ----------- | ------------- | --------------------- |
| currencyAlias    | string        | Currency              |
| items       | IPaginatedData<LedgerItem[]>  | Paginated list of ledger items  |
| totalDebitAmount  | number        | Total debit amount    |
| totalCreditAmount | number        | Total credit amount   |

### IPaginatedData

| Name            | Type     | Description                           |
| --------------- | -------- | ------------------------------------- |
| data            | LedgerItem[]  | Ledger item list                            |
| page            | number   | Current page number                   |
| totalPages      | number   | Total number of pages                 |
| totalCount      | number   | Total number of ledger items                |
| pageSize        | number   | Items per page                        |
| hasNextPage     | boolean  | Whether there is a next page          |
| hasPreviousPage | boolean  | Whether there is a previous page      |
| sort            | {sortBy: string, sortOrder: string}[] | Sort method |

### LedgerItem

| Name            | Type   | Description        |
| --------------- | ------ | ------------------ |
| id              | number | Ledger item ID     |
| voucherDate     | number | Voucher date, timestamp, seconds |
| no              | string | Account number     |
| accountingTitle | string | Accounting title   |
| voucherNumber   | string | Voucher number     |
| particulars     | string | Details            |
| debitAmount     | number | Debit amount       |
| creditAmount    | number | Credit amount      |
| balance         | number | Balance            |
| createAt        | number | Creation timestamp, seconds |
| updateAt        | number | Last update timestamp, seconds |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code": "200ISF0000",
    "message": "Success",
    "payload": {
        "currencyAlias": "TWD",
        "items": {
            "data": [
                {
                    "voucherDate": 1706745600,
                    "no": "1141",
                    "accountingTitle": "Accounts receivable",
                    "voucherNumber": "ZV2024-001",
                    "particulars": "Equipment purchase",
                    "debitAmount": 300000,
                    "creditAmount": 0,
                    "balance": 420000
                },
                {
                    "voucherDate": 1706745600,
                    "no": "1142",
                    "accountingTitle": "Notes receivable",
                    "voucherNumber": "ZV2024-002",
                    "particulars": "Invoice issued",
                    "debitAmount": 500000,
                    "creditAmount": 0,
                    "balance": 500000
                },
                // ... more ledger items
            ],
            "page": 1,
            "totalPages": 1,
            "totalCount": 2,
            "pageSize": 10,
            "hasNextPage": false,
            "hasPreviousPage": false,
            "sort": [
                {
                    "sortBy": "voucherDate",
                    "sortOrder": "asc"
                }
            ]
        },
        "totalDebitAmount": 2300000,
        "totalCreditAmount": 1300000
    }
}
```

- Failed response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code": "405ISF0000",
    "message": "Method not allowed",
    "payload": {}
}
```

# listAllAssets

- description: List all assets

## Request

### Request url

```typescript
GET /company/:companyId/asset
```

### Parameters

| name      | type   | description | required | default |
| --------- | ------ | ----------- | -------- | ------- |
| companyId | string | Company ID  | yes     | --      |

### Query

| name       | type   | description                                | required | default |
| ---------- | ------ | ------------------------------------------ | -------- | ------- |
| page       | number | Page number                                | no    | 1       |
| pageSize   | number | Items per page                             | no    | 10      |
| type       | string | Asset type                                 | no    | --      |
| status     | string | Asset status                               | no    | --      |
| startDate  | number | Start of time range (timestamp, seconds)   | no    | --      |
| endDate    | number | End of time range (timestamp, seconds)     | no    | --      |
| searchQuery | string | Search keyword                             | no    | --      |

### Request Example

```typescript
GET /company/1/asset?page=1&pageSize=10&type=equipment&status=normal&startDate=1672531200&endDate=1704067199&searchQuery=computer
```

## Response

### Response Parameters

| name    | type    | description        |
| ------- | ------- | ------------------ |
| powerby | string  | API version        |
| success | boolean | Success status     |
| code    | string  | Response code      |
| message | string  | Response message   |
| payload | IPaginatedData<IAssetItem[]> | Data containing asset list |

### IPaginatedData

| name            | type     | description                           |
| --------------- | -------- | ------------------------------------- |
| data            | Asset[]  | Asset list                            |
| page            | number   | Current page number                   |
| totalPages      | number   | Total number of pages                 |
| totalCount      | number   | Total number of items                |
| pageSize        | number   | Items per page                        |
| hasNextPage     | boolean  | Whether there is a next page          |
| hasPreviousPage | boolean  | Whether there is a previous page      |
| sort            | {sortBy: string, sortOrder: string}[] | Sort method |

### IAssetItem

| name | type | description |
| ---------------------- | ------ | ------------------------------ |
| id | number | Asset ID |
| currencyAlias | string | Currency |
| acquisitionDate | number | Acquisition date (timestamp, seconds) |
| assetType | string | Asset type |
| assetNumber | string | Asset number |
| assetName | string | Asset name |
| purchasePrice | number | Purchase price |
| accumulatedDepreciation| number | Accumulated depreciation |
| residualValue | number | Residual value |
| remainingLife | number | Remaining useful life (timestamp, seconds) |
| assetStatus | string | Asset status |
| createdAt | number | Creation time (timestamp, seconds) |
| updatedAt | number | Update time (timestamp, seconds) |
| deletedAt | number | Deletion time (timestamp, seconds) |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code": "200ISF0000",
    "message": "Success",
    "payload": {
        "data": [
            {
                "id": 1,
                "currencyAlias": "TWD",
                "acquisitionDate": 1632511200,
                "assetType": "123 Machinery",
                "assetNumber": "A-000010",
                "assetName": "MackBook",
                "purchasePrice": 100000,
                "accumulatedDepreciation": 5000,
                "residualValue": 5000,
                "remainingLife": 61580800,
                "assetStatus": "normal",
                "createdAt": 1632511200,
                "updatedAt": 1632511200,
                "deletedAt": null
            },
            // ... 
        ],
        "page": 1,
        "totalPages": 10,
        "totalCount": 100,
        "pageSize": 10,
        "hasNextPage": true,
        "hasPreviousPage": false,
        "sort": [
            {
                "sortBy": "acquisitionDate",
                "sortOrder": "desc"
            }
        ]
    }
}
```

- Failed response

```tsx
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# getAssetById

- description: Get details of a single asset

## Request

### Request url

```typescript
GET /company/:companyId/asset/:assetId
```

### Parameters

| name      | type   | description | required | default |
| --------- | ------ | ----------- | -------- | ------- |
| companyId | string | Company ID  | yes     | --      |
| assetId   | string | Asset ID    | yes     | --      |

### Request Example

```typescript
GET /company/1/asset/1
```

## Response

### Response Parameters

| name    | type    | description             |
| ------- | ------- | ----------------------- |
| powerby | string  | API version             |
| success | boolean | Success status          |
| code    | string  | Response code           |
| message | string  | Response message        |
| payload | Asset   | Asset details data      |

#### IAssetDetails

| name                | type   | description                        |
| ------------------- | ------ | ---------------------------------- |
| id | number | Asset ID |
| acquisitionDate | number | Acquisition date (timestamp, seconds) |
| assetType | string | Asset type |
| assetNumber | string | Asset number |
| assetName | string | Asset name |
| purchasePrice | number | Purchase price |
| accumulatedDepreciation| number | Accumulated depreciation |
| residualValue | number | Residual value |
| remainingLife | number | Remaining useful life (timestamp, seconds) |
| assetStatus | string | Asset status |
| currencyAlias | string | Currency |
| depreciationStart   | number | Depreciation start time, timestamp in seconds |
| depreciationMethod  | string | Depreciation method |
| usefulLife | number | Useful life (timestamp, seconds) |
| relatedVouchers | IRelatedVoucher[] | Related vouchers |
| note | string | Remarks |
| createdAt | number | Creation time (timestamp, seconds) |
| updatedAt | number | Update time (timestamp, seconds) |
| deletedAt | number | Deletion time (timestamp, seconds) |

### IRelatedVoucher

| name | type | description |
| ---------------------- | ------ | ------------------------------ |
| id | number | Voucher ID |
| number | string | Voucher number |


### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code": "200ISF0000",
    "message": "Successfully retrieved asset details",
    "payload": {
        "id": 1,
        "acquisitionDate": 1234567890,
        "assetType": "Equipment",
        "assetNumber": "EQ-001",
        "assetName": "Office Computer",
        "purchasePrice": 50000,
        "accumulatedDepreciation": 10000,
        "residualValue": 40000,
        "remainingLife": 1560000,
        "assetStatus": "normal",
        "currencyAlias": "TWD",
        "depreciationStart": 1234567890,
        "depreciationMethod": "straight-line",
        "usefulLife": 6000000,
        "relatedVouchers": [
            {"id": 101, "number": "V-2023-001"},
            {"id": 102, "number": "V-2023-002"}
        ],
        "note": "Main office computer",
        "createdAt": 1234567000,
        "updatedAt": 1234568000,
        "deletedAt": null
    }
}
```

- Failed response

```tsx
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# createAsset

- description: Create a new asset

## Request

### Request url

```typescript
POST /company/:companyId/asset
```

### Parameters

| name      | type   | description | required | default |
| --------- | ------ | ----------- | -------- | ------- |
| companyId | string | Company ID  | yes     | --      |

### Body

| name               | type   | description          | required |
| ------------------ | ------ | -------------------- | -------- |
| name               | string | Name                 | yes     |
| assetNumber     | string | Property number      | yes     |
| accountingSubject  | string | Accounting subject   | yes     |
| acquireDate        | string | Acquisition time, timestamp in seconds | yes     |
| depreciationStart  | string | Depreciation start time, timestamp in seconds | yes  |
| depreciationMethod | string | Depreciation method  | yes     |
| usefulLife           | number | Useful life (months) | yes     |
| purchasePrice      | number | Purchase price       | yes     |
| currencyAlias           | string | Currency             | yes     |
| note               | string | Remarks              | no    |

### Request Example

```typescript
POST /company/1/asset

const body = {
    "name": "New Office Laptop",
    "assetNumber": "EQ-002",
    "accountingSubject": "Equipment",
    "acquireDate": 1234567890,
    "depreciationStart": 1234567890,
    "depreciationMethod": "straight-line",
    "usefulLife": 36000,
    "purchasePrice": 30000,
    "currencyAlias": "TWD",
    "note": "Laptop for new employee"
}
```

## Response

### Response Parameters

| name    | type    | description              |
| ------- | ------- | ------------------------ |
| powerby | string  | API version              |
| success | boolean | Success status           |
| code    | string  | Response code            |
| message | string  | Response message         |
| payload | Asset   | Newly created asset data |

#### Asset

| name                | type   | description                        |
| ------------------- | ------ | ---------------------------------- |
| id                  | number | Asset ID                           |
| name                | string | Name                               |
| assetNumber      | string | Property number                    |
| accountingSubject   | string | Accounting subject                 |
| acquireDate         | number | Acquisition time, timestamp in seconds |
| depreciationStart   | number | Depreciation start time, timestamp in seconds |
| depreciationMethod  | string | Depreciation method                |
| usefulLife            | number | Useful life, timestamp in seconds  |
| purchasePrice       | number | Purchase price                     |
| currencyAlias            | string | Currency                           |
| accumulatedDepreciation     | number | Accumulated depreciation   |
| residualValue       | number | Residual value                     |
| remainingLife     | number | Remaining useful life, timestamp in seconds |
| note                | string | Remarks                            |
| relatedVouchers     | array  | Related vouchers                   |
| status              | string | Status                             |
| createdAt           | number | Creation time, timestamp in seconds |
| updatedAt           | number | Update time, timestamp in seconds  |
| deletedAt           | number | Deletion time, timestamp in seconds |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code": "200",
    "message": "Asset created successfully",
    "payload": {
        "id": 2,
        "name": "New Office Laptop",
        "assetNumber": "EQ-002",
        "accountingSubject": "Equipment",
        "acquireDate": 1234567890,
        "depreciationStart": 1234567890,
        "depreciationMethod": "straight-line",
        "usefulLife": 36000,
        "purchasePrice": 30000,
        "currencyAlias": "TWD",
        "accumulatedDepreciation": 0,
        "residualValue": 30000,
        "remainingLife": 36,
        "note": "Laptop for new employee",
        "relatedVouchers": [],
        "status": "normal",
        "createdAt": 1234567000,
        "updatedAt": 1234568000,
        "deletedAt": null
    }
}
```

- Failed response

```tsx
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# updateAsset

- description: Update asset information

## Request

### Request url

```typescript
PUT /company/:companyId/asset/:assetId
```

### Parameters

| name      | type   | description | required | default |
| --------- | ------ | ----------- | -------- | ------- |
| companyId | string | Company ID  | yes     | --      |
| assetId   | string | Asset ID    | yes     | --      |

### Body

| name               | type   | description          | required |
| ------------------ | ------ | -------------------- | -------- |
| name               | string | Name                 | yes     |
| assetNumber     | string | Property number      | yes     |
| accountingSubject  | string | Accounting subject   | yes     |
| acquireDate        | string | Acquisition time, timestamp in seconds | yes     |
| depreciationStart  | string | Depreciation start time, timestamp in seconds | yes  |
| depreciationMethod | string | Depreciation method  | yes     |
| usefulLife           | number | Useful life (timestamp, seconds) | yes     |
| purchasePrice      | number | Purchase price       | yes     |
| currencyAlias           | string | Currency             | yes     |
| note               | string | Remarks              | no    |

### Request Example

```typescript
PUT /company/1/asset/2

const body = {
    "note": "Updated: Laptop for marketing team",
    "status": "missing"
}
```

## Response

### Response Parameters

| name    | type    | description        |
| ------- | ------- | ------------------ |
| powerby | string  | API version        |
| success | boolean | Success status     |
| code    | string  | Response code      |
| message | string  | Response message   |
| payload | Asset   | Updated asset data |

#### Asset

| name                | type   | description                        |
| ------------------- | ------ | ---------------------------------- |
| id                  | number | Asset ID                           |
| name                | string | Name                               |
| assetNumber      | string | Property number                    |
| accountingSubject   | string | Accounting subject                 |
| acquireDate         | number | Acquisition time, timestamp in seconds |
| depreciationStart   | number | Depreciation start time, timestamp in seconds |
| depreciationMethod  | string | Depreciation method                |
| usefulLife            | number | Useful life, timestamp in seconds  |
| purchasePrice       | number | Purchase price                     |
| currencyAlias            | string | Currency                           |
| accumulatedDepreciation     | number | Accumulated depreciation   |
| residualValue       | number | Residual value                     |
| remainingLife     | number | Remaining useful life, timestamp in seconds |
| note                | string | Remarks                            |
| relatedVouchers     | array  | Related vouchers                   |
| status              | string | Status                             |
| createdAt           | number | Creation time, timestamp in seconds |
| updatedAt           | number | Update time, timestamp in seconds  |
| deletedAt           | number | Deletion time, timestamp in seconds |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code": "200",
    "message": "Asset updated successfully",
    "payload": {
        "id": 2,
        "name": "New Office Laptop",
        "assetNumber": "EQ-002",
        "accountingSubject": "Equipment",
        "acquireDate": 1234567890,
        "depreciationStart": 1234567890,
        "depreciationMethod": "straight-line",
        "usefulLife": 36000,
        "purchasePrice": 30000,
        "currencyAlias": "TWD",
        "accumulatedDepreciation": 0,
        "residualValue": 30000,
        "remainingLife": 36,
        "note": "Updated: Laptop for marketing team",
        "relatedVouchers": [],
        "status": "missing",
        "createdAt": 1234567000,
        "updatedAt": 1234568000,
        "deletedAt": null
    }
}
```

- Failed response

```tsx
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```

# deleteAsset

- description: Soft delete an asset

## Request

### Request url

```typescript
DELETE /company/:companyId/asset/:assetId
```

### Parameters

| name      | type   | description | required | default |
| --------- | ------ | ----------- | -------- | ------- |
| companyId | string | Company ID  | yes     | --      |
| assetId   | string | Asset ID    | yes     | --      |

### Request Example

```typescript
DELETE /company/1/asset/2
```

## Response

### Response Parameters

| name    | type    | description      |
| ------- | ------- | ---------------- |
| powerby | string  | API version      |
| success | boolean | Success status   |
| code    | string  | Response code    |
| message | string  | Response message |
| payload | Asset   | Asset details data      |

#### Asset

| name                | type   | description                        |
| ------------------- | ------ | ---------------------------------- |
| id                  | number | Asset ID                           |
| name                | string | Name                               |
| assetNumber      | string | Property number                    |
| accountingSubject   | string | Accounting subject                 |
| acquireDate         | number | Acquisition time, timestamp in seconds |
| depreciationStart   | number | Depreciation start time, timestamp in seconds |
| depreciationMethod  | string | Depreciation method                |
| usefulLife            | number | Useful life, timestamp in seconds  |
| purchasePrice       | number | Purchase price                     |
| currencyAlias            | string | Currency                           |
| accumulatedDepreciation     | number | Accumulated depreciation   |
| residualValue       | number | Residual value                     |
| remainingLife     | number | Remaining useful life, timestamp in seconds |
| note                | string | Remarks                            |
| relatedVouchers     | array  | Related vouchers                   |
| status              | string | Status                             |
| createdAt      | number | Creation time (timestamp, seconds) |
| updatedAt      | number | Update time (timestamp, seconds) |
| deletedAt      | number | Deletion time (timestamp, seconds) |

### Response Example

- Successful response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code": "200",
    "message": "Asset deleted successfully",
    "payload": {
        "id": 2,
        "name": "New Office Laptop",
        "assetNumber": "EQ-002",
        "accountingSubject": "Equipment",
        "acquireDate": 1234567890,
        "depreciationStart": 1234567890,
        "depreciationMethod": "straight-line",
        "usefulLife": 36000,
        "purchasePrice": 30000,
        "currencyAlias": "TWD",
        "accumulatedDepreciation": 0,
        "residualValue": 30000,
        "remainingLife": 36,
        "note": "Laptop for new employee",
        "relatedVouchers": [],
        "status": "normal",
        "createdAt": 1234567000,
        "updatedAt": 1234568000,
        "deletedAt": 2233448564
    }
}
```

- Failed response

```tsx
{
    "powerby": "iSunFA v2.0.0+1",
    "success": false,
    "code":  "405",
    "message": "Method not allowed",
    "payload": {}
}
```
# GET ALL Voucher
- Description: Get all voucher

## Request

### Request url
```
GET /company/voucher
```

### Session
Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Query

| name        | type                                                   | description                                                                                                                            | required | Default   |
| ----------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- | -------- | --------- |
| strategy    | "upcoming" \| "uploaded" \| "payment" \| "receiving"   | implement different types of voucher to get ("ledger" is not in here)                                                                  | true     | -         |
| canBeEdit   | boolean \| undefined                                   | get voucher that can be edit or not, get all if undefined                                                                              | no       | undefined |
| page        | number                                                 | The page number                                                                                                                        | no       | 1         |
| pageSize    | number                                                 | how many items in one page                                                                                                             | no       | 10        |
| type        | string (payment \| transfer \| receiving) \| undefined | get what "type" of voucher it is, get all if undefined                                                                                 | no       | undefined |
| sortBy      | string \| undefined                                    | which column to sort by (ex: "voucherDate", "period", "credit", "debit"),  will use sum of line items when sort by "credit" or "debit" | no       | undefined |
| sortOrder   | string ("asc"/"desc")                                  | The order to sort by                                                                                                                   | no       | undefined |
| startDate   | integer(timestamp in second)                           | item include and after `startDate`, default is 0                                                                                       | no       |           |
| endDate     | integer(timestamp in second)                           | item include and before `startDate`, default is infinity                                                                               | no       |           |
| searchQuery | string                                                 | this field is to search name                                                                                                           | no       |           |

## Resonse

### Response Parameter

To be continue

### Response Example


```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": {
    	"page": 1, // current page
    	"totalUnRead": 99,
	    "totalPages": 3,
	    "totalCount": 30,
	    "pageSize": 10,
	    "hasNextPage": true,
	    "hasPreviousPage": true,
	    "sort": [
		    {
			    "sortBy": "createAt",
			    "sortOrder": "desc"
		    }
	    ],
	    "data": [
{
  "id": 1001,
  "eventId": null,
  "status": "uploaded", // "uploaded" or "upcoming"
  "canBeEdit": true, // true or false
  "voucherNo": "240417-001",
  "voucherDate": 1000000,
  "type": "payment", // or transfer or receiving
  "note": "This is a note",
  "createAt": 1000000,
  "updateAt": 1000000,
  "deletedAt": null, // if have Number then it is deleted
  "reverseAt": 1727317, // if have Number then it is reversed
  "certificates": [
    {
      "id": 1,
      "inputOrOutput": "input",
      "certificateDate": 10000001,
      "certificateNo": "AB-12345678",
      "currencyAlias": "TWD",
      "priceBeforeTax": 4000,
      "taxRatio": 5,
      "taxPrice": 200,
      "totalPrice": 4200,
      "counterPartyId": 1,
      "invoiceType": "triplicate_uniform_invoice",
      "deductible": true,
      "connectToId": null,
      "name": "invoice001.jpg",
      "url": "/api/v2/certificate/1",
      "type": "invoice",
      "connectToType": "voucher",
      "mimeTYpe": "image/jpeg",
      "size": "3.0 MB",
      "uploadProgress": 50,
      "aiResultId": "douhvjax_-1",
      "aiStatus": "success",
      "createAt": 10000000,
      "updateAt": 10000000
    }
  ],
  "reverseVoucherIds": [
    // 或是完整的voucher?
    {
      "id": 1111,
      "voucherNo": "240817-001"
    },
    {
      "id": 1112,
      "voucherNo": "240817-002"
    }
  ],
  "issuer": {
    // IUser
    "id": 1001,
    "name": "Murky",
    "fullName": "Tiny Murky",
    "email": "fakeemail@cool.com",
    "phone": "1234567890",
    "imageId": "/api/v2/image/1001.jpg",
    "agreementList": ["agreement1", "agreement2"],
    "createdAt": 1000000,
    "updatedAt": 1000000
  },
  "counterParty": {
    // ICustomerVendor
    "id": 1001,
    "companyId": 1001,
    "name": "Cool LLC",
    "taxId": "12345678",
    "type": "customer",
    "note": "This is a note",
    "createdAt": 1000000,
    "updatedAt": 1000000
  },
  "payableInfo": {
    // payableInfo 如果存在，那麼receivingInfo就會都是0
    "total": 1000,
    "alreadyHappened": 400,
    "remain": 600
  },
  "receivingInfo": {
    "total": 1000,
    "alreadyHappened": 400,
    "remain": 600
  },
  "recurringInfo": {
    "type": "month", // or year or week or atOnce
    "startDate": 1000000,
    "endDate": 1000100,
    "daysOfWeek": [0, 1, 2], // 這邊是示範，如果type是week, 這個array才有東西, 0 = Sunday, 1 = Monday, 2 = Tuesday, 3 = Wednesday, 4 = Thursday, 5 = Friday, 6 = Saturday
    "daysOfMonth": [1, 15, 30], // 這邊是示範，如果type是month, 這個array才有東西
    "daysOfYears": [
      {
        "month": 1,
        "day": 1
      },
      {
        "month": 12,
        "day": 25
      }
    ] // 這邊是示範，如果type是year, 這個array才有東西
  },
  "assets": [
    // IAssetItem
    {
      "id": 1,
      "acquisitionDate": 1632511200,
      "assetType": "123 Machinery",
      "assetNumber": "A000010",
      "assetName": "MackBook",
      "purchasePrice": 100000,
      "accumulatedDepreciation": 5000,
      "residualValue": 5000,
      "remainingTimestamp": 1761580800,
      "assetStatus": "normal" //AssetStatus.NORMAL,
    }
  ],
  "lineItemsInfo": {
    "sum": {
      "debit": true,
      "amount": 1000
    },
    "lineItems": [
      {
        "id": 1001,
        "amount": 1000,
        "description": "This is a description",
        "debit": true,
        "account": {
          "id": 1001,
          "companyId": 1001,
          "system": "IFRS",
          "type": "Asset",
          "debit": true,
          "liquidity": true,
          "code": "1001",
          "name": "Cash",
          "forUser": true,
          "parentCode": "1000",
          "rootCode": "1000",
          "createdAt": 1000000,
          "updatedAt": 1000000,
          "level": 1,
          "deletedAt": null
        },
        "voucherId": 1001,
        "createdAt": 1000000,
        "updatedAt": 1000000,
        "deletedAt": null
      },
      {
        "id": 1002,
        "amount": 1001,
        "description": "This is a description",
        "debit": false,
        "account": {
          "id": 1002,
          "companyId": 1001,
          "system": "IFRS",
          "type": "Asset",
          "debit": true,
          "liquidity": true,
          "code": "1002",
          "name": "Accounts Receivable",
          "forUser": true,
          "parentCode": "1000",
          "rootCode": "1000",
          "createdAt": 1000000,
          "updatedAt": 1000000,
          "level": 1,
          "deletedAt": null
        },
        "voucherId": 1001,
        "createdAt": 1000000,
        "updatedAt": 1000000,
        "deletedAt": null
      }
    ]
  }
}
	    ],

    }
}
```

# GET One Voucher

## Request

### Request usrl
```
GET /company/voucher/[voucherId]
```

### Session
Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Parameter

| name      | type   | description               | required |
| --------- | ------ | ------------------------- | -------- |
| voucherId | number | The id of certain voucher | Yes      |

## Resonse

### Response Parameter

To be continue

### Response Example
```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": {
  "id": 1001,
  "eventId": null, // will be null if not recurring, integer if recurring
  "hasReaded": true, 
  "status": "uploaded", // "uploaded" or "upcoming"
  "canBeEdit": true, // true or false
  "voucherNo": "240417-001",
  "voucherDate": 1000000,
  "type": "payment", // or transfer or receiving
  "note": "This is a note",
  "createAt": 1000000,
  "updateAt": 1000000,
  "deletedAt": null, // if have Number then it is deleted
  "reverseAt": 1727317, // if have Number then it is reversed
  "certificates": [
    {
      "id": 1,
      "inputOrOutput": "input",
      "certificateDate": 10000001,
      "certificateNo": "AB-12345678",
      "currencyAlias": "TWD",
      "priceBeforeTax": 4000,
      "taxRatio": 5,
      "taxPrice": 200,
      "totalPrice": 4200,
      "counterPartyId": 1,
      "invoiceType": "triplicate_uniform_invoice",
      "deductible": true,
      "connectToId": null,
      "name": "invoice001.jpg",
      "url": "/api/v2/certificate/1",
      "type": "invoice",
      "connectToType": "voucher",
      "mimeTYpe": "image/jpeg",
      "size": "3.0 MB",
      "uploadProgress": 50,
      "aiResultId": "douhvjax_-1",
      "aiStatus": "success",
      "createAt": 10000000,
      "updateAt": 10000000
    }
  ],
  "reverseVoucherIds": [
    // 或是完整的voucher?
    {
      "id": 1111,
      "voucherNo": "240817-001"
    },
    {
      "id": 1112,
      "voucherNo": "240817-002"
    }
  ],
  "issuer": {
    // IUser
    "id": 1001,
    "name": "Murky",
    "fullName": "Tiny Murky",
    "email": "fakeemail@cool.com",
    "phone": "1234567890",
    "imageId": "/api/v2/image/1001.jpg",
    "agreementList": ["agreement1", "agreement2"],
    "createdAt": 1000000,
    "updatedAt": 1000000
  },
  "counterParty": {
    // ICustomerVendor
    "id": 1001,
    "companyId": 1001,
    "name": "Cool LLC",
    "taxId": "12345678",
    "type": "customer",
    "note": "This is a note",
    "createdAt": 1000000,
    "updatedAt": 1000000
  },
  "payableInfo": {
    // payableInfo 如果存在，那麼receivingInfo就會都是0
    "total": 1000,
    "alreadyHappened": 400,
    "remain": 600
  },
  "receivingInfo": {
    "total": 1000,
    "alreadyHappened": 400,
    "remain": 600
  },
  "recurringInfo": {
    "type": "month", // or year or week or atOnce
    "startDate": 1000000,
    "endDate": 1000100,
    "daysOfWeek": [0, 1, 2], // 這邊是示範，如果type是week, 這個array才有東西, 0 = Sunday, 1 = Monday, 2 = Tuesday, 3 = Wednesday, 4 = Thursday, 5 = Friday, 6 = Saturday
    "daysOfMonth": [1, 15, 30], // 這邊是示範，如果type是month, 這個array才有東西
    "daysOfYears": [
      {
        "month": 1,
        "day": 1
      },
      {
        "month": 12,
        "day": 25
      }
    ] // 這邊是示範，如果type是year, 這個array才有東西
  },
  "assets": [
    // IAssetItem
    {
      "id": 1,
      "acquisitionDate": 1632511200,
      "assetType": "123 Machinery",
      "assetNumber": "A000010",
      "assetName": "MackBook",
      "purchasePrice": 100000,
      "accumulatedDepreciation": 5000,
      "residualValue": 5000,
      "remainingTimestamp": 1761580800,
      "assetStatus": "normal" //AssetStatus.NORMAL,
    }
  ],
  "lineItemsInfo": {
    "sum": {
      "debit": true,
      "amount": 1000
    },
    "lineItems": [
      {
        "id": 1001,
        "amount": 1000,
        "description": "This is a description",
        "debit": true,
        "account": {
          "id": 1001,
          "companyId": 1001,
          "system": "IFRS",
          "type": "Asset",
          "debit": true,
          "liquidity": true,
          "code": "1001",
          "name": "Cash",
          "forUser": true,
          "parentCode": "1000",
          "rootCode": "1000",
          "createdAt": 1000000,
          "updatedAt": 1000000,
          "level": 1,
          "deletedAt": null
        },
        "voucherId": 1001,
        "createdAt": 1000000,
        "updatedAt": 1000000,
        "deletedAt": null
      },
      {
        "id": 1002,
        "amount": 1001,
        "description": "This is a description",
        "debit": false,
        "account": {
          "id": 1002,
          "companyId": 1001,
          "system": "IFRS",
          "type": "Asset",
          "debit": true,
          "liquidity": true,
          "code": "1002",
          "name": "Accounts Receivable",
          "forUser": true,
          "parentCode": "1000",
          "rootCode": "1000",
          "createdAt": 1000000,
          "updatedAt": 1000000,
          "level": 1,
          "deletedAt": null
        },
        "voucherId": 1001,
        "createdAt": 1000000,
        "updatedAt": 1000000,
        "deletedAt": null
      }
    ]
  }
}
}
```

# POST check already Read voucher
- Description: when enter list voucher, all voucher on that page will be consider readed
## Request

### Request usrl
```
POST /company/voucher/readed
```

### Session
Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |
### Body
| name       | type        | description                                       |
| ---------- | ----------- | ------------------------------------------------- |
| voucherIds | Integer\[\] | the vouchers that want to be updated to read:true |
```json
{
  "voucherIds": [
	  1,
	  2,
	  3
  ]
}
```

## Response

```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": "Success",
}
```


# Post Voucher
- Description:Post one voucher, if posting "recurring" event, it will create all the voucher in upcoming

### Request url
```
POST /company/voucher
```

### Session
Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Body

| name            | type                                   | description                                                                                   | default            | required                         |
| --------------- | -------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------ | -------------------------------- |
| certificateIds  | integer\[\]                            | certificate connect to  this voucher                                                          | \[\] (empty array) | true(but can be empty array)     |
| voucherDate     | integer                                | voucher occur day in second                                                                   | -                  | true                             |
| type            | "payment" \| "receiving" \| "transfer" | voucher type                                                                                  | -                  | true                             |
| note            | string                                 | note on voucher, can be empty string                                                          | -                  | true                             |
| counterPartyId  | integer                                | id of counterPartyId, id should come from `ICustomerVendor`                                   | -                  | true                             |
| lineItems       | lineItem\[\]                           | lineItems of voucher, need to make sure tax is same as  certificate and credit debit is equal | -                  | true, empty array is not allowed |
| recurringInfo   | recurringInfo \| undefined             | if is recurring entry, then add this object, if not please use undefined                      | undefined          | false                            |
| assetIds        | integer\[\]                            | asset to be connect to, empty array if not to connect                                         | -                  | true                             |
| reverseVouchers | reverseVoucher \[\]                    | empty array if not used                                                                       | -                  |                                  |

> lineItems

| name        | type    | description                          | default | required                  |
| ----------- | ------- | ------------------------------------ | ------- | ------------------------- |
| accoutId    | integer | id of account                        | -       | true                      |
| description | string  | custom description for user to input | -       | true(can be empty string) |
| debit       | boolean | is it credit or debit                | -       | true                      |
| amount      | number  | how much is this                     | -       | true                      |
> recurringInfo

| name        | type                               | description                                                                    | default | required |
| ----------- | ---------------------------------- | ------------------------------------------------------------------------------ | ------- | -------- |
| type        | "week", "month", "year"            | which type of frequency to be repeat                                           | -       | true     |
| startDate   | number                             | start date in second                                                           | -       | true     |
| endDate     | number                             | end date in second                                                             | -       | true     |
| daysOfWeek  | integer\[\]                        | date of week to be repeat, if not repeat by week, use empty array, 0 be sunday | -       | true     |
| daysOfMonth | integer\[\]                        | day of month to be repeat, if not repeat by month, use empty array             | -       | true     |
| daysOfYears | {"month": integer, "day": integer} | day of year to be repeat, if not repeat by year, use empty array               | -       | true     |
> reversedVoucher

| name      | type    | description                  | default | required |
| --------- | ------- | ---------------------------- | ------- | -------- |
| voucherId | integer | which voucher to be reversed | -       | true     |
| amount    | number  | how much is for amount       | -       | true     |


```json
{
	"certificateIds": [1001, 1002],
	"voucherDate": 10000000,
	"type": "payment",
	"note": "this is note",
	"counterPartyId": 1001
	"lineItems": [
		{"accoutId": 1001,
		"description": "this is for Particulars",
		"debit": true,
		"amount": 1000},
		{"accoutId": 1002,
		"description": "this is for Particulars",
		"debit": false,
		"amount": 1000},
	],
	"recurringEntry": { // undefined if not used
	    "type": "month", // or year or week or atOnce
	    "startDate": 1000000,
	    "endDate": 1000100,
	    "daysOfWeek": [0, 1, 2], // 這邊是示範，如果type是week, 這個array才有東西, 0 = Sunday, 1 = Monday, 2 = Tuesday, 3 = Wednesday, 4 = Thursday, 5 = Friday, 6 = Saturday
	    "daysOfMonth": [1, 15, 30], // 這邊是示範，如果type是month, 這個array才有東西
	    "daysOfYears": [
	        {
		        "month": 1,
		        "day": 1
	        },
		    {
		        "month": 12,
		        "day": 25
		    }
		] // 這邊是示範，如果type是year, 這個array才有東西
    },
    "assetIds": [1001],
    "reverseVouchers": [
	    {
		    "voucherId": 1003,
		    "amount": 500
		}
    ]
}
```

## Response

### Response Example
it will response id of voucher that created
```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": 1003,
}
```

# Put Voucher
- Description: Put voucher
- If recurring event is edit, all upcoming event should be edit

### Request url
```
PUT /company/voucher/[voucherId]
```

### Session
Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Parameter

| name      | type   | description               | required |
| --------- | ------ | ------------------------- | -------- |
| voucherId | number | The id of certain voucher | Yes      |

### Body
It is same as post voucher

### Response Example
it will response id of voucher that put
```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": 1003,
}
```

# Delete Voucher
- Description: this will create an reverse 

## Request

### Request usrl
```
DELETE /company/voucher/[voucherId]
```

### Session
Session data will be get from session, so not needed to be provided.

| name      | type   | description   |
| --------- | ------ | ------------- |
| companyId | number | id of company |
| userId    | number | id of user    |

### Parameter

| name      | type   | description                            | required |
| --------- | ------ | -------------------------------------- | -------- |
| voucherId | number | The id of certain voucher to be delete | Yes      |
## Response

### Response Example
it will response id of voucher that is created in reverse
```json
{
    "powerby": "iSunFA v2.0.0+1",
    "success": true,
    "code":  "200",
    "message": "Success",
    "payload": 1003,
}
```


# getUser

- description: This API provides the functionality to get an user.

## Request

### Request url

```typescript
GET `/user/:userId`
```

### Query

| name   | type   | description          | required | default |
| ------ | ------ | -------------------- | -------- | ------- |
| userId | string | specific user number | yes      | -       |

### Request Example

```typescript
GET `/user/1`
```

## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | iSunFA v0.1.2+50             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | User or null | response data or null |

### User

| name          | type   | description           |
| ------------- | ------ | --------------------- |
| id            | number | unique number of user |
| name          | string | user name             |
| fullName      | string | user full name        |
| email         | string | user email            |
| phone         | string | user phone            |
| imageId       | string | user image id         |
| agreementList | string[] | list of agreement hash|
| createdAt     | number | creation timestamp    |
| updatedAt     | number | update timestamp      |

### Response Example

- 成功的回傳

    ```json
    {
      "powerby": "iSunFA v0.1.2+50",
      "success": true,
      "code":  "200",
      "message": "Get User sucessfully",
      "payload": 
        {
          "id": 1,
          "name": "John",
          "fullName": "John Doe",
          "email": "john@mermer.cc",
          "phone": "12345678",
          "imageId": "552c2dbf-997c-4b13-957e-ea03c45d2ec1.svg",
          "agreementList": ["agreement1", "agreement2"],
          "createdAt": 1723538422,
          "updatedAt": 1723538422
        },
    }
    ```

- 失敗的回傳

  ```json
  {
    "powerby": "iSunFA v0.1.2+50",
  "success": false,
  "code": "404",
  "message": "Resource not found",
  "payload": {} 
  }
  ```

# deleteUser

- description: This API provides the functionality to delete an user.

## Request

### Request url

```typescript
DELETE `/user/:userId`
```

### Query

| name   | type   | description          | required | default |
| ------ | ------ | -------------------- | -------- | ------- |
| userId | string | specific user number | yes      | -       |

### Request Example

```typescript
DELETE `/user/1`
```

## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | iSunFA v0.1.2+50             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | user    |                              | {} | response data or {} |

### User

| name          | type   | description           |
| ------------- | ------ | --------------------- |
| id            | number | unique number of user |
| name          | string | user name             |
| fullName      | string | user full name        |
| email         | string | user email            |
| phone         | string | user phone            |
| imageId       | string | user image id         |
| agreementList | string[] | list of agreement hash|
| createdAt     | number | creation timestamp    |
| updatedAt     | number | update timestamp      |

### Response Example

- 成功的回傳

    ```json
    {
      "powerby": "iSunFA v0.1.2+50",
      "success": true,
      "code":  "200",
      "message": "Delete User sucessfully",
      "payload": 
        {
          "id": "1",
          "name": "John",
          "fullName": "John Doe",
          "email": "john@mermer.cc",
          "phone": "12345678",
          "imageId": "552c2dbf-997c-4b13-957e-ea03c45d2ec1.svg",
          "agreementList": ["agreement1", "agreement2"],
          "createdAt": 1723538422,
          "updatedAt": 1723538422
        },
    }
    ```

- 失敗的回傳

  ```json
  {
    "powerby": "iSunFA v0.1.2+50",
  "success": false,
  "code": "404",
  "message": "Resource not found",
  "payload": {} 
  }
  ```

# updateUser

- description: This API provides the functionality to update an user.

## Request

### Request url

```typescript
PUT `/user/:userId`
```

### Query

| name   | type   | description          | required | default |
| ------ | ------ | -------------------- | -------- | ------- |
| userId | string | specific user number | yes      | -       |

### Body

| name     | type   | description           |
| -------- | ------ | --------------------- |
| name     | string | name of the user      |
| fullName | string | full name of the user |
| email    | string | email of the user     |
| phone    | string | phone of the user     |
| imageId  | string | imageId of the user   |

### Request Example

```typescript
PUT `/user/1`

const body = {
      name: 'Jane',
      email: 'Jane@mermer.cc',
      fullName: 'Jane Doe',
      phone: '1234567890',
      imageId: 'imageId',
    }
```

## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | iSunFA v0.1.2+50             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | User    | response data |

### User

| name          | type   | description           |
| ------------- | ------ | --------------------- |
| id            | number | unique number of user |
| name          | string | user name             |
| fullName      | string | user full name        |
| email         | string | user email            |
| phone         | string | user phone            |
| imageId       | string | user image id         |
| agreementList | string[] | list of agreement hash|
| createdAt     | number | creation timestamp    |
| updatedAt     | number | update timestamp      |

### Response Example

- 成功的回傳

```json
    {
      "powerby": "iSunFA v0.1.2+50",
      "success": true,
      "code":  "200",
      "message": "Update User sucessfully",
      "payload": 
        {
          "id": 1,
          "name": "John",
          "fullName": "John Doe",
          "email": "john@mermer.cc",
          "phone": "12345678",
          "imageId": "552c2dbf-997c-4b13-957e-ea03c45d2ec1.svg",
          "agreementList": ["agreement1", "agreement2"],
          "createdAt": 1723538422,
          "updatedAt": 1723538422
        },
    }
```

- 失敗的回傳

  ```json
  {
    "powerby": "iSunFA v0.1.2+50",
  "success": false,
  "code": "404",
  "message": "Resource not found",
  "payload": {} 
  }
  ```