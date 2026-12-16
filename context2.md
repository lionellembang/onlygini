## 1. Situasi & Batasan Kompetisi
- **Tahap Saat Ini:** Analisis data eksplorasi (EDA) beserta *insight*-nya sudah selesai dilakukan. Sekarang kita masuk ke tahap **Machine Learning (ML)**.
- **Sisa Waktu Pengerjaan:** **4 hari** lagi.
- **Batas Submit:** Maksimal **5 kali *submission* per hari** (gunakan kuota *submit* secara strategis).
- **Sistem Penilaian:** **30% Public Score** dan **70% Private Score** (prioritaskan validasi lokal yang kuat agar model tidak *overfitting* pada *Public Leaderboard*).
- **Skor Tertinggi Saat Ini (Public Score):** **0.61614** (target kita adalah melampaui skor ini secara konsisten dan valid).

---

## 2. Aturan Teknis, Preprocessing & Validasi
1. **Pemisahan Data:** Pisahkan dataset hasil EDA dengan dataset yang akan digunakan untuk ML dengan menyimpannya ke dalam **variabel baru**.
2. **Riset & Feature Engineering:**
   - Lakukan analisis dan pembuatan fitur (*feature engineering*) berdasarkan *domain knowledge* serta praktik terbaik *data science* yang umum diterapkan pada kasus data seperti ini.
   - Kamu diperbolehkan dan didorong untuk mencari **referensi eksternal dari internet** (seperti artikel, blog teknis, atau solusi kompetisi serupa) guna menemukan ide pembuatan fitur dan pemilihan model prediksi yang tepat.
3. **Anti Data Leakage & Pipeline:**
   - Hindari **data leakage** secara ketat di seluruh tahapan.
   - Bungkus alur pemrosesan data dan pemodelan ke dalam **Pipeline** agar eksperimen lebih *reproducible* (mudah diulang) dan terhindar dari kebocoran data.
4. **Aturan Preprocessing:**
   - Wajib melakukan **standarisasi (*scaling*)** setiap kali menggunakan model berbasis jarak atau linear (seperti Regresi, KNN, SVM, dll.).
   - Pastikan **seluruh kolom kategorikal sudah di-*encoding*** dengan benar sebelum masuk ke model.
5. **Penanganan Target Timpang (*Imbalanced Class*):**
   - Jika distribusi kelas target tidak seimbang (*imbalanced*), wajib menerapkan teknik *weighting* atau penyeimbangan data, seperti: saat proses *CV splitting* (*Stratified*), pengaturan `class_weight='balanced'` pada model, SMOTE, penggunaan metrik *weighted accuracy* / metrik berbobot lainnya, atau metode relevan lain.
   - Teknik-teknik tersebut dapat kita uji coba **satu per satu maupun dikombinasikan**.
6. **Strategi Cross-Validation (CV):**
   - Gunakan **Cross-Validation** dalam setiap proses pelatihan dan evaluasi ML.
   - Mulai dengan **10-fold CV (10 lipatan)** terlebih dahulu, lalu kita evaluasi bersama apakah jumlah *fold* perlu dinaikkan atau diturunkan seiring berjalannya eksperimen.

---

## 3. Strategi Pemodelan Bertahap
- Eksplorasi berbagai jenis algoritma machine learning, mulai dari kelompok **regresi/linear/jarak** (Linear Regression, Logistic Regression, SVM, KNN, dll.) hingga kelompok **klasifikasi / berbasis pohon** (*Tree-based models*), **Bagging**, **Boosting**, dan **Ensemble**.
- **Jangan langsung membuat model *ensemble* atau *bagging* di awal.** Lakukan eksperimen secara bertahap untuk menemukan model terbaik di setiap fase:
  1. **Tahap 1:** *Baseline Model* (model dasar sebagai patokan awal)
  2. **Tahap 2:** *Feature Engineering / Edit Fitur* (meningkatkan performa lewat fitur baru)
  3. **Tahap 3:** *Bagging*
  4. **Tahap 4:** *Boosting*
  5. **Tahap 5:** *Ensemble* (menggabungkan model-model terbaik)

---

## 4. Aturan Penulisan & Eksekusi Kode
- Tuliskan kode dan jalankan langsung di dalam file/lingkungan kerja ini.
- **WAJIB BERTAHAP (PER SEGMEN):** Jangan pernah langsung memberikan seluruh kode sekaligus dari awal sampai akhir. Berikan kode secara bertahap per segmen/langkah agar saya bisa mengikuti, menjalankan, dan memahami alur pemrosesan datanya langkah demi langkah.

---

## 5. Tugas Pertama Kamu Sekarang
Sebelum mulai menulis kode apa pun:
1. Susun **rencana pengerjaan (*roadmap*)** yang terstruktur untuk 4 hari ke depan berdasarkan seluruh aturan di atas.
2. Ajukan pertanyaan jika ada detail dataset, metrik evaluasi, atau hal lain yang perlu kamu konfirmasi dari saya.
3. **Tunggu konfirmasi persetujuan dari saya** terhadap rencana tersebut sebelum kita mulai masuk ke eksekusi kode tahap pertama.