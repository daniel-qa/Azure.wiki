# Azure Blob Storage

https://xenby.com/b/238-%E6%95%99%E5%AD%B8-azure-blob-storage-%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97-%E5%89%B5%E5%BB%BA%E7%AF%87

* 基本介紹
Blob 主要架構分為三層

![](https://github.com/daniel-qa/Azure/blob/main/PIC/Blob%20%E4%B8%BB%E8%A6%81%E6%9E%B6%E6%A7%8B%E5%88%86%E7%82%BA%E4%B8%89%E5%B1%A4.png?raw=true)

1 **儲存體帳戶 (storage account)**：表示一個倉庫帳號，一個使用者可以創間多個儲存體帳戶

2 **容器 (container)**：類似於硬碟的概念，在一個 storage account 可以有多個 container，用來區分不同用途的檔案

3 **Blob (檔案或資料)**：類似於檔案系統的檔案，並且可以有資料夾多層式的階層來做更進一步的分類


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

