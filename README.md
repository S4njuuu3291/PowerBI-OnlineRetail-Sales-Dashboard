# 🛒 Dashboard Analisis Penjualan Online Retail (Power BI)

Proyek ini menganalisis dataset UCI Online Retail (Des 2010 – Des 2011) yang berisi lebih dari 500 ribu transaksi e-commerce dari sebuah perusahaan retail di UK.  
Tujuannya adalah membantu Sales Manager untuk memantau kinerja penjualan, memahami perilaku pelanggan, serta mengidentifikasi produk dan negara dengan kontribusi terbesar.

## 🎯 Pertanyaan Bisnis

1. Apakah total penjualan meningkat atau menurun sepanjang waktu?
2. Produk/kategori mana yang paling besar kontribusinya terhadap penjualan?
3. Negara mana yang menjadi pasar terbesar dan mana yang underperform?
4. Berapa rata-rata nilai pembelian per order (AOV)?
5. Berapa persentase pelanggan repeat buyer vs new customer?
6. Seberapa tinggi return rate, dan di negara mana return paling banyak terjadi?

## 🛠️ Proses yang Dilakukan

### 1. Data Cleaning

- Menghapus data duplikat
- Menangani missing value pada `CustomerID`
- Menghapus nilai tidak valid (`UnitPrice <= 0`)

### 2. Data Modeling

- Membuat star schema dengan:
  - Fact Table: Transaksi
  - Dimension Table: Date, Product, Customer, Country
- Membuat relasi antar tabel

![Model Data](images/image.png)

### 3. Measure (DAX)

- Total Sales → revenue utama (SUMX Quantity × UnitPrice)
- Total Orders → jumlah Invoice unik
- AOV → Total Sales ÷ Total Orders
- Total Customers → DISTINCTCOUNT(CustomerID)
- Repeat Customers → Customer dengan >1 Invoice
- New Customers → \[Total Customers] – \[Repeat Customers]
- Repeat Customer Rate → Repeat Customers ÷ Total Customers
- Returned Orders → COUNTROWS retur (Invoice unik atau baris retur)
- Return Rate → Returned Orders ÷ Total Orders
- YoY Growth % → (Sales – Sales LY) ÷ Sales LY

### 4. Visualisasi

- KPI Cards: Total Sales, AOV, Repeat Customers, Return Rate
- Line Chart: Tren penjualan per bulan/kuartal
- Bar Chart: Top produk berdasarkan total sales
- Bar Chart/Map: Penjualan berdasarkan negara
- Pie Chart: Repeat vs New Customers
- Bar Chart: Return rate per negara

## 📊 Dashboard

![Dashboard Overview](images/sales-analysis_page-0001.jpg)

### 🔑 Insight Utama

- Total penjualan mencapai £9.73M dengan AOV ~£375 per order
- Puncak penjualan terjadi pada November 2011 (£1.45M), dipengaruhi oleh musim liburan (holiday season)
- Pasar terbesar adalah UK (£8.2M), jauh di atas negara lain
- Sebagian besar pelanggan (≈70%) merupakan repeat buyer, menunjukkan loyalitas customer yang kuat.
- Return rate tinggi (20%+ di UK & Jerman) yang perlu investigasi lebih lanjut terkait kualitas produk atau logistik

## 📂 Struktur Repository

- `data/` → dataset, diambil dari UCI Repository (https://archive.ics.uci.edu/ml/datasets/online+retail)
- `images/` → screenshot dashboard & model data
- `pbix/` → file Power BI

## 🚀 Tools yang Digunakan

- Power BI → data modeling, DAX, visualisasi interaktif
- Pandas dan Excel → eksplorasi awal dataset

## 👤 Penulis

Sanjukin Pinem – Aspiring Data Analyst & Data Scientist  
[LinkedIn](https://www.linkedin.com/in/sanjukin-pinem/) | [GitHub](https://github.com/S4njuuu3291)
