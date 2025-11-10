語法

* 完整範例

```
// 範例說明：查詢 Cosmos DB 教師分享資料

// 1. 取得必填參數
if (!request.TryGetProperty("code", out JsonElement code)) return BadRequest();
if (!request.TryGetProperty("type", out JsonElement type)) return BadRequest();

// 2. 初始化列表，用來存放查詢結果
List<Share> shares = new List<Share>();

// 3. 取得 Cosmos DB 客戶端
var client = _azureCosmos.GetCosmosClient();

// 4. 組 SQL 查詢語句
// 基本格式：SELECT * FROM c WHERE c.pk = "Share" AND c.issuer = "1629875867"
// 若已先設 PartitionKey (pk)，效能已大幅減少，少於 10 萬筆資料差異不大
StringBuilder queryText = new StringBuilder("SELECT * FROM c WHERE c.pk = 'Share'");

// 5. 增加查詢條件
// 限制 issuer 為指定的教師編碼
// $ 告訴編譯器：這是一個插值字串，可以直接用 {變數} 放變數
// 不用再分段用 + 拼接，程式碼更乾淨、易讀，也不容易忘了加單引號或空格
queryText.Append($" AND c.issuer = '{code.GetString()}'");

// 6. 執行查詢並收集結果（不使用 PartitionKey）
await foreach (var item in client
    .GetContainer(Constant.TEAMModelOS, "Teacher")
    .GetItemQueryIteratorSql<Share>(queryText: queryText.ToString()))
{
    shares.Add(item); // 將查詢結果加入列表
}

// 7. 返回查詢結果
return Ok(new { shares = shares });

```


* 比較好看的寫法

```
// 執行查詢並收集結果
await foreach (var item in client
    .GetContainer(Constant.TEAMModelOS, "Teacher")
    .GetItemQueryIteratorSql<Share>(queryText: queryText.ToString()))
{
    shares.Add(item);
}
```

* 增加查詢條件

```
// 限制 issuer 為指定的教師編碼
queryText.Append($" AND c.issuer = '{code.GetString()}'");
```
                
**$ 告訴編譯器：這是一個 插值字串，可以直接用 {變數} 放變數。**

**不用再分段用 + 拼接，程式碼更乾淨、易讀，也不容易忘了加單引號或空格。**

* 基本格式
```
SELECT * FROM c WHERE c.pk = "Share" AND c.issuer = "1629875867"
```


有先設 pk，其實已經大大減少查詢負擔，其餘設定，效能差異不大(少於10萬筆情況下)