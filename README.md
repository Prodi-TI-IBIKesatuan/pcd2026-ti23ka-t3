# Restorasi Citra Terdegradasi

Proyek kelompok **Pengolahan Citra Digital 2026** · kelas `ti23ka` · topik **T3**

[![Cek proyek](https://github.com/Prodi-TI-IBIKesatuan/pcd2026-ti23ka-t3/actions/workflows/cek-proyek.yml/badge.svg)](https://github.com/Prodi-TI-IBIKesatuan/pcd2026-ti23ka-t3/actions/workflows/cek-proyek.yml)

**Lingkup kelompok kami:** [Degradasi citra menggunakan Gaussian Noise]

Memulihkan citra yang rusak oleh noise, blur, atau artefak kompresi JPEG. Anggota dan perannya ada di [ANGGOTA.yml](ANGGOTA.yml); cara kerja kelompok ada di [PANDUAN.md](PANDUAN.md).

## Notebook

| Notebook | Tahap | Isi | Buka |
| --- | --- | --- | --- |
| `01_dataset_preprocessing.ipynb` | 1 | Statistik dataset, cek anotasi, preprocessing, gambar sebelum–sesudah | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1mqwRI1Q_YxWZ-MOq2HhET12h5JDV3PlG?usp=sharing) |
| `02_metode_klasik.ipynb` | 2 | 2 metode klasik dan metriknya | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23ka-t3/blob/main/notebooks/02_metode_klasik.ipynb) |
| `03_metode_modern.ipynb` | 2 | Inferensi model pralatih dan metriknya | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23ka-t3/blob/main/notebooks/03_metode_modern.ipynb) |
| `04_evaluasi.ipynb` | 2 | Tabel perbandingan, uji ablasi, kasus gagal | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23ka-t3/blob/main/notebooks/04_evaluasi.ipynb) |

## Dataset (Tahap 1)

- Jumlah citra: [250]
- Foto sendiri: [66]
- Sumber data tambahan dan lisensinya: [DIV2K (DIVerse 2K Resolution Dataset) subset DIV2K_train_HR]
- Langkah preprocessing: 
  1. **Degradasi Gaussian Noise (sigma=25, seed tetap mulai dari 42):** Dilakukan untuk menghasilkan citra rusak sintetis secara konsisten dan dapat direproduksi (*reproducible*) sebagai pasangan uji bagi citra bersih (*ground truth*).
  2. **Pencocokan pasangan citra (`ambil_pasangan_citra`):** Memastikan setiap citra bersih dipasangkan dengan citra rusak yang tepat berdasarkan penamaan berkas dan `anotasi.csv`.
  3. **Resize sisi terpanjang maksimal 1024 px (`ubah_ukuran_maks`):** Dilakukan khusus untuk visualisasi perbandingan sebelum dan sesudah restorasi agar ukuran berkas gambar tetap ringan dan memenuhi batas pengecekan otomatis GitHub (kurang dari 10 MB).

Rincian dataset, format anotasi, dan tautan Drive: [data/README.md](data/README.md). Contoh sebelum–sesudah ada di [outputs/figures/](outputs/figures/).

## Hasil (Tahap 2)

| Metode | Jenis | PSNR | SSIM |
| --- | --- | --- | --- |
| Non-Local Means (NLM) | klasik | 26.597 | 0.692 |
| Bilateral Filter | klasik | 28.676 | 0.708 |
| DRUNet | modern | 32.570 | 0.882 |

- **Uji ablasi:** Uji ablasi dilakukan dengan mengubah parameter tingkat Gaussian Noise (sigma) pada metode DRUNet, yaitu sigma 15, 25, dan 35. Pengujian dilakukan terhadap 250 citra menggunakan metrik PSNR dan SSIM.

  | Sigma | PSNR | SSIM |
  | --- | ---: | ---: |
  | 15 | 25.149 | 0.511 |
  | 25 | 32.570 | 0.882 |
  | 35 | 31.351 | 0.848 |

  Hasil pengujian menunjukkan bahwa sigma 25 memperoleh nilai PSNR dan SSIM tertinggi. Dengan demikian, sigma 25 menjadi parameter terbaik dari ketiga pengaturan yang diuji.

- **Kasus gagal:** Berdasarkan evaluasi menggunakan DRUNet dengan sigma 25, ditemukan tiga citra dengan nilai SSIM terendah sebagai berikut:

  | Citra | PSNR | SSIM |
  | --- | ---: | ---: |
  | `rusak_095_noise.png` | 28.538 | 0.339 |
  | `rusak_086_noise.png` | 28.488 | 0.393 |
  | `rusak_152_noise.png` | 29.112 | 0.498 |

  Ketiga citra tersebut menunjukkan bahwa hasil restorasi masih memiliki perbedaan struktur atau pola visual terhadap citra referensi. Nilai SSIM yang rendah menunjukkan bahwa kesamaan struktural hasil restorasi belum optimal. Ketiganya dicatat sebagai kasus dengan performa restorasi terendah berdasarkan metrik SSIM.

- **Kesimpulan:** Berdasarkan pengujian terhadap 250 citra, DRUNet merupakan metode terbaik dibandingkan Non-Local Means (NLM) dan Bilateral Filter. DRUNet memperoleh PSNR sebesar 32.570 dB dan SSIM sebesar 0.882, lebih tinggi dibandingkan kedua metode klasik. Hasil uji ablasi juga menunjukkan bahwa parameter sigma 25 memberikan performa terbaik. Oleh karena itu, DRUNet dengan sigma 25 dipilih sebagai metode terbaik untuk restorasi citra dengan degradasi Gaussian Noise pada lingkup proyek ini.

## Demo

Aplikasi: [isi: tautan https://huggingface.co/spaces/...]

Unggah foto rusak, tampilkan hasil restorasi berdampingan dengan aslinya. Kode aplikasi ada di [app/](app/).

## Sumber dan atribusi

Tuliskan setiap kode, model, dataset, atau bantuan AI yang dipakai beserta sumbernya. Pemakaian tanpa sumber dihitung plagiarisme.

| Yang dipakai | Sumber | Dipakai untuk |
| --- | --- | --- |
| Model pralatih DRUNet (`drunet_color.pth`) | Zhang dkk. (IEEE TPAMI 2021) via pustaka [DeepInverse (`deepinv`)](https://github.com/deepinv/deepinv), lisensi BSD-3-Clause | Inferensi restorasi citra metode modern (`03_metode_modern.ipynb`) |
| Dataset DIV2K (`DIV2K_train_HR`) | Agustsson & Timofte (CVPRW 2017) | Data citra bersih tambahan |
| OpenCV (`cv2.fastNlMeansDenoisingColored`, `cv2.bilateralFilter`) | [OpenCV](https://opencv.org/) (Lisensi Apache 2.0) | Implementasi metode klasik 1 dan 2 (`02_metode_klasik.ipynb`) |
| Google Gemini | [Google Gemini](https://gemini.google.com/) | Bantuan perancangan kode inferensi DRUNet dengan *tiling*, debugging, dan penyusunan dokumentasi |
