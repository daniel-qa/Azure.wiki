
* [**Cosmos DB 語法**](https://github.com/daniel-qa/Azure/wiki/Cosmos-DB-%E8%AA%9E%E6%B3%95)

* 範例: (不加 PartitionKey)

直接使用 queryText 查詢

```
// 初始化分享列表，用於存儲查詢結果
List<Share> shares = new List<Share>();

// 取得教師編碼（必填）
if (!request.TryGetProperty("code", out JsonElement code)) { return BadRequest(); }

// 取得類型（必填）：coedit/share
if (!request.TryGetProperty("type", out JsonElement type)) { return BadRequest(); }
                

await foreach (var item in client
    .GetContainer(Constant.TEAMModelOS, "Teacher")
    .GetItemQueryIteratorSql<Share>(
        queryText: "SELECT * FROM c WHERE STARTSWITH(c.code, \"Share-share-\")"
    ))
{
    shares.Add(item);
}
```


* 查詢範例

PK 只能用完整、準確、無偏差的值，Cosmos 不陪你模糊、也不會腦補
```
// 取得必填參數
if (!request.TryGetProperty("code", out JsonElement code)) return BadRequest();
if (!request.TryGetProperty("type", out JsonElement type)) return BadRequest();

// 初始化分享列表
List<Share> shares = new List<Share>();

// 取得 Cosmos DB 客戶端
var client = _azureCosmos.GetCosmosClient();

// 執行查詢
await foreach (var item in client
    .GetContainer(Constant.TEAMModelOS, "Teacher")
    .GetItemQueryIteratorSql<Share>(
        queryText: "SELECT * FROM c WHERE c.pk = 'Share'",
        requestOptions: new QueryRequestOptions()
        {
            PartitionKey = new PartitionKey($"Share-{type}-{code}")   // 使用 PartitionKey 精準定位分區，提高效能
        }))
{
    shares.Add(item);
}

// 返回結果
return Ok(new { shares = shares });

```

**SQL 選資料內容**

**QueryRequestOptions 決定查哪個分區**


### 分區鍵

查詢現有容器的分區鍵(**Partition key**)：

在 Data Explorer 點進 Container → Settings → Partition key。

### Cosmos DB 和 Blob

| 服務           | 第一層             | 第二層       | 第三層       | 最底層           |
| ------------ | --------------- | --------- | --------- | ------------- |
| Cosmos DB    | Account         | **Database**  | **Container** | **Item/Document** |
| Blob Storage | Storage Account | **Container** | **Blob**      | –             |





* [Azure Blob Storage](https://github.com/daniel-qa/Azure/wiki/Azure-Blob-Storage)

* [Windows ssh連線 Linux VM](https://github.com/daniel-qa/Azure/wiki/Windows-ssh%E9%80%A3%E7%B7%9A-Linux-VM)



使用安全殼層 (SSH) 金鑰[連線](https://learn.microsoft.com/zh-tw/azure/virtual-machines/linux/ssh-from-windows#connect-to-your-vm)至 Azure 中的 Linux 虛擬機器 (VM) 的 Windows 使用者。 您也可以[在 Azure 入口網站中產生並儲存 SSH 金鑰](https://learn.microsoft.com/zh-tw/azure/virtual-machines/ssh-keys-portal)，以便透過入口網站建立 VM 時使用。