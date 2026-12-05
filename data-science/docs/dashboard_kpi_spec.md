# **Dashboard KPI Specification – Aisyah Gym**

## **Pendahuluan**

Dokumen ini berisi spesifikasi indikator kinerja utama (Key Performance Indicators/KPI), visualisasi, dan filter interaktif untuk Dashboard Admin Aisyah Gym Management & Smart Reminder System.

Dashboard dirancang untuk membantu admin memantau kondisi keanggotaan, pembayaran, risiko perpanjangan, pengingat WhatsApp, tren operasional, dan katalog produk.

## **Kelompok KPI**

Dashboard dirancang memiliki enam kelompok KPI sebagai berikut.

### **Membership**

Menampilkan kondisi keanggotaan anggota berdasarkan masa aktif.

| **Indikator** | **Keterangan** |
| ---------     | ----------     |
| Total Anggota | Jumlah anggota unik yang terdaftar. |
| Anggota Aktif | Jumlah anggota dengan masa aktif yang masih berlaku. |
| Segera Berakhir | Jumlah anggota yang masa aktifnya mendekati tanggal berakhir. |
| Expired | Jumlah anggota yang masa aktifnya telah berakhir. |

Visualisasi yang disarankan: kartu KPI dan grafik batang berdasarkan status membership.

### **Pembayaran**

Menampilkan ringkasan kondisi pembayaran anggota.

| **Indikator** | **Keterangan** |
| ------------- | -------------- |
| Pembayaran Lunas | Jumlah transaksi atau keanggotaan dengan status lunas. |
| Belum Lunas | Jumlah transaksi atau keanggotaan dengan status belum lunas. |
| Total Tagihan | Total nominal tagihan keanggotaan. |
| Total Pembayaran | Total nominal pembayaran yang telah diterima. |
| Sisa Tagihan | Selisih antara total tagihan dan total pembayaran yang diterima. |

Visualisasi yang disarankan: kartu KPI dan grafik batang berdasarkan status pembayaran. 

Catatan: Status pembayaran mengikuti penyesuaian MVP, yaitu lunas dan belum lunas tanpa skema cicilan.

### **Risiko Renewal**

Menampilkan distribusi prediksi risiko keterlambatan perpanjangan keanggotaan.

| **Indikator** | **Keterangan** |
| ------------- | -------------- |
| Risiko Rendah | Jumlah anggota dalam kategori risiko rendah. |
| Risiko Sedang | Jumlah anggota dalam kategori risiko sedang. |
| Risiko Tinggi | Jumlah anggota dalam kategori risiko tinggi. |
| Model Version | Versi model yang menghasilkan prediksi. |

Visualisasi yang disarankan: diagram donat (doughnut chart) untuk distribusi kategori risiko. 

### **Pengingat WhatsApp**

Menampilkan ringkasan aktivitas pengingat perpanjangan keanggotaan.

| **Indikator** | **Keterangan** |
| ------------- | -------------- |
| Total Pengingat | Jumlah pesan pengingat yang tercatat. |
| Berhasil Terkirim | Jumlah pesan yang tercatat berhasil dikirim. |
| Gagal Terkirim | Jumlah pesan yang tercatat gagal dikirim. |
| Delivery Rate | Persentase pesan yang berhasil dikirim dibandingkan total pesan yang dikirim. |

```
Rumus Delivery Rate:

(Jumlah pesan berhasil terkirim / Total pesan dikirim) × 100%
```


Target delivery rate yang digunakan sebagai acuan adalah 95%.

Catatan: Perhitungan delivery rate hanya dapat dilakukan apabila tersedia data log pengiriman. Penyusunan pesan dengan Generative AI tidak otomatis berarti pesan telah dikirim melalui WhatsApp

### **Tren Operasional**

Menampilkan perubahan kondisi keanggotaan dan pembayaran berdasarkan periode waktu.

**Indikator yang diamati:** 

- Tren pendaftaran anggota.

- Tren perpanjangan membership.

- Tren pembayaran anggota.

Visualisasi yang disarankan: grafik garis (line chart) berdasarkan periode tanggal.

### **Katalog Produk**

Menampilkan informasi katalog produk yang tersedia di Aisyah Gym.

**Indikator yang diamati:**

- Jumlah produk.
- Nama produk.
- Kategori produk.
- Harga produk.

Visualisasi yang disarankan: kartu ringkasan dan tabel katalog produk.

## **Filter Interaktif**

Dashboard menyediakan empat filter interaktif untuk membantu admin melihat informasi berdasarkan kondisi keanggotaan dan pembayaran.

| **No.** | **Filter** | **Fungsi** |
| ------- | ---------- | ---------- |
| 1 | Rentang Periode/Tanggal | Menampilkan data berdasarkan periode tanggal yang dipilih. |
| 2 | Status Membership | Memfilter data berdasarkan status keanggotaan, seperti aktif, segera berakhir, dan expired. |
| 3 | Status Pembayaran | Memfilter data berdasarkan status pembayaran, yaitu lunas dan belum lunas. |
| 4 | Kategori Risiko | Memfilter anggota berdasarkan tingkat risiko renewal, yaitu LOW, MEDIUM, dan HIGH. |

## **Jenis Visualisasi**

Visualisasi dashboard disesuaikan dengan kebutuhan pemantauan masing-masing kelompok KPI.

| **No.** | **Kelompok KPI** | **Jenis Visualisasi** |
| ------- | ---------------- | --------------------- |
| 1 | Membership | Kartu ringkasan dan grafik jumlah anggota berdasarkan status membership. |
| 2 | Pembayaran |Kartu ringkasan dan grafik status pembayaran anggota. |
| 3 |Risiko Renewal | Kartu ringkasan dan grafik distribusi kategori risiko LOW, MEDIUM, dan HIGH. |
| 4 | Pengingat WhatsApp | Kartu ringkasan status pengiriman dan aktivitas pengingat. |
| 5 | Tren Operasional | Grafik garis untuk melihat perubahan data berdasarkan periode. |
| 6 | Katalog Produk | Tabel informasi produk yang tersedia di Aisyah Gym. |

## **Sumber Data dan Pengolahan**

Dashboard menggunakan data yang berasal dari tujuh tabel database Back-End, yaitu:

- users

- members

- packages

- memberships

- products

- ai_inference_logs

- reminder_logs

Tim Data Science bersama tim Back-End menyiapkan query SQL untuk melakukan agregasi data sesuai kebutuhan masing-masing kelompok KPI.

Hasil pengolahan data digunakan untuk menyediakan informasi ringkasan yang akan ditampilkan pada Dashboard Admin.

## **Ketentuan Implementasi**

Beberapa ketentuan yang perlu diperhatikan dalam implementasi dashboard:

- Perhitungan KPI harus mengacu pada struktur dan relasi tujuh tabel database.

- Filter interaktif harus menyesuaikan informasi yang ditampilkan berdasarkan pilihan admin.

- Status pembayaran menggunakan dua kategori, yaitu lunas dan belum_lunas, tanpa tabel atau mekanisme cicilan.

- Kategori risiko menggunakan nilai baku LOW, MEDIUM, dan HIGH.

- Informasi katalog produk bersumber dari tabel products.

- Informasi pengingat WhatsApp bersumber dari tabel reminder_logs.

- Hasil prediksi dan versi model bersumber dari tabel ai_inference_logs.

- Data sintetis harus dibedakan secara jelas dari data operasional asli Aisyah Gym.

## **Kolaborasi dan Penanggung Jawab**

Penyusunan spesifikasi Dashboard KPI dilakukan oleh tim Data Science dan menjadi acuan integrasi bersama tim pengembang aplikasi.

**Pembagian kolaborasi:**

- Data Science: Agus Rahmatul Huda dan Agnesia Betania Saragih — penyusunan spesifikasi KPI dan kebutuhan agregasi data.

- Front-End: Fidelia Hahas Asabela dan Bima Rizqy Prasurya — implementasi tampilan dan visualisasi dashboard.

- Back-End: Davi Firdaus Handara dan Bima Rizy=qy Prasurya — penyediaan data dan query untuk kebutuhan dashboard.

Dokumen ini digunakan sebagai acuan bersama dalam pengembangan dan integrasi Dashboard Admin Aisyah Gym.


