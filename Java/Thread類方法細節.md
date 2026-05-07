#多線程 
1.如果沒有給線程設置名字，默認名字就是Thread-X (序號，從0開始)
2.名字可以用setName方法設置，也可以透過建構子設置
3.在JVM虛擬機啟動後，會啟動多條線程，其中一條就是main線程
而main線程的作用就是調用main方法執行代碼
所以在多線程章節前所有的代碼都是執行在main線程中
4.關於sleep方法：
哪條線程調用了這個方法，就會休眠，等時間到才醒來(包括main)

https://www.bilibili.com/video/BV1yW4y1Y7Ms?spm_id_from=333.788.videopod.episodes&vd_source=c0c11fbb5116c75e9f118daaa24dccff&p=140