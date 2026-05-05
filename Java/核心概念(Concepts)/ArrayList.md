#資料結構 #集合  
創建集合時，底層會產生一長度為0的數組
直到第一次添加元素時，會再創建一個數組，直到裝滿後，其會再創建一個更長的數組
在擴容之前會判別，如果新數組無法滿足需求，則擴容長度就以實際情況為準
集合不是這個數組，而是這個數組的0索引到最後一個不為空的索引

https://www.bilibili.com/video/BV17F411T7Ao?spm_id_from=333.788.videopod.episodes&vd_source=c0c11fbb5116c75e9f118daaa24dccff&p=190