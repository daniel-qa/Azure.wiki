
* **Cosmos DB 對一筆資料的最快取得方式是：**

```
container.ReadItemAsync(id, new PartitionKey(pkValue))
```

* 效率程度

| 查詢方式                   | 快？      | 走索引？        | RU 代價 |
| ---------------------- | ------- | ----------- | ----- |
| 用 `pk + id` 直接 GetItem | 🚀 直接飛  | ✅ 直接定位      | 最低    |
| 只用 `id` SQL 查詢         | 🐌 變掃描  | 可能用索引但還是跨分區 | 很高    |
| 用 `pk` + 其他欄位 filter   | ⚡ 只掃某分區 | ✅ 有機會用索引    | 中等    |
