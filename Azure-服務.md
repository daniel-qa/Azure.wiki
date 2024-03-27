## Azure 服務


### 認證


* **Microsoft Negotiate** [#](https://learn.microsoft.com/zh-tw/windows/win32/secauthn/microsoft-negotiate)

Microsoft Negotiate 是 SSP ([安全性支援提供者](https://learn.microsoft.com/zh-tw/windows/win32/secgloss/s-gly)) ，可作為 [安全性支援提供者介面](https://learn.microsoft.com/zh-tw/windows/win32/secgloss/s-gly) ([SSPI) 和其他 SSP](https://learn.microsoft.com/zh-tw/windows/win32/secauthn/sspi) 之間的應用層。 當應用程式呼叫 SSPI 以登入網路時，可以指定 SSP 來處理要求。 如果應用程式指定 Negotiate，Negotiate 會分析要求，並挑選最佳 SSP 以根據客戶設定的安全性原則來處理要求。


* **SSPI**

安全性支援提供者介面 (SSPI)。

SSPI 可以讓應用程式使用電腦或網路上提供的多種安全性模型，而不必變更安全性系統的介面。

* **SSP**


(SSP) 動態連結程式庫 (DLL) ，讓一或多個安全性套件可供應用程式使用，以實作 SSPI。