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