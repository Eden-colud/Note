
```
import matplotlib.pyplot as plt
```

|函式|作用|範例|
|---|---|---|
|`plt.figure()`|建立圖形、設定大小|`plt.figure(figsize=(8, 4))`|
|`plt.plot()`|繪製折線圖|`plt.plot(x, y)`|
|`plt.bar()`|繪製長條圖|`plt.bar(x, y)`|
|`plt.scatter()`|繪製散佈圖|`plt.scatter(x, y)`|
|`plt.hist()`|繪製直方圖|`plt.hist(x, bins=10)`|
|`plt.title()`|設定圖表標題|`plt.title("Loss")`|
|`plt.xlabel()`|設定 X 軸名稱|`plt.xlabel("Epoch")`|
|`plt.ylabel()`|設定 Y 軸名稱|`plt.ylabel("Loss")`|
|`plt.legend()`|顯示圖例|`plt.legend()`|
|`plt.grid()`|顯示網格|`plt.grid(True)`|
|`plt.xlim()` / `plt.ylim()`|設定座標範圍|`plt.ylim(0, 10)`|
|`plt.xticks()` / `plt.yticks()`|設定座標刻度|`plt.xticks([1, 2, 3])`|
|`plt.subplot()`|建立多個子圖|`plt.subplot(1, 2, 1)`|
|`plt.subplots()`|建立圖形與子圖物件|`fig, axes = plt.subplots(1, 2)`|
|`plt.tight_layout()`|自動調整版面|`plt.tight_layout()`|
|`plt.savefig()`|儲存圖表|`plt.savefig("plot.png")`|
|`plt.show()`|顯示圖表|`plt.show()`|
