# BreatheTrack — Monitor Laju Napas dari Gerak Bahu

Aplikasi web *live* yang memanfaatkan kamera (webcam) untuk melacak gerakan naik-turun bahu saat kita bernapas, mengubahnya menjadi grafik gelombang, lalu menghitung laju napas (napas per menit / BPM) secara langsung di browser.

---

## 1. URL Aplikasi

* **Link Aplikasi Live:** `https://respiratory-tracking.vercel.app/` 
* **Bentuk Proyek:** Aplikasi web statis 1 file (`index.html`), 

---

## 2. Cara Pakai

1. Buka link aplikasi di browser (disarankan Google Chrome atau Microsoft Edge).
2. Klik tombol **Mulai Kamera**, lalu pilih **Allow / Izinkan** saat browser meminta akses webcam.
3. **Atur posisi duduk dan kamera:**
   * Duduk tegak dan santai, usahakan badan tidak banyak bergerak.
   * Jarak duduk sekitar **50–80 cm** dari kamera.
   * Pastikan **kedua bahu dan dada atas terlihat jelas** di layar, serta cahaya dari depan cukup terang.
4. Pilih metode pelacakan pada tombol di atas tampilan kamera:
   * **Metode A (Klasik):** Klik dan geser kotak bahu kiri (biru) dan kanan (hijau) sehingga garis batas atas bahu berada tepat di tengah kotak.
   * **Metode B (Pose):** Titik bahu (11 dan 12) akan otomatis menempel mengikuti posisi bahu.
5. Klik **Reset Buffer** setiap kali selesai mengatur posisi atau mengganti pengaturan, lalu tunggu **15 detik** sampai data terkumpul penuh.
6. Angka **laju napas (napas/menit)**, grafik sinyal mentah vs bersih, serta spektrum frekuensi akan langsung bergerak *real-time*. Gunakan tombol **Catat Hasil Uji** dan **Unduh Grafik (PNG)** untuk menyimpan hasil percobaan.

---

## 3. Rancangan Pipeline

Berikut adalah alur kerja aplikasi dari gambar kamera hingga menghasilkan angka laju napas:

```
[1. Webcam Live]
       │
       ▼
[2. Lacak Gerak Bahu]
       ├──► Metode A (Klasik) : Pra-olah gambar (Grayscale, Blur 3x3, CLAHE)
       │                        ──► Lucas-Kanade Optical Flow di 2 kotak ROI bahu
       └──► Metode B (Pose)   : MediaPipe Pose Landmarker (titik bahu 11 & 12)
                                ──► Dinormalisasi dengan lebar bahu
       │
       ▼
[3. Bentuk Sinyal Napas] ──► Kumpulkan gerak vertikal bahu tiap frame
                         ──► Samakan jarak waktunya menjadi 20 data/detik (Resampling 20 Hz)
       │
       ▼
[4. Preprocessing Sinyal] ─► Detrending ──► Filter Band-Pass (0,13–0,60 Hz) ──► Moving Average
       │
       ▼
[5. Hitung Laju Napas]  ──► FFT (cari irama paling kuat) + Deteksi Puncak (jarak antar tarikan)
                        ──► Gabungkan keduanya (60% FFT + 40% Peak) pada jendela 15 detik
       │
       ▼
[6. Tampil di Layar]    ──► Angka Napas/Menit + Grafik Raw vs Bersih + Fase Napas
```

### Alasan di Balik Setiap Langkah

1. **Webcam Live:**
   Membaca video secara langsung (*real-time*) dari kamera perangkat tanpa perlu merekam atau mengunggah file video terlebih dahulu.

2. **Pelacakan Bahu (Perbandingan 2 Metode):**
   * **Algoritma Metode A (Klasik — Lucas-Kanade Optical Flow):**
     Video diperkecil dulu menjadi `160x120 px` dan diubah ke abu-abu (*grayscale*) agar ringan. Setelah itu, program menempatkan **32 titik pelacak** (grid `4x4` di kotak bahu kiri dan `4x4` di kotak bahu kanan). Di setiap frame, algoritma Lucas-Kanade menghitung seberapa jauh piksel di sekitar tiap titik bergerak naik atau turun dibanding frame sebelumnya, lalu mengambil nilai tengahnya (*median*) agar tidak mudah rusak oleh satu-dua titik yang meleset.
   * **Algoritma Metode B (Pose — MediaPipe Pose Landmarker):**
     Menggunakan model AI bawaan browser untuk mendeteksi posisi titik bahu kiri (landmark 11) dan bahu kanan (landmark 12). Rata-rata posisi tinggi keduanya dibagi dengan jarak lebar bahu, supaya hasil tidak terlalu berubah jika posisi duduk agak maju atau mundur.

3. **Menyamakan Kecepatan Data (*Resampling* 20 Hz):**
   Kecepatan kamera (FPS) pada tiap komputer bisa naik-turun. Data posisi bahu disusun ulang menjadi tepat 20 titik per detik agar perhitungan waktu dan frekuensinya akurat.

4. **Preprocessing (Pra-Tracking & Pembersihan Sinyal):**
   Gerakan bahu saat bernapas hanya beberapa milimeter sehingga sangat mudah tertutup oleh getaran kamera, cahaya yang berkedip, atau posisi duduk yang pelan-pelan bergeser. Oleh karena itu dilakukan dua tahap bersih-bersih:
   * **Pra-Tracking (khusus Metode Klasik):**
     * **Gaussian Blur 3x3:** Menghaluskan bintik-bintik halus (*noise*) dari sensor webcam.
     * **Kontras Lokal (CLAHE):** Memperjelas batas antara baju di bahu dan latar belakang tembok agar gerakan naik-turun bahu lebih mudah dibaca.
   * **Pembersihan Sinyal (untuk Klasik & Pose):**
     * **Detrending:** Meluruskan grafik yang miring akibat badan pelan-pelan melorot atau sedikit condong ke depan/belakang.
     * **Filter Band-Pass IIR (0,13–0,60 Hz):** Membuang gerakan yang terlalu lambat (geser badan) dan getaran yang terlalu cepat (*noise* kamera). Filter ini hanya meloloskan irama yang wajar untuk napas manusia, yaitu sekitar **8 sampai 36 napas/menit**.
     * **Moving Average (7 sampel):** Menghaluskan garis grafik yang masih bergerigi kecil agar puncak tiap tarikan napas terlihat bersih.

5. **Cara Menghitung Laju Napas:**
   Sinyal bersih dalam jendela waktu **15 detik terakhir** dihitung dengan dua cara sekaligus:
   * **FFT (Spektrum Frekuensi):** Mengubah gelombang waktu menjadi grafik frekuensi untuk mencari satu irama napas yang paling kuat dan teratur. Cara ini paling tahan terhadap gangguan singkat.
   * **Deteksi Puncak (*Peak Detection*):** Menandai setiap titik tertinggi gelombang (saat bahu naik maksimal), lalu menghitung jarak waktu rata-rata dari satu puncak ke puncak berikutnya untuk diubah menjadi napas/menit.
   * **Estimator Gabungan:** Menggabungkan hasil keduanya (**60% FFT + 40% Puncak**) supaya angka laju napas tetap stabil tetapi cepat mengikuti perubahan napas lambat ke cepat.

---

## 4. Parameter Penting

| Parameter | Nilai Bawaan | Fungsi & Pengaruhnya |
| :--- | :---: | :--- |
| **Ukuran Proses Klasik** | `160 x 120 px` | Menjaga pelacakan Optical Flow tetap cepat dan lancar di laptop standar. |
| **Grid Titik ROI Klasik** | `4x4` per bahu (32 titik) | Mengambil banyak titik sekaligus lalu dicari nilai tengahnya agar tahan *noise*. |
| **Kecepatan Sampling** | `20 Hz` | Jumlah titik data per detik yang seragam untuk proses filter dan FFT. |
| **Low Cut Band-Pass** | `0,13 Hz` (~8 BPM) | Membuang pergeseran posisi badan yang sangat lambat. |
| **High Cut Band-Pass** | `0,60 Hz` (~36 BPM) | Membuang getaran cepat atau *noise* kamera di atas irama napas normal. |
| **Jendela Moving Average** | `7 sampel` | Menghaluskan gerigi grafik tanpa membuat gelombang terlalu lambat merespons. |
| **Jendela Hitung (Window)** | `15 detik` | Lama data yang dihitung. Cukup cepat bereaksi saat ritme napas berubah. |

---

## 5. Tabel Hasil Uji

Pengujian mandiri dilakukan dengan membandingkan **Metode Klasik vs Pose**, kondisi **Preprocessing Nyala vs Mati (*Raw Only*)**, serta pola **Napas Rendah (lambat) vs Napas Tinggi (cepat)**.

| No | Waktu | Metode | Konfigurasi Preprocessing | Pola Napas | FFT (BPM) | Peak (BPM) | Selisih FFT vs Peak | Stabilitas | Catatan |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | 21.58.33 | Klasik (Optical Flow) | Blur, CLAHE, Detrend, BP `0.13-0.60Hz`, MA(7) | Rendah | **13.3** | **13.5** | `0.2` | 76% | Sangat konsisten & rapi |
| 2 | 21.59.08 | Klasik (Optical Flow) | Blur, CLAHE, Detrend, BP `0.13-0.60Hz`, MA(7) | Tinggi | **25.0** | **24.5** | `0.5` | 58% | Responsif naik ke napas cepat |
| 3 | 22.01.33 | Klasik (Optical Flow) | Detrend, BP `0.13-0.60Hz`, MA(7) *(tanpa Blur & CLAHE)* | Rendah | **14.9** | **15.4** | `0.5` | 65% | Tetap rapi, stabilitas sedikit di bawah lengkap |
| 4 | 22.02.31 | Klasik (Optical Flow) | `Raw Only` (Mati) | Rendah | 11.1 | 26.7 | `15.6` | 100%* | FFT & Peak sangat berbeda (banyak gerigi) |
| 5 | 22.03.11 | Klasik (Optical Flow) | `Raw Only` (Mati) | Tinggi | 31.7 | 15.4 | `16.3` | 55% | Angka kacau akibat *drift* dan *noise* |
| 6 | 22.06.44 | Pose (MediaPipe 11&12) | Detrend, BP `0.13-0.60Hz`, MA(7) | Rendah | **15.5** | **12.8** | `2.7` | 58% | Gelombang cukup terbaca, selisih agak lebar |
| 7 | 22.07.55 | Pose (MediaPipe 11&12) | Detrend, BP `0.13-0.60Hz`, MA(7) | Tinggi | 8.2 | 7.9 | `0.3` | 97% | Kurang responsif saat napas cepat (terbaca rendah) |
| 8 | 22.09.05 | Pose (MediaPipe 11&12) | `Raw Only` (Mati) | Rendah | 9.6 | 26.1 | `16.5` | 100%* | Puncak banyak salah deteksi karena *noise* |
| 9 | 22.09.49 | Pose (MediaPipe 11&12) | `Raw Only` (Mati) | Tinggi | 9.5 | 13.8 | `4.3` | 100%* | Tidak mampu membedakan napas cepat |

*\*Catatan: Pada kondisi `Raw Only`, angka stabilitas FFT bisa terbaca 100% bukan karena sinyal bersih, melainkan karena energi spektrum didominasi satu pergeseran pelan (*drift* badan), sementara deteksi puncak membaca gerigi *noise* sehingga hasil FFT dan Peak bertolak belakang.*

### Ringkasan Manfaat Preprocessing (Sebelum vs Sesudah)

* **Sebelum Preprocessing (`Raw Only`):** Grafik penuh gerigi dan miring. Akibatnya, hitungan FFT dan Peak saling bertolak belakang dengan selisih hingga **15,6 – 16,5 napas/menit**, dan perubahan dari napas rendah ke tinggi tidak terbaca dengan benar.
* **Sesudah Preprocessing (Aktif):** Grafik berubah menjadi gelombang naik-turun yang mulus. Selisih antara FFT dan Peak langsung turun drastis menjadi hanya **0,2 – 0,5 napas/menit** pada Metode Klasik, serta perbedaan napas rendah (~13,4 BPM) dan napas tinggi (~24,8 BPM) terlihat sangat jelas.

### Bukti Gambar Sebelum & Sesudah Preprocessing

| Metode Klasik — Sebelum (`Raw Only`) | Metode Klasik — Sesudah (Preprocessed) |
| :---: | :---: |
| ![Hasil mentah Metode Klasik](img/Klasik%20raw.png) | ![Hasil preprocessing Metode Klasik](img/klasik%20preprocessing.png) |

| Metode Pose — Sebelum (`Raw Only`) | Metode Pose — Sesudah (Preprocessed) |
| :---: | :---: |
| ![Hasil mentah Metode Pose](img/pose%20raw.png) | ![Hasil preprocessing Metode Pose](img/pose%20preprocessing.png) |

---

## 6. Kesimpulan Metode & Preprocessing Terbaik

* **Metode Terbaik:** **Metode A — Klasik (Lucas-Kanade Optical Flow)** dengan **Preprocessing Lengkap (`Blur + CLAHE + Detrend + Band-Pass 0,13–0,60 Hz + Moving Average 7`)**.
* **Alasan Berdasarkan Data Uji:**
  1. **Paling responsif terhadap perubahan ritme:** Metode Klasik berhasil membedakan napas rendah (~13,4 BPM) dan napas tinggi (~24,8 BPM) secara akurat, sedangkan Metode Pose justru meleset ke angka rendah (8,2 / 7,9 BPM) saat diuji pada napas tinggi karena gerakan bahu yang sangat kecil dan cepat kurang tertangkap oleh titik landmark pose.
  2. **Paling konsisten antar-estimator:** Rata-rata selisih antara hitungan FFT dan Peak pada Metode Klasik + Preprocessing Lengkap hanya **0,35 napas/menit** (jauh lebih rapat dibanding Pose yang mencapai 2,7 napas/menit pada uji napas rendah).
  3. **Manfaat Pra-Tracking terlihat:** Saat `Blur` dan `CLAHE` dimatikan pada Metode Klasik (uji nomor 3), stabilitas sinyal turun dari **76%** menjadi **65%**. Ini membuktikan perapian gambar sebelum pelacakan ikut membantu menjaga kualitas sinyal.
* **Kapan Metode Pose Berguna?** Meskipun pada posisi duduk diam Metode Klasik lebih tajam menangkap gerak kecil bahu, Metode Pose (MediaPipe) lebih praktis jika pengguna tidak ingin menggeser kotak ROI secara manual.

---

## 7. Keterbatasan Aplikasi

1. **Bukan Alat Medis:** Aplikasi ini dibuat untuk pembelajaran visi komputer, bukan untuk diagnosis kesehatan atau menggantikan alat medis.
2. **Sangat Sensitif terhadap Gerak Badan:** Jika pengguna berbicara, menoleh, bergeser duduk, atau tangan lewat di depan bahu, sinyal akan langsung terganggu dan perlu beberapa detik untuk stabil lagi.
3. **Bergantung pada Jenis Pernapasan:** Aplikasi membaca gerak naik-turun bahu. Jika pengguna bernapas sangat dangkal atau hanya memakai perut (*pernapasan diafragma*) tanpa mengangkat bahu, sinyal sulit terbaca.
4. **Pengaruh Cahaya dan Pakaian:** Khusus Metode Klasik, hasil paling baik didapat jika pencahayaan stabil dan warna baju cukup kontras dengan latar belakang di belakang bahu.
5. **Waktu Tunggu Awal:** Pengguna harus menunggu 15 detik pertama agar data gelombang cukup panjang sebelum angka laju napas muncul.
