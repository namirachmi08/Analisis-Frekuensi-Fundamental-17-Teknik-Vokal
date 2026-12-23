# Analisis-Frekuensi-Fundamental-17-Teknik-Vokal

**Kelompok 3 Proyek Pengolahan Sinyal Digital**
- Namira Rachmi Andini (25031554153)
- Astia Kamila Dwi Septiani (25031554162)
- Syahira Nanda Raihanna (25031554199)
  
Kelas: 2025C

Mata Kuliah: Pengolahan Sinyal Digital

Dosen Pengampu: Dr. Atik Wintarti, M.Kom.

Universitas Negeri Surabaya

## Deskripsi Proyek
Proyek ini merupakan implementasi Pengolahan Sinyal Digital (PSD) berbasis Python untuk menganalisis dan membandingkan frekuensi fundamental (F0) suara penyanyi laki-laki dan perempuan pada 17 teknik vokal menggunakan Butterworth Bandpass Filter, Fast Fourier Transform (FFT), Autokorelasi, dan pendekatan Hybrid.
Analisis dilengkapi dengan pengukuran amplitudo, energi, harmonik, spektrum, evaluasi algoritma, serta galeri audio dan visualisasi interaktif.

## Tujuan Proyek
- Menerapkan Butterworth Bandpass Filter dalam pemrosesan sinyal suara.
- Mengestimasi frekuensi fundamental menggunakan FFT, Autokorelasi, dan Hybrid.
- Membandingkan karakteristik suara laki-laki dan perempuan pada 17 teknik vokal.
- Menganalisis amplitudo, energi, harmonik, dan spektrum suara.
- Mengevaluasi ketepatan metode estimasi frekuensi fundamental.

## Dataset
Proyek ini menggunakan dua dataset yang saling melengkapi:
| Dataset | Keterangan | Sumber |
|---|---|---|
| VocalSet | Rekaman audio suara penyanyi profesional | [Download Dataset](https://zenodo.org/records/10200775) |
| Annotated-VocalSet | Anotasi frekuensi fundamental sebagai data acuan | [Download Dataset](https://zenodo.org/records/7061507) |

### Karakteristik Data
| Parameter | Jumlah |
|---|---:|
| Total rekaman dianalisis | 3.612 |
| Rekaman laki-laki | 1.991 |
| Rekaman perempuan | 1.621 |
| Total penyanyi | 20 |
| Penyanyi laki-laki | 11 |
| Penyanyi perempuan | 9 |
| Teknik vokal | 17 |
| Huruf vokal | 5 |
| Sampel galeri audio | 34 |
| Rekaman dievaluasi terhadap anotasi | 2.668 |

## Metode Penelitian
| Metode | Fungsi |
|---|---|
| Butterworth Bandpass Filter | Menyaring komponen frekuensi yang tidak diperlukan |
| Fast Fourier Transform (FFT) | Mengidentifikasi komponen frekuensi sinyal |
| Autokorelasi | Mengestimasi F0 berdasarkan pola periodik sinyal |
| Hybrid FFT–Autokorelasi | Menggabungkan kandidat estimasi FFT dan Autokorelasi |
| Short-Time Fourier Transform (STFT) | Memvisualisasikan perubahan frekuensi terhadap waktu |
| Welch PSD | Menganalisis distribusi daya sinyal terhadap frekuensi |

## Konfigurasi Penelitian
| Parameter | Nilai |
|---|---:|
| Sampling Rate | 22.050 Hz |
| Frame Length | 2.048 sampel |
| Hop Length | 256 sampel |
| Butterworth Bandpass | 60–1.200 Hz |
| Parameter Orde Filter | 4 |
| Frekuensi Minimum F0 | 65 Hz |
| Frekuensi Maksimum F0 | 1.000 Hz |
| Checkpoint | Setiap 25 rekaman |

## Teknologi dan Library
- Python
- Google Colaboratory
- Google Drive
- NumPy
- Pandas
- SciPy
- Librosa
- SoundFile
- Matplotlib
- Seaborn
- tqdm
- ipywidgets

## Visualisasi dan Fitur
- Waveform
- Spektrum FFT
- Grafik Autokorelasi
- Pitch Contour
- Spektrogram STFT
- Power Spectral Density (Welch)
- Boxplot karakteristik akustik
- Perbandingan 17 teknik vokal
- Galeri audio 34 sampel
- Pemilihan teknik dan huruf vokal secara interaktif
- Evaluasi metode estimasi frekuensi fundamental
- Penyimpanan checkpoint otomatis

## Hasil Penelitian
### Perbandingan Frekuensi Fundamental
| Parameter | Laki-laki | Perempuan |
|---|---:|---:|
| Median F0 | 204,01 Hz | 389,49 Hz |
| Rentang tipikal P5–P95 | 127,81–389,25 Hz | 262,44–600,28 Hz |

**Selisih median frekuensi fundamental: 185,48 Hz.**

### Perbandingan Teknik Vokal
- Perempuan memiliki median F0 lebih tinggi pada seluruh 17 teknik vokal.
- Selisih terbesar terdapat pada teknik *trill*, yaitu 284,55 Hz.
- Selisih terkecil terdapat pada kategori *spoken*, yaitu 96,91 Hz.

### Evaluasi Algoritma

| Metode | Accuracy Laki-laki | Accuracy Perempuan |
|---|---:|---:|
| FFT | 23,879% | 74,289% |
| Autokorelasi | 71,089% | 85,327% |
| Hybrid | **71,184%** | **86,861%** |

Evaluasi dilakukan menggunakan empat metrik:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Accuracy 50 cents
- Coverage

Metode Hybrid memperoleh Accuracy 50 cents tertinggi pada kedua kelompok penyanyi, meskipun performanya relatif setara dengan Autokorelasi pada kelompok laki-laki.

## Cara Menjalankan Proyek
1. Buka notebook proyek menggunakan Google Colab.
2. Hubungkan runtime Google Colab.
3. Jalankan instalasi dan import library.
4. Hubungkan Google Drive untuk penyimpanan checkpoint.
5. Jalankan proses pengunduhan dan validasi dataset.
6. Jalankan seluruh cell secara berurutan.
7. Tampilkan hasil analisis, visualisasi, dan galeri audio.
8. Simpan hasil penelitian dalam format CSV dan ZIP.

## Penyimpanan dan Checkpoint
Proyek dilengkapi dengan mekanisme checkpoint setiap 25 rekaman untuk menyimpan hasil pemrosesan secara bertahap melalui Google Drive. Dataset yang telah dicadangkan dapat dipulihkan ketika runtime terputus sehingga tidak perlu diunduh ulang.
Catatan: Cadangkan checkpoint lama atau gunakan folder terpisah sebelum mengubah konfigurasi penelitian, karena kode saat ini dapat menghapus checkpoint apabila konfigurasi berbeda.

## Kesimpulan
Hasil penelitian menunjukkan bahwa penyanyi perempuan dalam dataset memiliki median frekuensi fundamental lebih tinggi dibandingkan penyanyi laki-laki pada seluruh teknik vokal yang dianalisis. Meskipun demikian, rentang frekuensi kedua kelompok tetap memiliki bagian yang saling tumpang tindih. Hasil penelitian menggambarkan karakteristik rekaman dalam dataset, bukan batas kemampuan vokal manusia secara mutlak.

## Referensi
1. Aaen, M., & Frič, M. (2025). *Going Beyond the Register—Vocal Mode Categorization Across Four Octaves in Professional Male and Female Singing Voice Using Voice Range Profile, EGG, Acoustic, and Vibroacoustic Measurements: Double-Case Study*. Journal of Voice.  
   https://doi.org/10.1016/j.jvoice.2025.06.003

2. Faghih, B., & Timoney, J. (2022). *Annotated-VocalSet: A Singing Voice Dataset*. Applied Sciences.  
   https://doi.org/10.3390/app12189257

3. Faghih, B., Shoari Nejad, A., & Timoney, J. (2024). *Modelling Note’s Pitch and Duration in Trained Professional Singers*. EURASIP Journal on Audio, Speech, and Music Processing.  
   https://doi.org/10.1186/s13636-024-00380-4

4. Maiti, A. B., et al. (2024). *Effects of the Change in Respiratory Kinematics on the Singing Voice: Re-Visiting the Benefits of Diaphragmatic-Abdominal Breathing in Professional Singers with Problems in Pitch*. Ear, Nose & Throat Journal.  
   https://doi.org/10.1177/01455613241305984

Developed for academic and educational purposes.
