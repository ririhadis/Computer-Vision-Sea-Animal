# Computer Vision Sea Animal

English Version
---

The diversity of marine animals underwater brings its own sense of wonder. This project was created to introduce machines to marine animals underwater. This project can be used to identify the name of the given aquatic animal type.

---
### Data Set & Data Preparation
**DataSet**
The dataset in this project uses an image dataset with a total of 13,711 images across 23 classes. Here is the class breakdown in the dataset:

| Category             | Number of Images |
|----------------------|------------------|
| Clams                | 497              |
| Corals               | 500              |
| Crabs                | 499              |
| Dolphin              | 782              |
| Eel                  | 497              |
| Fish                 | 494              |
| Jelly Fish           | 845              |
| Lobster              | 499              |
| Nudibranchs          | 500              |
| Octopus              | 562              |
| Otter                | 500              |
| Penguin              | 482              |
| Puffers              | 531              |
| Sea Rays             | 517              |
| Sea Urchins          | 579              |
| Seahorse             | 478              |
| Seal                 | 414              |
| Sharks               | 590              |
| Shrimp               | 488              |
| Squid                | 483              |
| Starfish             | 499              |
| Turtle_Tortoise      | 1903             |
| Whale                | 572              |

with a total of 73 unique shape variations and RGB *(Red, Green, Blue)* color channels.

**Data Preparation** is carried out to prepare the image data so it can be processed using a suitable model. Here are the data preparation steps performed:
1. downloading image files from the website
2. renaming files according to the folder along with the image sequence number
3. splitting the data into training, validation, and test images with a ratio of 80% training images, 10% validation data, and 10% test data
4. performing image augmentation on the training images only
5. merging the augmented images into the training image folder
6. using an image data generator to automatically generate new image variations for each training, validation, and test folder.

---
### Model Approach & Architecture
This project uses the `EfficientNetB0` base model because it is the lightest EfficientNet model for identifying marine animal images blended with blue seawater. Besides that, this model only needs low computing power.

This project's model uses several layers so it can predict 23 classes from the image dataset, namely:

| Part | Setting | Role |
| :--- | :--- | :--- |
| `base_model_eff` | EfficientNet | Looks at the image and finds its important features |
| `Conv2D` | `64`, `(3, 3)`, `padding='same'`, `relu` | Filters those image features again inside a small `3×3` box so specific patterns in the dataset become clearer |
| `BatchNormalization` | Default | Keeps the processed numbers steady so the model learns faster and more neatly |
| `GlobalAveragePooling2D` | Default | Summarizes all those image features so they are simpler and lighter to calculate |
| `Dense` | `256`, `activation='relu'` | Connects those features with a larger capacity to recognize category patterns |
| `BatchNormalization` | Default | Steadies the combined numbers again before moving to the final guess |
| `Dropout` | `0.4` | Intentionally turns off 40% of the network at random during training so the model does not just memorize |
| `Dense` | `n`, `activation='softmax'` | Gives the final guess as percentage chances for each of the `n` image categories |

---
### Evaluation Results
Before Tuning

| Epoch   | accuracy(Train) | loss (Train) | val_accuracy     | val_loss |
| ------- | --------------- | ------------ | ---------------- | -------- |
| Epoch 3 | 0.7816 (78.16%) | 0.7145       | 0.85485 (85.49%) | 0.5167   |

After Fine-Tuning

| Epoch   | accuracy(Train) | loss (Train) | val_accuracy     | val_loss |
| ------- | --------------- | ------------ | ---------------- | -------- |
| Epoch 5 | 0.8195 (81.95%) | 0.5860       | 0.86360 (86.36%) | 0.5334   |

Overall Training, Validation, and Test Evaluation Results

| Train   | 87.09%          |
| ------- | ---------------- |
| Val     | 86.36%          |
| Test    | 85.50%          |

---
### How to Run
Quick installation step:

`pip install -r requirements.txt`

---
Versi Indonesia
---

Keanekaragaman binatang laut dibawah air menghadirkan kekaguman tersendiri. Proyek ini dibuat untuk mengenalkan mesin dengan binatang laut yang berada didalam air. Projek ini dapat digunakan untuk menginisialisasi jenis nama binatang air yang diberikan.

---
### Data Set & Tahap Persiapan Data
**Data Set** yang digunakan berasal dari website Kaggle https://www.kaggle.com/datasets/vencerlanz09/sea-animals-image-dataste .

Dataset pada projek ini menggunakan dataset gambar dengan total 13711 gambar dan 23 kelas. Berikut rincian kelas pada dataset:
| Kategori             | Jumlah Gambar |
|----------------------|-------------- |
| Clams                | 497  	       |
| Corals               | 500           |
| Crabs                | 499           |
| Dolphin              | 782           |
| Eel                  | 497           |
| Fish                 | 494           |
| Jelly Fish           | 845           |
| Lobster              | 499           |
| Nudibranchs          | 500           |
| Octopus              | 562           |
| Otter                | 500           |
| Penguin              | 482           |
| Puffers              | 531           |
| Sea Rays             | 517           |
| Sea Urchins          | 579           |
| Seahorse             | 478           |
| Seal                 | 414           |
| Sharks               | 590           |
| Shrimp               | 488           |
| Squid                | 483           |
| Starfish             | 499           |
| Turtle_Tortoise      | 1903          |
| Whale                | 572           |

dengan total unique shapes sebanyak 73 variasi dengan kanal warna RGB *(Red, Green, Blue)*

**Tahap Persiapan Data** dilakukan untuk menyiapkan data gambar bisa di proses menggunakan model yang sesuai. Berikut tahapan persiapan data yang dilakukan:
1. mengunduh file gambar dari website
2. mengubah nama file sesuai dengan folder disertai dengan urutan gambar
3. membagi data menjadi gambar latih, validasi dan uji dengan porsi 80% gambar latih, 10% data validasi dan 10% data uji
4. melakukan augmentasi gambar pada gambar latih saja
5. menggabungkan gambar hasil augmentasi ke dalam folder gambar latih
6. melakukan image data generator untuk menghasilkan variasi gambar baru secara otomatis untuk setiap folder latih, validasi dan uji.
---
### Pendekatan & Arsitektur Model
Projek ini menggunakan base model `EfficientNetB0` karena model ini merupakan model EfficientNet yang paling ringan untuk mengakurasi gambar binatang laut yang bercampur dengan warna air laut yang biru. Selain itu model ini hanya membuthkan komputasi yang rendah.  

Model projek ini menggunakan lapisan agar bisa menebak 23 kelas dari dataset gambar, yaitu:
| Bagian | Pengaturan | Tugasnya |
| :--- | :--- | :--- |
| `base_model_eff` | EfficientNet | Melihat gambar dan mencari ciri-ciri pentingnya |
| `Conv2D` | `64`, `(3, 3)`, `padding='same'`, `relu` | Menyaring ulang ciri gambar tadi dalam kotak kecil `3×3` supaya pola khusus dataset makin jelas |
| `BatchNormalization` | Bawaan | Menjaga angka hasil olahan tetap stabil supaya model lebih cepat dan rapi saat belajar |
| `GlobalAveragePooling2D` | Bawaan | Meringkas semua ciri gambar tadi supaya lebih simpel dan ringan dihitung |
| `Dense` | `256`, `activation='relu'` | Menghubungkan ciri-ciri tadi dengan kapasitas lebih besar untuk mengenali pola kategori |
| `BatchNormalization` | Bawaan | Menstabilkan lagi angka hasil gabungan sebelum masuk ke tahap tebakan akhir |
| `Dropout` | `0.4` | Sengaja mematikan 40% jaringan secara acak saat latihan supaya model tidak sekadar menghafal |
| `Dense` | `n`, `activation='softmax'` | Mengeluarkan tebakan akhir berupa peluang persentase untuk masing-masing dari `n` kategori gambar |

---
### Hasil Evaluasi
Sebelum Tuning

| Epoch   | accuracy(Train) | loss (Train) | val_accuracy     | val_loss |
| ------- | --------------- | ------------ | ---------------- | -------- |
| Epoch 3 | 0.7816 (78,16%) | 0.7145       | 0.85485 (85,49%) | 0.5167   |

Setelah Fine-Tuning

| Epoch   | accuracy(Train) | loss (Train) | val_accuracy     | val_loss |
| ------- | --------------- | ------------ | ---------------- | -------- |
| Epoch 5 | 0.8195 (81.95%) | 0.5860       | 0.86360 (86,36%) | 0.5334   |

Hasil Evaluasi Latih, Validasi dan Uji secara keseluruhan

| Train   | 87.09%          |
| ------- |---------------- |
| Val     | 86.36%          |
| Test    | 85.50%          |
---
### Cara Menjalankan
Langkah singkat instalasi:

`pip install -r requirements.txt`
