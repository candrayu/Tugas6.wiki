1. Buat dataset sederhana dengan minimal 20 data yang berisi:
   - Variabel independen (X) : No, Tahun, Jumlah Iklan
   - Variabel dependen (Y) : Penjualan Semua variabel bertipe data numerik
2. Lakukan analisis regresi linear menggunakan Excell dengan melakukan prediksi tahun setelahnya.
3. Visualkan dan Interpretasikan hasilnya

---

## 1. Data 


📊 Dataset Iklan & Penjualan (2005–2024)
📝 Metadata
Judul: Dataset Jumlah Iklan dan Penjualan Tahunan

Deskripsi: Dataset ini berisi informasi jumlah iklan (dalam juta) dan penjualan (dalam juta) dari tahun 2005 hingga 2024. Dataset ini digunakan untuk analisis regresi linear untuk melihat pengaruh jumlah iklan terhadap penjualan.

Jumlah Data: 20 baris

Variabel:

No (Integer): Nomor urut data

Tahun (Integer): Tahun pengamatan

Jumlah Iklan (juta) (Float): Total jumlah iklan yang dikeluarkan (dalam jutaan)

Penjualan (juta) (Float): Total penjualan yang diperoleh (dalam jutaan)

Tipe Data: Numerik (Integer & Float)

Sumber: Data simulasi (dibuat untuk keperluan analisis akademik)

| No | Tahun | Jumlah Iklan (juta) | Penjualan (juta) |
|----|-------|----------------------|------------------|
| 1  | 2005  | 2.1                  | 21.5             |
| 2  | 2006  | 2.4                  | 22.8             |
| 3  | 2007  | 2.5                  | 23.0             |
| 4  | 2008  | 2.6                  | 23.5             |
| 5  | 2009  | 2.8                  | 24.1             |
| 6  | 2010  | 3.0                  | 25.0             |
| 7  | 2011  | 3.3                  | 26.0             |
| 8  | 2012  | 3.5                  | 27.2             |
| 9  | 2013  | 3.7                  | 28.1             |
| 10 | 2014  | 4.0                  | 29.0             |
| 11 | 2015  | 4.2                  | 30.5             |
| 12 | 2016  | 4.4                  | 31.0             |
| 13 | 2017  | 4.7                  | 32.4             |
| 14 | 2018  | 5.0                  | 33.5             |
| 15 | 2019  | 5.3                  | 34.8             |
| 16 | 2020  | 5.5                  | 36.0             |
| 17 | 2021  | 5.8                  | 37.2             |
| 18 | 2022  | 6.0                  | 38.5             |
| 19 | 2023  | 6.3                  | 39.8             |
| 20 | 2024  | 6.6                  | 41.0             |

---

## 2. Analisi Regresi

📈 Hasil Regresi Linear — Jumlah Iklan vs Penjualan
🔢 Regression Statistics


| Statistik             | Nilai         |
|----------------------|---------------|
| Multiple R           | 0.999181253   |
| R Square             | 0.998363177   |
| Adjusted R Square    | 0.998272242   |
| Standard Error       | 0.256201682   |
| Observations         | 20            |

📊 ANOVA Table


| Sumber       | df  | SS           | MS           | F            | Significance F     |
|--------------|-----|--------------|--------------|--------------|--------------------|
| Regression   | 1   | 720.6479926  | 720.6479926  | 10978.91004  | 1.56535E-26        |
| Residual     | 18  | 1.181507437  | 0.065639302  |              |                    |
| Total        | 19  | 721.8295     |              |              |                    |

📐 Koefisien Regresi

| Variabel             | Koefisien       | Std. Error      | t Stat         | P-value        | Lower 95%       | Upper 95%       |
|----------------------|------------------|------------------|------------------|------------------|------------------|------------------|
| Intercept            | 11.99257632       | 0.183375559      | 65.39898969     | 7.41062E-23     | 11.60731856      | 12.37783407      |
| Jumlah Iklan (juta)  | 4.361391561       | 0.041624158      | 104.7802942     | 1.56535E-26     | 4.27394245       | 4.448840673      |

🧮 Persamaan Regresi Linear
Penjualan (juta) = 11.99 + 4.36 × Jumlah Iklan (juta)

---

🔍 Interpretasi Hasil Regresi Linear

🔹 1. Regression Statistics

| Statistik            | Nilai       | Penjelasan                                                                 |
|----------------------|-------------|----------------------------------------------------------------------------|
| Multiple R           | 0.99918     | Korelasi antara Jumlah Iklan dan Penjualan sangat kuat (hampir sempurna). |
| R Square (R²)        | 0.99836     | Sekitar 99.84% variasi penjualan dijelaskan oleh jumlah iklan.            |
| Adjusted R Square    | 0.99827     | R² yang disesuaikan, tetap sangat tinggi. Menunjukkan model tidak overfit.|
| Standard Error       | 0.2562      | Rata-rata kesalahan prediksi; kecil berarti prediksi mendekati nilai asli.|
| Observations         | 20          | Jumlah data yang dianalisis.                                               |

🔹 2. ANOVA (Analysis of Variance)

| Komponen      | Nilai       | Penjelasan                                                                       |
|---------------|-------------|----------------------------------------------------------------------------------|
| Regression df | 1           | Model hanya menggunakan 1 variabel independen.                                  |
| Residual df   | 18          | Sisa derajat kebebasan = total data - jumlah variabel - 1.                      |
| F-Statistic   | 10,978.91   | Nilai F sangat tinggi, menunjukkan model sangat signifikan secara statistik.    |
| Significance F| 1.56×10⁻²⁶  | Nilai p < 0.05, berarti hubungan antara jumlah iklan dan penjualan signifikan. |

🔹 3. Koefisien Regresi

| Komponen             | Nilai      | Penjelasan                                                                 |
|----------------------|------------|----------------------------------------------------------------------------|
| Intercept (α)        | 11.99      | Saat jumlah iklan = 0, penjualan diprediksi sebesar 11.99 juta.           |
| Jumlah Iklan (β)     | 4.36       | Setiap kenaikan 1 juta iklan meningkatkan penjualan sekitar 4.36 juta.    |
| Standard Error (β)   | 0.0416     | Ketidakpastian estimasi koefisien.                                        |
| t Stat               | 104.78     | Nilai tinggi menunjukkan koefisien signifikan.                            |
| P-value              | 1.56×10⁻²⁶ | Koefisien sangat signifikan secara statistik (p < 0.05).                  |
| Confidence Interval  | (4.27, 4.45)| Dengan 95% keyakinan, nilai koefisien β berada dalam rentang ini.         |

🔹 4. Persamaan Regresi
Y = 11.99 + 4.36 × X

Y: Penjualan (dalam juta)

X: Jumlah Iklan (dalam juta)

Contoh Prediksi:

Jika jumlah iklan tahun 2025 diprediksi 6.9 juta, maka:

text
Copy
Edit
Y = 11.99 + (4.36 × 6.9)
Y ≈ 11.99 + 30.08 = 42.07 juta


🔹 Kesimpulan Umum


✅ Model regresi ini sangat kuat dan akurat.

✅ Jumlah iklan berpengaruh signifikan terhadap penjualan.

✅ Cocok digunakan untuk prediksi penjualan di masa depan berdasarkan jumlah iklan.


---

## Hasil Visualisasi 

![image](https://github.com/candrayu/TugasVinix7/blob/main/WhatsApp%20Image%202025-04-16%20at%2020.43.55_96c25ce1.jpg)


📈 Interpretasi Grafik

Titik-titik biru menunjukkan data aktual penjualan berdasarkan jumlah iklan dari tahun ke tahun.

Garis merah merupakan hasil regresi linear yang memodelkan hubungan antara jumlah iklan dan penjualan.

Terlihat bahwa seluruh titik data sangat dekat dengan garis regresi, yang mengindikasikan bahwa model regresi sangat akurat dalam memprediksi penjualan.

Tren garis menunjukkan bahwa semakin besar jumlah iklan (dalam juta), maka penjualan juga meningkat secara signifikan.

Dengan kata lain, grafik ini mendukung kesimpulan statistik sebelumnya bahwa jumlah iklan memiliki pengaruh positif dan signifikan terhadap penjualan.