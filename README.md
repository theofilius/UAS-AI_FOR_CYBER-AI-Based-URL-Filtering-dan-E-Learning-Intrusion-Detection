# AI-Based URL Filtering dan E-Learning Intrusion Detection

**Mata Kuliah:** IF640 — AI in Cybersecurity  |  **Fase:** UAS (Mitigasi Teknis berbasis AI/ML)

Mitigasi *intelligent phishing*, *malicious URL*, *credential harvesting*, dan *akses tidak sah ke LMS/SSO* pada sistem e-learning universitas, dengan pendekatan **layered defense berbasis Machine Learning**.

---

## Arsitektur Layered Defense

| Layer | Nama | Fungsi | Kapan bekerja |
|-------|------|--------|---------------|
| **Layer 1** | Malicious URL Filtering | Mendeteksi URL berbahaya / phishing | Sebelum user mengklik link / masuk LMS |
| **Layer 2** | E-Learning Intrusion Detection | Mendeteksi aktivitas / session mencurigakan | Setelah aktivitas masuk sistem |
| **Layer 3** | Final Decision Layer | Menggabungkan output Layer 1 + Layer 2 menjadi keputusan risiko akhir | Pengambilan keputusan akhir |

Kedua dataset **tidak digabung mentah** karena beda unit observasi & ruang fitur — integrasi dilakukan di level decision layer, bukan training.

---

## Struktur Repository

```
.
├── UAS_IF640_AI_Cybersecurity.ipynb          # Notebook utama (82 sel)
├── e_learning_intrusion_dataset_v3.csv       # Dataset Layer 2 (3000 baris)
├── malicious_phish.csv                       # Dataset Layer 1 (651k URL)
├── outputs/                                  # Grafik, CSV evaluasi, JSON summary
│   ├── eda_*.png                             # 6 grafik EDA
│   ├── confusion_matrix_*.png                # Confusion matrix model terbaik
│   ├── imp_*.csv / .png                      # Hasil Bagian 4 & 5 (CV, bias, adversarial, dll)
│   ├── *_model_comparison.csv                # Perbandingan model
│   └── project_summary.json                  # Ringkasan project
└── models/                                   # Model `.joblib` siap pakai
    ├── best_elearning_intrusion_model.joblib
    ├── best_malicious_url_filter_model.joblib
    └── url_filter_combined_features.joblib
```

---

## Cara Menjalankan

### Prasyarat
- Python 3.10+
- Library: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `joblib`, `ipykernel`
- Opsional: `xgboost` (notebook auto-skip jika tidak tersedia)

```bash
pip install pandas numpy scikit-learn matplotlib joblib ipykernel xgboost
```

### Eksekusi notebook
```bash
jupyter notebook UAS_IF640_AI_Cybersecurity.ipynb
# atau (headless):
jupyter nbconvert --to notebook --execute --inplace UAS_IF640_AI_Cybersecurity.ipynb
```

Notebook dijalankan dari atas ke bawah; semua output (grafik, CSV, model) di-export ke `outputs/` dan `models/`.

---

## Ringkasan Hasil

| Layer | Model terbaik | macro-F1 | Recall (kelas serangan) |
|---|---|---|---|
| Layer 2 — LMS Intrusion | Logistic Regression | 1.000 | 1.000 |
| Layer 1 — URL Filter | Linear SVM (TF-IDF char 3–5) | 0.964 | 0.955 |

Catatan: dataset e-learning sintetis (v3) memang *linearly separable* — dikonfirmasi via *single-feature diagnosis* (Cell IMP1) dan 5-Fold CV (std = 0). Untuk URL: Linear SVM stabil di 0.964 ± 0.001 (3-Fold CV).

---

## Komponen Lengkap di Notebook

| Bagian | Isi |
|---|---|
| **Cell 1–4** | Header, imports, konfigurasi, helpers |
| **Bagian 1** (Cell 5–15) | LMS Intrusion Detection: load → EDA → feature engineering → train 7 model → evaluasi |
| **Bagian 2** (Cell 16–24) | URL Filtering: load → preprocessing → sampling 30k/kelas → train 3 model → evaluasi |
| **Bagian 3** (Cell 25–29) | Decision Layer + demo + project summary export |
| **Bagian 4** (IMP1–IMP10) | Penyempurnaan: diagnosis 100% score, CV, baseline majority, fitur eksplisit URL, model gabungan, PR curve, risk score kontinu, traceability matrix, demo realistis |
| **Bagian 5** (LLM1–LLM3) | LLM Security & Ethical Governance: prompt injection + PII redaction, adversarial URL robustness, bias/fairness analysis per subgroup |

---

## Catatan Penting

- **Tidak ada data leakage**: kolom `threat_type`, identifier (`session_id`, `user_id`), serta raw `timestamp` / `source_ip` / `destination_ip` di-drop. Fitur waktu dan karakteristik IP tetap dipertahankan dalam bentuk turunan.
- **Bias finding**: URL filter punya recall lebih rendah untuk kategori `phishing` (~90%) dibanding `defacement` (~99%) dan `malware` (~98%) → didokumentasikan di Bagian 5 sebagai *potensi bias*.
- **Adversarial weakness**: URL filter rentan terhadap `url_encode_dots`, `replace_dots_with_dashes`, dan `append_benign_path` (bypass ~12–14%) → saran mitigasi: tambahkan layer URL normalization sebelum prediksi.

---

## Dataset Sources

- `e_learning_intrusion_dataset_v3.csv` — log aktivitas e-learning sintetis (3000 baris × 21 kolom).
- `malicious_phish.csv` — [Malicious URLs dataset, Kaggle](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset) (651k URL, 4 kategori: benign, phishing, malware, defacement).
