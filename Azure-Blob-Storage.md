# Azure Blob Storage

## [Azure Blob Storage 基本介紹](https://github.com/daniel-qa/Azure/wiki/Azure-Blob-Storage-%E5%9F%BA%E6%9C%AC%E4%BB%8B%E7%B4%B9)


## 存取 Azure Blob Storage

### [使用 Visual Studio Code 將 Azure Functions 連線至 Azure 儲存體](https://learn.microsoft.com/zh-tw/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code?tabs=isolated-process%2Cv1&pivots=programming-language-csharp)




***

* 參考:


* [**共用存取簽章（SAS）**](https://learn.microsoft.com/zh-tw/azure/storage/blobs/quickstart-storage-explorer#generate-a-shared-access-signature)


 * [**使用共用存取簽章的時機**](https://learn.microsoft.com/zh-tw/azure/storage/common/storage-sas-overview#when-to-use-a-shared-access-signature)

```
SAS 很實用的一個常見案例，就是讓使用者在您的儲存體帳戶中讀取和寫入其資料的服務。
```


BlobEndpoint=https://xxx.blob.core.windows.net/

这个 URL 可以用来访问 Azure Blob 存储服务中的容器和其中的 Blob（文件）。

