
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

## 表二：Pandas（資料處理）

```
import pandas as pd
```

|函式／屬性|作用|範例|
|---|---|---|
|`pd.read_csv()`|讀取 CSV|`pd.read_csv("data.csv")`|
|`pd.read_excel()`|讀取 Excel|`pd.read_excel("data.xlsx")`|
|`pd.DataFrame()`|建立表格|`pd.DataFrame(data)`|
|`df.to_csv()`|輸出 CSV|`df.to_csv("out.csv", index=False)`|
|`df.head()` / `df.tail()`|查看前／後幾筆|`df.head()`|
|`df.shape`|查看列數與欄數|`df.shape`|
|`df.columns`|查看欄位名稱|`df.columns`|
|`df.dtypes`|查看欄位資料型別|`df.dtypes`|
|`df.info()`|查看資料結構與非空值|`df.info()`|
|`df.describe()`|數值統計摘要|`df.describe()`|
|`df["欄位"]`|取得單一欄位|`df["評分"]`|
|`df[["A", "B"]]`|取得多個欄位|`df[["年份", "評分"]]`|
|`df.loc[]`|依標籤取資料|`df.loc[0, "評分"]`|
|`df.iloc[]`|依位置取資料|`df.iloc[0, 1]`|
|`df.drop()`|刪除列或欄|`df.drop(columns=["ID"])`|
|`df.rename()`|修改欄位名稱|`df.rename(columns={"A": "B"})`|
|`df.sort_values()`|排序|`df.sort_values("評分")`|
|`df.isna().sum()`|計算各欄缺失值數量|`df.isna().sum()`|
|`df.dropna()`|刪除缺失值|`df.dropna()`|
|`df.fillna()`|填補缺失值|`df.fillna(0)`|
|`df.drop_duplicates()`|移除重複列|`df.drop_duplicates()`|
|`df.astype()`|轉換資料型別|`df.astype({"年份": int})`|
|`pd.get_dummies()`|類別變數 One-Hot 編碼|`pd.get_dummies(df["類別"])`|
|`df.groupby()`|依類別分組|`df.groupby("年份").size()`|
|`df.value_counts()`|計算各值出現次數|`df["評分"].value_counts()`|
|`df.corr()`|計算數值欄位相關係數|`df.corr(numeric_only=True)`|

## 表三：Matplotlib（資料視覺化）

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

## 表四：機器學習常用組合

|機器學習情境|常用函式組合|作用|
|---|---|---|
|讀取資料集|`pd.read_csv()` → `df.head()`|載入資料並初步檢查|
|了解資料規模|`df.shape`、`df.info()`、`df.describe()`|查看資料量、型別與統計摘要|
|分離特徵與目標|`df.drop()`、`df["欄位"]`|建立特徵 `X` 與標籤 `y`|
|處理缺失值|`df.isna().sum()` → `df.fillna()`|找出並處理缺失資料|
|處理類別特徵|`pd.get_dummies()`|將類別資料轉成數值特徵|
|計算特徵平均與標準差|`np.mean()`、`np.std()`|為標準化做準備|
|標準化特徵|`(X - mean) / std`|將特徵轉換至相近尺度|
|查看陣列形狀|`X.shape`、`X.reshape()`|確認模型輸入的維度|
|選取符合條件的樣本|`mask = X > 0` → `X[mask]`|篩選資料或節點內樣本|
|統計類別數量|`df.groupby().size()`、`value_counts()`|分析類別分布|
|觀察數值分布|`plt.hist()`|查看特徵或預測誤差的分布|
|觀察特徵關係|`plt.scatter()`、`df.corr()`|分析特徵間的關係|
|觀察資料趨勢|`plt.plot()`|繪製時間趨勢或 Loss 曲線|
|比較不同類別|`plt.bar()`|比較類別數量或指標|
|切分訓練集與測試集|`train_test_split()`|評估模型對未見資料的表現|
|訓練與預測|`model.fit()`、`model.predict()`|訓練模型並產生預測|
|評估分類模型|`accuracy_score()`、`classification_report()`|評估分類結果|
|評估回歸模型|`mean_squared_error()`、`mean_absolute_error()`|計算預測誤差|

建議優先熟記： NumPy 的 `array()`、`shape`、`reshape()`、`mean()`、`std()`；Pandas 的 `read_csv()`、`loc`、`groupby()`、`dropna()`；Matplotlib 的 `plot()`、`bar()`、`scatter()`、`hist()`。這些已足以應付許多入門機器學習資料處理與分析任務。