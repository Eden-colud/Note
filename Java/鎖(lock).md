#多線程 
jdk5以後，Java更新了能手動操作的鎖對象(Lock)，其提供開鎖與解鎖的方法，讓線程代碼不必綁死在[[同步代碼塊]]中，這個對象是一個接口，需創建實現類Reentrantlock的對象，與synchronized一樣，在繼承Thread類的情況下，需要加上靜態關鍵字，否則也會發生不同線程創建各自的鎖的問題。

關於unLock方法的細節：
程序停止的定義是非守護線程全部結束運行，但當一個鎖使用完畢後未解開時，其餘的線程就會被卡在lock方法前，在這時，即使方法已經執行完畢，但程序是不會停止的。

## 死鎖(死結)
synchronize務必不要嵌套，否則可能產生死鎖問題

https://www.bilibili.com/video/BV1yW4y1Y7Ms/?spm_id_from=333.1391.0.0&p=150&vd_source=c0c11fbb5116c75e9f118daaa24dccff