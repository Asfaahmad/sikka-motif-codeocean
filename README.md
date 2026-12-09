# Temu Kembali Citra Motif Tenun Ikat Sikka: pengaruh Gray-World pada tiga model

Capsule ini menghitung ulang tabel utama penelitian: mAP dan P@5 dari tiga model temu kembali citra
pada empat skenario pencahayaan, dengan dataset Motif-Sikka v3.

- **M1** Histogram HSV 16×4×4
- **M2** ResNet-18 pralatih ImageNet, tanpa pelatihan ulang
- **M3** ResNet-18 fine-tuned pada 24 motif Sikka (bobot di `/data/models/resnet18_motif_best.pt`)

Galeri 258 foto (train) dan kueri 86 foto (test), sesuai `/data/meta/split_manifest.csv`.

| Skenario | Kueri | Gray-World (kueri dan galeri) |
|---|---|---|
| S1 | cahaya asli | tidak |
| S2 | lima variasi: gelap ×0,65, terang ×1,35, gamma 2,0, lampu kuning, lampu biru | tidak |
| S3 | lima variasi cahaya | ya |
| S4 | cahaya asli | ya |

## Isi

- `code/run`: dijalankan oleh Reproducible Run
- `code/core.py`: pipeline (baca citra, variasi cahaya, Gray-World, potong tepi 4%, fitur, AP)
- `code/scripts/reproduce.py`: menghitung semua skenario dan membandingkan dengan angka laporan
- `data/data/`: 432 foto Motif-Sikka v3; `data/meta/`: pembagian data dan hasil di laporan; `data/models/`: bobot M3

## Keluaran di `/results`

- `ringkasan.md`: tabel mAP 3 model × 4 skenario dan status kecocokan dengan laporan
- `tabel_mAP.csv`: mAP dan P@5 per model dan skenario, berdampingan dengan angka laporan
- `ap_per_kueri.csv`: AP dan P@5 setiap kueri pada setiap kondisi

Run gagal (kode keluar 1) bila ada nilai yang berbeda lebih dari 0,0002 dari `data/meta/hasil/summary.csv`.

Hasil yang diharapkan (mAP):

| Model | S1 | S2 | S3 | S4 |
|---|---|---|---|---|
| M1 Histogram HSV | 0,1129 | 0,0846 | 0,1205 | 0,1465 |
| M2 ResNet-18 pralatih | 0,3493 | 0,3331 | 0,3338 | 0,3455 |
| M3 ResNet-18 fine-tuned | 0,9025 | 0,8812 | 0,8640 | 0,8752 |

## Tautan

- Web demo: https://sikka-motif.streamlit.app/
- Kode lengkap (termasuk web): https://github.com/Asfaahmad/sikka-motif-retrieval

## Dataset

I. D. Reja, "Motif-Sikka: A curated image dataset of traditional Sikka ikat weaving motifs for textile pattern
analysis," Mendeley Data, V3, 2025, doi: 10.17632/b2k52v9mkc.3. Lisensi CC BY 4.0.

## Tim

Ahmad Hamdan Hamidiy, Asfa Ahmad, dan Agus Eko Minarno. Program Studi Informatika, Universitas Muhammadiyah Malang.
