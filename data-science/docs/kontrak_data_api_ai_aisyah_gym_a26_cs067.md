# Kontrak Data & Integrasi API AI (AI Data Contract)

**Proyek:** Aisyah Gym Management & Smart Reminder System  
**ID Tim:** A26-CS067 — Kata Fidel Doa Umi  
**Tanggal Penguncian:** 4 Desember 2026 | **Versi:** 1.0 (Selaras Panduan DS v2.2)  
**Pihak Terkait:**
* **Data Science (Penyedia Data):** Agus Rahmatul Huda & Agnesia Betania Saragih
* **Generative AI / ML (Pemilik Model & FastAPI):** M. Naufal Dzihnin Firdaus
* **Back-End (Orkestrator & Pengirim Payload):** Davi Firdaus Handara
* **Front-End (Konsumsi Tampilan Dashboard):** Fidelia Hahas Asabela & Bima Rizqy Prasurya

---

## Mengapa Kontrak Ini Penting? (Jaminan untuk Seluruh Tim)

Dokumen ini menjadi **satu sumber kebenaran (*Single Source of Truth*)** antara Data Science, Gen AI, dan Back-End agar seluruh tim dapat bekerja paralel dengan tenang:
1. **Bebas *Training-Serving Skew*:** Rumus 9 fitur yang dipakai Data Science saat membentuk dataset pelatihan **100% identik** dengan rumus yang dihitung Back-End (Davi) saat memanggil FastAPI (Naufal).
2. **Bebas Revisi Mendadak:** Nama kolom, tipe data, konvensi nilai kosong (`null` vs `"none"`), hingga label risiko (`LOW`, `MEDIUM`, `HIGH`) sudah dikunci di sini sehingga Naufal bisa langsung menulis skema **Pydantic** dan Davi bisa langsung menulis validasi **Joi** serta *query* database tanpa saling menunggu.
3. **100% Aman Privasi (Anti-PII):** Tidak ada nama asli, nomor WhatsApp, maupun alamat pelanggan yang dikirim ke FastAPI atau dipakai melatih model.

---

## 1. Skema Dataset Pelatihan ML (11 Kolom Final)

Dataset pelatihan (`sample_50_rows.csv`, `model_ready.csv`, `train.csv`, `val.csv`, `test.csv`) menggunakan **11 kolom baku** yang sudah disesuaikan dengan realita operasional Aisyah Gym (**tanpa cicilan**, durasi paket standar 30 hari).

| No | Nama Kolom | Tipe Data | Nilai Valid | Peran | Penjelasan & Aturan Baku |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `member_ref` | `String` | `MBR-0001`, dst. | **ID (Non-Fitur)** | ID anonim untuk *tracking* dan *GroupSplit*. **Wajib di-drop dari fitur `X` saat training.** |
| 2 | `days_to_expiry` | `Integer` | $\in \{7, 5, 2, 0\}$ | **Fitur Numerik** | Sisa hari menuju `tanggal_keluar` saat *snapshot* Cron Job. |
| 3 | `total_due` | `Integer` | $> 0$ (Rupiah) | **Fitur Numerik** | Nominal tarif paket (angka murni tanpa simbol `Rp`). |
| 4 | `is_paid` | `Integer` | `1` atau `0` | **Fitur Numerik** | Status pelunasan **pada tanggal snapshot** (`1` = lunas jika `paid_at <= snapshot_date`, `0` = belum lunas). |
| 5 | `days_since_last_payment` | `Int / Float` | $\ge 0$ atau `NaN` | **Fitur Numerik** | Selisih hari dari `paid_at` ke tanggal *snapshot*. **Wajib `NaN` (CSV) / `null` (JSON) jika `is_paid = 0` (jangan isi `-1`).** |
| 6 | `previous_late_payment_count` | `Integer` | $0 \le x \le \text{renewal}$ | **Fitur Numerik** | Jumlah siklus terdahulu saat member telat melunasi (`paid_at > tanggal_masuk` atau berakhir `belum_lunas`). |
| 7 | `renewal_count` | `Integer` | $\ge 0$ | **Fitur Numerik** | Jumlah siklus membership sebelumnya (`0` untuk member baru). |
| 8 | `previous_late_renewal_count` | `Integer` | $0 \le x \le \text{renewal}$ | **Fitur Numerik** | Jumlah siklus terdahulu yang diperpanjang melewati `tanggal_keluar` siklus sebelumnya. |
| 9 | `package_type` | `String` | `bulanan_reguler`, `bulanan_pt` | **Fitur Kategorikal** | Jenis paket keanggotaan (untuk *One-Hot Encoding*). |
| 10 | `payment_method` | `String` | `transfer`, `cash`, `none` | **Fitur Kategorikal** | Metode bayar pada saat *snapshot*. **Wajib string `"none"` jika `is_paid = 0`.** |
| 11 | `renewed_after_expiry` | `Integer` | `1` atau `0` | **Target (`y`)** | `1` = telat perpanjang / tidak perpanjang tepat waktu; `0` = perpanjang tepat waktu. **Tidak dikirim saat request API.** |

---

## 2. Kontrak Request & Response FastAPI (Naufal $\leftrightarrow$ Davi)

### 2.1 Endpoint Prediksi Risiko (`POST /predict-risk`)
Back-End (Davi) mengirimkan **10 field** (kolom 1 s.d. 10 dari tabel di atas) ke layanan FastAPI (Naufal).

#### Contoh Request A — Member Sudah Lunas (`is_paid = 1`)
```json
{
  "member_ref": "MBR-0042",
  "days_to_expiry": 5,
  "total_due": 150000,
  "is_paid": 1,
  "days_since_last_payment": 20,
  "previous_late_payment_count": 1,
  "renewal_count": 3,
  "previous_late_renewal_count": 1,
  "package_type": "bulanan_reguler",
  "payment_method": "transfer"
}
```

#### Contoh Request B — Member Belum Lunas (`is_paid = 0`)
*Perhatikan: `days_since_last_payment` wajib `null` dan `payment_method` wajib `"none"`.*
```json
{
  "member_ref": "MBR-0108",
  "days_to_expiry": 7,
  "total_due": 350000,
  "is_paid": 0,
  "days_since_last_payment": null,
  "previous_late_payment_count": 2,
  "renewal_count": 2,
  "previous_late_renewal_count": 1,
  "package_type": "bulanan_pt",
  "payment_method": "none"
}
```

#### Contoh Response Sukses (`200 OK`)
Label `risk_level` **dikunci dalam huruf kapital bahasa Inggris (`LOW`, `MEDIUM`, `HIGH`)** untuk FastAPI dan database. Terjemahan ke *Rendah / Sedang / Tinggi* dilakukan hanya di tampilan UI React (Fidelia & Bima).
```json
{
  "member_ref": "MBR-0108",
  "risk_level": "HIGH",
  "late_renewal_probability": 0.7842,
  "model_version": "renewal-risk-rf-v1.0",
  "draft_message": "Halo {{nama}}, masa aktif membership Aisyah Gym Anda akan berakhir dalam 7 hari..."
}
```
*(Catatan: Jika Naufal memisahkan endpoint generator pesan ke `POST /generate-reminder`, `draft_message` dapat dikembalikan dari endpoint terpisah tersebut dengan tetap menggunakan placeholder `{{nama}}` agar Back-End yang menyisipkan nama asli anggota sebelum dikirim ke WhatsApp Gateway.)*

#### Standar Kode Error & Fallback
* **`422 Unprocessable Entity` / `400 Bad Request`:** Dikembalikan otomatis oleh Pydantic jika tipe data salah, field wajib kosong, atau nilai kategorikal di luar daftar valid.
* **`500 Internal Server Error` / Timeout:** Jika layanan AI lambat atau mengalami gangguan, Back-End (Davi) wajib menggunakan **template pesan fallback** sesuai tingkat risiko/offset agar pengiriman pengingat WhatsApp tidak terhenti, serta tetap mencatat error pada log database.

---

## 3. Panduan Pemetaan Back-End $\rightarrow$ FastAPI (Untuk Davi)

Agar data yang dikirim saat aplikasi berjalan (*runtime*) 100% cocok dengan data pelatihan:
1. **Batasan Waktu Pemanggilan (Domain Inferensi):** Endpoint `/predict-risk` **hanya dipanggil saat Cron Job** untuk member yang berada pada `days_to_expiry` $\in \{7, 5, 2, 0\}$. Jangan memanggil model untuk member yang baru mendaftar di `H-30` agar model tidak menerima angka di luar rentang latihnya.
2. **Aturan Konsistensi Pelunasan:**
   * Jika `memberships.keterangan_lunas == 'lunas'` dan `paid_at <= CURRENT_DATE`: kirim `is_paid = 1`, `days_since_last_payment = DATEDIFF(CURRENT_DATE, paid_at)`, dan `payment_method` (`"transfer"` atau `"cash"`).
   * Jika `memberships.keterangan_lunas == 'belum_lunas'`: kirim `is_paid = 0`, `days_since_last_payment = null`, dan `payment_method = "none"`.
3. **Mapping Jenis Paket:** `P` $\rightarrow$ `"bulanan_reguler"`, `PT` $\rightarrow$ `"bulanan_pt"` (atau ambil langsung dari `packages.package_code`).
4. **Penyimpanan Log:** Simpan `risk_level` (`LOW`/`MEDIUM`/`HIGH`), `late_renewal_probability`, dan `model_version` ke tabel `ai_inference_logs`.

---

## 4. Aturan Main Pemodelan & Evaluasi (Untuk Naufal & Agnesia)

Untuk memenuhi seluruh *Main Quest* dan *Side Quest* Gen AI serta Data Science (`TC-06`):
1. **Anti-Data Leakage (Wajib):** Data sudah dipisahkan oleh Data Science ke `train.csv` (70%), `val.csv` (15%), dan `test.csv` (15%) menggunakan **GroupSplit berbasis `member_ref`** (0 irisan member antar-split). Seluruh *preprocessing* (`SimpleImputer` untuk `days_since_last_payment`, `OneHotEncoder`, `StandardScaler`) dan penanganan *imbalanced data* (`SMOTE` / `class_weight='balanced'`) **wajib dibungkus dalam `Pipeline` dan hanya di-`fit` pada `train.csv`**.
2. **Komparasi Minimal 2 Model:** Bandingkan minimal **Logistic Regression** (*baseline*) melawan **Random Forest** (dan **XGBoost** bila memungkinkan) pada *split* yang identik.
3. **Metrik Utama:** Gunakan **Macro F1-score** pada *held-out* `test.csv` sebagai metrik penentu utama, dilengkapi *Precision*, *Recall*, *Confusion Matrix*, dan *Accuracy*.
4. **Penentuan Ambang Risiko (`LOW` / `MEDIUM` / `HIGH`):** Tentukan ambang probabilitas (*threshold*) menggunakan distribusi probabilitas pada `val.csv` (bukan `test.csv`), lalu dokumentasikan nilai ambang finalnya di `README.md`.

---

## 5. Jadwal Serah Terima Data & Persetujuan Lintas Divisi

| Tahap Serah Terima | File yang Diserahkan (Dari Agus) | Target Waktu | Kegunaan Langsung bagi Naufal |
| :--- | :--- | :--- | :--- |
| **Gelombang 1 (Cepat)** | `data/processed/sample_50_rows.csv` | **4 Desember 2026 (Malam)** | Langsung membangun skema Pydantic FastAPI, *preprocessing pipeline*, dan kerangka kode *training*. |
| **Gelombang 2 (Final)** | `data/processed/model_ready.csv` & `data/splits/{train,val,test}.csv` (2.000–3.000 baris) | **6 Desember 2026** | Menjalankan pelatihan final, *hyperparameter tuning*, komparasi model (`TC-06`), dan *deployment* FastAPI. |

### Konfirmasi Kesepakatan (*Sign-Off*)
* [ ] **Data Science (Agus & Agnesia):** Menjamin seluruh file CSV & *splits* mematuhi skema 11 kolom, aturan `paid_at <= snapshot_date`, dan lolos uji `TC-05`.
* [ ] **Gen AI (M. Naufal):** Menyetujui skema 10 field input JSON, standar `LOW`/`MEDIUM`/`HIGH`, serta aturan *pipeline* anti-*leakage*.
* [ ] **Back-End (Davi):** Menyetujui pemetaan 7 tabel ke 10 field JSON, domain Cron Job `{7, 5, 2, 0}`, serta mekanisme *placeholder* `{{nama}}` dan *fallback*.