
```
import pandas as pd
```

| 函式／屬性                     | 作用              | 範例                                  |
| ------------------------- | --------------- | ----------------------------------- |
| `pd.read_csv()`           | 讀取 CSV          | `pd.read_csv("data.csv")`           |
| `pd.read_excel()`         | 讀取 Excel        | `pd.read_excel("data.xlsx")`        |
| `pd.DataFrame()`          | 建立表格            | `pd.DataFrame(data)`                |
| `df.to_csv()`             | 輸出 CSV          | `df.to_csv("out.csv", index=False)` |
| `df.head()` / `df.tail()` | 查看前／後幾筆         | `df.head()`                         |
| `df.shape`                | 查看列數與欄數         | `df.shape`                          |
| `df.columns`              | 查看欄位名稱          | `df.columns`                        |
| `df.dtypes`               | 查看欄位資料型別        | `df.dtypes`                         |
| `df.info()`               | 查看資料結構與非空值      | `df.info()`                         |
| `df.describe()`           | 數值統計摘要          | `df.describe()`                     |
| `df["欄位"]`                | 取得單一欄位          | `df["評分"]`                          |
| `df[["A", "B"]]`          | 取得多個欄位          | `df[["年份", "評分"]]`                  |
| `df.loc[]`                | 依標籤取資料          | `df.loc[0, "評分"]`                   |
| `df.iloc[]`               | 依位置取資料          | `df.iloc[0, 1]`                     |
| `df.drop()`               | 刪除列或欄           | `df.drop(columns=["ID"])`           |
| `df.rename()`             | 修改欄位名稱          | `df.rename(columns={"A": "B"})`     |
| `df.sort_values()`        | 排序              | `df.sort_values("評分")`              |
| `df.isna().sum()`         | 計算各欄缺失值數量       | `df.isna().sum()`                   |
| `df.dropna()`             | 刪除缺失值           | `df.dropna()`                       |
| `df.fillna()`             | 填補缺失值           | `df.fillna(0)`                      |
| `df.drop_duplicates()`    | 移除重複列           | `df.drop_duplicates()`              |
| `df.astype()`             | 轉換資料型別          | `df.astype({"年份": int})`            |
| `pd.get_dummies()`        | 類別變數 One-Hot 編碼 | `pd.get_dummies(df["類別"])`          |
| `df.groupby()`            | 依類別分組           | `df.groupby("年份").size()`           |
| `df.value_counts()`       | 計算各值出現次數        | `df["評分"].value_counts()`           |
| `df.corr()`               | 計算數值欄位相關係數      | `df.corr(numeric_only=True)`        |

