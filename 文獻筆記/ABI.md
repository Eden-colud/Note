#計算機組織 
有時候，即使CPU架構相同，但不同作業系統撰寫的程式可能無法互通，因為不同業系統採用不同的ABI(當然，也可能相容)。

ABI規定了從高階語言編碼至機器碼的一系列規則，如下：

|組成|定義|
|---|---|
|Calling Convention|函式參數如何傳遞、結果如何返回|
|Register Usage|哪些暫存器可以使用、哪些必須保存|
|Data Type Layout|資料型別在記憶體中的大小、排列與對齊|
|Stack Organization|堆疊如何配置、函式呼叫如何使用|
|Symbol Naming|函式與變數的符號名稱如何表示|
|Object File Format|物件檔的格式與相關資訊|
|System Call Interface|程式如何向作業系統請求服務|

[[ISA小記]]