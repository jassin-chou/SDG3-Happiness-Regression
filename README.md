# 🌍 SDG3 World Happiness Regression Analysis

分析 2015–2019 年世界幸福報告資料，探討 GDP、健康、自由等因素對幸福感的影響，並以 Random Forest Regressor 建立預測模型。

---

## 📁 專案結構

```
archive/
├── sdg3_happiness_regression_midterm.py   # 主程式
├── 2015.csv                               # 世界幸福報告資料
├── 2016.csv
├── 2017.csv
├── 2018.csv
├── 2019.csv
├── requirements.txt                       # 套件清單
└── README.md
```

---

## ⚙️ 環境建置

### 1. 建立虛擬環境

```bash
python -m venv venv
```

### 2. 啟動虛擬環境

**Windows：**
```bash
venv\Scripts\activate
```

**Mac / Linux：**
```bash
source venv/bin/activate
```

### 3. 安裝套件

```bash
pip install -r requirements.txt
```

### 4. 執行程式

```bash
python sdg3_happiness_regression_midterm.py
```

---

## 📊 模型結果

| 指標 | 數值 |
|------|------|
| R² (Test) | 0.7617 |
| RMSE | 0.5606 |
| MAE | 0.4289 |
| 5-Fold CV R² | 0.7774 ± 0.0474 |

### 特徵重要性

| 排名 | 特徵 | 重要性 |
|------|------|--------|
| 1 | GDP per Capita | 44.7% |
| 2 | Health (Life Expectancy) | 30.4% |
| 3 | Freedom | 10.0% |
| 4 | Social Support | 6.2% |
| 5 | Generosity | 4.5% |
| 6 | Corruption | 4.2% |

---

## 🔍 資料來源

[World Happiness Report – Kaggle](https://www.kaggle.com/datasets/unsdsn/world-happiness)

---

## 📌 備註

- 資料為 2015–2019 年，共 782 筆，清理後保留 627 筆
- 2017 年資料欄位不同，部分欄位以中位數補值
- 使用 `MinMaxScaler` 對特徵進行標準化
