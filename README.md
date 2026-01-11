# **📊 Netflix Content Dashboard (Power BI)**
### 📌 Deskripsi

Proyek ini menganalisis dataset Netflix dengan tujuan mengeksplorasi distribusi dan tren konten berdasarkan tahun, bulan, negara, genre, dan rating.
Dashboard dibuat menggunakan Power BI untuk memberikan insight visual yang mudah dipahami.

Dataset: Netflix Movies and TV Shows on Kaggle
https://www.kaggle.com/api/v1/datasets/download/shivamb/netflix-shows

### ⚙️ Data Preparation

Langkah-langkah yang dilakukan sebelum visualisasi.

Cleaning & Preparation data (Python)

1. Missing value handling
2. Text preprocessing
3. Data type conversion
4. Feature engineering

Transformasi Data (Power BI)

1. Membuat Field Parameter (Year vs Month) untuk interaktif slicer di Power BI.
2. Membuat measure DAX untuk menghitung jumlah Movie & TV Show.
3. Split kolom Genre

### 📊 Insight Visualisasi

Dashboard terdiri dari beberapa komponen utama:

1. Line Chart (Tren Movie vs TV Show)
2. Map Chart (Sebaran Konten per Negara)
3. Stacked Column Chart (Top Country)
4. Stacked Bar Chart (Top Genre)
5. Donut Chart (Rating konten)
6. Cards (Total Konten)


### 📈 Hasil Insight Utama

1. Netflix mengalami lonjakan konten sejak tahun 2016.
2. Movie masih lebih dominan dibanding TV Show, tapi gap semakin kecil.
3. Konten internasional (non-US) makin banyak, terutama dari India.
4. Target audiens utama Netflix adalah dewasa & remaja.

### 📚 Tools

Python (untuk cleaning & preprocessing).

Power BI (untuk visualisasi & dashboard interaktif).

### Dasboard Preview

TAHUN
![Netflixtahun Dashboard](https://github.com/yazidabd/Netflix-Content-Dasboard/blob/main/Assets/Netflix%20Content%20Dasboard%20-%20Year.png?raw=true)

BULAN
![Netflixbulan Dashboard](https://github.com/yazidabd/Netflix-Content-Dasboard/blob/main/Assets/Netflix%20Content%20Dasboard%20-%20Month.png?raw=true)
