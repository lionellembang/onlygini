# CONTEXT & INSTRUKSI UTAMA: KOMPETISI DATA SCIENCE (KAGGLE)

## 1. Kondisi & Batasan Kompetisi
- **Sisa Waktu Pengerjaan:** **4 hari** lagi.
- **Batas Submit:** Maksimal **5 kali *submission* per hari** (gunakan kuota secara efisien).
- **Sistem Penilaian:** **30% Public Score** dan **70% Private Score** (utamakan skor *Cross-Validation* lokal yang stabil agar tidak *overfitting* terhadap *Public Leaderboard*).
- **Skor Tertinggi Saat Ini (Public Score):** **0.61614** (target kita adalah melampaui skor ini).

---

## 2. Urutan Wajib Sebelum Masuk ke Pengkodean
1. **Susun Rencana Pengerjaan (*Roadmap*):** Buat rencana kerja yang terstruktur untuk 4 hari ke depan sesuai seluruh aturan di bawah, dan ajukan pertanyaan jika ada hal yang perlu dikonfirmasi. **Tunggu konfirmasi persetujuan dari saya** sebelum mulai mengeksekusi langkah berikutnya.
2. **Pahami Data Terlebih Dahulu (Sebelum Coding):** Sebelum menulis kode ML apa pun, jelaskan terlebih dahulu kepada saya:
   - **Konteks data** dan masalah bisnis/kompetisinya.
   - ***Domain knowledge*** yang relevan dengan kasus data ini.
   - **Deskripsi setiap kolom** yang ada di dalam dataset secara jelas.

---

## 3. Aturan Preprocessing, Feature Engineering & Validasi
1. **Pemisahan Data:** Pisahkan data hasil EDA dengan data yang akan dipakai untuk proses ML dengan menyimpannya ke dalam **variabel baru**.
2. **Riset Referensi & Feature Engineering:**
   - Lakukan analisis dan pembuatan fitur (*feature engineering*) berdasarkan *domain knowledge* serta praktik terbaik *data science* yang umum digunakan pada tipe data seperti ini.
   - Cari **referensi dari luar** (seperti artikel, solusi kompetisi serupa, atau literatur terkait) mengenai cara orang-orang membuat fitur dan membangun model prediksi pada kasus data seperti ini.
3. **Evaluasi Tipe Kolom, Encoding & Scaling:**
   - Pastikan **seluruh kolom kategorikal sudah di-*encoding*** dengan tepat.
   - **Pertimbangkan ulang kolom numerik:** Evaluasi apakah ada kolom numerik yang sebenarnya lebih tepat diubah menjadi bentuk **kategori** terlebih dahulu (misalnya seperti kolom `annual income` yang bisa dikelompokkan/dikategorikan) sebelum masuk ke proses *encoding*.
   - **Wajib Standarisasi (*Scaling*):** Setiap kali menggunakan model berbasis jarak atau linear (seperti Regresi, KNN, SVM, dll.), data wajib distandarisasi terlebih dahulu.
4. **Penanganan Target Timpang (*Imbalanced Class*):**
   - Jika distribusi kelas target timpang, wajib menerapkan metode *weighting* atau penyeimbangan data, seperti: saat proses *CV splitting* (*Stratified*), parameter `class_weight='balanced'` pada model, SMOTE, metrik *weighted accuracy* / metrik berbobot lainnya, atau teknik lain yang relevan.
   - Kita bisa menguji teknik-teknik tersebut **satu per satu maupun mengombinasikannya** untuk melihat mana yang terbaik.
5. **Anti Data Leakage & Pipeline:**
   - Hindari **data leakage** secara ketat di setiap tahap pemrosesan.
   - Bungkus seluruh alur pemrosesan dan pemodelan ML ke dalam **Pipeline** agar lebih *reproducible* dan terhindar dari kebocoran data.
6. **Strategi Cross-Validation (CV):**
   - Gunakan **Cross-Validation** dalam setiap evaluasi model.
   - Mulai dari **10-fold CV** terlebih dahulu, lalu evaluasi bersama apakah jumlah *fold* perlu dinaikkan atau diturunkan seiring berjalannya eksperimen.

---

## 5. Strategi Pemodelan Bertahap
- Eksplorasi beragam algoritma machine learning, mulai dari kelompok **regresi/linear/jarak** (Linear Regression, Logistic Regression, SVM, KNN, dll.) hingga kelompok **klasifikasi / berbasis pohon** (*Tree-based models*), **Bagging**, **Boosting**, dan **Ensemble**.
- **Jangan langsung membuat model *ensemble* atau *bagging* di awal.** Lakukan secara bertahap agar kita menemukan model terbaik di setiap fase:
  1. **Tahap 1:** *Baseline Model*
  2. **Tahap 2:** *Edit Fitur / Feature Engineering*
  3. **Tahap 3:** *Bagging*
  4. **Tahap 4:** *Boosting*
  5. **Tahap 5:** *Ensemble* (menggabungkan model-model terbaik)

---

## 6. Aturan Penulisan & Eksekusi Kode
- Tuliskan kode dan jalankan langsung di dalam file/lingkungan kerja ini.
- **WAJIB BERTAHAP (PER SEGMEN):** Jangan pernah langsung memberikan seluruh kode sekaligus. Berikan kode secara bertahap per segmen langkahnya, agar saya dapat menjalankan, mengamati hasil, dan memahami alur pemrosesan datanya dari awal hingga akhir.