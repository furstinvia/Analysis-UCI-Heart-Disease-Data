# 🫀 Heart Disease Dataset Analysis

## Deskripsi Dataset
Dataset **Heart Disease** merupakan **dataset tabular** yang berisi data medis pasien dengan 14 fitur klinis seperti usia, jenis kelamin, tekanan darah, kadar kolesterol, hasil elektrokardiografi, denyut jantung maksimal, hingga riwayat angina. Kolom targetnya adalah **`num`**, yang menunjukkan ada atau tidaknya penyakit jantung (0 = sehat, 1–4 = tingkat keparahan penyakit). Dataset ini banyak digunakan sebagai benchmark dalam penelitian machine learning, terutama untuk membangun model klasifikasi risiko penyakit jantung.

- **Sumber Dataset:** [Kaggle – Heart Disease Data](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)  
- **Jenis Data:** Tabular  
- **Jumlah Fitur:** 14 fitur + 1 target  
- **Jumlah Data:** 303 entri  

---

## Fitur-fitur
1. **age** → usia pasien  
2. **sex** → jenis kelamin (1 = laki-laki, 0 = perempuan)  
3. **cp** → tipe nyeri dada (0–3)  
4. **trestbps** → tekanan darah istirahat (mmHg)  
5. **chol** → kadar kolesterol (mg/dl)  
6. **fbs** → gula darah puasa > 120 mg/dl (1 = true, 0 = false)  
7. **restecg** → hasil electrocardiographic (0–2)  
8. **thalach** → denyut jantung maksimal  
9. **exang** → angina akibat olahraga (1 = ya, 0 = tidak)  
10. **oldpeak** → depresi ST akibat olahraga dibanding istirahat  
11. **slope** → kemiringan segmen ST saat olahraga (0–2)  
12. **ca** → jumlah pembuluh utama (0–3)  
13. **thal** → thalassemia (3 = normal, 6 = fixed defect, 7 = reversible defect)  
14. **num** → **target** (0 = sehat, 1–4 = penyakit jantung)  

---

## Penyelesaian Problem
Beberapa task machine learning yang bisa diselesaikan dengan dataset ini antara lain:

- **Klasifikasi Biner** → Memprediksi apakah pasien punya penyakit jantung (num > 0) atau tidak (num = 0).  
- **Multi-class Classification** → Mengklasifikasi tingkat keparahan penyakit (num = 0,1,2,3,4).  
- **Clustering (Unsupervised)** → Mengelompokkan pasien berdasarkan kemiripan fitur, misalnya usia, kolesterol, tekanan darah.  
- **Regression (Prediksi nilai kontinu)** → Memprediksi nilai kontinu seperti denyut jantung maksimal (**thalach**) atau kadar kolesterol (**chol**).  
- **Feature Selection** → Mengidentifikasi fitur paling berpengaruh terhadap diagnosis penyakit jantung.  
- **Anomaly Detection** → Mendeteksi pasien dengan profil kesehatan yang tidak biasa.  

---







