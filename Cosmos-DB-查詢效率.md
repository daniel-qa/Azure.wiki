
* **Cosmos DB 對一筆資料的最快取得方式是：**

```
container.ReadItemAsync(id, new PartitionKey(pkValue))
```