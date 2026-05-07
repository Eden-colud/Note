#資料結構 #集合 
特性：可排序，不重複，無索引

底層數據結構為紅黑樹，在添加元素時透過比較器形成樹狀結構
比較規則默認數字從小到大排序，字符與字符串按照ASCII中數字的升序排列
添加時會根據紅黑規則調整
自定義類型需指定規則
比較器會返回一個數字，負就存在左分支，正就存在右分支，0捨棄不存

https://www.bilibili.com/video/BV17F411T7Ao?spm_id_from=333.788.videopod.episodes&vd_source=c0c11fbb5116c75e9f118daaa24dccff&p=198