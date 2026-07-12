# web-threat-nlp

![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-development-orange)

**NLP-based detection of web defacement and obfuscated webshells for any PHP application (WordPress, Laravel, etc.).**

Proyek ini menggabungkan pendekatan Natural Language Processing (NLP) dan analisis kode untuk mendeteksi dua ancaman umum pada aplikasi web berbasis PHP:
1. **Defacement** – analisis teks konten halaman yang berubah.
2. **Webshell** – analisis kode sumber file (termasuk yang di-obfuscate dengan ROT13, base64, XOR, dll).

---

## 🧠 Fitur Utama

- **Deteksi Defacement Halaman**
  - Ekstrak teks terlihat dari HTML.
  - Klasifikasi `clean` vs `defaced` menggunakan TF-IDF + N-gram.
  - Threshold dinamis untuk alerting.

- **Deteksi Webshell (PHP)**
  - Tokenisasi kode PHP.
  - Deobfuscation rekursif (ROT13, base64, hex, kombinasi).
  - Analisis AST (Abstract Syntax Tree) untuk mendeteksi panggilan fungsi berbahaya (`eval`, `system`, dsb.).
  - Model Random Forest / XGBoost pada fitur token & entropi string.

- **Pipeline Terintegrasi**
  - Preprocessing teks & kode.
  - Feature extraction untuk kedua modul.
  - API sederhana untuk klasifikasi real-time.

---

## 📁 Struktur Direktori (Rencana)

```
web-threat-nlp/
├── README.md
├── requirements.txt
├── config.yaml
├── data/
│   ├── raw/                 # Dataset mentah (snapshot halaman, file PHP)
│   └── processed/           # Hasil preprocessing
├── notebooks/               # Eksperimen & analisis data
├── src/
│   ├── deface/              # Modul deteksi defacement
│   │   ├── preprocess.py
│   │   ├── features.py
│   │   └── model.py
│   ├── webshell/            # Modul deteksi webshell
│   │   ├── deobfuscator.py  # Decoder ROT13/base64
│   │   ├── tokenizer.py
│   │   ├── ast_analyzer.py
│   │   └── model.py
│   ├── api/                 # Flask/FastAPI endpoint
│   └── utils.py
├── tests/
└── .gitignore
```

---

## 🔧 Workflow Umum

### 1. Deteksi Defacement (Konten Halaman)
1. Ambil HTML halaman target.
2. Ekstrak teks terlihat (visible text, title, meta).
3. Preprocessing: lowercasing, hapus JS/CSS, normalisasi leet speak.
4. Ekstrak fitur TF-IDF + n-gram karakter.
5. Klasifikasi menggunakan model Logistic Regression/SVM.
6. Jika probabilitas `defaced` > threshold → alert.

### 2. Deteksi Webshell (Kode PHP)
1. Baca file PHP.
2. **Deobfuscation Pipeline:**
   - Deteksi pola `eval(str_rot13(...))`, `base64_decode(...)`.
   - Dekode berulang hingga tidak ada perubahan.
3. Tokenisasi kode hasil decoding.
4. Bangun fitur:
   - N-gram token PHP.
   - Entropi string literal.
   - Fitur AST: jumlah fungsi `eval`, `exec`, variabel superglobal yang dieksekusi.
5. Klasifikasi dengan XGBoost.
6. Jika probabilitas `webshell` > 0.8 → isolasi file.

---

## ⚙️ Instalasi (akan datang)

```bash
git clone https://github.com/username/web-threat-nlp.git
cd web-threat-nlp
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## 🧪 Penggunaan (Contoh API)

```python
# Deteksi defacement
import requests
response = requests.post('http://localhost:5000/detect/deface', json={'url': 'https://example.com'})
print(response.json())  # {'prediction': 'defaced', 'confidence': 0.92}

# Deteksi webshell
files = {'file': open('suspicious.php', 'rb')}
response = requests.post('http://localhost:5000/detect/webshell', files=files)
print(response.json())  # {'prediction': 'webshell', 'confidence': 0.95}
```

---

## 📊 Evaluasi Model

| Modul        | Metrik     | Target Skor |
|--------------|------------|-------------|
| Defacement   | Recall (defaced) | ≥ 0.95      |
|              | Precision        | ≥ 0.90      |
| Webshell     | Recall (webshell)| ≥ 0.97      |
|              | Precision        | ≥ 0.95      |

*Dievaluasi dengan cross-validation dan uji adversarial terhadap variasi obfuscation.*

---

## 🚧 Status Proyek

- [x] Studi literatur & perancangan pipeline.
- [ ] Pengumpulan dataset (defacement & webshell).
- [ ] Implementasi preprocessing.
- [ ] Training model baseline.
- [ ] Evaluasi dan tuning.
- [ ] Pengembangan API.
- [ ] Dokumentasi lengkap.

---

## 🤝 Kontribusi

Proyek ini masih dalam tahap awal. Kontribusi terbuka setelah milestone pertama. Silakan buka issue untuk diskusi atau usulan fitur.

---

## 📜 Lisensi

MIT © 2026 Priyagung Elza Yogitama
