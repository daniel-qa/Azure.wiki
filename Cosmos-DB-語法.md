語法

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