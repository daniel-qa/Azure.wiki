# Azure Blob Storage

```
可以使用 [Azure 儲存體總管](https://storageexplorer.com/)，輸入 SAS 來連線 Azure Blob 。
```
## [Azure Blob Storage 基本介紹](https://github.com/daniel-qa/Azure/wiki/Azure-Blob-Storage-%E5%9F%BA%E6%9C%AC%E4%BB%8B%E7%B4%B9)


## 存取 Azure Blob Storage

* [使用 Visual Studio Code 將 Azure Functions 連線至 Azure 儲存體](https://learn.microsoft.com/zh-tw/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code?tabs=isolated-process%2Cv1&pivots=programming-language-csharp)

Visual Studio Code 可與 [Azure Functions Core 工具](https://learn.microsoft.com/zh-tw/azure/azure-functions/functions-run-local)整合，讓您能夠先在本機開發電腦上執行此專案，再發佈至 Azure。 如果您尚未在本機安裝 Core Tools，系統會提示您在第一次執行專案時安裝它。

將儲存體總管連線到您的帳戶
如果您已經安裝Azure 儲存體總管並將其連線到您的 Azure 帳戶，請略過本節。

==> 要先安裝「[Azure 儲存體總管](https://storageexplorer.com/)」


1 .執行 [Azure 儲存體總管](https://storageexplorer.com/) 工具，選取左側的連線圖示，然後選取 [新增帳戶]。

![](https://learn.microsoft.com/zh-tw/azure/includes/media/functions-storage-explorer-connect/storage-explorer-add-account.png)


2 .在 [連線] 對話方塊中，選擇 [新增 Azure 帳戶]，選擇您的 [Azure 環境]，然後選取 [登入]。

![](https://learn.microsoft.com/zh-tw/azure/includes/media/functions-storage-explorer-connect/storage-explorer-connect-azure-account.png)







***
## 參考:


* [**共用存取簽章（SAS）**](https://learn.microsoft.com/zh-tw/azure/storage/blobs/quickstart-storage-explorer#generate-a-shared-access-signature)


 * [**使用共用存取簽章的時機**](https://learn.microsoft.com/zh-tw/azure/storage/common/storage-sas-overview#when-to-use-a-shared-access-signature)

```
SAS 很實用的一個常見案例，就是讓使用者在您的儲存體帳戶中讀取和寫入其資料的服務。
```


BlobEndpoint=https://xxx.blob.core.windows.net/

这个 URL 可以用来访问 Azure Blob 存储服务中的容器和其中的 Blob（文件）。

