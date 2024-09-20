# Azure Cosmos DB 中查詢資料

從 Azure Cosmos DB 中查詢資料，並將結果存儲到一個字典中。

讓我們逐步解析：

* **字典初始化**：

```
Dictionary<string, TmidStics> tmidDic = new();
```

這行代碼**創建了一個名為 tmidDic 的字典，鍵為 string 類型，值為 TmidStics 類型**。這將用於存儲查詢結果。

* **查詢定義**：

```
QueryDefinition query =
    new QueryDefinition(@"SELECT c.id, c.name, c.picture, c.mobile, c.mail, 
      c.lang, c.wechat, c.facebook, c.google, c.ding, c.apple, c.educloudtw, c.ts 
    FROM c WHERE (ARRAY_CONTAINS(@key, c.id) OR ARRAY_CONTAINS(@key, c.mobile))")
    .WithParameter("@key", tmids);
```

這段代碼創建了一個 SQL 查詢，從容器 c 中選擇多個欄位。

使用 ARRAY_CONTAINS 函數來檢查 @key 參數（即 tmids 列表）中是否包含當前文檔的 id 或 mobile 屬性。

WithParameter("@key", tmids) 用於將 tmids 列表作為查詢參數傳遞。

* 執行查詢：

```
await foreach (var item in cosmosClientCsv2
    .GetContainer("Core", "ID2")
    .GetItemQueryStreamIteratorQuery(query, requestOptions: new QueryRequestOptions()
   { PartitionKey = new PartitionKey("base") }))
```

這段代碼**從 Cosmos DB 的 Core 容器中的 ID2 查詢資料**。

**GetItemQueryStreamIteratorQuery 方法會返回一個流的迭代器，用於逐個獲取查詢結果**。

**PartitionKey 被設置為 "base"，這是用於分區的鍵**。

* 總結

**這段代碼的目的是從 Azure Cosmos DB 中查詢特定的資料（如 id 和 mobile），並將查詢結果準備存儲到字典中**。

使用了 Azure Cosmos DB 的 SQL 查詢語法和流式迭代器以便於處理大量數據。