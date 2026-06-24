# EWS BTN KC Kediri — Decision Tree ID3

## Judul
Implementasi Algoritma Decision Tree ID3 pada Early Warning System di BTN KC Kediri

## Cara Menjalankan

### 1. Install Python Dependencies
```bash
pip install -r requirements.txt
```

### 2. Jalankan Aplikasi
```bash
python app.py
```

### 3. Buka Browser
```
http://localhost:5000
```

## Struktur Folder
```
ews_btn/
├── app.py                  # Flask app + Algoritma ID3
├── data.xlsx               # Data EWS (Nov, Des, Jan)
├── requirements.txt
├── templates/
│   └── index.html          # Template HTML utama
└── static/
    ├── css/
    │   └── style.css       # Stylesheet
    ├── js/
    │   └── main.js         # JavaScript frontend
    └── img/
        └── btn_logo.png    # Logo BTN
```

## Fitur
- **Dashboard**: Ringkasan statistik EWS 3 bulan + grafik
- **Prediksi EWS**: Input fitur debitur → prediksi HIJAU/KUNING/MERAH
- **Analisis ID3**: Information Gain, Entropy, Feature Importance per bulan
- **Pohon Keputusan**: Visualisasi interaktif pohon ID3 (D3.js, zoom/pan)
- **Perbandingan**: Analisis perbandingan 3 bulan (bar chart + radar chart)

## Data Fitur
| Fitur | Keterangan |
|-------|-----------|
| DPD_KAT | Kategori hari keterlambatan pembayaran |
| TUNGGAKAN_KAT | Kategori total tunggakan |
| ANGSURAN_KAT | Kategori besar angsuran |
| RATE_KAT | Kategori suku bunga |
| BAYAR_BELUM | Status pembayaran bulan ini |
| KELOLAAN_KAT | Kategori jenis pengelolaan debitur |

## Label Output
- **HIJAU**: Debitur aman
- **KUNING**: Debitur perlu pemantauan
- **MERAH**: Debitur berisiko tinggi
