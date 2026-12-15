# SIMUTEH - Portofolio Praktikum P1-P12 Computer Vision

Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra untuk Kelompok Tani Teh Rakyat di Kabupaten Sukabumi.
Nama: Suci Oktavia Ramadhani | NIM: 2330511010 | **SEED = 1010**

Repository: https://github.com/SuciOktavia02/simuteh-2330511010 | Tag terakhir: **v0.8-cnn**
(P8 adalah UTS, sehingga tidak ada praktikum.)

## Cara menjalankan
1. Pasang pustaka: `pip install -r requirements.txt`
2. Bangkitkan dataset dari folder utama repository: `python src/buat_dataset_sintetis.py`
   (menghasilkan 60 citra di data/sintetis/)
3. Jalankan notebook di folder `notebook/` secara berurutan dengan Restart & Run All:
   B1, B2, B3, B4, B5 (Evaluasi P1-P4), lalu P5_tepi dan P6_morfologi (Praktikum P5-P6), kemudian P7_Segmentasi, P9_Fitur, P10_Geometri,
   P11_Klasifikasi, dan P12_CNN.
   Notebook dapat dijalankan di Google Colab: clone repository ke /content/simuteh, lalu jalankan
   sel persiapan di awal notebook (folder kerja `/content/simuteh/notebook`).

## Struktur repository
- `src/` : buat_dataset_sintetis, utils_cv, praproses, praproses_acuan, utils_tepi, bercak,
  utils_segmentasi, segmentasi, fitur, geometri, simulasi, klasifikasi (.py)
- `notebook/` : B1-B5 (P1-P4), P5_tepi, P6_morfologi, P7, P9, P10, P11, P12
- `hasil/` : gambar, tabel .csv, berkas parameter .json, dan model
- `laporan/` : laporan dan slide

## Ringkasan hasil Evaluasi P1-P4 (SEED 1010)
- Kanal terpilih: **R**, KB tertinggi pada semua kondisi cahaya.
- Parameter praproses final Evaluasi P1-P4: lebar 640, gamma 1,8, CLAHE kanal V (clip 1,0; tile 8), median 3x3, tanpa penajaman.
- KB kanal R sebelum -> sesudah praproses (40 citra berbercak): normal 8,26 -> 19,54; gelap 8,96 -> 46,73; terang 6,59 -> 11,60; kontras rendah 3,69 -> 8,38; bayangan 5,10 -> 13,22.

## Ringkasan hasil P5-P6
- Deteksi tepi (P5): Canny pada kanal R paling baik (F1 0,984) dan tidak menimbulkan tepi palsu pada daun sehat. Ambang persentil (q = 98) stabil di semua kondisi cahaya (F1 0,981 sampai 0,993).
- Morfologi (P6): citra biner bercak awal sangat kasar (94 sampai 174 komponen). Opening dan closing dengan SE persegi 7x7 memberi galat jumlah komponen terkecil (daun sehat 0,35, k = 4).
- Penyaringan bentuk: luas >= 20 piksel, kebulatan >= 0,5, rasio aspek <= 1,8 menurunkan galat jumlah bercak pada daun sehat dari 8,60 menjadi 3,30.
- Modul `src/bercak.py` (parameter bawaan, `hasil/param_bercak.json`) pada 60 citra: galat persen bercak 0,367; korelasi 0,964; akurasi kelas 0,850.
- Keterbatasan: data sintetis dengan bercak bulat; parameter dan batas kelas ditentukan dari 60 citra yang sama dengan data evaluasi sehingga akurasi bersifat optimistis; kesalahan terbanyak pada kondisi gelap (akurasi 0,67).

## Ringkasan hasil P7-P12
- Segmentasi (P7): mask daun terbaik Otsu kanal S yang dirapikan (rerata IoU 0,995). Rangkaian P7 pada 60 citra: akurasi kelas 0,950; galat persen bercak 0,205; galat jumlah bercak 0,15; IoU bercak 0,802.
- Fitur (P9): fitur bentuk, warna, dan tekstur dievaluasi; 6 fitur terpilih dipakai pada P11.
- Geometri dan pencocokan (P10): syarat mutu penjajaran terpilih inlier >= 31 dan rasio inlier >= 0,91.
- Klasifikasi (P11): SVM RBF (C=10, gamma=1), F1 makro validasi silang 0,996 (KNN: 0,992). Akurasi pada 60 citra uji tahap 2: 1,000.
- CNN dan transfer learning (P12), F1 makro uji: SVM fitur rekayasa 0,983; transfer learning (kepala saja) 0,804; fine-tuning 0,796; CNN dari awal 0,524; CNN + augmentasi 0,354. Pendekatan akhir: **SVM fitur rekayasa (P11)**.
- Keterbatasan: seluruh data sintetis, sehingga kinerja pada foto daun teh nyata belum terbukti.

## Cara memakai analisis_daun
    import sys, json, cv2
    sys.path.insert(0, "src")
    import bercak
    from praproses import praproses
    PARAM = json.load(open("hasil/param_praproses.json"))
    hasil = bercak.analisis_daun(praproses(cv2.imread("daun.png"), PARAM))
    print(hasil["kelas"], hasil["persen_bercak"], hasil["jumlah_bercak"])
Parameter bercak dapat diubah lewat hasil/param_bercak.json atau argumen kedua analisis_daun.

## Versi pustaka
Lihat `requirements.txt`. P12 dijalankan dengan TensorFlow 2.21.0 dan Keras 3.15.1 (CPU).

## Penggunaan AI
Alat bantu AI generatif dipakai untuk memahami konsep dan memeriksa kode, serta membantu menulis beberapa bagian kode (grafik F1, canny_persentil, panel SE, diagram sebar, dan modul bercak.py) dan menyusun README ini. Seluruh kode dijalankan dan hasilnya dipahami sendiri.
