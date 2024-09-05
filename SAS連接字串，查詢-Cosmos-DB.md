# SAS連接字串，查詢 Cosmos DB


## 1. 獲取 SAS 連接字串

確保您已經擁有有效的 SAS 連接字串。SAS 連接字串通常包括 **AccountEndpoint** 和 **AccountKey**，以及可能的其他參數（例如，Permission 和 Expiry）。

* 四個重要參數

endpoint

Primary Key  

database-id

container-id



## 2. 設定 Cosmos DB 客戶端

使用 SAS 連接字串連接 Cosmos DB。SAS 連接字串的一部分會用於構造 Cosmos DB 客戶端。

```
using Microsoft.Azure.Cosmos;
using System;
using System.Threading.Tasks;

class Program
{
    private static readonly string endpointUri = "<your-cosmosdb-endpoint-uri>";
    private static readonly string sasToken = "<your-sas-token>"; // 使用 SAS Token 而非 Primary Key
    private static readonly string databaseId = "<your-database-id>";
    private static readonly string containerId = "<your-container-id>";

    private static CosmosClient cosmosClient;
    private static Database database;
    private static Container container;

    static async Task Main(string[] args)
    {
        var cosmosClientOptions = new CosmosClientOptions
        {
            // 可選項目：配置客戶端選項
        };

        cosmosClient = new CosmosClient(endpointUri, sasToken, cosmosClientOptions);
        database = cosmosClient.GetDatabase(databaseId);
        container = database.GetContainer(containerId);

        await QueryItemsAsync();
    }

    private static async Task QueryItemsAsync()
    {
        var sqlQueryText = "SELECT * FROM c WHERE c.someProperty = 'someValue'";

        QueryDefinition queryDefinition = new QueryDefinition(sqlQueryText);
        FeedIterator<MyItem> queryResultSetIterator = container.GetItemQueryIterator<MyItem>(queryDefinition);

        while (queryResultSetIterator.HasMoreResults)
        {
            FeedResponse<MyItem> currentResultSet = await queryResultSetIterator.ReadNextAsync();
            foreach (MyItem item in currentResultSet)
            {
                Console.WriteLine($"Item found: {item.Id}, {item.SomeProperty}");
            }
        }
    }
}

public class MyItem
{
    public string Id { get; set; }
    public string SomeProperty { get; set; }
}

```


* 使用 JObject

```
using System;
using Microsoft.Azure.Cosmos;
using System.Threading.Tasks;
using Newtonsoft.Json.Linq;
using Newtonsoft.Json;

namespace MyCosmosDB
{
    internal class Program
    {

        private static readonly string endpointUri = "https://teammodel-xxx.documents.azure.com:443/";  
        private static readonly string primaryKey = "xxZpKnWxxxxxxxxxxxxxxxxBA481dKA==";
        private static readonly string databaseId = "MyDB";
        private static readonly string containerId = "ID";

        private static CosmosClient cosmosClient;
        private static Database database;
        private static Container container;

        static void Main(string[] args)
        {
            var cosmosClientOptions = new CosmosClientOptions
            {
                // 可選項目：配置客戶端選項
            };

            //cosmosClient = new CosmosClient(endpointUri, primaryKey, cosmosClientOptions);
            //database = cosmosClient.GetDatabase(databaseId);
            //container = database.GetContainer(containerId);


            cosmosClient = new CosmosClient(endpointUri, primaryKey);
            container = cosmosClient.GetDatabase(databaseId).GetContainer(containerId);


            QueryItemsAsync();
        }

        private static void QueryItemsAsync()
        {
            var sqlQueryText = "SELECT * FROM c WHERE c.id = '123456'";


            QueryDefinition queryDefinition = new QueryDefinition(sqlQueryText);
            FeedIterator<JObject> queryResultSetIterator = container.GetItemQueryIterator<JObject>(queryDefinition);

            while (queryResultSetIterator.HasMoreResults)
            {

                // JObject

                FeedResponse<JObject> currentResultSet = queryResultSetIterator.ReadNextAsync().Result;
                // Print raw JSON string of each item
                foreach (JObject item in currentResultSet)
                {
                    string json = item.ToString(Formatting.Indented);
                    Console.WriteLine($"Item found: {json}");
                }
            }

        }
    }

}
```

