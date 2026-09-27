# Tugas 2 — Analisis Sinyal Suara & Noise Statis

## Ringkasan

Analisis rekaman suara pembacaan artikel berita di depan sumber noise statis, meliputi:
1. Akuisisi audio & ekstraksi metadata
2. Visualisasi audio 4 dimensi: Waveform, Spektrum FFT (dBFS), Spektrogram STFT, Mel-Spektrogram
3. Eksperimen resampling & pembuktian aliasing (naive decimation vs resampling anti-aliasing)

## Sumber Noise Statis

- **Sumber:** Kipas angin
- **Posisi rekam:** ±0.5–1 meter di depan sumber noise
- **Perangkat rekam:** _(isi nama HP/laptop yang kamu pakai)_

## Isi Folder

| File | Keterangan |
|---|---|
| `tugas_audio_noise_statis.ipynb` | Notebook lengkap (hasil eksekusi tersimpan) |
| `tugas_audio_noise_statis.pdf` | Ekspor PDF dari notebook (cadangan visual) |
| `audio_original.wav` | Rekaman asli (berita + noise kipas) |
| `audio_downsampled_naive.wav` | Hasil downsampling tanpa filter anti-aliasing |
| `audio_downsampled_clean.wav` | Hasil resampling dengan filter anti-aliasing |

## Ringkasan Temuan

- Noise kipas terkonsentrasi di frekuensi rendah dan tampil sebagai pita horizontal konstan pada seluruh visualisasi.
- Suara bicara tampak sebagai pola vertikal dinamis yang menjangkau frekuensi lebih tinggi.
- Naive decimation menyebabkan aliasing (folding) energi frekuensi tinggi ke frekuensi rendah, sedangkan resampling dengan filter anti-aliasing tidak.

Detail analisis lengkap ada di dalam notebook.
