# Pizza Sales Performance Dashboard

# Project Overview
Proyek ini menganalisis performa penjualan pizza selama periode **Januari–Desember 2015**. Tujuan utama proyek adalah mengevaluasi total pendapatan, jumlah pesanan, rata-rata nilai pesanan, jumlah pizza yang terjual berdasarkan kategori, perkembangan pendapatan bulanan, serta kontribusi setiap menu dan ukuran pizza terhadap penjualan. Proses pengolahan data dan pembuatan dashboard interaktif dilakukan menggunakan **Microsoft Excel**.
---

## Dataset

| Kolom | Keterangan |
|---|---|
| pizza_id | ID unik untuk setiap baris transaksi pizza |
| order_id | ID unik untuk setiap pesanan pelanggan |
| pizza_name_id | Kode unik berdasarkan nama dan ukuran pizza |
| quantity | Jumlah pizza yang dibeli dalam setiap transaksi |
| date_clean | Tanggal pesanan yang telah melalui proses cleaning |
| order_time | Waktu terjadinya pesanan |
| unit_price | Harga satu unit pizza |
| total_price | Total nilai penjualan berdasarkan jumlah dan harga satuan |
| pizza_size | Ukuran pizza, yaitu S, M, L, XL, dan XXL |
| pizza_category | Kategori pizza, yaitu Chicken, Classic, Supreme, dan Veggie |
| pizza_ingredients | Daftar bahan yang digunakan dalam pizza |
| pizza_name | Nama lengkap menu pizza |

---

## 3. Cleaning Process

Proses data cleaning dilakukan menggunakan Microsoft Excel agar data siap dianalisis dan divisualisasikan.

### 1. Menghapus Data Duplikat

Data mentah diperiksa untuk memastikan tidak terdapat transaksi yang tercatat lebih dari satu kali. Fitur **Remove Duplicates** digunakan berdasarkan kolom identitas transaksi agar tidak terjadi perhitungan ganda pada total pendapatan, jumlah pesanan, dan jumlah pizza terjual.

### 2. Standardisasi dan Cleaning Teks

Teks dibersihkan dari spasi tambahan, perbedaan kapitalisasi, dan karakter yang tidak diperlukan.

Contoh:

- `THE CLASSIC DELUXE PIZZA` menjadi `The Classic Deluxe Pizza`


### 3. Memecah Satu Kolom Menjadi Beberapa Kolom

Pemisahan dilakukan menggunakan fitur **Text to Columns** di Excel agar informasi yang sebelumnya tergabung dalam satu kolom dapat dianalisis secara terpisah.

### 4. Memperbaiki Tipe Data

Tipe data diperbaiki agar dapat dihitung dan dianalisis dengan benar. Kolom tanggal diubah menjadi format **Date**, kolom waktu menjadi format **Time**, sedangkan kolom harga dan jumlah diubah menjadi format numerik.

Pesan error seperti `#N/A`, `#DIV/0!`, dan `#VALUE!` ditangani dengan memeriksa referensi data dan menggunakan fungsi **IFERROR** agar tidak mengganggu proses analisis.

### 5. Menyeragamkan Teks Menggunakan Replace

Fitur **Find and Replace** digunakan untuk menyeragamkan singkatan dan penamaan kategori.

Contoh:
- `Large` menjadi `L`
---
## DASHBOARD
<img width="1565" height="960" alt="Dashboard" src="https://github.com/user-attachments/assets/089d95ae-55a0-41c0-8cc5-a8516e1fdba6" />

### KPI Summary

| KPI | Pertanyaan | Hasil |
|---|---|---:|
| Total Revenue | Berapa total pendapatan dari seluruh penjualan pizza? | **$817,860.05** |
| Total Orders | Berapa jumlah total pesanan yang diterima? | **21,350 pesanan** |
| Average Order Value | Berapa rata-rata pendapatan dari setiap pesanan? | **$38.31** |
| Quantity per Category | Kategori pizza mana yang paling banyak terjual? | **Classic: 14,888 pizza** |

### Rumus KPI

```text
Average Order Value =
Total Revenue / Total Orders

Category Sales Percentage =
Quantity per Category / Total Pizzas Sold × 100%
```

### 1. Berapa total pendapatan yang dihasilkan dari seluruh penjualan pizza?

**Visual:** KPI Scorecard – Total Revenue

**Insight:** Total pendapatan yang dihasilkan dari seluruh penjualan pizza mencapai **$817,860.05**. Nilai tersebut menunjukkan keseluruhan pendapatan yang diperoleh dari transaksi penjualan pizza selama periode Januari–Desember 2015.

**Rekomendasi:** Pertahankan menu dan kategori pizza yang memberikan kontribusi pendapatan tinggi. Analisis pendapatan juga perlu dilakukan berdasarkan kategori, ukuran, dan nama pizza agar perusahaan dapat menentukan produk yang perlu diprioritaskan.

---

### 2. Berapa jumlah total pesanan yang diterima?

**Visual:** KPI Scorecard – Total Orders

**Insight:** Jumlah total pesanan unik yang diterima selama periode analisis mencapai **21,350 pesanan**. Angka tersebut menunjukkan bahwa bisnis menerima rata-rata sekitar **58 pesanan per hari** selama satu tahun.

**Rekomendasi:** Lakukan analisis lebih lanjut berdasarkan tanggal dan waktu pesanan untuk mengetahui hari serta jam dengan jumlah pesanan tertinggi. Informasi tersebut dapat digunakan untuk mengatur jadwal karyawan, kapasitas produksi, dan persediaan bahan baku.

---

### 3. Berapa rata-rata pendapatan dari setiap pesanan?

**Visual:** KPI Scorecard – Average Order Value

**Insight:** Nilai Average Order Value atau AOV mencapai **$38.31**. Artinya, setiap pesanan yang dilakukan pelanggan rata-rata menghasilkan pendapatan sebesar **$38.31**.

**Rekomendasi:** Tingkatkan nilai rata-rata pesanan melalui paket bundling, penawaran menu tambahan, paket keluarga, serta strategi upselling dari ukuran kecil atau sedang ke ukuran pizza yang lebih besar.

---

### 4. Berapa jumlah pizza yang terjual pada setiap kategori?

**Visual:** Pie Chart – Total Pizza per Category

**Insight:** Kategori **Classic** memiliki jumlah penjualan tertinggi sebanyak **14,888 pizza** atau sekitar **30.03%** dari total pizza terjual. Kategori Supreme menyumbang **11,987 pizza atau 24.18%**, Veggie sebanyak **11,649 pizza atau 23.50%**, dan Chicken sebanyak **11,050 pizza atau 22.29%**.

**Rekomendasi:** Prioritaskan ketersediaan bahan baku untuk kategori Classic karena memiliki permintaan tertinggi. Kategori Supreme, Veggie, dan Chicken tetap perlu dipertahankan karena masing-masing memberikan kontribusi penjualan yang relatif seimbang.

---

### 5. Bagaimana perkembangan pendapatan setiap bulan?

**Visual:** Line Chart – Monthly Revenue Trend

**Insight:** Pendapatan mengalami fluktuasi sepanjang tahun. Pendapatan terendah terjadi pada **Oktober sebesar $64,027.60**, sedangkan pendapatan tertinggi terjadi pada **Juli sebesar $72,557.90**. Setelah mengalami penurunan pada September dan Oktober, pendapatan kembali meningkat pada November sebelum menurun kembali pada Desember.

**Rekomendasi:** Analisis strategi penjualan yang diterapkan pada Juli untuk mengetahui faktor yang mendorong kenaikan pendapatan. Promosi tambahan, diskon musiman, atau paket khusus dapat diterapkan pada bulan dengan pendapatan rendah, terutama Februari, September, Oktober, dan Desember.

---

### 6. Menu pizza mana yang paling banyak terjual?

**Visual:** Bar Chart – Top 10 Pizza by Quantity Sold

**Insight:** Menu **The Classic Deluxe Pizza** memiliki jumlah penjualan tertinggi sebanyak **2,453 pizza**, diikuti oleh **The Barbecue Chicken Pizza sebanyak 2,432 pizza** dan **The Hawaiian Pizza sebanyak 2,422 pizza**. Perbedaan jumlah penjualan ketiga menu tersebut relatif kecil, sehingga ketiganya menjadi produk utama yang mendorong volume penjualan.

**Rekomendasi:** Pastikan bahan baku untuk menu-menu terlaris selalu tersedia. The Classic Deluxe Pizza, The Barbecue Chicken Pizza, dan The Hawaiian Pizza juga dapat digunakan sebagai menu utama dalam program bundling, rekomendasi produk, dan promosi penjualan.

---

### 7. Kategori dan ukuran pizza mana yang menghasilkan pendapatan tertinggi?

**Visual:** Stacked Bar Chart – Revenue by Category and Pizza Size

**Insight:** Kategori **Classic** menghasilkan pendapatan tertinggi sebesar **$220,053.10**, diikuti oleh **Supreme sebesar $208,197.00**, **Chicken sebesar $195,919.50**, dan **Veggie sebesar $193,690.45**. Berdasarkan ukuran pizza, ukuran **L** memberikan kontribusi pendapatan terbesar sebesar sekitar **$375,318.70** atau **45.89%** dari total pendapatan.

**Rekomendasi:** Prioritaskan persediaan bahan dan kapasitas produksi untuk kategori Classic serta pizza ukuran L. Strategi upselling menuju ukuran L dapat diterapkan pada kategori dengan permintaan tinggi untuk membantu meningkatkan nilai transaksi dan total pendapatan.
