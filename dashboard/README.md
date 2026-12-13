# Cryptocurrency Analytics Dashboard

## Overview

Cryptocurrency Analytics Dashboard merupakan dashboard interaktif yang dikembangkan menggunakan Microsoft Power BI untuk menyajikan hasil analisis data historis cryptocurrency.

Dashboard ini mengintegrasikan tiga pendekatan utama Enterprise Analytics, yaitu Descriptive Analytics, Predictive Analytics, dan Prescriptive Analytics untuk memahami performa pasar, mengevaluasi hasil prediksi harga, serta mendukung pengambilan keputusan berbasis data.

## Dashboard Objectives

- Menganalisis performa historis cryptocurrency.
- Mengidentifikasi karakteristik return dan risiko cryptocurrency.
- Mengevaluasi performa model prediksi harga cryptocurrency.
- Mengidentifikasi fitur yang berpengaruh terhadap hasil prediksi.
- Menghasilkan simulasi rekomendasi investasi berdasarkan hasil analisis.
- Menyajikan informasi melalui visualisasi yang interaktif dan informatif.

## Dashboard Access

Dashboard interaktif dapat diakses secara publik melalui tautan berikut:

**[Access Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiY2M1OWUzZTAtYWUwZi00MmI0LThlZmUtYmFmY2I4M2YxNDI5IiwidCI6IjM0ODViOTYzLTgyYmEtNGE2Zi04MTBmLWI1Y2MyMjZmZjg5OCIsImMiOjEwfQ%3D%3D)**

Pengguna dapat mengakses dashboard untuk melakukan eksplorasi data melalui fitur navigasi, slicer, filter, dan visualisasi interaktif.

File Microsoft Power BI juga tersedia untuk diunduh:

**[Download Power BI File (.pbix)](2802401953_dashboard.pbix)**

## Dashboard Visualization

### 1. Descriptive Analytics

Descriptive Analytics bertujuan untuk memahami kondisi dan performa historis pasar cryptocurrency berdasarkan data yang telah melalui proses preprocessing.

![Descriptive Analytics](Descriptive_Analytics.png)

#### Key Performance Indicators (KPIs)

- Total Cryptocurrencies
- Total Historical Records
- Average Daily Return
- Average Daily Volatility

#### Data Visualization

| Visualization | Description |
|---|---|
| Top 10 Cryptocurrencies by Average Market Cap | Menampilkan sepuluh cryptocurrency dengan rata-rata kapitalisasi pasar tertinggi. |
| Top 10 Cryptocurrencies by Average Daily Return | Mengidentifikasi cryptocurrency dengan rata-rata return harian tertinggi. |
| Top 10 Cryptocurrencies by Daily Volatility | Membandingkan tingkat volatilitas sebagai indikator risiko historis cryptocurrency. |
| Historical Cryptocurrency Price Trend | Menampilkan perubahan harga cryptocurrency berdasarkan periode historis. |

#### Analytical Objective

Memberikan pemahaman mengenai performa pasar, karakteristik return, tingkat risiko, dan pergerakan harga historis cryptocurrency.

---

### 2. Predictive Analytics

Predictive Analytics bertujuan untuk mengevaluasi kemampuan model dalam memprediksi harga cryptocurrency berdasarkan data historis dan fitur yang telah dipersiapkan melalui proses feature engineering.

![Predictive Analytics](Predictive_Analytics.png)

#### Key Performance Indicators (KPIs)

- Best Model by RMSE
- Best Model R-Squared
- Best Model RMSE

#### Predictive Models

- Multiple Linear Regression
- Random Forest Regression
- Naive Forecasting (Baseline Model)

#### Data Visualization

| Visualization | Description |
|---|---|
| Actual vs Predicted Cryptocurrency Price | Membandingkan harga aktual dengan hasil prediksi model. |
| Model Performance Comparison (RMSE) | Membandingkan tingkat kesalahan prediksi dari setiap model. |
| Random Forest Feature Importance | Mengidentifikasi kontribusi relatif setiap fitur dalam model Random Forest Regression. |

#### Analytical Objective

Mengidentifikasi model dengan performa terbaik berdasarkan hasil evaluasi serta memahami faktor yang berkontribusi terhadap prediksi harga cryptocurrency.

---

### 3. Prescriptive Analytics

Prescriptive Analytics bertujuan untuk mendukung pengambilan keputusan melalui pendekatan penilaian cryptocurrency berdasarkan investment score, return, volatilitas, dan klasifikasi risiko.

![Prescriptive Analytics](Prescriptive_Analytics.png)

#### Key Performance Indicators (KPIs)

- Best Investment Cryptocurrency
- Best Investment Score
- Best Investment Risk Category

#### Data Visualization

| Visualization | Description |
|---|---|
| Top 10 Cryptocurrency Investment Scores | Menampilkan sepuluh cryptocurrency dengan investment score tertinggi berdasarkan metode penilaian yang digunakan. |
| Risk vs Return Analysis | Menggambarkan hubungan antara rata-rata return harian dan volatilitas cryptocurrency. |
| Cryptocurrency Investment Recommendations | Menampilkan peringkat, investment score, return, volatilitas, kategori risiko, dan simulasi rekomendasi. |

#### Risk Classification

| Risk Category | Description |
|---|---|
| Low Risk - Low Return | Risiko relatif rendah dengan return relatif rendah. |
| Low Risk - High Return | Risiko relatif rendah dengan return relatif tinggi. |
| High Risk - Low Return | Risiko relatif tinggi dengan return relatif rendah. |
| High Risk - High Return | Risiko relatif tinggi dengan return relatif tinggi. |

#### Analytical Objective

Menghasilkan simulasi pendukung pengambilan keputusan berdasarkan kombinasi performa historis, tingkat risiko, dan hasil penilaian cryptocurrency.

## Interactive Features

Dashboard menyediakan beberapa fitur interaktif untuk mempermudah eksplorasi data:

- **Page Navigation:** Memungkinkan pengguna berpindah antara Descriptive, Predictive, dan Prescriptive Analytics.
- **Cryptocurrency Slicer:** Memungkinkan pengguna memilih cryptocurrency yang ingin dianalisis.
- **Risk Category Slicer:** Memungkinkan pengguna melakukan filtering berdasarkan kategori risiko.
- **Interactive Visualizations:** Mendukung eksplorasi informasi melalui grafik, tabel, dan indikator performa.
- **Dynamic KPIs:** Menampilkan indikator yang dapat menyesuaikan dengan filter sesuai konfigurasi interaksi dashboard.

## Dashboard Data Sources

Dashboard menggunakan enam dataset hasil pengolahan dan analisis dari Python Notebook.

| Dataset | Purpose |
|---|---|
| Crypto_Cleaned_Data.csv | Data historis cryptocurrency yang telah dibersihkan. |
| Crypto_Descriptive_Analytics.csv | Hasil analisis deskriptif cryptocurrency. |
| Crypto_Prediction_Results.csv | Hasil prediksi harga cryptocurrency. |
| Crypto_Model_Evaluation.csv | Hasil evaluasi performa model prediksi. |
| Crypto_Feature_Importance.csv | Hasil analisis feature importance. |
| Crypto_Investment_Recommendations.csv | Hasil penilaian dan simulasi rekomendasi cryptocurrency. |

Seluruh dataset hasil pengolahan tersedia pada folder:

[Processed Datasets](../data/processed/)

## Tools and Technologies

- Microsoft Power BI Desktop
- Power BI Service
- Data Analysis Expressions (DAX)
- Power Query
- Python
- Google Colab
- CSV Dataset

## Dashboard Files

| File Name | Description |
|---|---|
| 2802401953_dashboard.pbix | File utama Microsoft Power BI. |
| Descriptive_Analytics.png | Screenshot halaman Descriptive Analytics. |
| Predictive_Analytics.png | Screenshot halaman Predictive Analytics. |
| Prescriptive_Analytics.png | Screenshot halaman Prescriptive Analytics. |
| README.md | Dokumentasi dashboard. |

## Conclusion

Cryptocurrency Analytics Dashboard mengintegrasikan Descriptive Analytics, Predictive Analytics, dan Prescriptive Analytics dalam satu platform visualisasi interaktif.

Dashboard ini membantu pengguna memahami performa historis cryptocurrency, mengevaluasi hasil prediksi harga, serta memperoleh informasi pendukung pengambilan keputusan berdasarkan analisis risiko dan return.

## Disclaimer

Dashboard ini dikembangkan untuk keperluan akademik dalam Final Examination Project mata kuliah Enterprise Analytics.

Seluruh hasil analisis, prediksi, investment score, klasifikasi risiko, dan rekomendasi merupakan simulasi berdasarkan data historis. Kategori risiko bersifat relatif terhadap dataset yang digunakan dan tidak menjamin performa cryptocurrency pada masa mendatang.

Hasil penelitian ini bukan merupakan rekomendasi investasi aktual.
