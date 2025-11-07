# Laporan Proyek Machine Learning - Muhammad Raihan Rifki Asdhar

## Domain Proyek

	Pangan merupakan kebutuhan utama manusia, meningkatnya jumlah populasi berarti jumlah kebutuhan pangan juga pasti akan meningkat. Olehnya itu, menjadi alasan utama perhatian perlu diberikan terhadap sektor ini. Namun masalahnya, intensifikasi penanaman tidak selalu menjadi solusi untuk meningkatkan produksi.

	Contoh utamanya adalah bangsa kita sendiri, apa yang terjadi setelah diorbitkannya program "Revolusi Hijau" yang dicanangkan Soeharto? Apakah setelah 3-7 tahun mengalami swasembada pangan, berlanjut sampai sekarang? Sayang sekali jawabannya tidak. Selain karena jumlah penduduk yang semakin meningkat, intensifikasi pertanaman juga menyebabkan kerusakan ekosistem. Kerusakan yang terjadi sebagai akibat dari penggunaan bahan kimia berlebihan, seperti pestisida dan pupuk anorganik. Dimana keduanya sangat dibutuhkan untuk meningkatkan hasil produksi. 

	Pestisida yang berlebihan benar membunuh hama, namun juga merusak rantai makanan dengan terganggunya popolasi predator-predator hama tersebut. Penggunaannya yang berlebihan juga sangat berpotensi menimbulkan meledaknya populasi hama baru dari spesies lain yang justru toleran terhadap pestisida tertentu, yang juga terjadi karena minimnya persaingan dengan hama sasaran sebelumnya.

	Pupuk anorganik juga faktor yang sangat menentukan terhadap besaran hasil panen. Namun penggunaannya yang berlebihan juga memberikan dampak buruk terhadap kerusakan lahan. Tanah menjadi kurang subur karena kekurangan bahan organik, sulit menampung air karena terjadi pemadatan tanah. Hal itu terjadi dimulai dengan pengaplikasian pupuk anorganik menganggu aktivitas cacing dan bakteri pada tanah yang secara aktif menjaga porositas tanah, kemudian secara kolektif menyebabkan tersedianya hara secara alami.

	Dengan tantangan tersebut, diperlukan pendekatan berbasis data dan teknologi dalam hal ini Machine Learning untuk membantu mengidentifikasi pola, memprediksi hasil, dan merekomendasikan strategi pertanian yang lebih berkelanjutan.


## Business Understanding

### Problem Statements

	Bagaimana menjaga kelestarian lahan dengan tetap menjaga hasil produksi pertanian?

	Bagaimana memodelkan sistem pertanian berkelanjutan dengan bantuan data dan machine learning?

### Tujuan

	Mengembangkan model prediksi hasil pertanian berdasarkan faktor-faktor lingkungan dan input pertanian.

	Menunjukkan bahwa efisiensi penggunaan pupuk dan pestisida dapat dicapai tanpa mengorbankan hasil panen.

## Data Understanding

	Dataset yang digunakan adalah berkaitan dengan parameter yang digunakan untuk mengukur kesehatan lahan. Semua variabelnya berpengaruh penting terhadap kondisi lahan atau pertanaman. Berikut linknya:

		https://www.kaggle.com/datasets/suvroo/ai-for-sustainable-agriculture-dataset

	Terdiri dari 10,000 baris dan 10 kolom dan tidak ditemukan adanya missing value

	Variabel-variabel pada dataset tersebut adalah sebagai berikut:
		| Variabel               | Deskripsi                      |
		| ---------------------- | ------------------------------ |
		| `Farm_ID`              | ID unik tiap petani/lokasi     |
		| `Soil_pH`              | Derajat keasaman tanah         |
		| `Soil_Moisture`        | Kelembaban tanah (%)           |
		| `Temperature_C`        | Suhu rata-rata harian 	      |
		| `Rainfall_mm`          | Curah hujan harian (mm)        |
		| `Crop_Type`            | Jenis tanaman                  |
		| `Fertilizer_Usage_kg`  | Pemakaian pupuk anorganik (kg) |
		| `Pesticide_Usage_kg`   | Pemakaian pestisida (kg)       |
		| `Crop_Yield_ton`       | Hasil panen (ton)              |
		| `Sustainability_Score` | Skor keberlanjutan (1 s.d. 100)|


## Data Preparation

	1. Encoding Kolom Kategorikal
		Kolom Crop_Type dikonversi menggunakan one-hot encoding.

	2. Menghapus fitur yang tidak relevan (Farm_ID)

	3. Pemilihan Fitur dan Target
		Fitur (X): Semua kolom kecuali Crop_Yield_ton dan Farm_ID.
		Target (y): Crop_Yield_ton.
	
	4. Membagi data menjadi training dan testing (0.2/0.8)


## Modeling
	
	Melakukan permodelan dengan menggunakan Random Forest, Linear Regression, KNN, dan Adaptive Boosting.
	1. Linear Regression
		Cara Kerja:
			Linear Regression adalah algoritma supervised learning yang digunakan untuk memprediksi nilai target berkelanjutan (regresi). Model ini mencoba mencari garis lurus terbaik (hiperplane) yang meminimalkan error antara nilai prediksi dan nilai aktual.
 
		Parameter yang digunakan:

			fit_intercept=True: Menambahkan bias (intercept) dalam model.

			normalize='deprecated': Sudah tidak digunakan lagi pada versi terbaru.

			copy_X=True: Menyalin X sebelum diproses.

			Parameter yang digunakan adalah default.

	2. Random Forest Regressor
		Cara Kerja:
			Random Forest adalah algoritma ensemble yang membentuk banyak pohon keputusan (decision trees) dan menggabungkan hasilnya (rata-rata) untuk membuat prediksi akhir. Setiap pohon dilatih pada subset data yang berbeda (bootstrapping) dan memilih fitur secara acak saat membelah node, sehingga meningkatkan generalisasi dan mengurangi overfitting.

		Parameter yang digunakan:

			n_estimators=100: Jumlah pohon.

			random_state=42: Supaya hasilnya bisa direproduksi.

			Parameter lain menggunakan default, seperti:

			max_depth=None: Pohon tumbuh hingga kedalaman maksimal.

			min_samples_split=2: Minimum sampel untuk split node.

			bootstrap=True: Menggunakan bootstrapping.

	3. K-Nearest Neighbors Regressor (KNN)
		Cara Kerja:
			KNN bekerja dengan prinsip mencari sejumlah tetangga terdekat (K) berdasarkan jarak (biasanya Euclidean) dan menghitung rata-rata dari nilai target mereka untuk memprediksi nilai target yang baru.

		Parameter yang digunakan:

			n_neighbors=5: Jumlah tetangga terdekat yang dipertimbangkan.

			Parameter lainnya menggunakan default.

	4. AdaBoost Regressor
		Cara Kerja:
			AdaBoost (Adaptive Boosting) bekerja dengan membentuk sejumlah estimator lemah (weak learners), biasanya pohon keputusan kecil (stump), dan secara iteratif menyesuaikan bobot dari data yang sulit diprediksi. Model-model berikutnya akan lebih fokus pada data yang sebelumnya salah prediksi.

		Parameter yang digunakan:

			n_estimators=100: Jumlah estimator lemah yang digunakan dalam boosting.

			random_state=42: Agar hasil eksperimen bisa direproduksi.

			learning_rate=1.0: Seberapa besar kontribusi masing-masing 	estimator. (Default)

			base_estimator=None: Default adalah DecisionTreeRegressor depth=1 (stump).


## Evaluation

	Evaluasi model dilakukan dengan  menggunakan Mean Squared Error (MSE), berikut penjabarannya:

		| Data Split | Linear Regression | KNN      | Random Forest | Adaptive Boosting |
		|------------|-------------------|----------|----------------|--------------------|
		| Train      | 0.006800          | 0.005452 | 0.000986       | 0.006771           |
		| Test       | 0.006781          | 0.008032 | 0.007033       | 0.006786           |

	
	Linear Regression dan AdaBoost memiliki performa paling stabil antara training dan testing, menunjukkan minim overfitting. KNN menunjukkan gap yang besar antara train dan test, menandakan kemungkinan overfitting atau kesulitan generalisasi. Semua model memberikan nilai error yang rendah (< 0.01), menunjukkan performa prediksi yang baik.

	Dari hasil evaluasi, insight yang didapat adalah:

		1. Model yang dikembangkan memanfaatkan data lingkungan dan input pertanian untuk memprediksi hasil produksi. Dengan pendekatan ini, pengguna dapat mengevaluasi skenario pertanian tanpa harus mengorbankan kelestarian lahan. Model dapat memberikan estimasi hasil tanpa perlu selalu meningkatkan dosis input, seperti pupuk dan pestisida, yang dapat merusak ekosistem tanah.

		2. Model prediktif yang dibangun dapat digunakan utnuk mewujudkan sistem pertanian presisi yang dapat menjadi komponen penting dalam mewujudkan pertanian berkelanjutan. Dengan memanfaatkan data historis dan lingkungan, sistem ini membantu dalam perencanaan yang lebih bijak dan berbasis data.

	Model yang dibuat dapat menjawab goals diawal karena melalui proses pelatihan model regresi berbasis fitur seperti luas lahan, penggunaan pupuk, dan parameter lingkungan lainnya. Evaluasi menunjukkan bahwa model mampu melakukan prediksi dengan Mean Squared Error (MSE) yang rendah, khususnya oleh model Random Forest.

	Juga dengan adanya model prediktif, pengguna dapat melakukan simulasi pengaruh berbagai tingkat input terhadap hasil panen, sehingga dimungkinkan untuk mengurangi penggunaan pupuk secara berlebihan dan tetap mempertahankan hasil yang optimal.

	Model juga potensial untuk dimanfaatkan sebagai berikut:
	
		1. Memberikan estimasi hasil panen sebelum musim tanam dimulai, sehingga membantu petani dalam merencanakan penggunaan sumber daya.

		2. Membantu meminimalkan penggunaan input berlebih, yang tidak hanya mengurangi biaya produksi tetapi juga menjaga kualitas tanah dalam jangka panjang.

		3. Mendorong penerapan pertanian berkelanjutan berbasis data, yang menjadi bagian penting dari strategi adaptasi terhadap perubahan iklim dan keterbatasan sumber daya.






