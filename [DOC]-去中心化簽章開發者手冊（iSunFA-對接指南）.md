## 📌 文件目的

本文件提供給 **欲串接 iSunFA 服務的外部開發者**，說明如何使用我們的去中心化簽章機制來產出合法的 `x-signature`，以成功通過 API 的授權驗證。

## ✅ 特性與簽章原則

* 所有參數皆可經由 RLP encode 並重現
* 簽章使用 secp256k1 + keccak256，可由任何人 recovery 出簽章者地址
* 驗證端僅需檢查地址是否為 `BAIFA_CERT` 即可，不依賴中心化驗證服務

---

## 🔐 簽章端流程（產出合法 x-signature）

### ▶ 流程圖

```mermaid
graph TD
    A["輸入：URL"] --> B["產生 hashcash + timestamp"]
    B --> C["建構 ApplyData (RLP encode [url, hashcash, timestamp])"]
    C --> D["ApplyHash = keccak256(ApplyData)"]
    D --> E{"hash 前三碼為 'cfc' ?"}
    E -- 否 --> B
    E -- 是 --> F["secp256k1 簽章 ApplyHash"]
    F --> G["ApplySignature = RLP(signatureHex, hashcash, timestamp)"]
```

### ▶ 模組分工

| 模組                                                          | 說明                                                              |
| ----------------------------------------------------------- | --------------------------------------------------------------- |
| `findValidHashcash(url)`                                    | 不斷嘗試 `hashcash`，直到 Keccak256(RLP(...)) 前置為 `cfc`                |
| `encodeApplyData(url, hashcash, timestamp)`                 | 使用 RLP 封裝上述三個欄位                                                 |
| `hashApplyData(applyData)`                                  | 對 RLP hex string 執行 keccak256                                   |
| `signApplyHash(applyHash, privateKey, hashcash, timestamp)` | 使用 secp256k1 私鑰簽署 ApplyHash，產出 signatureHex 並包裝成 ApplySignature |

---

## 📁 範例輸入／輸出

```ts
const url = "http://127.0.0.1:3000/api/v2/baifa/account_book";
const { hashcash, timestamp } = await findValidHashcash(url);
const applyData = encodeApplyData(url, hashcash, timestamp);
const applyHash = keccak256(applyData);

const wallet = new Wallet(privateKey);
const signature = wallet.signingKey.sign(applyHash);
const signatureHex =
  hexlify(signature.r) + hexlify(signature.s).slice(2) + signature.v.toString(16).padStart(2, '0');

const applySignature = encodeRlp([signatureHex, hashcash, toBeHex(timestamp)]);
```

### 🧪 呼叫 API 時送出 headers：

```http
x-signature: 0xf8...  // ApplySignature RLP encoded hex
```

---

## 📘 如何整合進您的系統

### 步驟一：使用你的私鑰建立 `x-signature`

1. 將完整的 API URL 作為輸入，例如：`http://api.isunfa.com/api/v2/baifa/account_book`
2. 呼叫 `findValidHashcash(url)`，產出 hashcash 與 timestamp
3. 使用 `encodeApplyData(url, hashcash, timestamp)` 打包成 ApplyData
4. 對 ApplyData 使用 keccak256 產出 ApplyHash
5. 使用私鑰對 ApplyHash 簽章，拼出 signatureHex
6. 使用 `encodeRlp([signatureHex, hashcash, timestamp])` 產出 `x-signature`

### 步驟二：發送 API 請求

於每次 API 請求中，夾帶以下 header：

```http
x-signature: [您的 ApplySignature RLP 字串]
```

iSunFA 將自動驗證該簽章是否由合法地址（`BAIFA_CERT`）發出，通過驗證才會執行對應 API。

> ⚠️ 注意：簽章時的 URL 必須與實際呼叫的完整 URL 完全一致（包含 http/https, host, path）

---

## 🧪 測試工具 CLI（可選）

我們內部提供測試用 CLI 工具供你參考驗證簽章流程：

```bash
npm run generate-signature
# 或：
ts-node -r tsconfig-paths/register scripts/generate-signature.ts
```

產出結果會包含：

* 測試地址（BAIFA\_CERT）
* 私鑰（僅供測試）
* URL / Hashcash / Timestamp / Signature
* 最終 x-signature 可直接用於驗證

---

如需提供你們系統開發者的 helper function、TS SDK 或驗證工具，也可聯繫我們取得。