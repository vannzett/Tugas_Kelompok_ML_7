🧠 Implementasi Neural Network: Dari Machine Learning Tradisional ke Deep Learning
Repository ini berisi dokumentasi dan kode implementasi untuk tugas praktik Computer Vision. Proyek ini mendemonstrasikan transisi dari pendekatan Machine Learning (ML) tradisional menuju Deep Learning (DL) menggunakan library Keras.

Untuk memahami fundamental Deep Learning sebelum masuk ke data gambar nyata, kita menggunakan dataset sintetis 2D yang dibuat secara acak untuk mengklasifikasikan 5 kelas berbeda menggunakan arsitektur Simple Dense Neural Network (DNN).

👥 Anggota Kelompok
M. Irvan Maulana Putra - 231001071
Alfadrian Januarsyah - 231001067
Tasri Zulfitriyati - 231001074
Nabila Isnaeni - 231001054
Silvia Fasya Aprilian - 231001002

🛠️ Tech Stack & Library
Bahasa: Python 3.x
Deep Learning: TensorFlow / Keras (Sequential, Dense, Activation)
Data Processing: NumPy, Scikit-Learn (LabelEncoder, train_test_split)
Visualisasi: Matplotlib, Seaborn (untuk Confusion Matrix)
Evaluasi: Scikit-Learn (classification_report, confusion_matrix)

📂 Struktur Materi & Alur Kode
Kode utama terdapat pada file Jupyter Notebook (2. Implementasi Neural Network.ipynb). Berikut adalah penjelasan alur materi dari setiap bagiannya:

1. Pendahuluan: ML vs DL
Membandingkan alur kerja sebelumnya (Haar Cascade untuk Deteksi, LBPH untuk Ekstraksi Fitur, SVM untuk Klasifikasi) yang memiliki kelemahan dalam menangani dataset besar dan noise, dengan pendekatan Deep Learning yang menangani proses tersebut secara end-to-end.

2. Bagian 0.1: Generate Dataset
Membuat data latih sintetis menggunakan fungsi generate_dataset().

Menghasilkan 100 titik koordinat (x1, x2).
Dikelompokkan ke dalam 5 kelas (0-4) dengan tambahan noise acak agar menyerupai data nyata.
Divisualisasikan menggunakan plt.scatter dengan warna rainbow.
3. Bagian 0.2: Encoding Label & Categoricalization
Mengubah format label agar dapat diproses oleh Neural Network.

Menggunakan LabelEncoder untuk mengubah label menjadi integer.
Menggunakan to_categorical untuk mengubah integer menjadi matriks One-Hot Encoding (Contoh: Kelas 3 menjadi [0, 0, 0, 1, 0]).
4. Bagian 0.3: Split Dataset
Memisahkan dataset menggunakan train_test_split.

75% data digunakan untuk Training.
25% data disimpan sebagai Testing untuk menguji model di akhir.
5. Bagian 0.4: Create Model
Membangun arsitektur jaringan saraf menggunakan Sequential API dari Keras:

Input Layer: Menerima 2 fitur (x1, x2).
Hidden Layer 1: 64 Neuron (Aktivasi ReLU).
Hidden Layer 2: 128 Neuron (Aktivasi ReLU).
Hidden Layer 3: 32 Neuron (Aktivasi ReLU).
Output Layer: 5 Neuron (Aktivasi Sigmoid).
Compile: Optimizer Adam, Loss Categorical Crossentropy, Metrics Accuracy.
Total parameter yang dilatih: 12.805.
6. Bagian 0.5: Train Model
Menjalankan proses pelatihan menggunakan model.fit().

Melatih model sebanyak 100 Epoch dengan Batch Size 64.
Menggunakan Validation Split (25% dari data latih) untuk memantau overfitting.
Menampilkan visualisasi grafik Accuracy dan Loss untuk data latih dan validasi di setiap epoch.
7. Bagian 0.6: Predict to all Test Dataset
Menguji model yang telah dilatih menggunakan 25 data uji (x_test) yang belum pernah dilihat sebelumnya menggunakan model.predict().

8. Bagian 0.7: Report Summary
Mengevaluasi hasil prediksi secara mendalam:

Confusion Matrix: Divisualisasikan dalam bentuk heatmap untuk melihat titik kebingungan model dalam membedakan kelas.
Classification Report: Menampilkan metrik Precision, Recall, F1-Score, dan Accuracy untuk setiap kelas.

🎯 Kesimpulan
Paradigma Baru: Deep Learning menawarkan pendekatan end-to-end yang lebih robust dibandingkan ML tradisional, terutama dalam menangani fitur yang kompleks.
Standarisasi Data: Proses One-Hot Encoding dan Train-Test Split adalah tahap krusial yang menentukan keberhasilan arsitektur jaringan.
Arsitektur Jaringan: Kita berhasil merancang dan melatih model Fully Connected Layer dengan memahami peran masing-masing parameter seperti Optimizer, Loss, dan Activation Function.
Evaluasi Komprehensif: Penggunaan Validation Split selama pelatihan serta Confusion Matrix di akhir evaluasi membuktikan bahwa kita tidak hanya mengejar angka akurasi, tetapi juga memahami karakter kesalahan model.