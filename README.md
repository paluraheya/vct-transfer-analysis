# Analisis Pengaruh Pindah Tim terhadap Performa Pemain Menggunakan Model Klasifikasi pada Valorant Champions Tour 2023-2026

Project Akhir Mata Kuliah Data Wrangling (Semester Gasal 2026/2027)
Program Studi S1 Sains Data, FMIPA, Universitas Negeri Surabaya

## Identitas Kelompok
- Kelompok: Kelompok 5
- Kelas: S1 Sains Data / 2025INT
- Anggota & Kontribusi:
  Mayoritas tahapan pengerjaan (data wrangling, EDA, analisis korelasi, pemodelan, evaluasi, laporan, dan presentasi) dikerjakan secara kolaboratif bersama-sama oleh seluruh anggota kelompok, kecuali tahap akuisisi/scraping dataset mentah yang dikerjakan oleh Muhammad Zaki:
  1. Muhammad Zaki (25031554091) - Scraping dan akuisisi dataset mentah (DuckDB VCT, Liquipedia Transfers, Valorant Patch Notes), serta kolaborasi penuh pada wrangling, EDA, pemodelan, laporan, dan presentasi.
  2. Muhammad Rafi Pratama (25031554035) - Kolaborasi penuh bersama tim pada data wrangling, profiling & audit outlier, EDA, korelasi, pemodelan, penyusunan laporan akhir, dan presentasi.
  3. Hammam Arifiyanto (25031554112) - Kolaborasi penuh bersama tim pada data wrangling, EDA, validasi & pemodelan klasifikasi, evaluasi, penyusunan laporan akhir, dan presentasi.
- Dosen Pengampu: Nurul Laili, S.Pd., M.Sc. & Dr. Belgis Ainatul Iza, S.Si., M.Mat.

## Ringkasan Project
Project ini mengintegrasikan tiga sumber data publik riil kompetisi Valorant untuk membentuk dataset bersih berformat satu baris per kejadian transfer pemain VCT (2023-2026), lalu mengklasifikasikan arah perubahan performa pasca-transfer (`turun`, `stabil`, `naik`) berdasarkan selisih rating rata-rata (`delta_rating`) sebelum dan sesudah pindah tim.

## Sumber Data Mentah (`raw/`)
1. `raw/player_duckdb.duckdb` : Basis data DuckDB statistik kompetisi VCT (VCT Reference, 2021-2026; 10 tabel, `player_map` 74.176 baris x 47 kolom, 2.952 laga, 1.243 pemain, 229 tim).
2. `raw/transfer_valorant.json` : Riwayat transfer pemain Valorant dari API Liquipedia (2023-2026; 32.613 baris x 18 field).
3. `raw/valorant_patches_all.json` : Riwayat pembaruan patch Valorant (2020-2026; 174 objek patch, 173 memiliki `release_date` valid).

## Struktur Berkas
- `raw/` : Data mentah dari tiga sumber asal.
- `build_dataset.ipynb` : Pipeline ingestion, integrasi SQL DuckDB, pembersihan, rekayasa fitur, verifikasi anti-leakage, dan ekspor dataset final.
- `eda_dan_modeling_vct.ipynb` : Audit outlier IQR, EDA, perangkingan improve/drop, uji konteks & patch, heatmap korelasi, seleksi fitur, pemodelan 10x5 CV, interpretasi, dan simulasi.
- `dataset_transfer_vct_final.csv` : Dataset bersih akhir hasil wrangling (136 baris x 62 kolom, 109 pemain unik, UTF-8).
- `Laporan_Akhir_Project_Data_Wrangling_Kelompok5.docx` : Laporan akhir project.
- `Presentasi_UAS_Data_Wrangling_Kelompok5_Template.pptx` : Slide presentasi 10 menit.

## Cara Menjalankan
1. Pastikan Python 3 dan pustaka berikut terpasang: `duckdb`, `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`, `joblib`.
2. Jalankan seluruh sel pada `build_dataset.ipynb` terlebih dahulu untuk menghasilkan `dataset_transfer_vct_final.csv` (sesuaikan path file di Cell 1 jika file mentah berada di dalam folder `raw/`).
3. Jalankan seluruh sel pada `eda_dan_modeling_vct.ipynb` untuk mereproduksi audit outlier, 6 visualisasi di folder `figures/`, evaluasi 5 skenario klasifikasi, dan simulasi prediksi.

## Ringkasan Hasil Utama
- **Dataset Final:** 136 kejadian transfer valid (109 pemain unik, 62 kolom, 0 duplikat). Sebanyak 11 baris `NaN` pada fitur tim tujuan (tim debutan VCT) dan 4 baris `NaN` pada `jeda_free_agent_hari` dibiarkan secara struktural di CSV agar diimputasi median di dalam fold latih CV (anti-leakage).
- **Distribusi Target (`tau = 0,0513`):** 57 stabil (41,9%), 44 turun (32,4%), dan 35 naik (25,7%), dengan rata-rata `delta_rating = -0,0111`.
- **Evaluasi Model (10x5 StratifiedGroupKFold, group = `player_id`):**
  - Baseline kelas mayoritas: F1 Macro `0,1968 +/- 0,0051`
  - Logistic Regression (L2, selected 32 fitur): F1 Macro `0,3423 +/- 0,0704`
  - Random Forest (selected 32 fitur, tanpa scaling): F1 Macro `0,4387 +/- 0,0771` (dengan scaling: `0,4386 +/- 0,0761`)
  - Random Forest (`pre_only`, 8 statistik individu): F1 Macro `0,4945 +/- 0,0820`
  - Sensitivitas target tertil (RF): F1 Macro `0,4987 +/- 0,0662`
- **Temuan Kunci:** Sinyal prediktif paling kuat berasal dari performa pra-transfer (`rating_sebelum`, `r = -0,4158`, `p < 0,0001`) yang mencerminkan regresi ke rata-rata, sementara pindah ke tim dengan win rate lebih tinggi tidak berkorelasi signifikan dengan peningkatan rating individu (`r = 0,086`, `p = 0,3411`).


## Data Attribution & License

All esports data used in this project is sourced from **[Liquipedia](https://liquipedia.net/valorant)** using the LiquipediaDB API. 
In accordance with Liquipedia's terms of use, the dataset and derived data are licensed under **[CC-BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)**.