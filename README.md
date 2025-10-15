# **Seblak Sales Analysis and Dropship Feasibility on Tokopedia**

---

## Overview
Project ini berfokus pada analisis data penjualan produk seblak di Tokopedia untuk menilai kelayakan bisnis dropship. Data produk seperti nama, harga, penjual, kota toko, jumlah terjual, dan rating telah dikumpulkan sebelumnya dan disimpan dalam file CSV. Proses dilakukan dengan Python, meliputi data cleaning, konversi tipe data, analisis statistik deskriptif, uji hipotesis, dan korelasi antar variabel untuk memahami tren harga, penjualan, rating, dan pendapatan produk seblak.

---

## File Description
- data_Penjualan_Seblak_Clean.csv: Data seblak yang sudah dibersihkan dan siap dianalisis.
- analysis_seblak_dropship.ipynb: Script Python untuk melakukan eksplorasi, pembersihan, dan analisis data, termasuk perhitungan statistik, confidence interval, uji t, dan korelasi.

---

## Steps
1.	Membuka Data & Mengenal Data
- Buka file CSV yang berisi data penjualan seblak.
- Lihat beberapa baris pertama untuk memahami isi data.
- Periksa tipe data setiap kolom untuk memastikan sudah sesuai.
- Fokus analisis pada tiga kolom utama: Harga Produk, Jumlah Terjual, dan Rating Produk.

2.	Membersihkan Data & Mengubah Format
- Harga Produk: Hapus simbol “Rp” dan titik, lalu ubah menjadi angka.
- Jumlah Terjual: Ubah format teks menjadi angka:
	- “Terjual 750+” → 750
	- “Terjual 1 rb” → 1000
   - Jika kosong → 0
- Pastikan semua kolom sudah dalam format angka yang benar agar bisa dianalisis.

3.	Analisis Statistik & Insight
- Hitung rata-rata, nilai tengah (median), penyebaran (standar deviasi), serta bentuk distribusi data untuk harga, jumlah terjual, dan rating.
- Buat kolom baru Pendapatan = Harga Produk × Jumlah Terjual untuk melihat potensi penghasilan.
- Hitung rata-rata pendapatan dan perkiraan kisaran pendapatan dengan tingkat kepercayaan 95%.
- Bandingkan harga produk di Jabodetabek dan luar Jabodetabek menggunakan uji statistik untuk melihat apakah ada perbedaan signifikan.
- Periksa hubungan antara harga produk dan rating untuk mengetahui apakah harga memengaruhi kepuasan pembeli.

---

## Insight from Analysis
Hasil Analisis
- Harga Produk: Rata-rata sekitar Rp29 ribu, sebagian besar produk dijual sekitar Rp22 ribu, tapi ada beberapa produk yang harganya lebih tinggi.
- Jumlah Terjual: Rata-rata produk terjual 13 ribu per bulan, tapi kebanyakan hanya sekitar 5 ribu, karena ada beberapa produk yang sangat laris (outlier).
- Rating Produk: Hampir semua produk mendapat rating tinggi, sekitar 4,79 dari 5, jadi kepuasan pembeli cukup konsisten.
- Pendapatan: Rata-rata pendapatan per bulan sekitar Rp366 juta, tapi bisa bervariasi antara Rp77 juta hingga Rp655 juta karena perbedaan jumlah terjual tiap produk.
- Perbedaan Harga Berdasarkan Lokasi: Tidak ada perbedaan signifikan antara produk di Jabodetabek dan luar Jabodetabek.
- Hubungan Harga dan Rating: Sangat lemah, artinya harga tidak memengaruhi rating produk.

---

## Kesimpulan
Harga produk tidak terlalu memengaruhi kepuasan pembeli. Jadi, dropshipper bisa menaikkan harga jual untuk mendapatkan keuntungan lebih besar tanpa mengurangi kepuasan pelanggan. Yang lebih penting adalah memilih supplier yang terpercaya, menulis deskripsi produk dengan jelas, dan melakukan promosi yang efektif.

---

## Tools & Libraries
- Python
- Pandas (data cleaning & analysis)
- NumPy & SciPy (statistical analysis)

---

## 👤 Author
Rifqi Nadhir Aziz