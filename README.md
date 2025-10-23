# Statistik Dasar Untuk Data Analysis

Repository ini dirancang untuk pembelajaran **Statistik Dasar** menggunakan **Excel dan Python (pandas, numpy, matplotlib)**. Fokusnya adalah memahami konsep mean, median, standar deviasi, distribusi, serta cara menganalisis pola data untuk mendapatkan insight.

---

## 📚 Ringkasan

* **Topik utama:** ukuran pemusatan (mean, median, mode), ukuran penyebaran (variance, SD, range, IQR), distribusi data (normal, skewed), korelasi, dan visualisasi distribusi.
* **Tools:** Excel (untuk eksplorasi manual) & Python (untuk automasi dan visualisasi).
* **Output akhir:** notebook analisis, file Excel analisis statistik, grafik distribusi, serta laporan insight.

---

## 🎯 Learning goals (hasil belajar)

1. Memahami konsep statistik deskriptif dasar.
2. Menghitung mean, median, mode, variance, dan standar deviasi secara manual (Excel) dan otomatis (Python).
3. Mengenali jenis distribusi (normal, skewed) dan memvisualisasikannya.
4. Menghitung korelasi antar variabel dan interpretasinya.
5. Mengidentifikasi outlier dan dampaknya terhadap analisis.
6. Membuat laporan insight dari hasil statistik dan visualisasi.
7. Menyusun workflow analisis di Excel & Python.

---

## ✅ Prasyarat

* Dasar Excel: formula, tabel, grafik.
* Dasar Python: pandas, numpy, matplotlib.
* Git & GitHub.

---

## 📁 Struktur repository (template)

```
statistik-dasar/
├─ README.md
├─ dataset/
│  └─ sample_data.csv
├─ notebooks/
│  ├─ 01-descriptive-statistics.ipynb
│  ├─ 02-distribution-visualization.ipynb
│  └─ 03-correlation-outlier-analysis.ipynb
├─ excel/
│  ├─ statistik_dasar.xlsx
│  └─ visualisasi_distribusi.xlsx
├─ src/
│  ├─ __init__.py
│  ├─ descriptive.py         # mean, median, sd, range, iqr
│  ├─ distribution.py        # plotting histogram, boxplot
│  └─ correlation.py         # pearson, spearman correlation
├─ scripts/
│  └─ summary_report.py      # generate insight text from data
└─ examples/
   └─ figures/
```

---

## 🔧 Setup cepat (Python)

### 1) Install environment

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn jupyterlab
```

### 2) Jalankan Jupyter Lab

```bash
jupyter lab
```

---

## 📊 Contoh fungsi Python (src/descriptive.py)

```python
import numpy as np
import pandas as pd

def mean(series: pd.Series):
    return np.mean(series)

def median(series: pd.Series):
    return np.median(series)

def mode(series: pd.Series):
    return series.mode().iloc[0] if not series.mode().empty else None

def variance(series: pd.Series):
    return np.var(series, ddof=1)

def std_dev(series: pd.Series):
    return np.std(series, ddof=1)

def summary(df: pd.DataFrame):
    return df.describe().T[['mean','std','min','25%','50%','75%','max']]
```

---

## 📈 Visualisasi distribusi (src/distribution.py)

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_histogram(df, column, bins=30):
    plt.figure(figsize=(8,4))
    sns.histplot(df[column], bins=bins, kde=True)
    plt.title(f'Distribusi {column}')
    plt.xlabel(column)
    plt.ylabel('Frekuensi')
    plt.tight_layout()
    plt.show()


def plot_boxplot(df, column):
    plt.figure(figsize=(6,3))
    sns.boxplot(x=df[column])
    plt.title(f'Boxplot {column}')
    plt.tight_layout()
    plt.show()
```

---

## 🔍 Korelasi & Outlier (src/correlation.py)

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd


def correlation_matrix(df: pd.DataFrame):
    corr = df.corr(numeric_only=True)
    plt.figure(figsize=(6,5))
    sns.heatmap(corr, annot=True, cmap='coolwarm', fmt='.2f')
    plt.title('Correlation Matrix')
    plt.tight_layout()
    plt.show()
    return corr


def detect_outliers_iqr(series: pd.Series):
    Q1, Q3 = series.quantile([0.25, 0.75])
    IQR = Q3 - Q1
    lower, upper = Q1 - 1.5*IQR, Q3 + 1.5*IQR
    return series[(series < lower) | (series > upper)]
```

---

## 📘 Excel Guide

### Rumus yang digunakan:

| Konsep          | Rumus Excel              |
| --------------- | ------------------------ |
| Mean            | `=AVERAGE(range)`        |
| Median          | `=MEDIAN(range)`         |
| Mode            | `=MODE.SNGL(range)`      |
| Variance        | `=VAR.S(range)`          |
| Standar Deviasi | `=STDEV.S(range)`        |
| Korelasi        | `=CORREL(array1,array2)` |

Tambahkan tabel & chart:

* Histogram harga → gunakan *Data Analysis Toolpak* → Histogram.
* Boxplot → *Insert → Chart → Box & Whisker* (Excel 2016+).

---

## 🧪 Latihan (Exercises)

1. Hitung mean, median, dan SD kolom `price` secara manual di Excel.
2. Bandingkan hasil dengan output Python (`df['price'].mean()`).
3. Visualisasikan distribusi `mileage` dengan histogram dan boxplot.
4. Hitung korelasi `price` vs `mileage` dan interpretasikan arah hubungan.
5. Temukan outlier dengan metode IQR dan hitung persentasenya.

---

## 📈 Project mini (capstone)

* **Analisis Penjualan Mobil:**

  * Hitung statistik deskriptif per `brand`.
  * Tampilkan perbandingan rata-rata `price` antar tahun.
  * Identifikasi outlier harga.
  * Visualisasikan distribusi `price`.
  * Laporkan insight di README / notebook akhir.

---

## 🔍 Tips & Best Practices

* Gunakan `describe()` untuk overview cepat dataset.
* Gunakan boxplot untuk melihat outlier dan spread data.
* Pastikan skala data konsisten sebelum interpretasi korelasi.
* Jangan hanya melihat angka — tambahkan konteks bisnis.

---

## 📎 Resource

* Khan Academy: Statistik Dasar
* Python Pandas Docs: [https://pandas.pydata.org](https://pandas.pydata.org)
* Seaborn: [https://seaborn.pydata.org](https://seaborn.pydata.org)
* Excel Data Analysis Toolpak: [https://support.microsoft.com/en-us/office/](https://support.microsoft.com/en-us/office/)

---

