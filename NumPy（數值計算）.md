
```
import numpy as np
```

|函式／屬性|作用|範例|
|---|---|---|
|`np.array()`|建立陣列|`np.array([1, 2, 3])`|
|`np.zeros()`|建立全 0 陣列|`np.zeros((2, 3))`|
|`np.ones()`|建立全 1 陣列|`np.ones(5)`|
|`np.arange()`|依間距產生數值|`np.arange(0, 10, 2)`|
|`np.linspace()`|平均產生指定數量的數值|`np.linspace(0, 1, 5)`|
|`np.random.rand()`|產生均勻分布隨機數|`np.random.rand(2, 3)`|
|`.shape`|查看陣列形狀|`X.shape`|
|`.ndim`|查看維度數|`X.ndim`|
|`.size`|查看元素總數|`X.size`|
|`.dtype`|查看資料型別|`X.dtype`|
|`.reshape()`|改變陣列形狀|`X.reshape(-1, 1)`|
|`.flatten()`|攤平成一維陣列|`X.flatten()`|
|`.T`|轉置|`X.T`|
|`np.mean()`|計算平均值|`np.mean(X, axis=0)`|
|`np.median()`|計算中位數|`np.median(X)`|
|`np.std()`|計算標準差|`np.std(X, axis=0)`|
|`np.var()`|計算變異數|`np.var(X)`|
|`np.sum()`|加總|`np.sum(X)`|
|`np.min()` / `np.max()`|最小值／最大值|`np.max(X)`|
|`np.argmax()` / `np.argmin()`|最大值／最小值的索引|`np.argmax(X)`|
|`np.exp()` / `np.log()`|指數／自然對數|`np.log(X)`|
|`np.where()`|依條件選擇值|`np.where(X > 0, 1, 0)`|
|`np.concatenate()`|串接陣列|`np.concatenate([a, b])`|
|`np.dot()` / `@`|點積／矩陣乘法|`A @ B`|
|`np.linalg.norm()`|計算範數|`np.linalg.norm(X)`|
