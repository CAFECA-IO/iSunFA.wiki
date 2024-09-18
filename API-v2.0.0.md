## *API code example : A011001*

The initial letter 'A' indicates that the API is located in a folder whose name begins with 'A'. Following this, the first two digits '01' specify the API's position in a sequence of folders, suggesting that it is the first folder starting with 'A'. The third digit '1' denotes the API's position within a subsequence of folders inside the initial folder starting with 'A', indicating it is in the first subfolder. Lastly, the final three digits '001' represent the API's sequence number within the subfolder, meaning it is the first API listed there.

# API list

### BaseUrl: `/api/v2`

- [C010001](#listAllCustomersVendors) - `GET user/:userId/company/:companyId/customer_vendor_setting` - `customer/vendor setting`
- [C010002](#createACustomerVendor) - `POST user/:userId/company/:companyId/customer_vendor_setting` - `customer/vendor setting`
- [C011001](#getACustomerVendorById) - `GET user/:userId/company/:companyId/customer_vendor_setting/:customerVendorId` - `customer/vendor setting`
- [C011002](#updateACustomerVendorById) - `PUT user/:userId/company/:companyId/customer_vendor_setting/:customerVendorId` - `customer/vendor setting`
- [C011003](#deleteACustomerVendorById) - `DELETE user/:userId/company/:companyId/customer_vendor_setting/:customerVendorId` - `customer/vendor setting`

# listAllCustomersVendors

- description: list all customers and vendors

## Request

### Request url

```typescript
GET user/:userId/company/:companyId/customer_vendor_setting
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |
| companyId        | string | id of the company associated with the customer or vendor | true     | --      |

### Request Example

```typescript
GET user/1/company/1000/customer_vendor_setting
```

## Response

### Response Parameters

| name    | type             | description                                   |
| ------- | ---------------- | --------------------------------------------- |
| powerby | string           | the version of the API                        |
| success | boolean          | true or false                                 |
| code    | string           | response code                                 |
| message | string           | a message detailing the result of the request |
| payload | CustomerVendor[] | response data                                 |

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
    "payload": [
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
       {
          "id": 2,
          "companyId": 1000,
          "name": "isunfa",
          "country": "Taiwan",
          "taxId": "3333",
          "type": "vendor",
          "note": "good",
          "createdAt": 1630000000,
          "updatedAt": 1630000000,
          "deletedAt": null,
       }
     ],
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
# createACustomerVendor

- description: create a customer or vendor

## Request

### Request url

```typescript
POST user/:userId/company/:companyId/customer_vendor_setting
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |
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
POST user/1/company/1000/customer_vendor_setting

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

# getACustomerVendorById

- description: get a customer or vendor by id

## Request

### Request url

```typescript
GET user/:userId/company/:companyId/customer_vendor_setting/:customerVendorId
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |
| companyId        | string | id of the company associated with the customer or vendor | true     | --      |
| customerVendorId | string | id of the customer or vendor                             | true     | --      |

### Request Example

```typescript
GET user/1/company/1000/customer_vendor_setting/1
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

# updateACustomerVendorById

- description: update a customer or vendor by id

## Request

### Request url

```typescript
PUT user/:userId/company/:companyId/customer_vendor_setting/:customerVendorId
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |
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
PUT user/1/company/1000/customer_vendor_setting/1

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

# deleteACustomerVendorById

- description: soft delete a customer or vendor by id through update the delete time

## Request

### Request url

```typescript
DELETE user/:userId/company/:companyId/customer_vendor_setting/:customerVendorId
```

### Parameters

| name             | type   | description                                              | required | default |
| ---------------- | ------ | -------------------------------------------------------- | -------- | ------- |
| userId           | string | id of the user                                           | true     | --      |
| companyId        | string | id of the company associated with the customer or vendor | true     | --      |
| customerVendorId | string | id of the customer or vendor                             | true     | --      |

### Request Example

```typescript
DELETE user/1/company/1000/customer_vendor_setting/1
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