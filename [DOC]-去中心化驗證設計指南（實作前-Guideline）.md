## 📌 目的

設計一套 **可對外開放、無需中心化伺服器即可驗證請求真實性** 的機制，並提供清楚的模組切分與資料流，以利後續模組實作與文件撰寫。

## ✅ 特性與驗證原則

* 所有參數皆可經由 RLP encode 並重現
* 簽章使用 secp256k1 + keccak256，可由任何人 recovery 出簽章者地址
* 驗證者僅需具備目標 URL、簽章資料與 `BAIFA_CERT` 公鑰，即可驗證是否合法
* 無需中心化服務，驗證程序完全公開透明

---

## 🔐 加密端（產出簽章）

### ▶ 步驟流程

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

| 模組                                         | 說明                                               |
| ------------------------------------------ | ------------------------------------------------ |
| `findValidHashcash(url)`                   | 不斷嘗試 `hashcash`，直到 Keccak256(RLP(...)) 前置為 `cfc` |
| `buildApplyData(url, hashcash, timestamp)` | 使用 RLP 封裝上述三個欄位                                  |
| `hashApplyData(applyData)`                 | 對 RLP hex string 執行 keccak256                    |
| `signApplyHash(applyHash)`                 | 使用 secp256k1 私鑰簽署 ApplyHash，產出 signatureHex      |

---

## 🧓️ 驗證端 (Verify API 驗證簽署)

### ▶ 驗證流程 (VerifyApplySignature)

```mermaid
graph TD
    A["輸入：URL + ApplySignature RLP hex"] --> B["解 RLP"]
    B --> C["取得 signatureHex, hashcash, timestamp"]
    C --> D["重建 ApplyData = RLP(url, hashcash, timestamp)"]
    D --> E["ApplyHash = keccak256(ApplyData)"]
    E --> F["recovery address from signatureHex + ApplyHash"]
    F --> G{"比對是否為 BAIFA_CERT"}
```

### ▶ 驗證邏輯說明

1. **解 RLP**：從簽署資料中取得原始 hashcash 與 timestamp
2. **重建 ApplyData 與 ApplyHash**
3. **執行 secp256k1 recovery**
4. **比對 address 是否為指定的 `BAIFA_CERT`（公鑰地址）**

---

## 🔪 安全設計補充

* **Keccak256 前置檢查 (`cfc`)**：防止 hash 值被更換，要求必須由發送者經過計算產生，具抗偵造性
* **Timestamp 過期設計**：可加上有效期間邏輯，避免 Replay Attack
* **簽名公開驗證**：使用公開演算法 recovery address，所有驗證者行為一致

---

## 📁 範例輸入／輸出（實作完成後填全）

* 將於實作完成後提供完整範例組合：

```ts
const url = "http://127.0.0.1:3000/api/v2/baifa/account_book";
const hashcash = "abc123";
const timestamp = 1718900000;

// ApplyData = RLP.encode([url, hashcash, timestamp])
// ApplyHash = keccak256(ApplyData)
// Signature = secp256k1.sign(ApplyHash)
// ApplySignature = RLP.encode([signatureHex, hashcash, timestamp])
```