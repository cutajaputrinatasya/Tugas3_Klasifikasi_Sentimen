# Tugas 3 — Klasifikasi Sentimen Ulasan E-Commerce Bahasa Indonesia

**Nama:** Cut Aja Putri Natasya
**NIM:** 24146005
**Mata Kuliah:** Natural Language Processing (SIF301)
**Program Studi:** Sistem Informasi, Fakultas Teknik, Universitas Abulyatama

## Deskripsi

Membandingkan tiga model klasifikasi sentimen (Naive Bayes, Logistic Regression, dan SVM) pada dataset ulasan e-commerce berbahasa Indonesia, dengan fitur TF-IDF dan preprocessing yang sama seperti Tugas 2.

## Isi Repository

| File                                | Keterangan                                     |
| ----------------------------------- | ---------------------------------------------- |
| `Tugas3_Klasifikasi_Sentimen.ipynb` | Notebook utama (kode dan hasil)                |
| `dataset_sentimen_kompleks.csv`     | Dataset 98 ulasan (49 positif, 49 negatif)     |
| `hasil_evaluasi.csv`                | Tabel metrik evaluasi ketiga model             |
| `images/`                           | Confusion matrix dan grafik perbandingan model |

## Langkah

1. Preprocessing: case folding, cleaning, tokenisasi, stopword removal
2. Split data 80% training dan 20% testing (stratified)
3. Ekstraksi fitur TF-IDF (unigram + bigram)
4. Training MultinomialNB, Logistic Regression, dan LinearSVC
5. Evaluasi: Accuracy, Precision, Recall, F1-Score, dan Confusion Matrix
6. Perbandingan model (ditambah 5-fold cross-validation sebagai penentu)

## Hasil

| Model               | Accuracy | Precision | Recall | F1-Score | CV F1  |
| ------------------- | -------- | --------- | ------ | -------- | ------ |
| Naive Bayes         | 0.8500   | 0.8535    | 0.8500 | 0.8496   | 0.8043 |
| Logistic Regression | 0.8500   | 0.8535    | 0.8500 | 0.8496   | 0.8041 |
| SVM (LinearSVC)     | 0.8500   | 0.8535    | 0.8500 | 0.8496   | 0.8037 |

Ketiga model seri pada data testing. Berdasarkan rata-rata F1 cross-validation, **Naive Bayes** menjadi model terbaik, dengan selisih yang sangat tipis.

## Cara Menjalankan

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook Tugas3_Klasifikasi_Sentimen.ipynb
```
