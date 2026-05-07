#資料結構 #集合   
初始化創建指針與上一個索引，指針默認指向0索引，上一個索引就是-1
hasNext會判斷當前是否有下個元素(索引會不會越界)
然後next也會做類似的事，判定是否超出集合或數組，移動指針
再透過變量"上一個索引"回傳上一個元素

modcount變量會記錄集合修改(增加或刪除)的次數
在創建迭代器時，會被賦值給exceptmodcount變量，而後每次調用next都會比較
比較modcount是否發生改變(與exceptmodcount不合)
如果不一，這時候就知道了，在迭代器運行時，集合已經更動
會拋出"並發修改"異常

結論：迭代器運行時，不要使用集合的增刪方法

https://www.bilibili.com/video/BV17F411T7Ao?spm_id_from=333.788.videopod.episodes&vd_source=c0c11fbb5116c75e9f118daaa24dccff&p=191