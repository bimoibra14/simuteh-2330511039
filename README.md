# SIMUTEH — Portofolio Praktikum Computer Vision (P1–P12)

Repositori ini berisi pengerjaan praktikum Computer Vision Pertemuan 1 sampai 12 (P8 UTS), studi kasus SIMUTEH (deteksi dan klasifikasi bercak cacar daun teh *Exobasidium vexans*), Program Studi Teknik Informatika Universitas Muhammadiyah Sukabumi.

- **Nama:** Mochammad Bimo Ibrahim
- **NIM:** 2330511039
- **Kelas:** TI-7A
- **SEED dataset:** 1039
- **Tag versi terakhir:** v0.8-cnn *(sesuaikan jika berbeda di repositori kamu)*

## Struktur
- `notebook/`: notebook praktikum P1–P12 (B1–B5, P5_tepi, P6_morfologi, P7 Segmentasi, P9 Fitur, P10 Geometri, P11 Klasifikasi, P12 CNN & Transfer Learning)
- `src/`: kode sumber modular (`buat_dataset_sintetis.py`, `utils_cv.py`, `praproses.py`, `utils_tepi.py`, `bercak.py`, `utils_segmentasi.py`, `segmentasi.py`, `fitur.py`, `simulasi.py`, `geometri.py`, `klasifikasi.py`)
- `hasil/`: tabel CSV, grafik, overlay, parameter JSON, dan model terlatih
- `requirements.txt`: versi pustaka yang dipakai

## Cara Menjalankan
1. Buka notebook di Google Colab (aktifkan GPU untuk P12).
2. Clone repositori ini, lalu masuk ke folder repo.
3. Bangkitkan dataset dengan `python src/buat_dataset_sintetis.py` (folder `data/` tidak di-commit).
4. Jalankan notebook dari awal sampai akhir (**Runtime → Restart session and run all**).

## Ringkasan Hasil P1–P12
- **P1–P4 (Citra, Histogram, Penapisan, Praproses):** Kanal R memberi kontras bercak tertinggi; penapis median 3×3 menaikkan PSNR 12 citra normal *(sesuaikan angka PSNR dan persentase kenaikan KB dengan output notebook SEED 1039 kamu)*.
- **P5–P6 (Deteksi Tepi & Morfologi):** Evaluasi deteksi tepi (Sobel, Prewitt, LoG, Canny) dengan Canny kanal R sebagai metode terbaik; modul `bercak.py` (opening/closing + saringan luas/kebulatan/rasio) untuk pengukuran MAE persen bercak, korelasi, dan akurasi klasifikasi *(isi angka spesifik dari output P5–P6 kamu)*.
- **P7 (Segmentasi):** Mask daun berbasis Otsu kanal S + perapian morfologi + isi lubang (`segmentasi.py`) serta watershed berbasis *distance transform* memisahkan bercak menyatu dan menurunkan galat jumlah bercak pada kelas berat.
- **P9 (Ekstraksi Fitur):** Ekstraksi 54 fitur (bentuk, warna dalam mask, GLCM, LBP, HOG, titik kunci ORB/SIFT) dan seleksi berbasis rasio Fisher menghasilkan fitur terpilih paling kuat terhadap kelas dan tahan variasi cahaya, dengan standardisasi dihitung hanya dari data latih.
- **P10 (Transformasi Geometri & Penjajaran):** Pelurusan perspektif nampan (homografi 4 titik), normalisasi orientasi daun berbasis momen orde dua, penjajaran SIFT + RANSAC dengan pola acuan sudut nampan, pemantauan bercak berkala, dan panorama.
- **P11 (Klasifikasi KNN & SVM):** Evaluasi pembagian berstrata & pencegahan kebocoran data; penyetelan `GridSearchCV` pada pipeline `StandardScaler` + SVM/KNN dengan fitur terpilih menghasilkan skor F1 makro pada data uji *(isi nilai F1 makro dari hasil P11 kamu)*.
- **P12 (CNN & Transfer Learning):** Perbandingan CNN dari awal, augmentasi data, dan Transfer Learning MobileNetV2 (kepala & *fine-tuning* `lr=1e-5`), analisis kurva kebutuhan data dan peta oklusi, serta keputusan pendekatan akhir proyek.

## Pengungkapan Bantuan AI
Pengerjaan dibantu AI generatif untuk diskusi konsep, penyusunan draf kode tugas, dan penyusunan draf jawaban analisis. Seluruh kode dijalankan sendiri di Google Colab dengan `SEED = 1039`, hasil diperiksa, dan jawaban disesuaikan dengan keluaran sendiri.
