# POS Data Audit & Decision Support

Audit end-to-end atas database POS (aplikasi Laravel, dump MariaDB `estd1628_pos_dump.sql`) yang menghasilkan rangkaian notebook analisis, temuan kualitas data, dan dashboard visual pendukung keputusan.

## Ringkasan

Data mentah POS dimuat **read-only** dari dump SQL, diprofilkan, direkonsiliasi, diberi flag kualitas data, lalu dianalisis bisnisnya. Setiap angka dilaporkan dalam 3 versi agar keputusan tidak memakai angka yang keliru:

| Versi | Definisi | Transaksi | Revenue net |
|---|---|---|---|
| A | Semua baris | 3.766 | Rp 962.805.325 |
| B | Hanya status `PAID` | 3.439 | Rp 886.173.525 |
| C | `PAID` minus transaksi uji (**angka resmi**) | 3.286 | Rp 848.442.400 |

Tidak ada baris yang dihapus: anomali diberi **flag + alasan** di `data/transaction_flags.csv`.

## Temuan utama

- **Kategori tidak konsisten**: `CASH` / `Cash` / `cash`, `DINE_IN` / `dine in`, `TAKE_AWAY` / `take-away` - laporan per kategori salah tanpa normalisasi.
- **812 selisih subtotal vs jumlah item** - dijelaskan oleh `discount_amount` (bukan kehilangan data).
- **Transaksi bermasalah**: 225 `CANCELLED`, 102 `PENDING_SYNC`, plus transaksi uji/tinker.
- **Harga janggal**: Kacang Mente tercatat Rp400.000/pcs (median produk lain jauh lebih kecil) sehingga mendominasi angka revenue - perlu validasi sebelum dipakai.
- **Produk duplikat ejaan**: mis. "Kopi Jos Arang" vs "Kopi Joss Arang".
- **Selisih kas**: 80 dari 312 shift punya `cash_difference` != 0 - perlu rekonsiliasi harian.
- **Kolom agregat shift** (`total_cash_sales`) tidak konsisten dengan transaksi - semantik kolom perlu diklarifikasi ke developer.

## Struktur folder

```
.
├── estd1628_pos_dump.sql          # dump database sumber (read-only)
├── analysis/                      # skrip pembangun notebook
│   ├── dump_parser.py             # parser dump MariaDB -> DataFrame
│   ├── nb_build.py                # helper NB (bangun + eksekusi notebook)
│   └── build_phase0.py ... build_phase7.py
├── data/
│   ├── data_dictionary.json       # kamus kolom semua tabel
│   ├── dump_sha256.txt            # checksum dump
│   ├── transaction_flags.csv      # flag kualitas per transaksi
│   └── extracted/                 # tabel dipecah ke CSV
└── output/
    ├── 00_setup_and_dictionary.ipynb
    ├── 01_profiling.ipynb
    ├── 02_reconciliation.ipynb
    ├── 03_data_quality.ipynb
    ├── 04_business_insights.ipynb
    ├── 05_executive_memo.ipynb
    ├── 06_audit_and_corrections.ipynb
    ├── 07_decision_support_visuals.ipynb
    └── figures/                    # PNG dari Fase 7
```

## Alur notebook

| Fase | Notebook | Isi |
|---|---|---|
| 0 | `00_setup_and_dictionary` | Setup, checksum dump, kamus data |
| 1 | `01_profiling` | Profil per tabel & kolom |
| 2 | `02_reconciliation` | Rekonsiliasi antar tabel, outlier |
| 3 | `03_data_quality` | Pembersihan terkendali (flag, tanpa hapus baris) |
| 4 | `04_business_insights` | KPI 3 versi, margin, market basket, pola waktu |
| 5 | `05_executive_memo` | Verifikasi anomali, scorecard, memo eksekutif |
| 6 | `06_audit_and_corrections` | Audit skeptis atas klaim Fase 0-5 + koreksi |
| 7 | `07_decision_support_visuals` | 8 grafik keputusan + tingkat keyakinan |

## Menjalankan ulang

Prasyarat: Python 3.13 dengan `pandas`, `numpy`, `matplotlib`, `seaborn`, `nbformat`, `nbclient`, `ipykernel` (tersedia di `.venv` proyek).

```bash
python analysis/build_phase7.py        # bangun ulang notebook Fase 7 + grafik
```

Setiap `build_phaseN.py` menulis notebook ke `output/` dan mengeksekusi semua selnya (output tersimpan di dalam notebook). `analysis/dump_parser.py` hanya membaca file dump dan tidak pernah menulis ke database.

## Catatan keyakinan

Angka bisnis dalam notebook Fase 7 diberi label **TINGGI / SEDANG / RENDAH**. Angka revenue per produk berlabel RENDAH karena harga snapshot yang janggal, dan angka kas shift berlabel TINGGI untuk nominalnya tetapi penyebab selisih masih perlu wawancara kasir.
