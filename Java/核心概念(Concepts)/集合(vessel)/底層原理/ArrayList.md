創建集合時，底層會產生一長度為0的數組，直到第一次添加元素時，會再創建一個長度為10的數組，直到裝滿後其會再創建一個長度為當下1.5倍的數組，在此之前會判別，如果1.5倍無法滿足需求，則擴容就以實際情況為準，集合不是這個數組，而是這個數組的0索引到最後一個不為空的索引。

https://www.bilibili.com/video/BV17F411T7Ao?spm_id_from=333.788.videopod.episodes&vd_source=c0c11fbb5116c75e9f118daaa24dccff&p=190