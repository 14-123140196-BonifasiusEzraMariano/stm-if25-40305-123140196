# BreatheTrack — Monitor Laju Napas dari Gerak Bahu

Aplikasi web *live* yang menggunakan kamera (webcam) untuk melihat gerakan naik-turun bahu saat kita bernapas, mengubahnya menjadi grafik gelombang, lalu menghitung berapa kali kita bernapas dalam satu menit (napas/menit atau BPM).

---

## 1. URL Aplikasi

* **Link Aplikasi Live:** `https://nama-proyek-kamu.vercel.app` *(ganti dengan link Vercel kamu setelah deploy)*
* **Dibuat dengan:** 1 file mandiri (`index.html`), berjalan langsung di browser tanpa butuh server tambahan.

---

## 2. Cara Pakai

1. Buka link aplikasi di browser (disarankan Chrome atau Edge).
2. Klik tombol **Mulai Kamera**, lalu pilih **Allow / Izinkan** saat browser meminta akses webcam.
3. **Atur posisi duduk:**
   * Duduk tegak dan santai, jangan terlalu banyak menggoyangkan badan.
   * Jarak dari kamera sekitar **50–80 cm**.
   * Pastikan **kedua bahu terlihat jelas** di layar dan pencahayaan cukup terang dari depan.
4. Pilih metode yang ingin dicoba pada tombol di bagian atas kamera:
   * **Metode A (Klasik):** Jika kotak bahu kurang pas, kamu bisa **klik dan geser** kotak hijau/biru tersebut tepat ke atas bahu kiri dan kanan.
   * **Metode B (Pose):** Titik bahu akan otomatis menempel di bahu kiri dan kanan.
5. Tunggu sekitar **15 detik** sampai bar pengumpulan data penuh. Angka laju napas (napas/menit) akan langsung muncul dan diperbarui otomatis.
6. Kamu bisa menyalakan/mematikan pengaturan di panel **Kontrol Preprocessing** untuk melihat bedanya grafik sebelum dan sesudah dibersihkan, lalu klik **Catat Hasil Uji** atau **Unduh Grafik (PNG)** untuk menyimpan bukti percobaan.

---

## 3. Rancangan Pipeline

Berikut adalah alur kerja aplikasi dari gambar kamera sampai keluar angka laju napas:

```text
[1. Webcam Live]
       │
       ▼
[2. Lacak Gerak Bahu] ──► Pilihan A: Klasik (Optical Flow di kotak bahu)
       │              ──► Pilihan B: Pose (MediaPipe titik bahu 11 & 12)
       ▼
[3. Ubah Jadi Sinyal] ──► Ambil posisi naik-turun bahu setiap frame -> disamakan jadi 20 data/detik
       │
       ▼
[4. Bersihkan Sinyal] ──► Detrending ──► Filter Band-Pass ──► Moving Average
       │
       ▼
[5. Hitung Laju Napas] ─► Cari irama utama (FFT) & hitung puncak gelombang (Peak)
       │
       ▼
[6. Tampil di Layar]  ──► Angka Napas/Menit + Grafik + Fase Napas (Tarik/Hembus)
```

### Alasan di Balik Setiap Langkah

1. **Webcam Live (Kamera Langsung):**
   Mengambil gambar wajah dan bahu secara langsung dari kamera tanpa perlu merekam atau mengunggah video terlebih dahulu.
2. **Lacak Gerak Bahu (Klasik vs Pose):**
   * *Metode Klasik (Optical Flow)* membandingkan pergeseran piksel di dalam kotak bahu dari gambar sebelumnya ke gambar sekarang. Sebelum dihitung, gambar diperkecil (`160x120`), dihaluskan (*blur* tipis), dan kontrasnya diperjelas agar gerakan kecil tetap terbaca dan tidak berat di browser.
   * *Metode Pose (MediaPipe)* langsung mencari letak titik bahu kiri (titik 11) dan bahu kanan (titik 12). Posisi tinggi bahu lalu dibagi dengan lebar bahu agar hasil tidak gampang kacau jika kita agak maju atau mundur sedikit dari kamera.
3. **Menyamakan Kecepatan Data (Resampling 20 Hz):**
   Kecepatan kamera (FPS) tiap laptop atau HP bisa naik-turun. Supaya hitungan waktunya akurat, data yang masuk dirapikan ulang menjadi tepat 20 titik per detik.
4. **Membersihkan Sinyal (Preprocessing):**
   Gerakan bahu saat bernapas itu sangat kecil (hanya beberapa milimeter), sehingga sangat mudah tertutup oleh getaran kamera atau posisi duduk yang pelan-pelan melorot.
   * **Detrending:** Meluruskan grafik yang miring akibat badan pelan-pelan bergeser atau membungkuk.
   * **Filter Band-Pass (0.13 – 0.60 Hz):** Membuang gerakan yang terlalu lambat (badan goyang pelan) dan getaran yang terlalu cepat (noise kamera). Jadi, hanya irama yang masuk akal sebagai napas manusia (sekitar 8 sampai 36 napas per menit) yang diloloskan.
   * **Moving Average:** Menghaluskan garis grafik yang bergerigi supaya bentuk gelombangnya mulus dan puncaknya mudah dihitung.
5. **Menghitung Laju Napas (FFT & Deteksi Puncak):**
   * **FFT (Spektrum Frekuensi):** Melihat irama yang paling kuat dan teratur dalam 15–30 detik terakhir. Cara ini paling tahan terhadap sedikit gangguan.
   * **Deteksi Puncak:** Menghitung jarak waktu dari satu puncak tarikan napas ke puncak berikutnya.
   * **Gabungan:** Menggabungkan keduanya (60% FFT + 40% Puncak) supaya angkanya stabil tapi tetap responsif.

---

## 4. Parameter Penting

| Parameter | Nilai Bawaan | Fungsi & Pengaruhnya |
| :--- | :--- | :--- |
| **Ukuran Proses Klasik** | `160 × 120 px` | Membuat pelacakan klasik tetap ringan dan lancar di berbagai perangkat. |
| **Kecepatan Sampling** | `20 Hz` | Jumlah titik data per detik yang dipakai untuk analisis sinyal. |
| **Batas Bawah Filter (Low Cut)** | `0.13 Hz` (~8 BPM) | Membuang pergeseran badan yang sangat lambat. |
| **Batas Atas Filter (High Cut)** | `0.60 Hz` (~36 BPM) | Membuang getaran cepat atau *noise* dari kamera. |
| **Jendela Moving Average** | `7 sampel` | Semakin besar angkanya, grafik makin mulus (tapi sedikit lebih lambat merespons). |
| **Jendela Hitung (Window)** | `15 detik` | Lama data yang dihitung. `15 dtk` cepat bereaksi, `30 dtk` angkanya paling stabil. |

---

## 5. Tabel Hasil Uji

> **Catatan:** Lakukan pengujian selama minimal 15–30 detik sambil menghitung napas sendiri (manual dengan stopwatch) sebagai patokan, lalu isi tabel di bawah ini menggunakan data dari tombol **Catat Hasil Uji** di aplikasi.

| No | Metode | Preprocessing | Napas Manual (Patokan) | Hasil FFT (BPM) | Hasil Peak (BPM) | Stabilitas | Catatan |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | Klasik (Optical Flow) | Tanpa Filter (Raw) | `15` BPM | `...` | `...` | `...%` | Grafik masih banyak noise/miring |
| 2 | Klasik (Optical Flow) | Blur + CLAHE + Detrend + BP + MA | `15` BPM | `...` | `...` | `...%` | Gelombang jauh lebih rapi |
| 3 | Pose (MediaPipe 11&12) | Tanpa Filter (Raw) | `15` BPM | `...` | `...` | `...%` | Cukup terbaca, tapi masih ada getaran kecil |
| 4 | Pose (MediaPipe 11&12) | Detrend + BP (0.13–0.60Hz) + MA(7) | `15` BPM | `...` | `...` | `...%` | Paling stabil & mendekati hitungan manual |

### Bukti Grafik Sebelum & Sesudah Preprocessing
*(Simpan gambar dari tombol **Unduh Grafik (PNG)** ke folder repositori, lalu tampilkan di sini)*

```markdown
![Perbandingan Sinyal Raw vs Preprocessed](./nama-file-grafik.png)
```

---

## 6. Kesimpulan Metode & Preprocessing Terbaik

* **Metode Terbaik:** **Metode B (MediaPipe Pose Landmark 11 & 12)** secara umum lebih unggul dan praktis untuk penggunaan sehari-hari. Berbeda dengan metode klasik yang butuh kotak bahu tetap diam di tempatnya, MediaPipe bisa otomatis mengikuti bahu meskipun kepala atau badan sedikit bergeser.
* **Kapan Metode Klasik Unggul?** Metode Klasik (Optical Flow) jauh lebih ringan, tidak perlu mengunduh model AI dari internet, dan tetap cukup akurat **selama pengguna duduk benar-benar diam** dengan baju yang kontras dengan latar belakang.
* **Preprocessing Terbaik:** Kombinasi **Detrending + Band-Pass Filter (0.13–0.60 Hz) + Moving Average (7 sampel)** dengan estimator **Gabungan (FFT + Peak)** pada jendela **20–30 detik** memberikan hasil yang paling bersih. Tanpa filter ini, sinyal mentah sangat mudah terganggu oleh gerakan kecil badan sehingga angka laju napas melompat-lompat.

---

## 7. Keterbatasan Aplikasi

1. **Bukan Alat Medis:** Aplikasi ini dibuat untuk pembelajaran dan eksperimen visi komputer, **bukan** untuk diagnosis kesehatan atau pengganti alat medis.
2. **Sensitif Terhadap Gerakan Badan:** Jika pengguna berbicara, tertawa, menoleh, atau menggerakkan tangan di depan bahu, grafik akan langsung terganggu dan butuh beberapa detik untuk stabil kembali.
3. **Jenis Pernapasan:** Aplikasi hanya membaca gerak bahu (pernapasan dada). Jika pengguna bernapas sangat pelan hanya menggunakan perut (pernapasan diafragma) tanpa menggerakkan bahu, sinyal akan sulit terbaca.
4. **Pencahayaan & Pakaian:** Di ruangan yang terlalu gelap atau jika warna baju menyatu dengan tembok belakang, akurasi pelacakan (terutama Metode Klasik) akan menurun.
5. **Butuh Waktu Awal:** Pengguna harus menunggu 15 detik pertama sebelum angka laju napas bisa ditampilkan agar data gelombang cukup untuk dihitung.