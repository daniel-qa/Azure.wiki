# Azure Cosmos DB 帳戶 與 Azure 儲存體帳戶的差異

| **比較項目** | **Cosmos DB 帳戶** | **Azure 儲存體帳戶** |
|-------------|------------------|------------------|
| **用途** | 管理 NoSQL 資料庫 | 管理 Blob、檔案、表格和佇列等儲存資源 |
| **儲存資料類型** | 結構化或半結構化（JSON 文件、Key-Value、圖形等） | 非結構化（物件、檔案、日誌等） |
| **API** | SQL、MongoDB、Cassandra、Table、Gremlin API | Blob、File、Table、Queue API |
| **全球分佈** | 內建全球分佈，支援多區域讀寫 | 透過 GRS（地理冗餘儲存）提供異地備援 |
| **使用案例** | 交易型應用程式、即時分析、物聯網數據 | 大型檔案儲存、備份、日誌、靜態網站 |


[https://learn.microsoft.com/zh-tw/azure/cosmos-db/resource-model](https://learn.microsoft.com/zh-tw/azure/cosmos-db/resource-model)