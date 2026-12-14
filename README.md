# Voice-to-Voice Sentiment Analysis & STT Error Evaluation System

Sistem Analisis Sentimen Suara ke Suara (*Voice-to-Voice*) Bahasa Indonesia dan Evaluasi Pengaruh Kesalahan *Speech-to-Text* (STT) terhadap Hasil Klasifikasi. Dilengkapi dengan penyimpanan riwayat analitik cloud via Neon PostgreSQL dan ekspor laporan tabular (Excel/PDF).

---

## 📌 Ringkasan Proyek

Sistem ini menerima masukan ucapan lisan berbahasa Indonesia melalui peramban web (*microphone*), melakukan transkripsi otomatis menggunakan Google Speech Recognition, menerapkan serangkaian pra-pemrosesan teks (normalisasi kata gaul, reduksi karakter berulang, pembersihan jeda vokal lisan, serta koreksi ejaan peka konteks berbasis Bigram LM), kemudian mengklasifikasikan polaritas sentimen (Positif, Netral, Negatif) menggunakan model **`sklearn.svm.SVC` dengan kernel linear** (`SVC(kernel="linear", C=1.0, probability=True, decision_function_shape="ovr")`) dan pembobotan **TF-IDF**. Hasil analisis disajikan secara transparan di antarmuka web dan direspon kembali dalam bentuk audio lisan melalui Text-to-Speech (gTTS).

---

## 🔄 Alur & Arsitektur Sistem

1. **Halaman Pembuka (`/`)**: Pengguna membuka antarmuka awal ([templates/index.html](templates/index.html)) dan menekan tombol **Mulai** untuk masuk ke halaman utama (`/main`).
2. **Perekaman Audio di Browser ([static/js/record.js](static/js/record.js))**:
   - Browser merekam suara melalui mikrofon (`MediaRecorder` / Web Audio API) dengan *Voice Activity Detection* (VAD) untuk mendeteksi jeda hening otomatis.
   - Audio di-downsample menjadi **16 kHz Mono PCM WAV** agar langsung kompatibel dengan server lokal maupun Vercel Serverless (tanpa wajib FFmpeg).
3. **Transkripsi & Pipeline NLP ([app.py](app.py))**:
   - Endpoint `/analyze` menerima audio WAV, menghitung durasi, lalu mengirimkannya ke **Google Speech Recognition (`id-ID`)**.
   - Teks mentah melewati `text_normalization` ([preprocessing/normalization.py](preprocessing/normalization.py)) dan `context_aware_spelling` ([preprocessing/context_spelling.py](preprocessing/context_spelling.py)) menggunakan Bigram LM ([preprocessing/ngram_model.py](preprocessing/ngram_model.py)) dan kamus [model/corpus.txt](model/corpus.txt).
4. **Klasifikasi Sentimen ([app.py](app.py) & [model/rulebased.py](model/rulebased.py))**:
   - Teks diperiksa terlebih dahulu oleh *rule-based guard* (deteksi umpatan, konteks hewan literal, dan kalimat formal).
   - Jika tidak cocok aturan, teks diubah menjadi vektor **TF-IDF** (`tfidf_vectorizer3.pkl`) dan diprediksi oleh model **Linear SVC** (`svm_model3.pkl`).
5. **Umpan Balik Suara (TTS) & Evaluasi Koreksi**:
   - Hasil sentimen diubah menjadi audio Bahasa Indonesia oleh **gTTS** dan diputar di browser.
   - Pengguna dapat mengedit transkrip yang salah dengar pada panel **Evaluasi Koreksi Teks** (`/reanalyze_text`) untuk melihat perubahan sentimen serta **Word Edit Distance**.
6. **Penyimpanan Riwayat & Ekspor ([db.py](db.py) & [exporter.py](exporter.py))**:
   - Setiap hasil analisis dan koreksi disimpan ke database **Neon PostgreSQL** (`speech_history`) dan dapat diekspor ke **Excel (`.xlsx`)** maupun **PDF**.

---

## 📂 Struktur Direktori Proyek (Standar Industri)

```
FLASK2/
├── api/
│   └── index.py               # Entry point Vercel Serverless Function (WSGI handler)
├── docs/                      # Dokumentasi teknis, arsitektur, dan spesifikasi produk
│   ├── PRD.md                 # Product Requirements Document
│   ├── DESIGN.md              # Spesifikasi desain sistem & UI/UX
│   ├── architecture.md        # Diagram dan dokumentasi arsitektur sistem resmi
│   ├── agent.md               # Panduan operasional AI coding agent
│   └── README.txt             # Catatan pengembang legacy
├── model/
│   ├── model3/
│   │   ├── svm_model3.pkl        # Model SVC(kernel="linear") terlatih
│   │   ├── tfidf_vectorizer3.pkl # TF-IDF Vectorizer (5.000 fitur)
│   │   └── label_encoder.pkl     # Label encoder kelas sentimen
│   ├── corpus.txt             # Kosakata Bahasa Indonesia bawaan proyek
│   ├── data_training.csv      # Dataset sentimen teks (15.099 entri)
│   └── rulebased.py           # Guard kalimat formal & deteksi umpatan
├── preprocessing/
│   ├── normalization.py       # Pipeline normalisasi teks lisan ke baku
│   ├── context_spelling.py    # Koreksi ejaan peka konteks
│   ├── ngram_model.py         # Implementasi Bigram Language Model
│   ├── spelling_candidate.py  # Pembangkit kandidat berbasis Levenshtein
│   └── lexicon.py             # Leksikon kata makian, pronomina, intensifier
├── scripts/                   # Skrip evaluasi offline, automasi, & push git
│   ├── evaluate.py            # Skrip evaluasi performa model ilmiah (offline benchmark)
│   └── push.bat               # Skrip automasi git add, commit, dan push ke GitHub
├── static/
│   ├── css/
│   │   └── style.css          # Desain antarmuka responsif
│   ├── js/
│   │   └── record.js          # Logika perekaman, VAD, state machine UI
│   └── tts/                   # Direktori penyimpanan sementara file audio gTTS
├── templates/
│   ├── index.html             # Halaman pembuka / splash screen
│   └── main.html              # Halaman kerja utama aplikasi
├── app.py                     # Server web Flask utama & routing API lokal
├── db.py                      # Koneksi & utilitas database Neon PostgreSQL
├── exporter.py                # Utilitas generator ekspor dokumen Excel & PDF
├── requirements.txt           # Daftar dependensi Python (dioptimalkan untuk Vercel)
├── vercel.json                # Konfigurasi routing deployment Vercel
├── .vercelignore              # Filter payload Vercel (mengecualikan ffmpeg 260MB & venv)
├── .gitignore                 # Konfigurasi ignore file Git
├── run.bat                    # Skrip peluncur cepat aplikasi di sistem Windows
└── README.md                  # Dokumentasi utama proyek
```

---

## ⚙️ Prasyarat Sistem & Dependensi

1. **Sistem Operasi**: Windows 10/11 (64-bit), Linux, atau macOS.
2. **Python**: Python 3.11 atau 3.12.
3. **Versi Scikit-Learn**: Disarankan `scikit-learn>=1.5.0,<=1.7.1`.
4. **Koneksi Internet**: Diperlukan untuk mengakses Google Speech Recognition API, gTTS, dan database cloud Neon.
5. **Hardware**: Mikrofon fisik yang berfungsi dan speaker audio.

---

## 🚀 Menjalankan Aplikasi Secara Lokal (Windows)

### Cara Cepat (1-Klik):
Cukup klik ganda file:
```cmd
run.bat
```
Skrip ini akan otomatis mendeteksi virtual environment `venv`, menambahkan FFmpeg lokal ke PATH, membuka peramban web di `http://127.0.0.1:5000`, dan menjalankan server Flask.

### Cara Manual via PowerShell:
```powershell
# 1. Masuk ke direktori proyek
cd "c:\Users\VIVOBOOK\Documents\TUGAS KAMPUS NOW\PROJECT DANIA\FLASK2"

# 2. Aktifkan virtual environment
.\venv\Scripts\Activate.ps1

# 3. Jalankan server Flask
python app.py
```

---

## 📊 Menjalankan Evaluasi Ilmiah (Offline Benchmark)

Pengujian model ilmiah dilakukan secara independen dari server web menggunakan modul di dalam folder `scripts/`:

```powershell
$env:OPENBLAS_NUM_THREADS="1"
python scripts/evaluate.py
```

Skrip ini menjalankan tahapan:
1. **Akuntansi Data & Deduplikasi Sebelum Split**: Eksklusi teks berlabel konflik dan deduplikasi.
2. **Pencegahan Kebocoran Teks Identik**: Stratified split (80:20, `random_state=42`).
3. **Isolasi Penuh Test Set**: `TfidfVectorizer` dan `BigramLM` hanya di-fit pada data train.
4. **Baseline Retraining Reproduksibel**: Evaluasi akurasi, presisi, recall, dan macro-F1.
5. **Evaluasi Diagnostik**: Pengujian diagnostik terhadap artefak tersimpan `svm_model3.pkl`.
6. **Simulasi Sensitivitas Distorsi Teks**: Menguji ketahanan model terhadap variasi derau kata (5%, 10%, 20%).

---

## ☁️ Panduan Deploy ke Vercel melalui Local CLI

Repositori ini telah disiapkan secara penuh dengan konfigurasi Vercel:
- `api/index.py` (WSGI handler untuk serverless runtime).
- `vercel.json` (Konfigurasi routing serverless).
- `.vercelignore` (Mencegah upload binary FFmpeg lokal 260MB dan folder venv agar tetap berada di bawah batas ukuran payload Vercel 250MB).

### Langkah Deploy:
1. **Buka Terminal / PowerShell di root proyek**:
   ```powershell
   cd "c:\Users\VIVOBOOK\Documents\TUGAS KAMPUS NOW\PROJECT DANIA\FLASK2"
   ```
2. **Pastikan Akun Vercel Aktif**:
   ```bash
   vercel whoami
   ```
   *(Pastikan terhubung dengan akun `daniasella29@gmail.com`)*
3. **Deploy Preview**:
   ```bash
   vercel
   ```
   Ikuti prompt interaktif (tekan Enter untuk opsi default: Link to existing project? `N`, Project name: `sentimen-analisis-tts`, etc.).
4. **Deploy ke Production**:
   ```bash
   vercel --prod
   ```
5. **Pengaturan Environment Variables di Vercel (Opsional / Database URL)**:
   Jika ingin menggunakan koneksi database Neon PostgreSQL kustom, tambahkan environment variable di dashboard Vercel atau via CLI:
   ```bash
   vercel env add DATABASE_URL
   ```

---

## 🐙 Push Pembaruan ke GitHub

Untuk melakukan commit dan push seluruh perubahan ke repositori GitHub **`daniasella29/SENTIMEN-ANALISIS-TEXT-TO-SPEECH`**:

Jalankan skrip automasi di folder `scripts/`:
```cmd
scripts\push.bat
```
Atau via perintah git standar:
```bash
git add .
git commit -m "Refactor: Standardize directory layout (docs, scripts, api) and prepare Vercel deployment"
git push origin main
```
