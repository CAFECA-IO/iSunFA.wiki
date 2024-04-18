## API code
API code example : `A011001 `

The initial letter 'A' indicates that the API is located in a folder whose name begins with 'A'. Following this, the first two digits '01' specify the API's position in a sequence of folders, suggesting that it is the first folder starting with 'A'. The third digit '1' denotes the API's position within a subsequence of folders inside the initial folder starting with 'A', indicating it is in the first subfolder. Lastly, the final three digits '001' represent the API's sequence number within the subfolder, meaning it is the first API listed there. 

# API list
### BaseUrl: `/api/v1`

- [A010001](#listAdmin) - `GET /admin`
- [A010002](#getAdminById) - `GET /admin/:id`
- [A010003](#createAdmin) - `POST /admin`
- [A010004](#updateAdminById) - `PUT /admin/:id`
- [A010005](#deleteAdminById) - `DELETE /admin/:id`

- [A020001](#audit_reports) - `GET /audit_reports`

## URL /login
1. POST

## /accounting
1. POST `/ocr/upload`
2. GET `/ocr/[resultId]/process_statue`
3. GET `/ocr/[resultId]/result`
4. POST `/voucher/create`
5. GET `/voucher/[resultId]/process_statue`
6. GET `/voucher/[resultId]/result`

## URL /api/v1/subject ==> 原 configuration 改成 subject, 與 setting 共用
1. Get `/all?code=&subject=`
2. Get `?type=&liquid=`
3. Post 
4. PUT `/[:id]`
5. DELETE `/[:id]`

## URL /api/v1/dashboard
1. GET `/profit`
2. GET `/projects/status`
3. GET `/projects/value`

## URL /api/v1/employees
1. Get `?id=`
2. Get `/departments`
3. Post 
4. Delete `?id=`
5. Put `?id=`

## URL /api/v1/salary
1. Get `?id=`
2. Put `?id=`

## URL /api/v1/report
1. Post `/financial`
2. Post `/analysis`

## URL v1 Contract Management
1. GET `/contracts`
2. GET `/contracts?id`
3. GET `/contracts/images?id`
4. POST `/contracts/images`
5. POST `/contracts`
6. PUT `/contracts?id`


## URL v1 Project

### a. projects
> 在 financial report裡面 下拉選單可以用 `/projects` 呼叫既有project
1. GET `/projects`
2. POST `/projects`

### b. main
4. GET `projects/:id/values` (包含 project value, total Revenue, net profit, net project, total expense)
5. GET `projects/:id/cases_count`
6. GET `projects/:id/progress`
7. GET `projects/:id/milestone`
8. GET `projects/:id/sales`
9. GET `projects/:id/worker_rate`

### c. contracts, accounting
10. GET `projects/:id/contracts`
11. GET `projects/:id/event/accounting`  (也許可以和get accounting 合併)
- [x] 12. POST `projects/:id/event/income`
- [x] 13. POST `projects/:id/event/expence`
- [x] 14. POST `projects/event/upload`


### d. management
16. POST `projects/property_management` (Propert不是有一個統一管理的地方)
17. PUT `projects/property_management/:id`

## URL v1 Invoice and Certificate
> 以下兩個為共用invoice和certificate

1. GET `/certificate/:id`
2. GET `/invoice/:id`


## URL v1/setting

1. GET /tradePartners
2. GET /tradePartners/:id
3. GET /tradePartnerCode 
4. POST /tradePartner
5. PUT /tradePartner/:id
6. DELETE /tradePartner/:id
12. GET /payment
13. GET /payment/:id
14. POST /payment
15. DELETE /payment/:id
16. GET /subscribe
17. POST /subscribe
19. PUT /subscribe/:id
20. DELETE /subscribe/:id

## URL v1/kyc

1. POST /authority
2. POST /entity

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

# Login
- description: for user to login into ISF system
## Request
### Request url
```typescript
POST /login
```
### body
| name         | type   | description       | required | default |
| ------------ | ------ | ----------------- | -------- | ------- |
| name         | string | user's name         | true     | -       |
| credentialId | string | generate by fido2 | true     | -       |

### Request Example

```typescript
POST /login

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

# listTradePartners
- description: list all trade partners
## Request
### Request url
```typescript
GET /tradePartners
```
### Parameters
| name     | type    | description             | required | default |
| -------- | ------- | ----------------------- | -------- | ------- |
| favorite | boolean | favorite trade partners | false    | false   |

### Request Example

```typescript
GET /tradePartners?favorite=false
```
## Response

### Response Parameters

| name    | type     | description                  |
| ------- | -------- | ---------------------------- |
| powerby | string   | ISunFa api 1.0.0             |
| success | boolean  | true or false                |
| code    | string   | response code                |
| message | string   | description of response data |
| payload | tradePartner[] | response data                |

#### tradePartner

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| name | string  | trade partner's name             |
| code    | string  | trade partners's code       |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "list all trade partners",
    "payload": [
       {
          "name": "cafeca","code":"1234" 
       },
       {
          "name": "isunfa","code":"3333" 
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

# getTradePartnerByCode

- description: get trade partner by code

## Request
### Request url
```typescript
GET /tradePartners/:code
```

### Request Example

```typescript
GET /tradePartners/1234
```
## Response

### Response Parameters

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | tradePartner  | response data                |

#### tradePartner

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| name | string  | trade partner's name             |
| code    | string  | trade partners's code       |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "get trade partners by code",
    "payload": {
          "name": "cafeca","code":"1234" 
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

# createTradePartner

- description: create trade partner

## Request
### Request url
```typescript
POST /tradePartners/
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| name | string | trade partner's name | true | - |
| code | string | trade partner's code | true | - |

### Request Example

```typescript
POST /tradePartners

const body = {
        name: 'cafeca',
        code: '1234',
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
| payload | tradePartner  | response data                |

#### tradePartner

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| name | string  | trade partner's name             |
| code    | string  | trade partners's code       |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create trade partners successfully",
    "payload": {
          "name": "cafeca","code":"1234" 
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

# updateTradePartner
- description: update trade partner
## Request
### Request url
```typescript
PUT /tradePartners/:code
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| name | string | trade partner's name | true | - |
| code | string | trade partner's code | true | - |

### Request Example

```typescript
PUT /tradePartners/1234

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
| payload | tradePartner  | response data                |

#### tradePartner

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| name | string  | trade partner's name             |
| code    | string  | trade partners's code       |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "update trade partners successfully",
    "payload": {
          "name": "cafeca","code":"5678" 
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

# deleteTradePartner
- description: delete trade partner
## Request
### Request url
```typescript
DELETE /tradePartners/:code
```
### Request Example

```typescript
DELETE /tradePartners/3333
```
## Response

### Response Parameters


| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| powerby | string  | ISunFa api 1.0.0             |
| success | boolean | true or false                |
| code    | string  | response code                |
| message | string  | description of response data |
| payload | tradePartner  | response data                |

#### tradePartner

| name    | type    | description                  |
| ------- | ------- | ---------------------------- |
| name | string  | trade partner's name             |
| code    | string  | trade partners's code       |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "delete trade partners successfully",
    "payload": {
          "name": "isunfa","code":"3333" 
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

# listAdmin
- description: list all admin
## Request
### Request url
```typescript
GET /admin
```
### Request Example

```typescript
GET /admin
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
GET /admin/:id
```

### Request Example

```typescript
GET /admin/1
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
POST /admin/
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| name | string | admmin's name | true | - |
| email | string | admin's email | true | - |


### Request Example

```typescript
POST /admin/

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
PUT /admin/:id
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
PUT /admin/1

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
DELETE /admin/:id
```

### Request Example

```typescript
DELETE /admin/1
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

# listPayment
- description: list all payment
## Request
### Request url
```typescript
GET /payment
```
### Request Example

```typescript
GET /payment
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
GET /payment/:id
```

### Request Example

```typescript
GET /payment/1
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
POST /payment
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
POST /payment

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

# updatePaymentById

- description: update payment by id

## Request
### Request url
```typescript
PUT /payment/:id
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
POST /payment

const body = {
        type: 'VISA',
        no: '1234-1234-1234-5678',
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
    "message": "update payment {id} sucessfully",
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

# deletePaymentById

- description: delete payment by id

## Request
### Request url

```typescript
DELETE /payment/:id
```

### Request Example

```typescript
DELETE /payment/1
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

# listSubscription
- description: list subscription
## Request
### Request url
```typescript
GET /subscription
```
### Request Example

```typescript
GET /subscribe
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
POST /subscription
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| plan | string | subscription's plan | true | - |
| paymentId | string | payment's id | true | - |
| autoRenewal | boolean | auto renew subscription | false | true |

### Request Example

```typescript
POST /payment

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
PUT /subscription/:id
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| plan | string | subscription's plan | true | - |
| paymentId | string | payment's id | true | - |
| autoRenewal | boolean | auto renew subscription | false | true |

### Request Example

```typescript
POST /payment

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
DELETE /subscription/:id
```

### Request Example

```typescript
DELETE /subscription/1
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

# authorityKYC

- description: KYC for authority

## Request
### Request url
```typescript
POST /kyc/authority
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
POST /kyc/authority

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
| payload | string  | response data                |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create Authority KYC",
    "payload": "Authority KYC is under review",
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

# EntityKYC

- description: KYC for entity

## Request
### Request url
```typescript
POST /kyc/entity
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
POST /kyc/entity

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
| payload | string  | response data                |

### Response Example
- 成功的回傳
```json
{
    "powerby": "ISunFa api 1.0.0",
    "success": true,
    "code":  "200",
    "message": "create entity KYC",
    "payload": "Entity KYC is under review",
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

# audit_reports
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
GET `/api/v1/audit_reports`
```
- example 2
```typescript
GET `api/v1/audit_reports?region=TW&page=2&limit=5&begin=2024-01-01&end=2024-12-31&search=TSMC`
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFa api 1.0.0 |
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
        "powerby": "iSunFa api 1.0.0",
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
        "powerby": "iSunFa api 1.0.0",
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
        "powerby": "iSunFa api 1.0.0",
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
        "powerby": "iSunFa api 1.0.0",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# GET `/dashboard/projects/status`
- description: This API provides the functionality to get the status of various projects.
## Request
### Request url
```typescript
GET `/api/v1/dashboard/projects/status`
```

### Request Example
```typescript
GET `/api/v1/dashboard/projects/status`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFa api 1.0.0 |
| success  | boolean   | true or false |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | response data[] \| null    | array of response data |

### Response data
| name   | type   | description            |
| ------ | ------ | ---------------------- |
| status | string | stauts of the projects |
| names  | string[] | names of the projects  |

### Response Example
- 成功的回傳
    ```json
    {
        "powerby": "iSunFa api 1.0.0",
        "success": true,
        "code":  "200",
        "message": "request successful",
        "payload": [
            {
                "status": "Designing",
                "names": ["Project 1", "Project 2", "Project 3"]
            },
            {
                "status": "Beta Testing",
                "names": ["Project 4", "Project 5"]
            },
            {
                "status": "Developing",
                "names": ["Project 6", "Project 7", "Project 8"]
            },
            {
                "status": "Sold",
                "names": ["Project 9"]
            },
            {
                "status": "Selling",
                "names": ["Project 10", "Project 11"]
            },
            {
                "status": "Archived",
                "names": ["Project 12", "Project 13", "Project 14"]
            }
        ]
    }
    ```
- 失敗的回傳

    ```json
    {
        "powerby": "iSunFa api 1.0.0",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```

# GET `/dashboard/projects/value`
- Description: This API provides the functionality to retrieve financial details of various projects.
## Request
### Request URL
```typescript
GET `/api/v1/dashboard/projects/value`
```

### Request Example
```typescript
GET `/api/v1/dashboard/projects/value`
```

## Response

### Response Parameters

| Name     | Type      | Description               |
| -------- | --------- | ------------------------- |
| powerby | string    | iSunFa api 1.0.0          |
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
    "powerby": "iSunFa api 1.0.0",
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
    "powerby": "iSunFa api 1.0.0",
    "success": false,
    "code":  "400",
    "message": "bad request",
    "payload": null
}
```

# GET `/dashboard/profit`
- description: This API provides the functionality to query total income and expenses within the designed period.
## Request
### Request url
```typescript
GET `/api/v1/dashboard/profit`
```
### Query
| name   | type   | description          | required | default |
| ------ | ------ | -------------------- | -------- | ------- |
| period | string | the period displayed | no       | day     |


### Request Example
- example
```typescript
GET `/api/v1/dashboard/profit`
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | iSunFa api 1.0.0 |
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
        "powerby": "iSunFa api 1.0.0",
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
        "powerby": "iSunFa api 1.0.0",
        "success": false,
        "code":  "400",
        "message": "bad request",
        "payload": null
    }
    ```