# Azure Blob Storage


```
連接字串，可以存取整個 Blob

可以連接，和讀取，但下載有問題

故使用「Blob 容器和目錄」的選項

並使用 SAS URL 的進行連接 Blob

SAS URL, 需拆成為特殊格式

https://xxx.blob.core.windows.net?sv=UuzhBEyMdMS%2BVf2zp6vZO5...;BlobEndpoint=https://xxx.blob.core.windows.net/; 

端點 (BlobEndpoint)

```

***

不行的話，試試連接字串;或多試試其他選項
```
可以使用 [Azure 儲存體總管](https://storageexplorer.com/)，輸入 SAS 來連線 Azure Blob 。
```
***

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


3 . 「連線」-「連線至Azure儲存體」

4 . 「選取資源」- 「儲存體帳戶或服務」

![](https://github.com/daniel-qa/Azure/blob/main/PIC/%E9%81%B8%E5%8F%96%E8%B3%87%E6%BA%90-%E5%84%B2%E5%AD%98%E9%AB%94%E5%B8%B3%E6%88%B6%E6%88%96%E6%9C%8D%E5%8B%99.png?raw=true)

5 . 「選取連線方法」- 連接字串(金鑰或SAS))

![](https://github.com/daniel-qa/Azure/blob/main/PIC/%E9%80%A3%E6%8E%A5%E5%AD%97%E4%B8%B2(%E9%87%91%E9%91%B0%E6%88%96SAS).png?raw=true)

6. 輸入連線資訊

![](https://github.com/daniel-qa/Azure/blob/main/PIC/%E9%80%A3%E6%8E%A5%E5%AD%97%E4%B8%B2.png?raw=true)



***

> 下面是 SAS URL 的參數參考，一般直接使用連接字串就可以


SAS URL 格式範例

***

https://xxx.blob.core.windows.net?sv=2023-01-03&ss=b&srt=sco&st=2023-11-23T01%3A30%3A05Z&se=2024-12-25T01%3A30%3A00Z&sp=rl&sig=IkIMM%2B%2BUuzhBEyMdMS%2BVf2zp6vZO5;BlobEndpoint=https://xxx.blob.core.windows.net/;

***
"https://xxx.blob.core.windows.net" 後面會接 "?sv"

要把下面的字串組成上面的格式



***
SharedAccessSignature=sv=2023-01-03&ss=b&srt=sco&st=2023-11-23T01%3A30%3A05Z&se=2024-12-25T01%3A30%3A00Z&sp=rl&sig=IkIMM%2B%2BUuzhBEyMdMS%2BVf2zp6vZO5nva7NhEDz1zw1k%3D;BlobEndpoint=https://xxx.blob.core.windows.net/;
***

https://xxx.blob.core.windows.net/ : Blob  端點 (BlobEndpoint)

sv=2023-01-03....  : SharedAccessSignature


***



##  參考:


* [**共用存取簽章（SAS）**](https://learn.microsoft.com/zh-tw/azure/storage/blobs/quickstart-storage-explorer#generate-a-shared-access-signature)


 * [**使用共用存取簽章的時機**](https://learn.microsoft.com/zh-tw/azure/storage/common/storage-sas-overview#when-to-use-a-shared-access-signature)

```
SAS 很實用的一個常見案例，就是讓使用者在您的儲存體帳戶中讀取和寫入其資料的服務。
```


BlobEndpoint=https://xxx.blob.core.windows.net/

这个 URL 可以用来访问 Azure Blob 存储服务中的容器和其中的 Blob（文件）。

